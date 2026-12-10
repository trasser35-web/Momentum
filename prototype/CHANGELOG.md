# Momentum Prototype V4: change log

Prototype: [index.html](index.html) in this folder. Before/after screenshots for each change are in [`changes/`](changes/).
Built from: Momentum Wireframe V4 (18 screens). All times are Nov 30, 2026, Central Time.

From change 20 on, each change gets a numbered folder in [`changes/`](changes/) with `before-*.png` and `after-*.png`
screenshots of every screen it touched. Changes 01–19 happened before screenshot logging started,
so they have no step-by-step screenshots. For those, the before pictures are Wireframe V4 itself:
- [`00-wireframe-v4-before/`](changes/00-wireframe-v4-before/): the 18 V4 wireframe screens, rendered at phone size.
- [`00-baseline/`](changes/00-baseline/): every prototype screen after change 19 (the after pictures).
- [`00-compare/`](changes/00-compare/): all 19 screens side by side (Wireframe V4 left, prototype now right), numbered in app order,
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
Before: [`00-wireframe-v4-before/`](changes/00-wireframe-v4-before/) (18 screens). After: [`00-baseline/`](changes/00-baseline/) (19 screens). Side by side: [`00-compare/`](changes/00-compare/).

### 20 · 9:35 PM · Turning a one-off event into a repeating one
Folder: [`20-make-event-repeat/`](changes/20-make-event-repeat/)
- Before: picking Daily, Weekly or Custom on a one-off event and saving silently added the repeats,
  with only a short message afterwards, so it was easy to miss that it worked.
- Edit Event now says what will happen before you save: "Saving adds 14 more events: next Sun, Nov 29, through Feb 2027."
- Save opens a pop-up: "Make 'D&A presentation prep' repeat? It will repeat every week on Sunday. That adds
  14 more events to your calendar, through Feb 2027." with Cancel and "Add 14 events".
- After confirming, the repeats appear on the calendar and the message names the event.
- Also fixed button text wrapping onto two lines in all confirm pop-ups.
Screenshots: before-1/after-1 (Edit Event with Weekly picked), before-2/after-2 (what Save does), after-3 (result), compare-1 and compare-2 side by side.

### 21 · Events vs. focus sessions, app & website usage
Folder: [`21-events-vs-focus-sessions/`](changes/21-events-vs-focus-sessions/)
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
Folder: [`22-focus-screens/`](changes/22-focus-screens/)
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
Folder: [`23-focus-info-icon/`](changes/23-focus-info-icon/)
- The Focus session explanation on the Focus tab is now hidden by default. A "Start a focus session" label has an (i) icon next to it.
- Tapping the icon opens the same note (Focus session pill, explanation, "add an event" link) just below; tapping it again closes it.
  The icon gets a light blue circle while the note is open.
Screenshots: before-1, after-1 (closed), after-2 (open), compare-1 and compare-2.

### 24 · 10:28 PM · Info icon centered on its label
Folder: [`24-center-info-icon/`](changes/24-center-info-icon/)
- The (i) icon next to "Start a focus session" now lines up with the middle of the capital letters instead of sitting a little low,
  and sits closer to the label (smaller 30px tap circle, slightly smaller icon).
Screenshots: before/after 1 (closed), 2 (open), 3 (2x close-up), compare-1 to compare-3.

### 25 · 10:45 PM · Buttons and icons centered with what's around them
Folder: [`25-center-icons-buttons/`](changes/25-center-icons-buttons/)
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

### 26 · Dec 6, 8:05 PM · Progress is the home screen
Folder: [`26-progress-as-home/`](changes/26-progress-as-home/)
- The prototype now opens on Progress instead of Events, and "Reset sample data" returns to Progress.
- Progress moved to the first spot in the bottom tab bar (Progress, Events, Focus, Time) and to the top of the jump menu.
Screenshots: before-1 (opened on Events), after-1 (opens on Progress), compare-1.

### 27 · Dec 6, 8:30 PM · Log in and account settings (top-right avatar)
Folder: [`27-login-and-settings/`](changes/27-login-and-settings/)
None of the wireframes (V3, V4, Desktop V1) had log in or settings screens, so these are new designs in the app's existing style.
- Top-right avatar: shows your initials in brand blue when you're logged in, and the grey silhouette when you're logged out.
  Tapping it opens Account (logged in) or Log in (logged out). Before, it only showed "Profile isn't part of the V4 wireframe yet."
