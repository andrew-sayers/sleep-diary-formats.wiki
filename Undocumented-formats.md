This page is a loose collection of formats that are known but not documented.  Links are included where possible.

# Sleep Diary Software

Most formats are tied to a specific piece of software

* FitBit
  * [community documentation](https://community.fitbit.com/t5/Fitbit-com-Dashboard/Working-with-JSON-data-export-files/td-p/3098623?nobounce)
* Motiv Ring
  * [community documentation](https://medium.com/@deadroxy/how-to-access-raw-data-from-a-motiv-ring-25a5e4ffca94)
* PrimeNap
  * [download link](https://play.google.com/store/apps/details?id=com.primenap)
* Rise Sleep & Energy Tracker
  * [download link](https://apps.apple.com/us/app/rise-sleep-energy-tracker/id1453884781)
* Samsung Health
  * [community documentation](https://towardsdatascience.com/extract-health-data-from-your-samsung-96b8a2e31978?gi=a490269ba4c)
* SleepBot
  * [Wikipedia page](https://en.wikipedia.org/wiki/SleepBot)
  * [Android APIs](https://sleepbot-dev.squarespace.com/sleepbot-android-api)
* SleepChart
  * [version 1](http://www.super-memory.com/articles/sleepchart.htm) (download link at the end of the page)
  * data is stored in a binary format, with no obvious way to export it
* Sleep Cycle
  * [Website](https://www.sleepcycle.com/)
  * [discussion of the CSV export format](https://forum.quantifiedself.com/t/sleep-cycle/707)

# Informal software solutions

## Spreadsheet graphs

Many people track their sleep in Excel.  They will usually create 24 columns (one per hour) and style cells based on whether they were awake or asleep during that hour.  Different people use slightly different approaches.  For example, some people will add short comments in a cell to indicate e.g. disturbed sleep.

## Spreadsheet tables

Some people track their sleep by creating a table with columns called something like `Sleep` and `Wake` or `SleepStart` and `SleepEnd`.  Dates can be displayed in a number of formats, but tables created in Excel are usually stored in Excel's "date" format.

## Calendars

Some people track their sleep with time-management software, such as [Google Calendar](https://www.google.com/calendar/).  These tools can usually export to [iCalendar format](https://tools.ietf.org/html/rfc5545), although there's no standard way to separate sleep-related events from other event types.

# Non-electronic solutions

Many people track their sleep on paper, usually in a graph or table that resembles the spreadsheet formats above.

# Contributing

Please edit this page and add more formats or documentation!