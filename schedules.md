---
title: "Schedules"
description: "Search current official routes, book flights, generate itineraries, and suggest missing recent routes."
icon: "calendar-search"
sidebarTitle: "Schedules"
---

<iframe src="https://www.youtube.com/embed/2-IlgTrcdRw" title="YouTube video player" frameborder="0" className="w-full aspect-video rounded-xl" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen />

<iframe src="https://www.youtube.com/embed/JtnQWu_GHqM" title="YouTube video player" frameborder="0" className="w-full aspect-video rounded-xl" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen />



Schedules is the main Free Flight page for current official airline routes.

Use it to search routes manually, generate an itinerary, and submit missing recent schedule routes for review.

<Note>
This page is for Free Flight Mode. Career Mode has its own [dispatch flow](/career-dispatch).
</Note>

## Modes

Schedules has three modes:

| Mode | Use it when |
| --- | --- |
| Manual Bid | You want to search specific routes and book one flight at a time. |
| Weather Scout | You want FlyHub to find current routes by live METAR weather, VFR windows, challenging arrivals, scenery, and weather-ranked route cards. |
| Scheduler | You want FlyHub to generate a multi-leg itinerary from your filters. |

You can switch between Manual Bid, Weather Scout, and Scheduler from the top of the page.

For the full weather-based search guide, see [Weather Scout](/weather-scout).

## Free and premium access

Free users can book routes from:

- The five weekly rotating airlines.
- Their one monthly airline choice.

Premium users can book from all active official FlyHub airlines.

<Info>
Schedules only uses airlines in the official FlyHub roster. If you want to fly a non-roster airline, use [Manual Flights](/manual-flights) as a premium user.
</Info>

## Manual Bid overview

<Frame>
  ![Screenshot 2026 05 02 202008](/images/Screenshot-2026-05-02-202008.png)
</Frame>

Manual Bid lets you search the current schedule database.

Use it when you already know what you want to fly, or when you want to browse by airline, aircraft, airport, distance, or flight time.

## Manual Bid filters

### Airline

Use Airline to select one or more carriers.

Free users can only select airlines available through the weekly rotation or monthly choice. Locked airlines may appear unavailable or show a premium prompt.

Premium users can select any active official airline.

### Airline type

You can narrow the airline list by operation type:

- Passenger.
- Cargo.
- Passenger/cargo.

Use this when you want to avoid cargo-only or passenger-only operators.

### Aircraft

Use Aircraft to select the aircraft types you want to fly.

The aircraft list is based on the selected airlines and available schedule fleet data.

If you select no aircraft, FlyHub searches all aircraft types that match your other filters.

### Match aircraft

Match aircraft filters the airline list based on your selected aircraft.

Use it when you want the airline list to show only carriers that operate the aircraft types you selected.

Example: if you select A320 and enable Match aircraft, FlyHub hides airlines that do not have A320 routes in the available schedule data.

### Departure and arrival

Use Departure and Arrival to search by airport.

You can enter:

- A full ICAO code, such as `KJFK`.
- A partial prefix, such as `KJ`, to browse airports that start with that prefix.

Use the swap button to switch departure and arrival.

### Distance range

Distance Range filters routes by nautical miles.

Use it to find:

- Short hops.
- Medium-haul routes.
- Long-haul routes.

### Flight time

Flight Time filters by estimated duration.

Use it when you know how much time you have to fly.

When aircraft filters are selected, FlyHub also checks aircraft-specific flight time estimates when available.

## Manual Bid step-by-step

<Steps>
  <Step title="Open Manual Bid">
    Open Schedules and choose **Manual Bid**.
  </Step>
  <Step title="Set your filters">
    Select airlines, aircraft, departure, arrival, distance, or flight time filters.
  </Step>
  <Step title="Search routes">
    Click **Search Routes** and review the route results.
  </Step>
  <Step title="Book a route">
    Click **Book** on the route you want. If the route has multiple aircraft types, choose the aircraft you will fly, then confirm the booking.
  </Step>
  <Step title="Fly it from My Flights">
    Open [My Flights](/my-flights) when you are ready to start.
  </Step>
</Steps>

## Route results

Route results can show:

- Airline.
- Flight number.
- Origin.
- Destination.
- Distance.
- Estimated flight time.
- Aircraft options.
- Book action.

If a route has more than one aircraft option, FlyHub asks you to select one before booking.

## Scheduler overview

<Frame>
  ![Screenshot 2026 05 02 202110](/images/Screenshot-2026-05-02-202110.png)
</Frame>

Scheduler generates a multi-leg itinerary from your rules.

Use it when you want FlyHub to build a trip instead of searching one route at a time.

## Scheduler settings

### Number of legs

Choose how many flights you want in the itinerary.

Each generated leg becomes a booking when you save the itinerary.

### Routing type

| Type | What it does |
| --- | --- |
| Random | Builds a set of valid routes from your filters. |
| Continuous | Builds a chain where each leg continues from the previous arrival airport when possible. |
| Roundtrip | Builds hub-based pairs that return to the same hub. |