- **Account** screen: profile card (initials, name, email, Edit), then settings in groups:
  - Focus: Start focus with events (turning this off stops events from starting focus on their own), Distraction reminders
    (same setting as Set Goals), Default focus session length 25 / 50 / 90 min (the Focus tab now starts on this length).
  - Notifications: Event reminders (10 min before), Daily summary (8 PM), Weekly report (Sunday).
  - Apps & websites: Track apps and websites, Label apps and websites (opens App & Website Usage), Goals and limits (opens Set Goals).
  - Account: Edit profile, Change password (sends a reset link), Export my data.
  - Log out and Delete account, each with a confirm pop-up; Back at the bottom.
- **Edit Profile**: big initials avatar that updates as you type, Name, Email, Save changes, Back. Checks for an empty name or bad email.
- **Log in**: Momentum logo and pup, Email, Password with Show/Hide, Forgot password?, Log in, "or", Continue with Apple / Google,
  and "New to Momentum? Create an account". Missing or invalid fields turn red with a message. Enter submits.
- **Create account**: Name, Email, Password (at least 8 characters). A new account starts empty, so you land on the first-day
  Progress screen that asks you to set goals.
- **Reset password**: Email, Send reset link, then a "Check your email" confirmation with Send again / Back to log in.
- Logging out keeps your data and pre-fills your email on Log in. Deleting the account clears everything (Reset sample data brings it back).
- Jump menu: Log in, Sign up, Forgot password, Account & settings, Edit profile.
Screenshots: before-1/2 and after-1 to after-8; compare-1 and compare-2 side by side, compare-3 to compare-6 for the new screens.

### 28 · Dec 6, 8:45 PM · Switch between persona accounts and a guest account
Folder: [`28-persona-switcher/`](changes/28-persona-switcher/)
Built from `Personas.pdf` in the Context folder.
- Tapping the top-right avatar now opens a **Switch account** pop-up. It lists the four personas (avatar, name,
  persona type, job and city, age, and their quote) and a **Guest** account under "Try it fresh". The current account has a check mark.
  "Account & settings" at the bottom opens the Account screen.
- Each persona has their own sample data, and the app opens as Sally:
  - **Sally** (The Professional, finance): Team meeting, Q4 forecast deck, Leadership review; Work/Fitness/Entertainment/Personal;
    Gmail, Slack, Zoom, Excel; 3-day streak, 72% consistency.
  - **Jordan** (The Student): Study group, History essay draft and due date, bookstore shifts; Part-time job/School/Gaming/Personal;
    Canvas, Google Docs, Discord, Valorant, Twitch; Gaming over its limit; 1-day streak, 48%.
  - **Maya** (The Remote Worker, designer): Client check-in, Northwind brand concepts and presentation, Yoga; Client work/Creative/
    Entertainment/Personal; Figma, Pinterest, Zoom; 6-day streak, 84%.
  - **Chris** (The Parent, team lead): Team standup, Plan next sprint, Kids' soccer practice, Parent-teacher conference;
    Work/Family/Entertainment/Fitness; Outlook, Teams, Jira; 2-day streak, 60%.
  Streak, consistency, weekly completion, productivity streak days, Reports week chart and tip, and Growth chart now come from the
  account instead of being fixed numbers.
- **Guest** starts as a brand-new user with no data (first-day Progress and Time screens) and resets each time you choose it.
  Its Account screen says nothing is saved and offers Create an account / Switch account.
- Changes you make as a persona stay with that persona when you switch away and back (for this visit). Reset sample data resets
  only the current account.
- Logging in with a persona's email (e.g. jordan@example.com) opens that persona. The Log in screen has "Use a persona or guest
  account". Account has a Switch account button and shows the persona type under the email.
- The placeholder user "Sam Taylor" is gone. The side panel has "Switch account (personas or guest)…" and "Use a guest account".
Screenshots: before-1 to before-3; after-* for each persona's home, Events and Time, the guest screens, the switcher and Account;
compare-1 to compare-4.

