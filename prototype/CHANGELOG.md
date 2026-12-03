# Momentum Prototype V4: change log

Prototype: [index.html](index.html) in this folder. The before/after screenshots mentioned below are kept outside this repository.
Built from: Momentum Wireframe V4 (18 screens). All times are Nov 30, 2026, Central Time.

From change 20 on, each change gets a numbered folder here with `before-*.png` and `after-*.png`
screenshots of every screen it touched. Changes 01–19 happened before screenshot logging started,
so they have no step-by-step screenshots. For those, the before pictures are Wireframe V4 itself:
- `00-wireframe-v4-before/`: the 18 V4 wireframe screens, rendered at phone size.
- `00-baseline/`: every prototype screen after change 19 (the after pictures).
- `00-compare/`: all 19 screens side by side (Wireframe V4 left, prototype now right), numbered in app order,
  with full-length prototype screens, plus `Wireframe-V4-vs-Prototype.pdf` with every comparison in one file.
  Time Management for new users is new in the prototype, so its left side says so.

---

## History (before screenshot logging)

### 01 · 7:25 PM · Prototype created
- Built all 18 V4 screens as one clickable, stateful prototype with the V4 logo and pup art.
- Working tab bar and back navigation, add/edit/delete events, new categories, running focus timer,
  Event Log, Reports (day and week), Growth, Time Management and Set Goals.
- Side panel to jump to any screen and try three scenarios: drift to another app, brand-new user, reset data.

### 02 · 7:35 PM · Back buttons, button text, Set goals size, new-user Time screen
- Removed the top-left back arrows (they were invisible navy-on-navy) and added a Back button at the
  bottom of every detail screen, matching Add Event.
- Text on blue and dark blue buttons is now white.
- Fixed buttons being squeezed on long screens (the small Set goals button).
- Added a new-user version of Time Management.

### 03 · 7:38 PM · New-user Time screen
- Removed the "Start a focus session" button; "Set your goals" is the only action.

### 04 · 7:41 PM · Set Goals values and wheel picker
- Goals show as large values (e.g. 4:00 h, 80%, 5/7). Tapping one opens a timer-style wheel picker sheet.

### 05 · 7:48 PM · Set Goals: completion and streak controls
- Weekly completion became a number box with %; Streak target became a 1–7 segmented control.

### 06 · 7:52 PM · Weekly completion back to the wheel
- Reverted weekly completion from the number box to the wheel picker.

### 07 · 7:59 PM · Weekly completion back to − / +
- Weekly completion uses the original − / + buttons (50–100% in steps of 5).

### 08 · 8:02 PM · Weekly completion styling
- Put the − 80% + control in the same gray rounded box as the other goal values.

### 09 · 8:05 PM · Gray box only around the value
- The gray box now wraps only the percentage; − and + sit outside it in blue.

### 10 · 8:07 PM · First-day Progress asks for goals first
- New users see "Set your goals" on Progress; after saving goals it switches to "Start your first focus session".

### 11 · 8:14 PM · Time wheels and pop-up date calendar
- Start and End on Add Event, Edit Event and Edit Entry show times like 3:00 PM and open an hour/minute/AM-PM wheel.
- Tapping Date opens a mini calendar under the row; typing a date still works.

### 12 · 8:16 PM · Year in the date box
- The date box shows the year (e.g. Nov 25, 2026); the Date column was widened to fit.

### 13 · 8:20 PM · Date calendar behavior and highlight
- The calendar stays open after picking a day and closes only when you click outside it.
- The selected day is brand blue with white bold text.

### 14 · 8:24 PM · Custom repeat pop-up
- Custom repeat sheet: repeat every N days/weeks/months, weekday buttons, monthly day or "fourth Tuesday",
  ends never or after N times, live summary. Shown under Repeat with an Edit link.

### 15 · 8:26 PM · Smoother custom repeat pop-up
- Sections slide open and closed in place; the slide-up animation only plays when the pop-up first opens.

### 16 · 8:33 PM · Editing repeating events
- Repeating events are real linked series through Feb 2027 (Team meeting is now weekly on Sundays).
- "Next: … · N more scheduled" line under Repeat.
- Changing Repeat warns and confirms before removing or replacing upcoming events; past events stay.
- Other edits to a repeating event ask "This event only" or "This and all future events".
- Delete "this and all future" removes only that series.

### 17 · 8:38 PM · Event Log by week with day dropdowns
- Week-by-week log with a dropdown per day showing category color dots and an item count; today opens automatically.
- Calendar events now appear in the log alongside tracked time; each day has its own "Add time" button.

### 18 · 8:42 PM · Week picker calendar on the Event Log
- The week label opens a pop-up calendar that highlights whole weeks in brand blue; closes on click-off.

### 19 · 8:45 PM · Month and year view, Today button
- On all three calendars, tapping the month title shows a 3×4 month grid with year arrows.
- A "Today" pill appears when you've moved away from the current month or week.

---

## Screenshot log

### 00 · Wireframe V4 vs. prototype after change 19 · 8:58 PM
Before: `00-wireframe-v4-before/` (18 screens). After: `00-baseline/` (19 screens). Side by side: `00-compare/`.

### 20 · 9:35 PM · Turning a one-off event into a repeating one
Folder: `20-make-event-repeat/`
- Before: picking Daily, Weekly or Custom on a one-off event and saving silently added the repeats,
  with only a short message afterwards, so it was easy to miss that it worked.
- Edit Event now says what will happen before you save: "Saving adds 14 more events: next Sun, Nov 29, through Feb 2027."
- Save opens a pop-up: "Make 'D&A presentation prep' repeat? It will repeat every week on Sunday. That adds
  14 more events to your calendar, through Feb 2027." with Cancel and "Add 14 events".
