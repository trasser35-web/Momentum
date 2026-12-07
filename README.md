# Momentum

Momentum is an anti-procrastination app that helps people see where their time goes and stay on task. It tracks planned events and focus sessions, gently nudges you back when you drift into distracting apps, and turns your day into simple reports, growth trends and goals.

> **Status:** design and prototyping. The app is currently defined by wireframes (mobile V4 and desktop V1) and two clickable prototypes: mobile in [`prototype/`](prototype/) and desktop in [`desktop-prototype/`](desktop-prototype/). No production code lives in this repository yet.

## Try the prototypes

Each prototype is a single self-contained web page. Clone or download the repo and open the `index.html` file in any modern browser. There's nothing to install or build.

### Mobile app

Open [`prototype/index.html`](prototype/index.html).

![Momentum prototype, Progress screen](prototype/preview.png)

- The phone works like the real app: switch tabs, add, edit and delete events, start a focus session, and change goals. Changes last until you reload the page.
- The side panel lets you jump to any screen and try scenarios: drifting to another app during focus, seeing the app as a brand-new user, and resetting the sample data.
- Sample data is set on Sunday, Nov 22, 2026.
- The page loads the Inter font from Google Fonts and falls back to a system font when offline.
- Every change since the prototype was built from Wireframe V4 is listed in [`prototype/CHANGELOG.md`](prototype/CHANGELOG.md).
- Before, after and side-by-side screenshots for each change are in [`prototype/changes/`](prototype/changes/), one numbered folder per change.

### Desktop app

Open [`desktop-prototype/index.html`](desktop-prototype/index.html).

![Momentum desktop prototype, Progress page](desktop-prototype/preview.png)

- Built from Wireframe (Desktop) V1, with the same behaviour and sample data as mobile Prototype V4.
- A sidebar replaces the bottom tabs, forms open in side drawers, and Progress + Growth and Time + Goals share one page.
- The **Demo controls** button at the top right opens the demo panel with scenarios and sample data controls.

## The problem

Small distractions add up. Important tasks slip, and that causes stress for students, busy professionals and anyone who struggles to focus. Momentum tracks daily activities and gives clear time breakdowns, so people can spot their patterns and make better choices.

## Who it's for

| Persona | Goal | What they need |
| --- | --- | --- |
| **Jordan**, 20, college student | Make time for school and gaming without falling behind | Study timers, reminders, reports, easy categories |
| **Maya**, 32, remote designer | Find the best time of day for creative work | Project tracking, focus sessions, trends, peak hours |
| **Sally**, 25, finance professional | Know where the workday goes and finish on time | Daily tracking, weekly reports, focus goals, distraction spotting |
| **Chris**, 41, team lead and parent | Keep work from taking over family time | Quick tracking, daily summaries, goals and reminders, minimal setup |

## Features

The mobile app has four tabs: **Events**, **Focus**, **Progress** and **Time Management**.

### Events (plan and log)
- Calendar hub for planning events, with custom categories (name, color, productive or not).
- Repeating events: daily, weekly or custom (every N days/weeks/months, specific weekdays, "fourth Tuesday", ends never or after N times). Edits ask "This event only" or "This and all future events".
- Event Log, grouped by week with a dropdown per day, showing both events and focus sessions.

### Focus
Momentum has two kinds of entries:
- **Event**: planned in advance on the calendar. When it starts, focus mode turns on by itself and ends with the event, logging the apps and websites used. Events can repeat.
- **Focus session**: started by you from the Focus tab for unplanned work. It's saved when you stop it or when the timer runs out. Sessions don't repeat.

While focusing, Momentum shows the apps and websites used in real time. If you drift off task or pass a limit, a reminder notification and a distraction screen (featuring the sad pup) bring you back.

### Progress
- Progress overview with the mascot pup and a consistency ring, plus a first-day empty state that walks new users through setting goals.
- Reports by day (hour-by-hour timeline) and by week (stacked time by category).
- Growth: this week compared with last week.

### Time Management
- Progress against your goals, plus an **App & website usage** view that labels each app or site as Productive, Entertainment or Social media and tracks time against limits.
- Set Goals: daily focus targets, weekly completion percentage, streak targets, limits and reminders.

## Screen flow

```mermaid
flowchart LR
    Events -->|"+ add"| AddEvent[Add Event]
    Events -->|"tap event"| EditEvent[Edit Event]
    Events --> EventLog[Event Log]
    EventLog --> FocusSession[Focus Session]
    EventLog --> EditEvent
    Events -->|"Start focus"| FocusStart[Focus: Start]
    FocusStart --> FocusRunning[Focus: Running]
    FocusRunning -->|"End & save"| EventLog
    FocusRunning -.->|"drift off task"| Reminder[Reminder notification]
    Reminder --> Nudge[Distraction reminder]
    Nudge -->|"back to focus"| FocusRunning
    Progress --> ReportsDay[Reports: Day]
    ReportsDay <--> ReportsWeek[Reports: Week]
    Progress --> Growth
    TimeManagement[Time Management] --> SetGoals[Set Goals]
    TimeManagement --> Usage[App & Website Usage]
```

## Design versions

| Version | What it covers |
| --- | --- |
| Wireframe V2 | Component kit, including the mascot pup states (happy, sad, skeleton) |
| Wireframe V3 | First full mobile flow |
| Wireframe V4 | Most complete mobile flow (18 screens) |
| Desktop V1 | Sidebar navigation in place of tabs; forms open in side drawers; combines several mobile screens per page |
| Prototype V4 | Clickable, stateful mobile prototype built from Wireframe V4, iterated with a numbered [change log](prototype/CHANGELOG.md). See [`prototype/`](prototype/) |
| Desktop Prototype V1 | Clickable desktop prototype built from Desktop V1 with Prototype V4's behaviour. See [`desktop-prototype/`](desktop-prototype/) |

## Roadmap

- [x] Client brief and personas
- [x] Mobile wireframes (V3, V4) and desktop wireframe (V1)
- [x] Clickable mobile prototype ([`prototype/`](prototype/))
- [x] Clickable desktop prototype ([`desktop-prototype/`](desktop-prototype/))
- [ ] Choose a tech stack and set up the app project
- [ ] Build the mobile app
- [ ] Build the desktop app