### 29 · Dec 6, 8:35 PM · Pup changes with consistency
Folder: [`29-pup-mood/`](changes/29-pup-mood/)
- The pup on Progress (and on Growth) now follows "Consistency this week":
  - 50% and up: happy pup, "3-day streak! Keep it going." (as before)
  - Below 50%: sad pup, "Consistency dipped below 50%. Let's get back on track."
  - 10% or less: bone (skeleton) pup lying down, "Your pup needs you. Consistency is at 8%. Plan one small event today to bring it back."
- The bone pup image comes from the Momentum Wireframe V2 PDF in the Context folder (saved as pup-bone.png in the prototype).
- Jordan (48%) now shows the sad pup. To try any value, the side panel has a "Consistency this week" slider for the current account.
Screenshots: before/after 1 (Sally 72%), 2 (Jordan 48%), after-3 (8%), after-4 (Growth at 8%), compare-1 to compare-3.

### 30 · Dec 6, 8:45 PM · More button and most-recent-first categories
Folder: [`30-more-categories/`](changes/30-more-categories/)
- Category pickers (Add/Edit Event, Focus Session, Focus tab, Focus running) show at most 4 categories. When an account has
  more than 4, a **More** button with a count appears before the + button.
- More opens a "More categories" pop-up listing the rest (most recent first) and a New category button. Picking one selects it
  and moves it to the front.
- The most recently used category is always first, pushing the rest down. A category counts as used when you save an event or
  focus session with it, start a focus session with it, switch to it during focus, create it, or pick it from More.
