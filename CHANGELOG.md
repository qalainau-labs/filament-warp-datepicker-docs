# Changelog

## [Unreleased]

## [1.8.4] - 2026-12-30

Run `php artisan filament:assets` after this update.

### Fixed

- In a date and time field, choosing a time right after typing a date used today, or the date that was there before, instead of the typed one. The typed date is now kept with the chosen time. If the typed text is not a date or that day cannot be chosen, the error is shown and the value stays as it was.
- A date typed into the field is now kept when you go on without pressing Enter: with Tab into the open calendar, with another month shown first, or with the save shortcut (Ctrl+S or ⌘S). Before, the form was saved with the date that was there before, and nothing told you. The same is true for a time field and the save shortcut.
- Text typed into the field no longer comes back and replaces the value after *Clear*, *Now*, a suggestion or a day in the calendar was chosen.

## [1.8.3] - 2026-12-28

### Fixed

- A list with a date far in the future, such as 9999-12-31 for "no end date", could take very long or not open when it counts business days or business hours. It now opens normally, and the counts are the same as before.
- With the Japanese holidays, a date thousands of years ahead ended in an error. Japanese holidays now have names up to the year 2150.
- A closure or an imported calendar entry that runs for many years no longer slows down every page that reads the calendar.

## [1.8.2] - 2026-12-27

Run `php artisan filament:assets` after this update.

### Fixed

- On slower devices, the focus did not move into the list of months (and of weeks, quarters or years) when it opened. It now does.

## [1.8.1] - 2026-12-26

### Security

- Calendars read from a web address are now fetched uncompressed, and a compressed answer is refused, so the size limit holds.

## [1.8.0] - 2026-12-25

### Changed

- Saving the business hours on the company calendar page writes only the days you painted after opening the page, so days a colleague saved in the meantime stay. If you both changed the same day, nothing is saved, a message says so and your painting stays on the page until you reload it.

## [1.7.0] - 2026-12-13

### Added

- `countFromNextBusinessDay()`: with `minBusinessDaysAfter()` and `fillFrom()` (a number of business days), a day-off date counts from the next business day, like an order taken after the cut-off.
- `validateOnlyWhenChanged()` skips business-date rules when a field keeps its Eloquent record's saved date.
- `startsInJanuary(false)`: with `months(12)`, the 12 months start at the current month instead of January.

### Fixed

- The day-off message of `onDayOff(DayOff::Disallow)` now names the next business day.
- Saving a record whose date has not changed no longer has to fail on today-relative rules: `validateOnlyWhenChanged()`.
- The Company calendar page starts at the current month, so a day off added in December is on the first screen.
- Counting business days from a day-off date can now start from the next business day like an order after the cut-off: `countFromNextBusinessDay()`.

## [1.6.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.5.0] - 2026-12-05

### Added

- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.4.2] - 2026-12-03

### Fixed

- Time pickers with business hours no longer break in Chinese (zh_CN, zh_TW) or Brazilian Portuguese (pt_BR) when the visitor's browser is in a different time zone from the field: the time list failed to draw with "Invalid language tag".

## [1.4.1] - 2026-12-03

### Changed

- `naturalTyping()`: the line under the field that shows the date Enter will use is easier to spot (larger, in the primary color on a light tint), and the open calendar marks that day with a dashed outline while you type, moving to its month if needed. Fields without `naturalTyping()` are unchanged.
- Japanese: the typing example now reads 「来週の金曜」, matching the README and the demo. Chinese (Simplified and Traditional): no more half-width spaces around dates in messages such as 可以从:date开始选. Japanese and Chinese: no half-width space after 。 between the “not a date” message and the typing examples. German: the line under the field says *Enter*, like the rest of the texts, instead of *Eingabetaste*.

## [1.4.0] - 2026-12-03

### Added

All four are off by default: fields that don't call the new methods render exactly the same HTML and behave as before.

