# ICS to CSV Guide

A simple, practical guide to turning `.ics` calendar exports from **Google Calendar**, **Microsoft Outlook**, and **Apple Calendar** into clean Excel or Google Sheets spreadsheets — with repeating meetings expanded and total hours calculated automatically.

**Free Online Tool:** [ICS to CSV Converter (`ics2csv.com`)](https://ics2csv.com/) — 100% free, no sign-up, runs privately inside your browser with zero file uploads.

---

## 1. How to Export a `.ics` File From Your Calendar

### Google Calendar
1. Open Google Calendar on desktop and click the **Settings** gear -> **Settings**.
2. In the left menu, choose **Import & export** -> **Export**.
3. Unzip the downloaded `.zip` folder to get your `.ics` calendar file.

### Microsoft Outlook (Web & Desktop)
- **Outlook on the web**: **Settings** -> **Calendar** -> **Shared calendars** -> publish your calendar -> download the **ICS** link.
- **Classic Outlook Desktop**: Open **Calendar** -> **File** -> **Save Calendar** -> pick **iCalendar Format (`*.ics`)** -> click **More Options** to choose your date range and details.

### Apple Calendar (macOS)
1. Open **Calendar** and select the calendar you want in the sidebar.
2. Click **File** -> **Export** -> **Export...** and save the `.ics` file.

---

## 2. Why Simple Converters Often Break in Excel

When moving calendar schedules into spreadsheets for timesheets, invoicing, or reporting, basic converters commonly run into four issues:

- **Missing repeating meetings**: Weekly or monthly series show up only once instead of listing every actual occurrence in your chosen date range (including skipped or rescheduled meetings).
- **Shifted meeting times**: Events across different time zones or Daylight Saving Time changes can drift by an hour or more.
- **Garbled characters or merged columns in Excel**: Without proper Excel-friendly encoding and regional separator support (comma for US/UK Excel, semicolon for European Excel), opening the CSV directly in Excel breaks accents, symbols, or columns.
- **Inaccurate total hours**: All-day events (holidays, PTO, reminders) often get counted as 24 hours unless they are clearly separated and excluded from work hours by default.

---

## 3. Convert in 3 Steps (No Upload, Instant Preview)

1. Open **[https://ics2csv.com/](https://ics2csv.com/)**.
2. Drop your `.ics` file (or click **Try a sample calendar** to preview the format right away) — conversion happens automatically in your browser.
3. Optional: open **Filter & Options** to pick a quick date range (*This month*, *Last month*, *This year*, or custom dates), search by keyword, adjust your local time zone, or switch Excel separator format. **Events** and **Total Hours** update live (all-day events are excluded from Total Hours; overlapping events are summed together).
4. Click **Download Excel CSV** to get the full 11-column spreadsheet ready for Microsoft Excel or Google Sheets.