### Start and end airports

For Continuous routing, you can enter a starting airport and an ending airport.

Use these when you want the itinerary to begin or finish at a specific place.

### Round-trip hub

For Roundtrip routing, enter the hub airport.

<Warning>
Roundtrip itineraries require an even number of legs because each outbound leg needs a return leg.
</Warning>

### Avoid round-trip duplicates

This option avoids duplicate reverse pairs when generating non-roundtrip itineraries.

Example: if FlyHub already used `KJFK -> KBOS`, it tries not to also use `KBOS -> KJFK` in the same itinerary.

### Airline and aircraft

Select airlines and aircraft before generating.

Scheduler needs at least one eligible airline. Aircraft filters narrow the generated routes to matching types.

### Distance and flight time

Distance and Flight Time work like Manual Bid filters, but they apply to every generated leg.

### Airport Rules

<Frame>
  ![Image](/images/image.png)
</Frame>

Airport Rules let you control which airports the generator can use.

You can:

- Include required airports.
- Exclude airports.
- Save presets.
- Load presets later.
- Use scenery preference rules.

Airport Rules and scenery preferences use the same scenery airport list explained in [Scenery Scanner](/scenery-scanner).

Included airports tell FlyHub to try to include those airports in the itinerary.

Excluded airports tell FlyHub not to use those airports.

An airport cannot be both included and excluded.

### Scenery preference

If you use the [Scenery Scanner](/scenery-scanner), Scheduler can use your scanned and manually added scenery airports.

Options include:

- Off: no scenery filtering.
- Prefer: FlyHub prefers airports you have scenery for.
- Only: FlyHub only uses airports found in your scenery list when possible.

You can also choose which scenery sources count, such as MSFS, X-Plane, or manual entries. See [Scenery Scanner](/scenery-scanner) for the setup tutorial.

## Scheduler step-by-step

<Steps>
  <Step title="Open Scheduler">
    Open Schedules and choose **Scheduler**.
  </Step>
  <Step title="Shape the itinerary">
    Select the number of legs and choose Random, Continuous, or Roundtrip. Set a start, end, or hub airport if needed.
  </Step>
  <Step title="Pick airlines and aircraft">
    Choose airlines. Choose aircraft types if you want to restrict the fleet.
  </Step>
  <Step title="Set ranges and rules">
    Set distance and flight time ranges. Add airport rules and choose scenery preferences if needed.
  </Step>
  <Step title="Generate and review">
    Click **Generate Itinerary** and review the generated legs on the map and list.
  </Step>
  <Step title="Save to My Flights">
    Select aircraft for any leg that still needs an aircraft choice, then click **Save to My Flights**.
  </Step>
</Steps>

## Saving an itinerary

When you save an itinerary, FlyHub adds all generated legs to My Flights.

Each leg becomes an upcoming booking. You can then schedule them on the Calendar or start them from My Flights in order.

## Suggest a route

<Frame>
  ![Screenshot 2026 05 02 202218](/images/Screenshot-2026-05-02-202218.png)
</Frame>

Use Suggest a route only for current official schedule routes.

Submit a Schedules suggestion when:

- The route has operated within the last 2 months.
- The airline is already part of FlyHub's official roster.
- The route is missing from the latest data update.

<Warning>
Do not use Schedules suggestions for older routes. Older routes belong in [Historical Routes](/historical-routes).

Do not submit Schedules suggestions for airlines that are not part of FlyHub's official roster. Premium users who want to fly a non-roster airline should use [Manual Flights](/manual-flights).
</Warning>

## Suggest a route step-by-step

<Steps>
  <Step title="Click Suggest a route">
    Click **Suggest a route**.
  </Step>
  <Step title="Enter the route">
    Enter the airline ICAO, flight number, origin ICAO and destination ICAO.
  </Step>
  <Step title="Add aircraft and proof">
    Enter the aircraft type or types. Add a proof link if you have one.
  </Step>
  <Step title="Submit">
    Submit the suggestion. Admins review suggestions before they appear in FlyHub.
  </Step>
</Steps>

## Common mistakes

<Warning>
- Suggesting an old route in Schedules instead of Historical Routes.
- Suggesting a route for an airline that is not in the official FlyHub roster.
- Forgetting to select aircraft before saving a generated itinerary.
- Using Roundtrip with an odd number of legs.
- Excluding the same airport you entered as a departure, arrival, or hub.
</Warning>

## Related

<CardGroup cols={2}>
  <Card title="Weather Scout" icon="cloud-sun" href="/weather-scout">
    Find routes by live weather.
  </Card>
  <Card title="My Flights" icon="list-checks" href="/my-flights">
    Start the flights you booked.
  </Card>
  <Card title="Historical Routes" icon="history" href="/historical-routes">
    Fly routes that no longer operate.
  </Card>
  <Card title="Scenery Scanner" icon="scan-search" href="/scenery-scanner">
    Prefer airports you have scenery for.
  </Card>
</CardGroup>