- **Type words and shortcuts into a date field** with `naturalTyping()`: *tomorrow*, *next fri*, *+3d*, *+3bd* (3 business days, skipping holidays and days off), *end of month*, in all ten languages (*明日*, *来週の金曜*, *morgen*, *demain*…). A line under the field shows the date Enter will use. Dates typed the usual way are read as before.
- **A minimum length for ranges** with `minDays()` on `WarpDateRangePicker` and `WarpDateTimeRangePicker`: shorter ranges are gray after the first click, shorter quick picks are disabled, and shorter ranges are refused on save. `unitLabel('night')` shows the range as nights: *3 nights (2 business days)*.
- **Ranges that can't go across a booked day** with `blockSpanningUnavailable()`: after the first click, days beyond the next `unavailableDates()` day are gray, and a range containing one is refused on save.
- **Only some weekdays** with `onlyWeekdays([2, 4])` on `WarpDatePicker` (also `multiple()` and `WarpDateTimePicker`): other weekdays can't be picked or typed and are refused on save; *Today*, suggested dates and `fillFrom()` move to the next allowed day.

## [1.3.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages and the script that keeps what people type before the picker's JavaScript arrives. Without a nonce the HTML is unchanged.

### Fixed

- With Warp SaaS installed, the company days-off subscription (`.ics`) and the next-business-time link now run inside the link's company. Before, closures in `closures()`, `workingDates()`, `calendars()` and the business hours that read your own models were called without a company: in strict mode the link failed with an error, otherwise company days off silently went missing. Links without a tenant, and apps without Warp SaaS, work as before. If the link's company has been deleted, the link returns 404.

## [1.2.5] - 2026-11-30

### Fixed

- **Company calendar: saving the business hours, going back to the code hours and reading a calendar link again no longer look unfinished when the reply is lost** — when the connection dropped after the server had already saved, the table still said "Not saved yet" with no message, and going back or reading a link again showed the old screen. Now a yellow message says we could not confirm the change, and the table or list is read again from what is saved. The change is never sent twice.

## [1.2.4] - 2026-11-28

### Fixed

- **Text in the calendar is easier to read when the panel color is a light one (Amber, Yellow, Lime, Green…)**: the selected day and time (white text on the panel color), the "Today" and "Clear" buttons, the suggestion, the time in the header, the chosen AM/PM and the chosen preset used the panel's primary-600, which reads at only 2.6–3.2:1 with those colors. Text now uses primary-700 (primary-800 on the light primary background of a chosen preset), and the selected day and time use a primary-700 background, so every Filament color reads at 4.5:1 or more. In dark mode the selected day and time are now primary-400 with dark text (white on primary-500 was 3.8:1 even with Blue) and the text links use primary-400. Outlines and borders keep primary-600.

## [1.2.3] - 2026-11-28

### Fixed

- **Holidays, opening hours and booking counts are no longer missing after a slow answer**: on a busy server Livewire sometimes ends a call without its answer. The picker then treated that year (holidays, opening hours, day labels) or that day (booking counts and unavailable times) as loaded and never asked again, so they stayed missing until the page was reloaded. It now asks once more, and if there is still no answer it asks again the next time you open that month or day. A time field that follows a date field (`forDateField()`) keeps the opening hours it had instead of losing them.
- The company calendar's "Save" for business hours no longer says the hours are saved when no answer came back; you can press it again.

## [1.2.2] - 2026-11-25

### Fixed

- **A date typed before the picker's script finished loading was lost**: the picker loads its script when it appears, and on a slow connection or a busy device a date typed right away was cleared when the script arrived, so the field stayed empty and the record could be saved without it. The typed text now stays in the field and becomes the picker's value (when you have already moved to another field, it is read just as if you had pressed Enter). Nothing to change in your app.

## [1.2.1] - 2026-11-25

### Fixed

- **`WarpPeriodFilter` and `WarpDateRangeFilter` can now use an index on the date column.** They compared `DATE(column)` (`whereDate()`), which stops MySQL, MariaDB and PostgreSQL from using an index on that column, so filtering a large table by month or range read far more rows than needed. They now compare the column itself (`>= first day` and `< the day after the last day`). The rows you get are the same for date and datetime columns, including the last day's late times and the "Business days only" / "Days off only" choices.

