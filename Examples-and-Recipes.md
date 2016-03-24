This page contains examples and recipes contributed by community members. Feel free to add your own contributions by clicking on the "Edit" button. Please "sign" your contributions by adding a link to your GitHub profile. **But please understand that your contributions will henceforth be considered donated under the [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/)**.  If this requirement is a problem for anyone, bring it to Howard's attention and we will try to work out a compromise.

##Contents
- [Obtaining a `time_point` from `y/m/d h:m:s` components](#time_point_to_components)
- [Obtaining `y/m/d h:m:s` components from a `time_point`](#components_to_time_point)
- [Normalizing `y/m/d` when it is `!ok()`](#normalize)
- [Converting from {year, microseconds} to CCSDS](#ccsds)
- [Difference in months between two dates](#deltamonths)
- [Parsing ISO strings](http://stackoverflow.com/a/33438989/576911)
- [Working with the ISO week-based year](#iso_week)
- [2Gs Birthday](#birthday2gs)
- [Calculating Ordinal Dates](#year_day)
- [Find all instances when a daylight savings shift is not 1 hour](#tz_search)
- [How many timezones are using daylight saving?](#tz_daylight)

***

<a name="time_point_to_components"></a>
### Obtaining a `time_point` from `y/m/d h:m:s` components
(by [ecorm](https://github.com/ecorm))

See http://stackoverflow.com/questions/31711782.

```c++
using namespace std::chrono;
using namespace date;
// Component values (as obtained from an UI form, for example)
int y=2015, m=7, d=30, h=12, min=34, s=56;
auto ymd = year(y)/m/d; // Yields a year_month_day type
if (!ymd.ok())
    throw std::runtime_error("Invalid date");
system_clock::time_point = day_point(ymd) +
                           hours(h) + minutes(min) + seconds(s);
```

Alternatively, using `struct tm` to hold the components:

```c++
// Ignores tm_isdst!
template <typename Clock, typename Duration>
void to_time_point(const std::tm& t,
                   std::chrono::time_point<Clock, Duration>& tp)
{
    using namespace std::chrono;
    using namespace date;
    int y = t.tm_year + 1900;
    auto ymd = year(y)/(t.tm_mon+1)/t.tm_mday; // Yields a year_month_day type
    if (!ymd.ok())
        throw std::runtime_error("Invalid date");
    tp =  day_point(ymd) +
          hours(t.tm_hour) + minutes(t.tm_min) + seconds(t.tm_sec);
}

std::chrono::system_clock::time_point tp;
std::tm components = {...};
to_time_point(components, tp);
```

<a name="components_to_time_point">
### Obtaining `y/m/d h:m:s` components from a `time_point`
(by [ecorm](https://github.com/ecorm))

```c++
using namespace date;
auto time = std::chrono::system_clock::now();
auto daypoint = floor<days>(time);
auto ymd = year_month_day(daypoint);   // calendar date
auto tod = make_time(time - daypoint); // Yields time_of_day type

// Obtain individual components as integers
auto y   = int(ymd.year());
auto m   = unsigned(ymd.month());
auto d   = unsigned(ymd.day());
auto h   = tod.hours().count();
auto min = tod.minutes().count();
auto s   = tod.seconds().count();
```

Alternatively, using `struct tm` to hold the components:

```c++
template <typename Clock, typename Duration>
std::tm to_calendar_time(std::chrono::time_point<Clock, Duration> tp)
{
    using namespace date;
    auto date = floor<days>(tp);
    auto ymd = year_month_day(date);
    auto weekday = year_month_weekday(date).weekday_indexed().weekday();
    auto tod = make_time(tp - date);
    days daysSinceJan1 = date - day_point(ymd.year()/1/1);

    std::tm result;
    std::memset(&result, 0, sizeof(result));
    result.tm_sec   = tod.seconds().count();
    result.tm_min   = tod.minutes().count();
    result.tm_hour  = tod.hours().count();
    result.tm_mday  = unsigned(ymd.day());
    result.tm_mon   = unsigned(ymd.month()) - 1u; // Zero-based!
    result.tm_year  = int(ymd.year()) - 1900;
    result.tm_wday  = unsigned(weekday);
    result.tm_yday  = daysSinceJan1.count();
    result.tm_isdst = -1; // Information not available
    return result;
}

auto t = to_calendar_time(std::chrono::system_clock::now());
std::cout << t.tm_year << "-" << t.tm_mon << "-" << t.tm_day << " ";
          << t.tm_hour << ":" << t.tm_min << ":" << t.tm_sec << "\n";

```
<a name="normalize"></a>
### Normalizing `y/m/d` when it is `!ok()`
(by [Howard Hinnant](https://github.com/HowardHinnant))

The following function will "normalize" a `year_month_day`, much like `mktime` normalizes a `tm`.  This function is not part of the library, but is offered as an example if you find yourself needing things like this:

    date::year_month_day
    normalize(date::year_month_day ymd)
    {
        using namespace date;
        ymd += months{0};
        ymd = day_point(ymd);
        return ymd;
    }

The first line simply adds 0 months to the `ymd`.  If `ymd.month()` is 0, this will subtract one from the `year` and set the month to `Dec`.  If `ymd.month()` is greater than 12, the year will be incremented as many times as appropriate, and the month will be brought within the proper range.  This operation will do nothing if `ymd.month().ok()` is already true.

The second line will "normalize" the day field.  The second line requires that the month field is already normalized.  For example `2015_y/dec/32` will become `2016_y/jan/1`.  If the day field is already in range, there will be no change.

The conversion from `year_month_day` to `day_point` calls this algorithm:

http://howardhinnant.github.io/date_algorithms.html#days_from_civil

And the conversion from `day_point` back to `year_month_day` calls this algorithm:

http://howardhinnant.github.io/date_algorithms.html#civil_from_days

Example:

    int
    main()
    {
        using namespace date;
        auto ymd = 2015_y/55/250;
        std::cout << ymd << (ymd.ok() ? "\n" : " invalid date\n");
        ymd += months{0};
        std::cout << ymd << (ymd.ok() ? "\n" : " invalid date\n");
        ymd = day_point(ymd);
        std::cout << ymd << (ymd.ok() ? "\n" : " invalid date\n");
    }

Outputs:

    2015-55-250 invalid date
    2019-07-250 invalid date
    2020-03-06

The specifications for these functions do not yet guarantee this "normalization behavior."  But the implementation has been thoroughly tested for this behavior and the specification will be updated soon.

<a name="ccsds"></a>
### Converting from {year, microseconds} to CCSDS
(by [Howard Hinnant](https://github.com/HowardHinnant))

CCSDS (http://public.ccsds.org/default.aspx) has a data structure that looks like this:

    struct CCSDS
    {
        std::uint16_t days;
        std::uint32_t ms;
        std::uint16_t us;
    };

where `days` is the number of days since Jan 1, 1958, `ms` is the count of milliseconds of the current day, and `us` is the count of microseconds of the current millisecond.

A need arose to convert a {year, microsecond} data structure to the above CCSDS data structure, where the second component is the number of microseconds since the start of the year.  Furthermore, the count of microseconds includes leap seconds.

Here is a function to perform that conversion:

    CCSDS
    to_CCSDS(date::year y, std::chrono::microseconds us)
    {
        using namespace date;
        using namespace std::chrono;
        auto utc = utc_clock::sys_to_utc(day_point(y/jan/1)) + us;
        auto sys = utc_clock::utc_to_sys(utc);
        auto dp = floor<days>(sys);
        auto d = dp - day_point(1958_y/jan/1);
        us = utc - utc_clock::sys_to_utc(dp);
        auto ms = duration_cast<milliseconds>(us);
        us -= ms;
        return {static_cast<std::uint16_t>(d.count()),
                static_cast<std::uint32_t>(ms.count()),
                static_cast<std::uint16_t>(us.count())};
    }

The variable `utc` holds the “year + us” as a time point with microseconds precision.  This time point counts microseconds, including leap seconds, since 1970-01-01 00:00:00 UTC.

The next step is to find when the day started that is associated with `utc`.  To do this one must convert `utc` back to “Unix time”, and then truncate that time point to a precision of `days`, resulting in the variable `dp`.  `dp` is a count of days since 1970-01-01.  Since the required epoch is 1958-01-01, this is taken into account in creating `d`, the first value needed in the return type.

Now the number of microseconds since the start of the day needs to be computed.  The start of the day, `dp`, is converted back into the leap-second aware system, and subtracted from the microsecond time point: `utc`.  The variable `us` is reused to hold “microseconds since midnight”.  Now it is a simple computation to split this into milliseconds since midnight, and microseconds since the last millisecond.

<a name="deltamonths"></a>
### Difference in months between two dates
(by [Howard Hinnant](https://github.com/HowardHinnant))

I recently stumbled across this Stack Overflow question:

http://stackoverflow.com/q/19290421/576911

And I decided to see if I could answer it (here) using this library.  The question asks:  How can I get the number of months between two dates?  And it gives two example dates:

    auto d1 = 1_d/oct/2013;
    auto d2 = 30_d/oct/2016;

(I've converted the syntax to that of this library).

The question isn't perfectly clear since "months" is not a very precise unit.  Do we want the number of "full months"?  Or perhaps we should round to the nearest number of integral months?  Or do we want a floating-point representation of months which can show fractional months?

These are all reasonable possibilities, and you can compute all of these things with this library.  Sometimes the hardest part of a question is sufficiently refining it until you know what is really being asked.

If we want to just ignore the day-field in these dates, and then compute the number of months, that is easily done like so:

    std::cout << (d2.year()/d2.month() - d1.year()/d1.month()).count() << '\n';

This creates two `year_month` objects and subtracts them.  This gives a `std::chrono::duration` that represents a signed-integral number of months.  The output is:

    36

To include the influence of the day-fields, it is best to convert `d1` and `d2` to `day_point`s:

    auto dp1 = day_point(d1);
    auto dp2 = day_point(d2);

Now we could (for example) subtract the two `day_point`s, and round the result to the nearest integral month:

    std::cout << round<months>(dp2-dp1).count() << '\n';

This outputs:

    37

Or we could create a new `std::chrono::duration` type based on `float`, but with a period of months, and convert the difference to that:

    std::cout << duration<float, months::period>(dp2-dp1).count() << '\n';

This outputs:

    36.9617

These are all reasonable answers to the question, and all easily computable with this library.

<a name="iso_week"></a>
### Working with the ISO week-based year
(by [Howard Hinnant](https://github.com/HowardHinnant))

The [ISO week date](https://en.wikipedia.org/wiki/ISO_week_date) is an internationally recognized system of counting weeks of the year.  This is in effect a separate calendar system, though it is closely related to the Gregorian calendar.  Instead of specifying a year, month and day, each day is specified by year, week number, and day of the week.  For example 2015-W51-Sat is a fully specified date.  One can form such a date using the `<iso_week.h>` header like so:

    using namespace iso_week::literals;
    auto iso_date = 2015_y/51/sat;

Like `<date.h>`, you can specify an ISO week date in any of the three orders: y/wn/wd, wd/wn/y, wn/wd/y (big endian, little endian, mixed (american) endian).

Also like `<date.h>`, you can implicitly convert a ISO week date to `day_point`, and vice-versa.  For convenience, an alias of `date::day_point` exists as `iso_week::day_point`:

    iso_week::day_point dp = iso_date;

And recall that `day_point` is just a type alias for a `std::chrono::time_point<std::chrono::system_clock, days>`.  So the ISO week date (`iso_week:year_weeknum_weekday`) is immediately interoperable with the entire `<chrono>` library, just like `date::year_month_day` is.

    auto now = std::chrono::system_clock::now();
    auto dp = date::floor<iso_week::days>(now);
    iso_week::year_weeknum_weekday iso_date = dp;
    auto time = date::make_time(now-dp);
    std::cout << iso_date << ' ' << time << '\n';

Which just output for me:

    2016-W11-Sat 03:07:02.460737

And because `iso_week:year_weeknum_weekday` is implicitly convertible to and from `day_point`, that makes it immediately (and explicitly) convertible to any other calendar system that is implicitly convertible to and from `day_point`:

    auto civil_date = date::year_month_day{iso_date};
    std::cout << civil_date << ' ' << time << '\n';

which outputs:

    2016-03-19 03:07:02.460737

And there you have it:  `day_point` is a _Rosetta Stone_ for translating _any_ calendar to any other calendar.  Just make your calendar convert to and from `day_point`, and you have interoperability with _every_ other calendar which does so.

    using namespace date::literals;
    auto today = 2016_y/mar/19;
    std::cout << "civil   : " << today << '\n';
    std::cout << "Julian  : " << julian::year_month_day{today} << '\n';
    std::cout << "Coptic  : " << coptic::year_month_day{today} << '\n';
    std::cout << "iso_week: " << iso_week::year_weeknum_weekday{today} << '\n';

Output:

    civil   : 2016-03-19
    Julian  : 2016-03-06
    Coptic  : 1732-07-10
    iso_week: 2016-W11-Sat

This is somewhat of a teaser because as I write this the Julian and Coptic calendars aren't publicly available yet.  The software exists, but is not fully tested yet.  But more importantly, just follow the recipe in `<iso_week.h>` for your favorite calendar (convert to and from `day_point`), and your calendar is now part of the club!  Contribute your calendar so we can all use it!

<a name="birthday2gs"></a>
### 2Gs Birthday
(by [Howard Hinnant](https://github.com/HowardHinnant))

This example demonstrates both some simple date arithmetic, and how to handle discontinuities in a timezone.  Dave was born in the "America/Los_Angeles" timezone at 10:03am on April 24, 1954.  When will he be 2,000,000,000 seconds old in the same timezone?

    #include <chrono>
    #include <iostream>
    #include "date.h"
    #include "tz.h"
 
    int
    main()
    {
        using namespace std::chrono_literals;
        using namespace date;
        //  Dave was born April 24, 1954. 10:03 AM pst
        //  Want to know when he is 2 Gigaseconds old
        auto birth = day_point{apr/24/1954} + 10h + 3min;
        auto z = locate_zone("America/Los_Angeles");
        auto t = z->to_sys(birth);
        t += 2'000'000'000s;
        auto p = z->to_local(t);
        std::cout << p.first << ' ' << p.second << '\n';
    }

One first creates the local time, and then converts that to UTC using the `Zone` for "America/Los_Angeles".  Then add 2Gs, then convert the time from UTC back to "America/Los_Angeles".  The result is a pair, with the first part holding a `time_point` and the second part holding the abbreviation for the local time.  This outputs:

2017-09-08 14:36:20 PDT

Note that without handling the timezone correctly, this result would be an hour off (2017-09-08 13:36:20) because the birth date falls in PST, and the celebration date falls in PDT.

Also note that this library correctly handles the changes in timezone rules throughout the decades.  Several Apr 24ths have fallen within daylight saving over the decades, all of them since 1987.

<a name="year_day"></a>
### Calculating Ordinal Dates
(by [Roland Bock](https://github.com/rbock))

An [ordinal date](https://en.wikipedia.org/wiki/Ordinal_date) consists of a year and a day of year (1st of January being day 1, 31st of December being day 365 or day 366). The year can be obtained directly from year_month_day. And calculating the day is wonderfully easy. In the code below we make us of the fact that year_month_day can deal with invalid dates like the 0th of January:

    int main()
    {
       using namespace date;
       
       const auto time = std::chrono::system_clock::now();
       const auto daypoint = floor<days>(time);
       const auto ymd = year_month_day{daypoint};
       
       // calculating the year and the day of the year
       const auto year = ymd.year();
       const auto year_day = daypoint - day_point{year/jan/0};
       
       std::cout << year << '-' << std::setfill('0') << std::setw(3) << year_day.count() << std::endl;
       
       // inverse calculation and check
       assert(ymd == year_month_day{day_point{year/jan/0} + year_day});
    }

<a name="tz_search"></a>
### Find all instances when a daylight savings shift is not 1 hour
(by [Howard Hinnant](https://github.com/HowardHinnant))

Let's say you want to search the globe, and all time, for time zones when the daylight savings shift was not 1 hour.  Sound strange?  Maybe, but this code teaches you how to _efficiently_ iterate over **all** timezone transitions and inspect their characteristics.  So you can use this code for all kinds of searches over time zones.

    #include "tz.h"
    #include <iostream>

    int
    main()
    {
        using namespace date;
        using namespace std::chrono_literals;
        auto& db = get_tzdb();
        for (auto const& z : db.zones)
        {
            auto begin = day_point{jan/1/year::min()} + 0s;
            auto end   = day_point{jan/1/2035} + 0s;
            do
            {
                auto info = z.get_info(begin, tz::utc);
                if (info.save != 0h && info.save != 1h)
                {
                    std::cout << z.name() << " has a daylight savings offset of "
                              << info.save.count() << "min from " << info.begin
                              << " UTC to " << info.end << " UTC with the abbreviation "
                              << info.abbrev << '\n';
                }
                begin = info.end;
            } while (begin < end);
        }
    }

You first get a reference to the tz database, then iterate over each zone in the database.  For each zone, set a range of time points to search over.  In this example I start searching as far back as possible, and search forward to the year 2035.

Starting at the beginning of time, get an `Info` for that UTC `time_point`.  An `Info` looks like this:

    struct Info
    {
        second_point         begin;
        second_point         end;
        std::chrono::seconds offset;
        std::chrono::minutes save;
        std::string          abbrev;
    };

Each time zone transition happens at `begin` (UTC).  The total offset from UTC for this timezone and period is `offset`.  This `offset` will be in effect until `end` (UTC).  The difference between this period's "normal" `offset`, and this `offset` is `save`.  And this period's timezone abbreviation is `abbrev`.

For this example, we are looking for those periods when the `save` is neither 0 minutes, nor 60 minutes.  When we find one, just print it out.

To increment the loop, set the local variable `begin` to `info.end`, and look up a new `Info`.

It is really remarkably simple to search the globe and and all time for interesting chronological events related to timezone transitions.

Sample output of this program:

    Africa/Accra has a daylight savings offset of 20min from 1920-09-01 00:00:00 UTC to 1920-12-30 23:40:00 UTC with the abbreviation GHST
    ...

<a name="tz_daylight"></a>
### How many timezones are using daylight saving?
(by [Howard Hinnant](https://github.com/HowardHinnant))

Ever wonder how the global use of daylight saving time is trending with time?  Here's one way to find out:

    #include "tz.h"
    #include <iostream>

    int
    main()
    {
        using namespace date;
        using namespace std::chrono_literals;
        auto& db = get_tzdb();
        std::cout << db.version << '\n';
        for (auto y = 1850_y; y < 2020_y; ++y)
        {
            auto use_daylight = 0;
            auto total = 0;
            for (auto& z : db.zones)
            {
                ++total;
                auto info1 = z.get_info(day_point{y/jan/15}, tz::utc);
                auto info2 = z.get_info(day_point{y/jul/15}, tz::utc);
                if (info1.save != 0min || info2.save != 0min)
                    ++use_daylight;
            }
            std::cout << y << " : " << use_daylight << '/' << total
                      << " = " << static_cast<float>(use_daylight)/total << '\n';
        }
    }

This code loops over a wide range of years, and then for each year, loops over all timezones in the database, and for each timezone, detects whether it is switching back and forth between standard time and daylight time for that year.  The switch detection is rather crude, but you can make this detection as elaborate as you want.  Currently it picks two dates 6 months apart which are unlikely to both be using standard time if the zone is using daylight saving time that year.  For each of those two dates, the `Info.save` member is checked.  If either `save != 0min`, daylight saving is in use that year.

The results of this program are plotted below (the plotting code is not part of the above program).

![Plot of daylight saving use by year](https://github.com/HowardHinnant/HowardHinnant.github.io/blob/master/tz_year.jpg)
***

![CC BY Logo](http://mirrors.creativecommons.org/presskit/buttons/80x15/svg/by.svg) _This work is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/)._