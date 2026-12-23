# Julian Days

A Julian Date <-> calendar date converter. It turns a date and time in UT into a Julian Date, and a Julian Date back into a date and time.

**[Open App](https://einst3inm.github.io/JulianDateConverter/)** · **[Download App](https://github.com/Einst3inm/JulianDateConverter/releases/latest/download/julian-days.html)**

This site runs on date functions originally coded in [Python](https://github.com/Einst3inm/PeriodTracker/blob/6dad460dfbbf02f6c9bed8fa4b2b7fa166c03bc1/PeriodTracker.py). That link goes to the exact version ported to JavaScript here: `sign`, `date2JD`, `jd2Date` and `UT2hhmmss`.

## What it does

- Date to Julian Date, and Julian Date to date
- A Copy button for every value
- Modified Julian Date, day of the year and day of the week
- The Julian Date right now
- UT by default, with a switch to local time
- Works offline, and can be installed on a phone or computer

## Checked against USNO

The formula is from the [US Naval Observatory](https://aa.usno.navy.mil/faq/JD_formula). It works for dates from 1801 to 2099, so the app accepts only those.

| Date | Julian Date |
| --- | --- |
| 1877-08-11 07:30 UT | 2406842.8125 |
| 1978-01-01 00:00 UT | 2443509.5 |
| 1978-07-21 15:00 UT | 2443711.125 |

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest`, `icon-*.png` | Name and icons for the installed app |
| `sw.js` | Lets the app open offline |

`julian-days.html`, attached to each Release, is the same app as one file that works alone.

## Font

Plus Jakarta Sans, Copyright 2020 The Plus Jakarta Sans Project Authors, under the SIL Open Font License 1.1. The full licence is in a comment at the top of `index.html`.
