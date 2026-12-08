# ICS to CSV Guide

A simple, practical guide to turning `.ics` calendar exports from **Google Calendar**, **Microsoft Outlook**, and **Apple Calendar** into clean Excel or Google Sheets spreadsheets — with repeating meetings expanded, canceled events skipped, and total hours calculated automatically.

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

When moving calendar schedules into spreadsheets for timesheets, invoicing, or reporting, basic converters commonly run into five issues:

- **Missing repeating meetings or keeping canceled ones**: Weekly or monthly series show up only once instead of listing every actual occurrence, or canceled meetings still inflate your hours.
- **Empty results on older calendar exports**: Fixed "this year only" filters hide older schedules until you hunt for dates manually.
- **Shifted meeting times**: Events across different time zones or Daylight Saving Time changes can drift by an hour or more.
- **Broken columns or non-summable hours in Excel**: Without proper Excel-friendly encoding and regional separator/decimal formatting (comma for US/UK Excel, semicolon + comma decimals for European Excel), opening the CSV directly breaks accents, splits columns wrong, or stops Excel from summing hours.
- **Inaccurate total hours**: All-day events (holidays, PTO, reminders) often get counted as 24 hours unless they are separated and excluded from work hours by default.

---

## 3. Convert in 3 Steps (No Upload, Instant Preview)

1. Open **[https://ics2csv.com/](https://ics2csv.com/)**.
2. Drop your `.ics` file anywhere on the page (or click **Try a sample calendar** to preview the format right away) — conversion runs automatically in your browser, fits the default date range to your file, and skips canceled events automatically.
3. Optional: adjust the visible **date range**, or open **More options** to filter by keyword, choose your local time zone, toggle repeating-event expansion, or switch to European Excel format (semicolon separator + comma decimals). **Total Hours** and event counts update live (all-day events are excluded from Total Hours; overlapping events are summed together).
4. Click **Download Excel CSV** to get the full spreadsheet ready for Microsoft Excel or Google Sheets.