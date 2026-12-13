---
title: "Calendar"
description: "Plan Free Flight bookings on a monthly roster, move flights between days, and view route maps."
icon: "calendar-days"
sidebarTitle: "Calendar"
---

Calendar lets you plan when to fly your Free Flight bookings.

It shows a monthly roster, pending queue, selected-day panel, and route map.

<Note>
Career Mode uses a separate [Career calendar](/career-calendar) and assignment rules.
</Note>

<Frame>
  ![Screenshot 2026 05 02 203009](/images/Screenshot-2026-05-02-203009.png)
</Frame>

## Monthly roster

The main calendar shows one month at a time.

You can:

- Move to the previous month.
- Move to the next month.
- Return to Today.
- Select a day.

Each day can show:

- Flight count.
- Status dots.
- Today highlight.
- Selected-day highlight.

## Status colors

| Color | Meaning |
| --- | --- |
| Amber | Pending flight without a scheduled date. |
| Blue | Scheduled or active flight. |
| Green | Completed flight. |

## Pending queue

Pending flights are bookings without a scheduled date.

Use Pending when you know you want to fly a route but have not picked a date yet.

If Pending is empty, the queue shows an empty state.

## Selected day panel

Click a day to open its flight list.

The selected day panel shows flights assigned to that date.

If the day is empty, you can drag a pending flight onto it.

## Moving flights

You can drag flights:

- From Pending to a day.
- From one day to another day.
- From a day back to Pending.

Dropping a flight on a date schedules it for that date.

Dropping a flight into Pending clears the scheduled date.

<Info>
FlyHub saves the change after the move. If saving fails, the flight returns to its previous state.
</Info>

## Completed flights

Completed flights can appear on the calendar for history.

Completed flights are not draggable.

Calendar history may be filtered by recent periods such as 7 days, 30 days, 6 months, 1 year, all, or none.

If you landed at an alternate airport, the completed route may use the logbook arrival airport when available.

## Route map

The map shows visible pending, scheduled, active, and completed routes.

Route colors match the calendar state.

Repeated routes and reverse routes may curve so they are easier to see.

The map automatically fits the visible route area.

## Step-by-step scheduling

<Steps>
  <Step title="Open Calendar">
    Open Calendar.
  </Step>
  <Step title="Find a pending flight">
    Find the flight in Pending.
  </Step>
  <Step title="Drag it onto a day">
    Drag it onto the day you want and wait for the success message.
  </Step>
  <Step title="Confirm the day">
    Click that day to confirm the flight is listed.
  </Step>
  <Step title="Start from My Flights">
    Open [My Flights](/my-flights) when you are ready to start it.
  </Step>
</Steps>

## Common mistakes

<Warning>
- Trying to drag completed flights.
- Forgetting that Calendar only schedules the booking date; you still start the flight from My Flights.
- Looking for Career assignments on the Free Flight Calendar.
</Warning>

## Related

<CardGroup cols={2}>
  <Card title="My Flights" icon="list-checks" href="/my-flights">
    Start, resume and manage the bookings you scheduled.
  </Card>
  <Card title="Schedules" icon="search" href="/schedules">
    Find and book new routes to plan.
  </Card>
</CardGroup>