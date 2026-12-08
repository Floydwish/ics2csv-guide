# ICS to CSV Guide

A concise reference for exporting `.ics` (iCalendar / RFC 5545) calendar files from **Google Calendar**, **Microsoft Outlook**, and **Apple Calendar** into clean, Excel-ready `.csv` spreadsheets — including recurring event expansion and billable hours summaries.

**Online Tool:** [ICS to CSV Converter (`ics2csv.com`)](https://ics2csv.com/) — free, no sign-up, runs 100% locally in your browser with zero file uploads.

---

## 1. How to Export Your `.ics` File

### Google Calendar
1. Open Google Calendar on desktop and click **Settings** (gear icon) -> **Settings**.
2. In the left sidebar, click **Import & export** -> **Export**.
3. Unzip the downloaded `.zip` archive to find the `.ics` file for each calendar.

### Microsoft Outlook (Web & Desktop)
- **Outlook on the web**: **Settings** -> **Calendar** -> **Shared calendars** -> publish a calendar -> copy or download the **ICS** link.
- **Classic Outlook Desktop**: Open **Calendar** -> **File** -> **Save Calendar** -> set **Save as type** to **iCalendar Format (`*.ics`)** -> click **More Options** to select the date range and detail level.

### Apple Calendar (macOS)
1. Open the **Calendar** app and select the target calendar in the left sidebar.
2. Choose **File** -> **Export** -> **Export...** and save as `.ics`.

---

## 2. Common Pitfalls When Converting `.ics` to Excel CSV

Many simple converters only read raw `DTSTART` / `DTEND` lines and break on real-world calendars:

- **Missing recurring instances (`RRULE` / `EXDATE` / `RECURRENCE-ID`)**: Weekly or monthly meetings appear only once unless the recurrence rule is expanded across a target date range while respecting skipped dates (`EXDATE`) and rescheduled occurrences (`RECURRENCE-ID`).
- **Timezone drift (`VTIMEZONE` / `TZID`)**: Events exported across timezones or Daylight Saving Time transitions can shift by 1+ hours if `TZID` values are ignored.
- **Excel encoding & delimiter issues**: Without a UTF-8 BOM (`EF BB BF`), Excel on Windows mangles non-ASCII characters (accents, CJK, symbols). European locales also expect semicolons (`;`) instead of commas (`,`).
- **All-day events inflating hours**: An all-day `VALUE=DATE` entry should be flagged separately (`All Day = Yes`) instead of silently adding 24 hours to a timesheet, and its inclusive end date should follow calendar display convention (`DTEND - 1 day`).
- **CSV formula injection**: Event summaries starting with `=`, `+`, `-`, or `@` can execute as spreadsheet formulas in Excel unless escaped safely.

---

## 3. Fast Local Conversion (No Upload)

If you need a clean spreadsheet with expanded recurring events and automatic total hours without uploading private calendar data to a server:

1. Open **[https://ics2csv.com/](https://ics2csv.com/)**.
2. Drop your `.ics` file (or click **Load sample .ics** to test the output format first).
3. Choose your date range, output timezone, and delimiter (comma for US/UK Excel, semicolon for EU Excel).
4. Filter by keyword or date range if needed — the event count and **Total Hours** update live (all-day events are excluded from hours by default; overlapping timed events are summed as-is).
5. Download the UTF-8 BOM `.csv` file and open it directly in Microsoft Excel or Google Sheets.
