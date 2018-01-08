## Contents
- [Why can't I do day arithmetic on a `year_month_day`?](#day_arithmetic)
- [Why is `%A` failing?](#week_day_parse_bug)
- [Why is `local_t` not a proper clock?](#local_t)
- [Why can't I compare instances of `zoned_time`?](#zoned_time_comparison)
***

<a name="day_arithmetic"></a>
### Why can't I do day arithmetic on a `year_month_day`?

This library is meant to be a foundational library upon which you can efficiently build higher-level date libraries (like tz.h). A core component of this library is that it makes expensive computations explicit, so that you can see where they are in your code. Higher-level code can hide these expensive/explicit operations as desired.

A good way to estimate the cost of any given date computation is to count the number of conversions from a field type (e.g. `year_month_day` or `year_month_weekday`) to a serial type (e.g. `sys_days`), and vice-versa.  As an example, here is a real-world example (found in the issues list):

We need to compute the day after the 3rd Tuesday of the month.  If day-oriented arithmetic was allowed on `year_month_weekday`, that would be in the form of a function like this:

    constexpr
    year_month_weekday
    operator+(const year_month_weekday& ymwd, const days& dd) noexcept
    {
        return year_month_weekday{sys_days{ymwd} + dd};
    }

The programmer would probably use it like this:

    year_month_day
    get_meeting_date(year y, month m)
    {
        return year_month_day{tue[3]/m/y + days{1}};
    }

That is super-compact syntax!  Here is what it costs:

1. Convert `tue[3]/m/y` (`year_month_weekday`) to `sys_days` in order to add `days`.
2. Convert the `sys_days` computed back to `year_month_weekday`.
3. Convert the temporary `year_month_weekday` computed in 2 back to `sys_days`.
4. Convert the `sys_days` to a `year_month_day`.

4 conversions.

Here is the way you have to write this function today (because `tue[3]/m/y + days{1}` is a compile-time error):

    year_month_day
    get_meeting_date(year y, month m)
    {
        return year_month_day{sys_days{tue[3]/m/y} + days{1}};
    }

The syntax is slightly more verbose in that you have to explicitly convert the `year_month_weekday` into a `sys_days` in order to perform the day-oriented arithmetic.  Here is what it costs:

1. Convert `tue[3]/m/y` (`year_month_weekday`) to `sys_days` in order to add `days`.
2. Convert the `sys_days` to a `year_month_day`.

2 conversions.  Roughly twice as fast!

This philosophy is similar to that which we have for containers:  It would be super easy to create `vector<T>::push_front(const T&)`.  But that would make it too easy for programmers to write inefficient code.  The compiler helps remind the programmer that perhaps `deque<T>` or `list<T>` would be a better choice when he attempts to code with `vector<T>::push_front(const T&)`.

It would be very easy to add `T& list<T>::operator[](size_t index)`.  But that would encourage the programmer to use `list<T>` when a random-access container would probably be more appropriate for the task.

This library continues in that tradition:  The expensive operations are not hidden.

<a name="week_day_parse_bug"></a>
### Why is `%A` failing?

This program is supposed to work:

```c++
#include "date/date.h"
#include <iostream>
#include <sstream>

int
main()
{
    using namespace date;
    std::istringstream in{"Sun 2016-12-11"};
    sys_days tp;
    in >> parse("%A %F", tp);
    std::cout << tp << '\n';
}
```

But for me it outputs `1970-01-01` and `in.fail()` is true.

_Answer:_ This is a bug in your std::lib `std::time_get` facet.  It _should_ use both `%a` and `%A` identically, and these should both parse either the abbreviated or full `week_day` name in a case-insensitive manner.  Unfortunately some implementations won't do that, resulting in this failure.  These same implementations have the same bug with `%b` and `%B` (month names).

You can work around this bug by compiling with `-DONLY_C_LOCALE`.  This flag restricts you to the "C" locale, but it also avoids use of your `std::time_get` and `std::time_put` facets, instead implementing that logic within this library.

<a name="local_t"></a>
### Why is `local_t` not a proper clock?

`local_time` is a `time_point<local_t, Duration>`, where `local_t` is just an empty `struct`.  Every other `time_point` has a proper clock with (`now()`) for that template parameter.  Why is `local_time` special this way, and won't this make generic programming with `time_point`s harder?

This was done because `local_time` _is_ different from all other `time_point`s.  It has no associated timezone.  Thus it has no epoch.  A `local_time` could be paired with _any_ timezone.  For example:

    auto tp = local_days{nov/6/2016} + 7h;

This represents Nov. 6, 2016 07:00:00 in _any_ timezone.  To make this time_point concrete, you have to pair it with a specific timezone:

    auto zt = make_zoned("America/New_York", tp);

Now `zt` represents Nov. 6, 2016 07:00:00 in New York.  We could have just as easily paired it with any other timezone, including `current_zone()`.

Now imagine if `local_time` had an associated clock with which you could call `now()`:  What would this code mean?

    std::this_thread::sleep_until(tp);

This would be a logic error because it is _ambiguous_ what time to sleep until.  As specified, with `local_t` being an empty `struct`, the above line of code (a logic error) does not compile:

    error: no member named 'now' in 'date::local_t'
        while (_Clock::now() < __t)
               ~~~~~~~~^
    note: in instantiation of function template specialization
       'std::this_thread::sleep_until<date::local_t, std::chrono::hours>>' requested here
        std::this_thread::sleep_until(tp);

So this is yet another example of errors being detected at compile time, rather than letting them happen at run time.

The proper way to do this is to pair `tp` with some timezone creating a `zoned_time` (`zt` above), and then saying:

    std::this_thread::sleep_until(zt.get_sys_time());

This compiles and will do exactly what it looks like it does:  Sleeps until Nov. 6, 2016 07:00:00 in New York.  This works correctly even if there is a daylight saving transition between the time the `sleep_until` is called, and the time to wake up (currently such a transition is scheduled 6 hours earlier than the wakeup time).  It works because all `sleep_until` has to worry about is the `sys_time` (`time_point<system_clock, Duration>`) it was handed, and that `sys_time` has been correctly mapped from "America/New_York".

<a name="zoned_time_comparison"></a>
### Why can't I compare instances of `zoned_time`?

When working with `zoned_time` objects, it seems natural that one should be able to make comparisons between two instances in relation to the instant in time each represents.  Though each `zoned_time` references a `sys_time`, it also has an associated local timezone complicates the consideration of how operators like `<` should be defined.  Such operations could be defined relative to `sys_time` or to `sys_time` and `time_zone*`, though there are issues with each.  For two instances of `zoned_time` `x` and `y`, `operator<` could be defined as `x.get_sys_time() < y.get_sys_time()`; however, there would then be cases where `!(x < y) && !(y < x) && x != y`, which breaks not only with tradition but probably several algorithms as well. I.e. if `x` and `y` have the same `sys_time`, but different `time_zone*`.

In the case that comparison is required by an application, named functors or lambdas defining the comparison operations should be used.