- After confirming, the repeats appear on the calendar and the message names the event.
- Also fixed button text wrapping onto two lines in all confirm pop-ups.
Screenshots: before-1/after-1 (Edit Event with Weekly picked), before-2/after-2 (what Save does), after-3 (result), compare-1 and compare-2 side by side.

### 21 · Events vs. focus sessions, app & website usage
Folder: `21-events-vs-focus-sessions/`
- Two kinds of entries now, clearly marked everywhere:
  - **Event** (light blue calendar pill, solid color bar): planned in advance on the calendar. When it starts, focus mode starts
    on its own and ends with the event, logging the apps and websites you use. Events can repeat.
  - **Focus session** (dark navy timer pill, striped/dashed color bar): started by you from the Focus tab. It's logged when you
    stop it or when the timer runs out (new: the timer now ends and saves the session automatically). Sessions can't repeat.
- Event Log: a legend at the top explains the two pills. Separate "Tracked" app entries (like YouTube) are gone from the log.
  "Add time" is now "Add event on <day>". Lunch & walk is a regular event.
- Edit Entry is now **Focus Session**: a simplified edit screen (name, category, date, times, note) with a note that sessions
  can't repeat, the apps and websites used during it, Save changes / Delete session / Back. No repeat options.
- Edit Event for an event that has ended shows "During this event's focus block" with each app or website, its time and label.
- App and website usage moved to Time Management: new "App & website usage" card (Entertainment and Social media against
  their limits, plus how many apps need a label) with See all.
- New **App & Website Usage** screen: today's total as a stacked bar (Productive, Entertainment, Social media, Not labeled) and every
  app or website with a Productive / Entertainment / Social media switch. Unlabeled ones say "Needs a label".
- Reports day draws focus sessions striped and events solid, and only counts events that have started.
- Dropped: the unfinished, never-published attempt to let a focus session (Email & planning) be made repeating, per the new direction.
Screenshots (taken with the clock set to 5:00 PM on Nov 22): before/after 1 Event Log, 2 Edit Entry → Focus Session,
3 an ended event (D&A presentation prep), 4 Time Management, 5 App & Website Usage (new, after only), 6 Reports day;
compare-1 … compare-6 side by side.

### 22 · 10:15 PM · Focus screens match events vs. focus sessions
Folder: `22-focus-screens/`
- Focus tab: the "Up next" card no longer pre-fills the form or shows "Selected". It's now a "Next event" card with the Event pill
  and "Focus mode starts on its own at 3:00 PM"; tapping it opens the event.
- A Focus session note explains these are for unplanned work, are saved when you stop or the timer runs out, and don't repeat
  (with an "add an event" link). The form starts blank, and the button says "Start focus session".
- Focus session running: navy "Focus session" pill, "of 50m · ends 3:40 PM", a live "Apps & websites this session" list,
  and "End & save".
- New: when an event with focus turned on starts, focus mode starts by itself and the Focus tab shows "Event · focus started on its own",
  "event ends 4:30 PM", "Apps & websites so far", Pause / "End early", and a note that nothing new is added to the Event Log
  (the event is the record). When the event ends, focus turns off with a message. A new jump entry, "Event focus (auto)", shows this.
- Distraction reminder screen is unchanged (compare-4 for reference).
Screenshots (clock set to 2:50 PM on Nov 22; before-2 is reused for compare-3 because the old app had no separate event focus).

### 23 · 10:25 PM · Focus session note behind an info icon
Folder: `23-focus-info-icon/`
- The Focus session explanation on the Focus tab is now hidden by default. A "Start a focus session" label has an (i) icon next to it.
- Tapping the icon opens the same note (Focus session pill, explanation, "add an event" link) just below; tapping it again closes it.
  The icon gets a light blue circle while the note is open.
Screenshots: before-1, after-1 (closed), after-2 (open), compare-1 and compare-2.

### 24 · 10:28 PM · Info icon centered on its label
Folder: `24-center-info-icon/`
- The (i) icon next to "Start a focus session" now lines up with the middle of the capital letters instead of sitting a little low,
  and sits closer to the label (smaller 30px tap circle, slightly smaller icon).
Screenshots: before/after 1 (closed), 2 (open), 3 (2x close-up), compare-1 to compare-3.

### 25 · 10:45 PM · Buttons and icons centered with what's around them
Folder: `25-center-icons-buttons/`
Measured every screen and pop-up for icons, pills and button labels that sat off-center from the text next to them, then fixed:
- Event and Focus session pills sat about 3–4px higher than the words beside them (Event Log legend, every Event Log row,
  Focus tab next-event card). They now line up on the same center.
- Focus tab next-event card: the line under the name no longer wraps onto a second line ("Focus starts on its own").
- Info and tip boxes (Event Log, App usage, Reports week, event focus, the repeat warning line on Edit Event): the icon is now
  vertically centered on the text instead of sitting at the top. The event-focus note now uses the same blue info box as the rest of the app.
- Pop-up headers (Start/End time wheel, Custom repeat): the title was pushed off-center because "Cancel" and "Done" are different
  widths. It's now centered on the sheet.
- Segmented buttons whose labels wrapped onto two lines ("Until I stop" on the Focus tab, "After a number of times" in Custom repeat)
  now stay on one line and sit centered.
- Notification banner: the app icon is centered on the message instead of top-aligned.
Left as is on purpose: calendar day numbers sit a little above center to leave room for the category dots, and the profile
picture's silhouette sits at the bottom of its circle.
Note: the broken logo in the "before" shots of changes 22–24 was a screenshot setup issue (the logo file wasn't next to the copy),
not a problem in the app. Fixed for these shots.
Screenshots: before/after 1–8 and compare-1 to compare-8.
