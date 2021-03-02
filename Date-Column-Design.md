Proposal: a new "date" column type.

## Why?

Users currently use "timestamp" to represent dates. This is _ambiguous_: to different people, the same timestamp happens at different dates.

You should be allowed to format a "timestamp" in any timezone. That makes no sense with dates.

# Data-model change

A new "date" format will store an int32 number of days since 1970-01-01.

The allowed values range from `0000-01-01` to `9999-12-31`. (Why? That's pyarrow's `date32` range.)

## Resolution (year / week / quarter / day)

A "date" column has a "resolution": "year", "month", "day", "week-monday", "week-sunday", "quarter", "half".

## Format

Let's defer deciding upon a "format" akin to the Number type's "format". We can create one "auto" format per resolution.

# User-facing features

## Seeing the resolution

The column header should show the column type as "Date (week starting Monday)" or "Date (Year)".

## Converting resolutions

The user can convert from "year" to "day": Workbench will impute the first day of the year. Ditto for all casts to a more-specific type ("week-monday => day", "month=>quarter", etc.)

The user can "round" from "day" to "year" or "week-monday" that the date appears in.

The user can "round" _Timestamp_s to Dates, by supplying a timezone and resolution.

It should be difficult to convert from "week-sunday" to "week-monday" or from "week-sunday" to "month", because the data isn't there. The user could explicitly "convert + round" ... and forcing the user go to through those two steps should encourage them to realize they're creating errors in their workflow.

## The "Group by" module

The most obvious use case is helping users chart with aggregation.

As of 2021-03-02, the "group by" module lets users group timestamps into "rounded timestamps". That was a big mistake, because those timestamps have no timezone.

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