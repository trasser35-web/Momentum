# Momentum

Momentum is an anti-procrastination app that helps people see where their time goes and stay on task. It tracks planned events and focus sessions, gently nudges you back when you drift into distracting apps, and turns your day into simple reports, growth trends and goals.

> **Status:** design and prototyping. The app is currently defined by wireframes (mobile V4 and desktop V1) and two clickable prototypes: mobile in [`prototype/`](prototype/) and desktop in [`desktop-prototype/`](desktop-prototype/). No production code lives in this repository yet.

## Try the prototypes

Each prototype is a single self-contained web page. Clone or download the repo and open the `index.html` file in any modern browser. There's nothing to install or build. The `index.html` at the repo root sends you straight to the mobile prototype, so the site's home page opens the phone version.

### Mobile app

Open [`prototype/index.html`](prototype/index.html).

![Momentum prototype, Progress screen](prototype/preview.png)

- The phone works like the real app: switch tabs, add, edit and delete events, start a focus session, and change goals. Changes last until you reload the page.
- The side demo panel (jump to any screen, try scenarios, reset sample data) is hidden in this repo's copy, so the page shows just the phone. To bring it back, remove the `hidden` attribute from the `<aside class="rail">` element in `prototype/index.html`. Keep it hidden when syncing a new prototype build into the repo.
- Sample data follows the date on your device, so "today" is always your today. Past and upcoming sample events keep the same spacing around it.
- **Productivity score and Reports dropdowns.** At the bottom of Progress, Growth is a **Productivity score** dropdown holding the score graph (4 weeks, 8 weeks, 6 months). At the bottom of Events, Reports is a preview showing today's tracked time, opening into a Today / This week breakdown and an Open full report button.
- **A/B test.** Each visitor is randomly shown Version A or Version B, and keeps the same version when they come back (saved in the browser's localStorage). Preview either one by adding `?variant=a` or `?variant=b` to the URL; a preview doesn't change the saved assignment. To get a fresh random draw in your own browser, open the site with `?variant=reset`. The version is sent to Microsoft Clarity as `clarity("set", "variant", "A" | "B")`, and previews also set `variant_preview` to `true` so they can be filtered out. The only difference between the versions is how you add an event:
  - **Version A:** the Add Event button next to Event log on the Events screen.
  - **Version B:** a floating **+** button at the bottom right, just above the tab bar, on the Progress and Events screens. It stays in place as the page scrolls.
  - **Success metric:** when someone saves a new event, the page sends `clarity("event", "completed")` and `clarity("set", "time_to_complete", bucket)`, where the bucket is `0-10s`, `10-30s`, `30-60s` or `60s+`, timed from opening Add Event (either button) to saving.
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

The mobile app has four tabs: **Progress** (the home screen), **Events**, **Focus** and **Time**. See the [screen map](#screen-map) for every screen.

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

## Screen map

This is the current map of the clickable prototypes (mobile Prototype V4 through change 41, and Desktop Prototype V1). Every screen listed here can also be opened directly from the desktop prototype's demo panel.

### Mobile

The app opens on **Progress**. The bottom tab bar has four tabs in this order: **Progress**, **Events**, **Focus** and **Time**. The avatar at the top right opens the account switcher from any tab.

```mermaid
flowchart LR
    subgraph AUTH["Signed out"]
        LogIn[Log in]
        SignUp[Create account]
        Forgot[Reset password]
        LogIn --> SignUp
        LogIn --> Forgot
    end

    subgraph PROGRESS["Progress tab (home)"]
        Progress["Progress<br/>pup, consistency, pattern spotted"]
        ProgressEmpty["Progress: first day"]
        ReportsDay[Reports: Day]
        ReportsWeek[Reports: Week]
        Growth
    end

    subgraph EVENTS["Events tab"]
        Events["Events<br/>calendar + day list"]
        EventDetails["Event details<br/>view only"]
        AddEvent[Add Event]
        EditEvent[Edit Event]
        Delete{"Delete event<br/>this one or all future"}
        Category["New / Edit Category<br/>+ More categories pop-up"]
        EventLog[Event Log]
        FocusSession["Focus Session<br/>edit a past session"]
    end

    subgraph FOCUS["Focus tab"]
        FocusStart[Focus: Start]
        FocusRunning[Focus session running]
        EventFocus["Event focus<br/>started on its own"]
        Notification[/Reminder notification/]
        Nudge["Distraction reminder<br/>sad pup"]
    end

    subgraph TIME["Time tab"]
        Time[Time Management]
        TimeEmpty["Time: new user"]
        SetGoals[Set Goals]
        Usage[App & Website Usage]
    end

    subgraph ACCOUNT["Avatar, top right"]
        Switcher["Switch account pop-up<br/>4 personas + Guest"]
        Account[Account & settings]
        EditProfile[Edit Profile]
    end

    LogIn -->|"log in"| Progress
    SignUp -->|"new account"| ProgressEmpty

    Progress -->|"Reports"| ReportsDay
    ReportsDay <-->|"Day / Week"| ReportsWeek
    Progress -->|"Growth"| Growth
    Progress -->|"upcoming event"| EventDetails
    ReportsDay -->|"tap event"| EventDetails
    ProgressEmpty -->|"Add your first event"| AddEvent
    ProgressEmpty -->|"Set your goals"| SetGoals
    ProgressEmpty -->|"Start your first focus session"| FocusStart

    Events -->|"tap event"| EventDetails
    Events -->|"Add Event"| AddEvent
    Events -->|"Event log"| EventLog
    EventDetails -->|"Edit event"| EditEvent
    EditEvent -->|"Delete event"| Delete
    AddEvent -->|"+ / More / tap selected custom"| Category
    EditEvent --> Category
    EventLog -->|"event pencil"| EditEvent
    EventLog -->|"focus session"| FocusSession

    FocusStart -->|"Start focus session"| FocusRunning
    FocusStart -->|"Next event card"| EventDetails
    FocusRunning -->|"End & save"| EventLog
    EventFocus -.->|"event ends"| FocusStart
    FocusRunning -.->|"drift off task"| Notification
    EventFocus -.->|"drift off task"| Notification
    Notification --> Nudge
    Nudge -->|"Refocus"| FocusRunning

    Time -->|"tap a goal / Set goals"| SetGoals
    Time -->|"See all"| Usage
    TimeEmpty -->|"Set your goals"| SetGoals

    Switcher -->|"Account & settings"| Account
    Account --> EditProfile
    Account -->|"Label apps and websites"| Usage
    Account -->|"Log out"| LogIn
```

| Tab | Screens |
| --- | --- |
| **Progress** (home) | Progress, Progress: first day (new or guest account), Reports: Day, Reports: Week, Growth |
| **Events** | Events (calendar and day list), Event details, Add Event, Edit Event, Delete confirmation, New / Edit Category and the More categories pop-up, Event Log, Focus Session (edit a past session) |
| **Focus** | Focus: Start, Focus session running, Event focus (starts on its own when an event with focus begins), Reminder notification, Distraction reminder |
| **Time** | Time Management, Time: new user, Set Goals, App & Website Usage |
| **Avatar** (top right) | Switch account pop-up (Sally, Jordan, Maya, Chris and Guest), Account & settings, Edit Profile |
| **Signed out** | Log in, Create account, Reset password |

Pop-ups that open on top of a screen: start and end time wheels, the date and week calendars, Custom repeat, the "make this event repeat?" and "this event only / all future events" confirmations, More categories, and the Log out and Delete account confirmations.

### Desktop

A sidebar replaces the bottom tabs, and forms open in side drawers instead of new screens.

| Sidebar item | What it holds |
| --- | --- |
| **Progress** | Progress and Growth on one page; first-day version for new users |
| **Events** | Month and week calendar. Event details, Add / Edit Event, Custom repeat, Delete and New category open as drawers or pop-ups |
| **Event Log** | Table of events and focus sessions; Focus session details opens in a drawer |
| **Focus** | Focus: Start, Focus session running, Event focus (auto), desktop notification and Distraction reminder |
| **Reports** | Week and Day views |
| **Time & Goals** | Time Management and Set Goals on one page, plus App & website usage; new-user version |
| **Avatar** | Switch account, Account & settings, Edit profile; Log in, Sign up and Forgot password when signed out |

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
