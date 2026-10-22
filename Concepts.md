The full specification, with an example for every edge case, lives in `DESIGN.md` (milestone M2). This page summarises it.

## Rules

A rule produces blocks of time. It is either *available* (working time) or *time off*.

- **Work day:** start time, end time, working weekdays and a time zone. If the end is at or before the start, the shift is overnight and ends the next day. The shift belongs to the weekday it starts on, and a shift already in progress at the query time counts.
- **Break:** same shape as a work day, but subtracts time.
- **Holiday:** a set of dates in a time zone. Each date removes 00:00–24:00 local time.
- **Rules:** combines rules into available time minus time off.

## Time zones and DST

Working hours are wall-clock times in the rule's zone. Durations are elapsed real time.
