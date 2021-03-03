Proposal: a new "date" column type.

## Why?

Users currently use "timestamp" to represent dates. This is _ambiguous_: to different people, the same timestamp happens at different dates.

You should be allowed to format a "timestamp" in any timezone. That makes no sense with dates.

# Data-model change

A new "date" format will store an int32 number of years/months/weeks/days since 1970-01-01.

The allowed values range from `0001-01-01` to `9999-12-31`. (Why? Because those dates are compatible with pyarrow `date32` and Python `date`.)

## Resolution (year / half / quarter / month / week / day)

A "date" column has a "resolution": "year", "month", "day", "week-monday", "week-sunday", "quarter", "half".

## Format

Let's defer deciding upon a "format" akin to the Number type's "format". For now, format one "auto" format per resolution:

* Year: `2021`
* Month: `2021-03`
* Quarter: `2021-Q1`
* Half: `2021-H1`
* Week: `2021-03-01`
* Day: `2021-03-03`

## Export format

The export format is the same as the user-visible format.

# Prior art

* Arrow has `date32` but it's only for days.
* Pandas has `Period`. It's very flexible: e.g., it allows "3-hour intervals starting from 2021-03-03T13:48:12.142Z", and it supports int64. There's also "business day" and "business hour" functionality. All this flexibility makes for ValueErrors and edge cases when alternating between Timestamp and Period.

## How we deviate

* We don't use Arrow `date32` for years/months/weeks, because that makes easy math tricky. (For instance, what is "2012 + 1 year"? In years, it's 2013. In days, you need to know 2012 is a leap year so it's [whatever 2012 was] + 366.)
* We use the name "Date", not Pandas' "Period", because "Period" has annoying nuance. "Period" represents a range of Timestamps: it has an origin and our users would need to know its timezone. "Date" omits the concept of timezone, because _most users don't know or care about timezones_ and they want their output to be accurate to the nearest date. (We assume many users want to convert Timestamps to Dates, but _few_ users want to convert Dates to Timestamps.)

## Potential problems

* What are **period origins**? ISO "Week" starts Monday, but in USA culture Sunday is common. There are 12 typical financial quarters (Q1=Jan-Mar, Q1=Feb-Apr, Q1=Mar-May, etc.). We can address this later. Our internal API should set "origin = 1970-01-01" for everything except "week-sunday" and "week-monday", which round down.
* Are we locking ourselves away from "Hours" and "Minutes"? (These would involve timezones.)
* Should we be formatting and understanding **ISO week** (e.g., `2021-W13`)? We can add it later, if users ask; but we may end up with an awkward distinction between "ISO Week" and "Week starting Monday": they'd be the same data with different formatting.

# User-facing features

## Seeing resolution

The column header should show the column type as "Date (week starting Monday)" or "Date (Year)".

## Converting resolutions

The user can convert from "year" to "day": Workbench will impute the first day of the year. Ditto for all casts to a more-specific type ("week-monday => day", "month=>quarter", etc.)

The user can "round" from "day" to "year" or "week-monday" that the date appears in.

The user can "round" _Timestamp_s to Dates, by supplying a timezone and resolution.

It should be difficult to convert from "week-sunday" to "week-monday" or from "week-sunday" to "month", because the data isn't there. The user could explicitly "convert + round" ... and forcing the user go to through those two steps should encourage them to realize they're creating errors in their workflow.

## The "Group by" module

The most obvious use case is helping users chart with aggregation.

As of 2021-03-02, the "group by" module lets users group timestamps into "rounded timestamps". That was a mistake that led to wrong output: those timestamps have no timezone.

Ideally, "group by" users will _all_ migrate away from that icky way of doing things to this new one. TODO determine whether to retrofit the "group by" date-math section (there may be huge backwards-compatibility problems) or to nudge the user towards "round timestamp to date".

## Charting

Line charts will also have an "auto" format per resolution. This should look good enough for now.

# List of modules that need tests/changes

* convert-date (??? What to do with this one???)
* converttotext
* countbydate (??? what to do with this one???)
* filter (condition)
* formula (need to convert from int32 to Excel int date)
* groupby (??? what to do with this one???)
* linechart
* reshape
* selectsql (maybe)
* timestampmath
* transpose
* valuefilter (consider allowing dates)

# List of new modules

* converttimestamptodate (requires timezone)
* converttexttodate (no timezone)
* convertdatetotimestamp?
* splittimestamp (output dates, not text)
* datemath