- If the selected category isn't in the top 4, it is shown in front so you can always see what's selected.
- Each account keeps its own order.
Screenshots: before-1 (6 categories, all shown), after-1 (top 4 + More 2), after-2 (More pop-up), after-3 (Focus tab after
saving an event with Entertainment: it's now first), compare-1 and compare-2.

### 31 · Dec 6, 8:42 PM · More categories pop-up capped at half the screen
Folder: [`31-more-categories-half-screen/`](changes/31-more-categories-half-screen/)
- The More categories pop-up is now at most half the phone screen tall (422 of 844 px). Before, it grew to about 57% with 10 extra categories.
- Once the list hits that limit, only the list scrolls. The title, Done and the New category button stay in place, with a thin line above New category.
Screenshots: before-1 and after-1 with 10 categories in More, after-2 scrolled to the end, compare-1.

### 32 · Dec 6, 9:00 PM · Events list limit, edit/delete custom categories, category icons, no Entertainment
Folder: [`32-events-list-category-edit-icons/`](changes/32-events-list-category-edit-icons/)
- **Events screen:** the selected day's list is now at most half the screen tall (422 px). Past that, the list scrolls inside
  its card. The heading also shows the count, e.g. "Today · Sun, Nov 22 · 9 events".
- **Edit or delete custom categories:** tapping a category you created when it's already selected opens **Edit Category**
  (the selected chip shows a small pencil). You can rename it, change its color or productive setting, see how many events and
  focus sessions use it, Save changes, or Delete category. Delete asks first; anything using it moves to Personal (or the first
  remaining category). The built-in categories can't be edited this way.
- **Icons:** Work (briefcase), Fitness (dumbbell) and Personal (person) show an icon in their category color on category chips and
  in the More pop-up, and a white icon when selected. Places with little space (calendar dots and legend, event row bars,
  report charts) keep the color.
- **Entertainment category removed** for Sally, Maya, Chris and Guest. Their weekly report time that was Entertainment is now
  counted under Personal. Jordan keeps Gaming. The app-usage label "Entertainment" (Productive / Entertainment / Social media)
  is a separate thing and stays.
Screenshots: before/after 1 (chips), 2 (tapping a selected custom category; after-2b delete confirm, after-2c after delete),
3 (Events with 9 events today), 4 (Reports week); compare-1 to compare-4.

### 33 · Dec 6, 9:15 PM · Event details screen (view only, Edit button at the bottom)
Folder: [`33-event-detail-screen/`](changes/33-event-detail-screen/)
- Tapping an event now opens a new read-only **Event** screen instead of the editor. This applies to the Events day list,
  Upcoming Events on Progress, the Next event card on Focus, and events in Reports.
- It shows the category (with its icon or color) and a status (Planned, Happening now or Done), the event name, date, time
  and length, how it repeats, whether auto focus mode and distraction reminders are on, the description, and the apps used
  during the focus block once the event has happened.
- **Edit event** is pinned to the bottom of the screen, with Back under it. Saving changes returns to the Event screen with the
  updates. Deleting from there returns to where you started.
- The **Event Log** pencil still goes straight to Edit Event for quick changes.
- Added "Event details" to the side rail jump list.
Screenshots: before/after 1 (tap an event on Events), 2 (tap an upcoming event on Progress), after-3 (Edit event opens the
editor), after-4 (full Event screen), event-log-unchanged; compare-1 to compare-3.

### 34 · Dec 6, 9:06 PM · Description moved to the top of event screens
Folder: [`34-description-at-top/`](changes/34-description-at-top/)
- **Event details:** the Description card now sits right under the event name card, above date, time and repeat.
  (Still hidden when the event has no description.)
- **Edit Event and Add Event:** the Description box now comes right after Event name, before Category. Before, it was at the
  bottom, under the focus settings and app usage.
- Focus session screens have no description, so they are unchanged.
Screenshots: before/after for event, edit-event and add-event (full length); compare-1 to compare-3.

### 35 · Dec 6, 9:12 PM · Focus block moved up under the description
Folder: [`35-focus-block-under-description/`](changes/35-focus-block-under-description/)
- **Event details and Edit Event:** "During this event's focus block" (apps and websites used) now comes right after the
  description, above date, time, repeat and the focus settings. If an event has no description, it sits right under the
  name instead. It still only shows for past events with auto focus on.
- Add Event is unchanged (new events have no focus block yet).
Screenshots: before/after for event and edit-event (full length), after-add-event-unchanged; compare-1 and compare-2.

### 36 · Dec 6, 9:35 PM · Tracking outside focus sessions, settings cleanup, event reminders
Folder: [`36-settings-tracking-event-reminders/`](changes/36-settings-tracking-event-reminders/)
- **Account › Apps & websites:** "Track apps and websites" is now two switches, **Track during focus sessions** and the new
  **Track outside focus sessions** (both on by default). They change what App & Website Usage and the Time screen count:
  in the prototype, Sally's day is 2h 25m with both on, 1h 45m during focus only, 40m outside only, 0m with both off. When
  only one is on, the usage screen says so with a link back to settings.
- **Removed from Account (already set elsewhere):** Start focus with events (set per event), Distraction reminders (per
  event, on Focus start, and in Goals and limits), and Event reminders (now per event). A short note under Apps & websites
  says where those live now. Default focus length, Daily summary and Weekly report stay.
- **Event reminders:** Add Event and Edit Event have a new **Remind me before** row with 1 day, 1 hour and 10 min. Any
  combination (or none) can be picked; 10 min is on by default, matching the old global setting. The Event details screen
  shows them as a Reminders row (e.g. "1 day, 1 hour and 10 min before" or "No reminders"). Saving to all future events in a
  series carries the reminders too.
Screenshots: before/after account, add-event, edit-event, event, usage; after-usage-focus-only; compare-1 to compare-5.

### 37 · Dec 6, 9:32 PM · Account section moved to the top of Account settings
Folder: [`37-account-section-top/`](changes/37-account-section-top/)
- The Account group (Edit profile, Change password, Export my data) now sits right under the profile card, above Focus,
  Notifications and Apps & websites. Before, it was the last group. Nothing else changed.
Screenshots: before-account, after-account (full length), compare-1.

### 38 · Dec 6, 9:33 PM · Goals and limits removed from Account
Folder: [`38-remove-goals-from-account/`](changes/38-remove-goals-from-account/)
- Removed the "Goals and limits" row from Account › Apps & websites, since Set Goals is already on the Time Management tab.
- The note under Apps & websites now says reminders and auto focus are set on each event and in Set Goals on the Time tab.
Screenshots: before-account, after-account (full length), compare-1.

### 39 · Dec 6, 9:45 PM · Back button at the top left of long screens
Folder: [`39-top-back-button/`](changes/39-top-back-button/)
- A white **‹ Back** pill now sits at the top left of the header on screens that are long enough to hide the bottom Back
  button. It does the same thing as the bottom Back (or Cancel) button. It's white on the navy header with a shadow, so it
  stands out.
- It shows only when needed: the screen has to scroll and its bottom Back button can't be seen without scrolling. Today
  that's Add Event, Edit Event, Event Log, Focus Session, Reports (day and week), App & Website Usage, Set Goals and Account.
  Short screens (Edit Profile, New category, Growth, Delete) and Event details (Back is pinned to the bottom) don't get it.
- Tab home screens (Progress, Events, Focus, Time) have no Back, so they're unchanged.
Screenshots: before/after for the 9 screens, after-event-log-tapped-back, after-event-details-no-top-back; compare-1 to compare-9.

### 40 · Dec 6, 9:48 PM · Patterns spotted on Progress
Folder: [`40-patterns-on-progress/`](changes/40-patterns-on-progress/)
- The **Pattern spotted** tip (same one as on the weekly Report) now also shows on the Progress home screen, under
  Consistency this week and above Growth and Reports. It uses each account's own pattern (e.g. Sally: most focused 9–11 AM;
  Jordan: studies best 7–10 PM). The first-day screen for a new or guest account doesn't show it, since there's no data yet.
