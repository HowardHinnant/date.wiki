This page contains examples and recipes contributed by community members. Feel free to add your own contributions by clicking on the "Edit" button. Please "sign" your contributions by adding a link to your GitHub profile. **But please understand that your contributions will henceforth be considered donated under the [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/)**.  If this requirement is a problem for anyone, bring it to Howard's attention and we will try to work out a compromise.

##Contents
- [Obtaining a `time_point` from `y/m/d h:m:s` components](#time_point_to_components)
- [Obtaining `y/m/d h:m:s` components from a `time_point`](#components_to_time_point)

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

***

![CC BY Logo](http://mirrors.creativecommons.org/presskit/buttons/80x15/svg/by.svg) _This work is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/)._