## [1.2.0] - 2026-11-23

### Added

- **Time-only field `WarpTimePicker`**: pick just a time (saved as `H:i`, like Filament's `TimePicker`) with the same lists, typing and gray business hours as `WarpDateTimePicker`. `businessHours()` grays the closed times, `businessHoursOnly()` refuses them (also on the server), and `forDay()` / `forDateField()` choose whose day's hours apply. See [Time only](README.md#time-only).
- **Several separate days: `WarpDatePicker::multiple()`**: click days one by one; they show as chips you can remove, and are saved as a sorted list of `Y-m-d` dates. `minItems()` / `maxItems()` and the days-off rules are checked on the server for every day. Off unless you call it; the field then needs an `array` cast. See [Several separate days](README.md#several-separate-days).
- **Month, week, quarter or year: `WarpPeriodPicker` and `WarpPeriodFilter`**: one click picks “November 2026”, ISO week 46 or Q3. Saves the first day of the period (or a key like `2026-11`, `2026-W46`, `2026-Q3` with `storeAsKey()`), can fill the last day into another field, and follows your fiscal year with `fiscalYearStartsIn(4)`. See [Month, week, quarter or year](README.md#month-week-quarter-or-year).
- **Public holidays for China, Taiwan, Hong Kong, Singapore and India**: these countries were not available before (choosing them threw an error). Their holidays, including lunar-calendar ones, ship with the plugin up to 2030, and the weekend working days China and Taiwan swap in count as business days. See [Countries, states and working days](README.md#countries-states-and-working-days).
- **Japanese era and other calendars: `displayCalendar()`**: show and type dates as 令和8年11月6日 / `R8.11.6`, 民國115年11月6日 or the Thai Buddhist year, on date fields, columns and entries. Dates are still saved as normal `Y-m-d`. Off unless you call it. See [Japanese era and other calendars](README.md#japanese-era-and-other-calendars).
- **Week numbers: `weekNumbers()` and `isoWeek()`**: ISO week numbers beside the calendar, and `2026-W45` in columns and entries. See [Week numbers](README.md#week-numbers).

### Fixed

- **Typing displayed dates**: dates with localized month and weekday names, including punctuation and custom `displayFormat()` values, can now be typed back into the field in all ten supported languages. Numeric shortcuts still work; a mismatched weekday does not change the date.

## [1.1.3] - 2026-11-20

### Fixed

- **Console error `warpDate is not defined`**: on pages where Livewire re-renders a date field inside another Alpine component, the browser console could show `warpDate is not defined` before the component's script had arrived. An empty component is now registered up front, and the real one replaces it as soon as it loads. No visible change.

## [1.1.2] - 2026-11-17

### Fixed

- **Time fields in Spanish with `hours12(true)`**: the field shows times as “1:30 p. m.” (the way Spanish writes it), but typing a time the same way was not understood. Times written “p. m.” / “a. m.” (with any kind of space) are now read.

## [1.1.1] - 2026-11-16

### Fixed

- **Static analysis**: Larastan no longer reports “Call to an undefined method” for the business-day methods on Carbon (`addBusinessDays()`, `isBusinessDay()` …), also when one is called on the result of another. The plugin ships `extension.neon` (loaded automatically with `phpstan/extension-installer`; otherwise add it to `includes`). See “Static analysis” in the README.

## [1.1.0] - 2026-11-15

### Added

- `canAccessUsing()` and `canWriteUsing()` on the plugin decide, from your app's roles, who can open the company calendar page and who can only look at it. See [Restricting pages per role](README.md#restricting-pages-per-role).

## [1.0.2] - 2026-11-14

### Fixed

- Accessibility: days that are not working days, the legend, closure dates and other grey text now meet 4.5:1 (they were too light, especially on white). In dark mode the text links of the calendar (Today, Clear) are lighter. The scrolling table of opening hours on the company calendar page can be reached with the keyboard.

## [1.0.1] - 2026-11-12

### Changed

- Now requires Filament 5.11 or later (was 5.0). Parts of the plugin did not work on older 5.x versions, which were never tested. The tests now also run on the lowest supported versions before each release.

### Fixed

- Company calendar links: a malformed address such as `http:///file` is now refused with the usual "not a valid URL" message instead of a server error.
- A date and time field near the right edge of the page (for example in the right column of a Repeater row) kept the calendar where it opened when the list of times appeared beside it, so the later times ended up off the screen and could not be clicked. The calendar now moves back inside the screen when its width changes.

## [1.0.0] - 2026-11-11

### Added

- **`WarpDatePicker`**, a drop-in for Filament's `DatePicker` that knows public holidays of 49 countries and 157 calendars with their states and regions (Yasumi; Japan from the Cabinet Office list), shows their names on the calendar, and shows 1–12 months at once or `inline()`. Dates can be typed in the order of each language, and the calendar works with the keyboard.
- **Company days off** in code (`closures()`), on the **Company calendar** page (per tenant, with yearly repeats, half days and working days such as a Saturday you work), or from **iCal links** that keep their days when a link fails. Events with a time close only those hours, and events that can't be read for sure are left out and counted. A signed link to subscribe to the company days off in a calendar app, and *Make a new link* to stop a shared one.
- **Days off in the field:** `onDayOff()` to allow, warn, suggest the next business day or refuse them (the `BusinessDay` rule), `minBusinessDaysFromToday()`, `showBusinessDaysFromToday()`, `workingDates()`, `dayLabels()` and `unavailableDates()` for your own data on the calendar.
- **`WarpDateRangePicker`** with presets (fiscal year from `fiscalYearStartMonth()`), `maxDays()`, `fields()` for two columns and the *First day* / *Last day* buttons, and **`WarpDateRangeFilter`** with *business days only* / *days off only*.
- **Dates that follow another field:** `PaymentTerms` (net days, business days, end of month, monthly closing and payment days) with `Roll`, and `TimeTerms`, for `fillFrom()` and `minBusinessDaysAfter()`.
- **`WarpDateColumn` and `WarpDateEntry`** with business days left or late, also in Warp Table's `->warp()` tables.
- **Business hours:** `businessHours()` per weekday, `breaks()`, `hoursBeforeHolidays()`, `hoursOn()`, `closedHours()`, `cutoff()` and `timezone()`, on the panel, per place or painted on the Company calendar page; an *Open now* badge in the top bar and a signed JSON link with the next business time.
- **`WarpDateTimePicker`**, a drop-in for `DateTimePicker`, with times as buttons, lists or a clock face, typed times in many languages, `businessHoursOnly()`, `minBusinessHoursFromNow()`, `showBusinessHoursFromNow()`, `slotCounts()`, `timeLabels()`, `unavailableTimes()` and `alsoShowTimezones()`; times that don't exist or come twice on a clock-change day are refused. **`WarpDateTimeRangePicker`** with lengths (also in business hours) and overnight ranges. **`WarpDateTimeColumn`**, **`WarpDateTimeEntry`** and **`BusinessHoursFilter`**.
- **A calendar per place** with `calendars()` (a warehouse or a shop with its own country, working days, hours and time zone), also built from each tenant's records with a closure.
- **Business days and hours in PHP:** `HolidayCalendar` (`isBusinessDay()`, `addBusinessDays()`, `businessDaysBetween()`, `addBusinessHours()`, `nextOpen()`, `isOpen()` and more) and Carbon macros such as `now()->addBusinessDays(3)`.
- **Filament multi-tenancy:** days off, business hours and links are kept per tenant; `WarpDate::get()->asTenant($team, fn () => …)` reads one team's calendar from commands, queued jobs or a panel without tenancy, and `php artisan warp:assign-tenant` gives existing rows a tenant.
- **Who can change days off:** `canManageClosures()` or the `warp-datepicker.manage-closures` gate. iCal links to the server's own network are refused, and the links that open without signing in are rate limited.
- Instructions for AI coding assistants through [Laravel Boost](https://laravel.com/docs/boost) (a guideline and the `warp-datepicker-development` skill), and ten languages.