- Progress now scrolls by about 12 px on the 844 px phone.
Screenshots: before/after Progress for Sally and Jordan (full length); compare-1 and compare-2.

### 41 · Dec 6, 9:52 PM · Progress fits the screen again
Folder: [`41-progress-fits-screen/`](changes/41-progress-fits-screen/)
- The pup card on Progress is shorter: the pup is 88 px instead of 110 px and the card has less padding. The bone pup
  (10% or less) is 114 px wide instead of 150 px.
- Progress no longer scrolls on the 844 px phone for any account (Sally, Jordan, Maya, Chris) at any pup mood (happy, sad,
  bone). The tightest case, Chris with the bone pup, leaves 3 px to spare.
Screenshots: before/after Progress for Sally, Chris, and Sally at 5% (bone pup); compare-1 to compare-3.

### 42 · Dec 9, 7:10 PM · "Today" follows the device's date
Folder: `42-today-follows-device-date/`
- "Today" is no longer fixed to Sun, Nov 22, 2026. It's the date on the viewer's own device, in their time zone.
- All sample data moves with it, keeping the same spacing. For example, today's events stay on today, Leadership review is
  always 3 days ahead, the weekly Team meeting repeats on today's weekday, and the past events and repeat horizon shift by
  the same number of days. The Events calendar opens on the current month.
- **Time › Productivity streak:** still Mon–Sun, but today is now in its real spot, days after today are shown dashed, and the
  hit days before today line up with each account's streak (e.g. Sally on a Wednesday: Mon, Tue, Wed = 3/7).
- **Reports › Week:** the bar labels follow the real weekdays of the 7 days shown (e.g. T F S S M T W ending on a
  Wednesday), and a range across two months reads "Nov 30 – Dec 6".
- Removed "Monday" from Sally's Q4 deck description, and the side rail note now says sample data follows today's date.
- Tested with device dates of Nov 22 (same as before), Dec 9 and Mar 15, 2027: every screen opens with no errors.
Screenshots: before/after Events, Progress, Time, Reports week, Event Log with the device date set to Wed, Dec 9;
compare-1 to compare-5.

### 43 · Dec 9, 7:25 PM · Goals, completion and productivity kept in sync
Folder: `43-consistent-goals-completion-productivity/`
- One set of calculations now feeds Progress, Time, Growth and Set Goals, so a change anywhere (saving goals, adding, editing
  or deleting an event or focus session, switching accounts, the consistency slider) updates every screen.
- **Productivity goal:** a day counts toward the streak when productive focus reaches the daily focus goal from Set Goals
  (it used to count at half the goal for today only). The Time screen says so under the streak.
- **Streak:** Progress ("2-day streak!"), Time (Mon–Sun circles and X/7) and Growth ("Best streak so far") all use the same
  live streak. Today only adds to it once the goal is met, and doesn't break it before then.
- **Weekly completion:** now counted from the real events this Mon–Sun week (finished so far ÷ all planned), instead of a
  fixed "8 of 12". Time shows the target as a small mark on the bar. Growth compares it with the same point last week.
- **Growth:** this week's Productivity score is the consistency number (same as Progress and the rail slider). Focus time and
  Completion in "This week vs last week" are live and compare with the same point last week. Distractions stay sample data,
  since the prototype doesn't log them yet.
- Note: because only today has detailed sample activity, this week's focus time on Growth is lower than the old fixed 14h 20m.
Screenshots: before/after Time, Progress, Growth (Sally, device date Wed, Dec 9); compare-1 to compare-3.
