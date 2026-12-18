---
title: Scoring and XP
description: Learn how FlyHub scores flights, applies penalties, awards XP, and ranks pilots in online and offline tracking modes.
icon: "star"
sidebarTitle: "Scoring and XP"
---

FlyHub uses scoring to measure how safely and realistically a flight was completed.

There are two separate results:

- **Flight score** is the performance score for the flight, shown out of 10.
- **XP** is the experience earned from the flight, based on the hours flown, final score, and any XP modifiers.

Online flights are scored from simulator telemetry. Offline flights are scored from your check-ins, debrief, trust, plausibility, and punctuality.

## Online and offline scoring

| Tracking mode | How it is scored | XP behavior |
| :--- | :--- | :--- |
| Online tracking | FlyHub reads simulator telemetry during the flight. It can score the landing, runway use, aircraft-specific takeoff and landing limits, OFP weight and fuel compliance, speed restrictions, taxi speed, lights, gear, altimeter, approach stability, bounces, crashes, and telemetry events. | Full XP is available unless penalties, crash detection, SimRate, or other modifiers reduce it. |
| Manual and Offline Mode | You complete the flight through required check-ins and a final debrief. FlyHub scores the flight from your inputs, route plausibility, timing, and trust. | Offline XP is reduced because FlyHub cannot verify full telemetry. Punctuality and trust can improve the offline multiplier. |

## What the flight score means

FlyHub starts with the landing and then adjusts the score for the rest of the flight.

The score shown in the logbook is the **final score**, not only the raw touchdown score.

The final score can include:

- Touchdown deduction (from the landing G-force, see [Landing score](#landing-score)).
- Runway alignment and touchdown-zone analysis.
- Operational penalties.
- Approach and landing penalties.
- Crash or cheating detection.
- Difficult-condition compensation when the flight was harder than normal.

The final score is capped to the normal 0 to 10 range. A severe crash or cheating detection can force the score to 0.

## XP formula

FlyHub calculates base XP from the hours you actually flew and your final score. The same formula is used in Free Flight, Career Mode and VA World.

```text
Hours = time in the air, capped at (Distance NM / 250) + 0.5
XP    = (270 + 345 x Hours^0.75) x (Final Score / 9)^2
```

Example:

```text
1000 NM flight, 2 h 20 min in the air, 9.5 final score

(270 + 345 x 2.33^0.75) x (9.5 / 9)^2 = 1027 XP
```

- **Real hours count, not distance.** Flying faster, or using time acceleration, does not earn extra XP. The distance cap only stops holding patterns or loitering from adding hours.
- **Long flights pay more, with diminishing returns.** A 12 hour flight earns about four times the XP of a 1 hour flight, not twelve times.
- **The score multiplies the XP.** A 9 is the reference score:

| Final score | 10 | 9.5 | 9 | 8 | 7 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| XP multiplier | x1.23 | x1.11 | x1.00 | x0.79 | x0.60 | x0.31 |

XP is saved with each flight when it is completed. Flights completed before this formula was introduced keep the XP they earned.

## XP modifiers

XP can be changed after the base XP is calculated.

| Modifier | What it does |
| :--- | :--- |
| Online flight with no XP penalties | Uses the full base XP. |
| Offline flight | Applies an offline multiplier based on trust, plausibility, debrief quality, and punctuality. |
| SimRate or time compression | Reduces XP when the flight is completed much faster than the planned airborne time. |
| VATSIM or IVAO network bonus | Adds a +10% XP bonus when FlyHub can verify that at least 80% of the flight was flown online on the matching network account. |
| Crash | Awards 0 XP for the flight. |
| Cheating detection | Can force the score and XP to 0. |

## Landing score

For online flights, FlyHub primarily evaluates landing impact through **touchdown G-force**.

Vertical speed is still shown in the flight report, but G-force is the better measure of what the aircraft actually experienced at touchdown. A touchdown can look low in feet per minute but still hit hard because of aircraft attitude, bounce, sink rate changes, runway slope, or gear compression.

Every flight starts at **10.00**. The touchdown G-force sets the landing score, and every other penalty is then subtracted from it. In the flight report, any points lost on the touchdown show up as their own **Touchdown** card under Score Adjustments, next to cards like Altimeter Setting or Landing Accuracy. Cards are sorted by how many points they cost. Each one says what happened, shows the key numbers, gives a tip for next time, and keeps the raw data under **Technical data**.

| Touchdown band | Touchdown G-force | Deduction |
| :--- | :--- | :--- |
| Butter (too soft) | Below 1.05 G | 0 to 0.50, growing as the touchdown gets softer. Reaches 0.50 at 0.85 G or less. See [Why butter landings are penalized](#why-butter-landings-are-penalized). |
| Great | 1.05 G to 1.40 G | None. This is the target range. |
| Good | 1.40 G to 1.70 G | 0 to 1.00, growing with G-force. |
| Firm | 1.70 G to 2.00 G | 1.00 to 1.30. |
| Hard | 2.00 G to 2.20 G | 1.30 to 1.60. |
| Very hard | 2.20 G to 2.50 G | 1.60 to 2.00. |
| Severe | 2.50 G to 3.00 G | 3.00. |
| Structural | Above 3.00 G | Landing score drops to 0. |

The landing score is rounded to one decimal. For example, a 1.00 G "greased" touchdown is in the Butter band and loses 0.10, so the flight starts from 9.90 before any other penalty.

When difficult conditions are detected at touchdown, the Great band extends to 1.50 G and the Good band to 1.80 G. See [Difficult conditions compensation](#difficult-conditions-compensation).

### Go-arounds

If you go around after touching the runway, FlyHub scores only your final landing. The touchdown you climbed away from does not count.

The exception is a crash. If the earlier touchdown already met crash conditions, it stays the scored landing even if you climb away and land again. See [Crash detection](#crash-detection).

FlyHub also checks whether the touchdown was usable and safe. A soft touchdown is not automatically perfect if it causes a long float, poor runway placement, runway overrun risk, or weak directional control.

## Why butter landings are penalized

In the sim community, a "butter" landing (a touchdown so soft you barely feel it) is often treated as the goal. Real airline pilots don't fly that way. They aim for a **firm, positive touchdown** at the right spot on the runway, and airline training treats a long, floating flare as a mistake. FlyHub scores landings the way an airline would, so a touchdown below **1.05 G** never earns a full 10.

### What goes wrong with a butter landing

<AccordionGroup>
  <Accordion title="You use up runway while floating">
    A very soft touchdown usually means holding the flare and letting the aircraft float just above the runway. At typical airliner approach speeds you cover roughly 70 m (230 ft) every second. A few seconds of float can put the touchdown hundreds of meters past the touchdown zone. Published landing distances assume a normal flare and touchdown, so every meter you float comes out of your safety margin. Runway excursions and overruns are among the most common types of airliner accidents, and long, floated landings are a well-known cause.
  </Accordion>
  <Accordion title='The aircraft is slow to "know" it has landed'>
    Ground spoilers, autobrakes and reverse thrust depend on the aircraft detecting that it is on the ground (weight-on-wheels sensors and wheel spin-up). A barely-there touchdown can delay that detection. Until the spoilers deploy, the wings are still producing lift, so the wheels carry less weight, braking is weaker, and the aircraft is more likely to skip or bounce.
  </Accordion>
  <Accordion title="Less grip on wet or contaminated runways">
    On a wet runway, a positive touchdown pushes the tires through the water film so they can grip the pavement. A gentle touchdown lets the tires ride on the water, which increases the risk of hydroplaning. Aircraft manufacturers' training manuals specifically recommend a firm touchdown on wet and contaminated runways.
  </Accordion>
  <Accordion title="Worse control in crosswinds and gusts">
    Floating in a crosswind gives the wind more time to push the aircraft sideways or drift it off the centerline. Getting the wheels firmly on the ground lets the tires and nosewheel steering take over directional control.
  </Accordion>
  <Accordion title="Higher risk of tailstrikes and bounces">
    Stretching the flare means pulling the nose higher while the airspeed bleeds away. That raises the risk of a tailstrike, and a late, soft touchdown with the wings still flying often turns into a bounce.
  </Accordion>
  <Accordion title="A firm landing is not a hard landing">
    Airliners are built to take normal positive touchdowns on every flight. A firm landing is well inside the aircraft's design limits and does not damage it. Structural inspections only come into play at much higher impacts, which FlyHub scores in the Severe and Structural bands.
  </Accordion>
</AccordionGroup>

Passengers do enjoy a smooth landing, and FlyHub doesn't punish soft-but-positive touchdowns: everything from 1.05 G to 1.40 G scores a full 10. What it doesn't reward is chasing the softest possible number at the cost of runway, braking and control.

### How FlyHub scores it

- Below **1.05 G** the touchdown is in the **Butter** band. The deduction starts at 0 and grows as the touchdown gets softer, up to **0.50** at **0.85 G** or less.
- Because the landing score is rounded to one decimal, a touchdown just under 1.05 G can still round back to 10.00. Around 1.00 G costs 0.10.
- The deduction shows up in the flight report as **Touchdown (Butter)**, with a link back to this section.
- Floating usually costs more than the touchdown row alone. If you touched down past the touchdown zone, the [runway scoring](#runway-scoring) long-landing penalty applies on top.
- Difficult conditions widen the upper bands, but the 1.05 G lower limit stays the same.

### How to land in the target range

<Tip>
- Fly a stable approach and aim for the touchdown zone markers, not for the softest touchdown.
- Flare to stop the descent, not to stop the aircraft from touching down. Once the attitude is set, let the aircraft settle onto the runway.
- Don't hold the aircraft off the runway to bleed the last few feet per minute.
- On wet runways, short runways, or in gusty crosswinds, plan for a deliberately firm touchdown.
</Tip>

## Runway scoring

FlyHub reviews runway behavior during takeoff and landing when telemetry has enough data.

### Landing runway checks

FlyHub can score:

- Whether you landed on or near the correct runway surface.
- Whether the aircraft was aligned with the runway centerline.
- Whether the touchdown was inside a reasonable touchdown zone.
- Whether the landing was short, long, or beyond the safe touchdown area.
- Whether the aircraft left the runway edges during landing rollout.
- Whether the aircraft overran the runway.
- Whether difficult conditions, such as crosswind, affected the landing.

Landing on the centerline and touching down in a reasonable zone helps protect the score. Touching down far down the runway, landing off-center, leaving the pavement, or overrunning the runway can create penalties even if the touchdown G-force was low.

Microsoft Flight Simulator often reports a runway as ending exactly at its thresholds, without the paved overrun beyond them. When real-world runway data shows more than 150 m of pavement past the thresholds, FlyHub uses that pavement for the overrun check instead. A normal rollout onto that pavement is not counted as an overrun.

### Takeoff runway checks

FlyHub can also review the takeoff roll.

It can detect:

- Takeoff alignment with the runway.
- Whether the aircraft was too far from the centerline.
- Whether the aircraft lifted off outside the runway surface.
- Whether the aircraft left the runway during takeoff.
- Takeoff overrun behavior.
- Difficult conditions during the takeoff roll.

These checks are meant to catch unsafe runway use, not punish normal small corrections.

## Aircraft-specific takeoff and landing limits

When FlyHub can match the simulator aircraft title to a published aircraft profile, it applies the limits for that aircraft. This makes the checks more realistic than using one generic limit for every airplane.

The aircraft match uses the aircraft information reported by the simulator.

<Note>
If FlyHub cannot confidently match the aircraft, these additional aircraft-specific checks are skipped. Your flight is not penalized for a limit FlyHub cannot verify.
</Note>

### Flap configuration

FlyHub checks the flap setting used for takeoff and landing when a profile includes the applicable flap range.

The flight report uses these penalty names:

| Report penalty | What it means |
| :--- | :--- |
| Takeoff Flap Configuration | The flap setting at takeoff was outside the aircraft's published takeoff range. |
| Landing Flap Configuration | The flap setting at landing was outside the aircraft's published landing range. |

FlyHub converts the simulator's flap control into a normalized position before comparing it with the aircraft profile. This allows different flap axes and detent systems to be compared consistently. A missing or unmatched aircraft profile does not create an incorrect-flaps penalty.

### Landing configuration below 1,000 feet

For aircraft profiles that use the landing-configuration check, the landing gear must be extended and the required landing flap configuration must be complete and stable by **1,000 feet AGL** on final approach.

If the configuration is incomplete below that gate, the report can show **Late Landing Configuration**. The check is associated with the landing attempt that was actually completed. A go-around gives you another landing attempt rather than permanently carrying an earlier attempt into the final landing.

### Pitch and bank attitude

FlyHub considers runway slope when evaluating the aircraft's pitch attitude. When reliable runway elevation is available, the pitch is interpreted relative to the runway instead of treating an uphill or downhill runway as level. If reliable runway geometry is unavailable, FlyHub avoids inventing a slope and uses the available aircraft attitude data.

Aircraft-specific attitude penalties use the following report names:

| Report penalty | What it means |
| :--- | :--- |
| Takeoff Tailstrike | Takeoff pitch exceeded the aircraft profile's tailstrike-clearance limit. |
| Landing Tailstrike | Touchdown pitch exceeded the aircraft profile's tailstrike-clearance limit. |
| Takeoff Wing/Pod Strike | Takeoff bank exceeded the aircraft profile's ground-clearance limit. Depending on the aircraft, this represents a wingtip, engine pod, or similar low-mounted part. |
| Landing Wing/Pod Strike | Touchdown bank exceeded the aircraft profile's ground-clearance limit. |

These checks are evaluated at the takeoff or landing transition, not continuously as a new penalty every second. Each failed check is shown once in the report and has one corresponding map marker.

### Tailwind and crosswind limits

FlyHub calculates the wind component along the runway and across the runway at takeoff and landing. It compares those components with the matched aircraft profile.

| Report penalty | What it means |
| :--- | :--- |
| Takeoff Tailwind Limit | The tailwind component at takeoff exceeded the aircraft's published limit. |
| Landing Tailwind Limit | The tailwind component at landing exceeded the aircraft's published limit. |
| Takeoff Crosswind Limit | The crosswind component at takeoff exceeded the aircraft's published limit. |
| Landing Crosswind Limit | The crosswind component at landing exceeded the aircraft's published limit. |

Headwind is not treated as tailwind. Crosswind is measured as the component across the runway, so the direction from which the wind is coming and the runway direction both matter. The flight report shows the wind and component values used for the decision.

## Operational compliance scoring

Online tracked flights can also be checked against operational limits and procedures.

Some operational checks use only simulator telemetry. Other checks need a SimBrief OFP because FlyHub must know the planned limits, fuel, or scheduled time for that flight.

Operational compliance can affect the final flight score. The flight report shows the penalty name, the amount deducted, and the telemetry values FlyHub used for the decision.

### When OFP data is required

FlyHub can only apply OFP-based penalties when the needed SimBrief data is present and FlyHub can read the units safely.

The OFP can be in kilograms or pounds. FlyHub converts the OFP values to match the simulator telemetry before comparing them.

<Note>
If FlyHub is missing a required OFP field, the OFP units are unclear, or the telemetry sample is not available, FlyHub skips that specific penalty instead of guessing.
</Note>

OFP-based checks include:

- Maximum zero-fuel weight.
- Maximum takeoff weight.
- Maximum landing weight.
- Takeoff fuel mismatch.
- Insufficient fuel reserves.
- Career departure punctuality.

Telemetry-only checks include:

- Taxi speed.

### Maximum zero-fuel weight

Maximum zero-fuel weight checks whether the aircraft's zero-fuel weight exceeded the maximum allowed by the SimBrief OFP.

FlyHub checks this during the flight when online telemetry is available.

The check uses:

- The OFP maximum ZFW limit.
- The aircraft zero-fuel weight reported by telemetry.
- If direct zero-fuel weight is not available, FlyHub may derive it from total weight minus fuel weight when those values are available.

The flight report can show:

- The telemetry maximum ZFW observed.
- The OFP ZFW limit.
- How far over the limit the aircraft was.
- When the maximum sample was seen.
- When the exceedance was first detected.

Small rounding differences are ignored. FlyHub uses a tolerance before applying the penalty.

### Maximum takeoff weight

Maximum takeoff weight checks whether the aircraft was too heavy for takeoff according to the SimBrief OFP.

FlyHub checks this before takeoff and during the takeoff phase. It does not keep re-scoring takeoff weight later in cruise.

When SimBrief provides a structural maximum takeoff weight, FlyHub uses the structural value. If a structural value is not available, FlyHub uses the regular OFP maximum takeoff weight.

The flight report can show:

- The maximum takeoff weight FlyHub observed.
- The OFP maximum takeoff weight used for comparison.
- The amount above the limit.
- The UTC time of the maximum sampled value.
- The UTC time when the exceedance first triggered.

### Maximum landing weight

Maximum landing weight checks whether the aircraft was too heavy at landing.

FlyHub only samples landing weight after there is touchdown or taxi-in evidence. It does not apply a maximum landing weight penalty just because the aircraft is heavy while still airborne on final approach.

Landing weight can be sampled when:

- The flight has already taken off.
- The aircraft has landed, is on the ground, or is in taxi-in.
- Total aircraft weight telemetry is available.

When SimBrief provides a structural landing-weight or maximum landing-weight value, FlyHub uses that first. If no structural value is available, FlyHub uses the regular OFP maximum landing weight.

The flight report can show:

- The maximum landing weight FlyHub observed after landing evidence.
- The OFP maximum landing weight used for comparison.
- The amount above the limit.
- The UTC time of the maximum sampled value.
- The UTC time when the exceedance first triggered.

### Takeoff fuel mismatch

Takeoff fuel mismatch checks whether the aircraft took off with less fuel than planned by the OFP.

FlyHub captures takeoff fuel at the first takeoff, climb, or airborne evidence.

The check uses the aircraft fuel weight reported by telemetry and compares it against the best OFP takeoff-fuel value available.

FlyHub looks for the OFP value in this order:

1. Minimum takeoff fuel.
2. Planned takeoff fuel.
3. Planned ramp fuel minus taxi fuel.

<Note>
The penalty is for under-fueling. FlyHub does not penalize a pilot for taking more fuel than the minimum/planned takeoff fuel.
</Note>

The flight report can show:

- Actual fuel at takeoff.
- Required takeoff fuel from the OFP.
- The OFP source used for the requirement.
- The fuel shortfall.
- The UTC time when takeoff fuel was captured.

Small rounding and unit differences are ignored before a penalty is applied.

### Insufficient fuel reserves

Insufficient fuel reserves checks whether the flight landed with enough reserve fuel remaining.

FlyHub captures landing fuel only after the aircraft has landed, is on the ground, or is in taxi-in. It uses the simulator fuel weight telemetry.

The check compares landing fuel against the stricter available reserve requirement:

- At least 90% of the OFP final reserve fuel.
- At least 25 minutes of fuel, when the OFP reserve time is available.

If the OFP final reserve is available but reserve time is not available, FlyHub can still check the 90% final-reserve requirement. If the needed reserve data is missing, this penalty is skipped.

Example:

```text
OFP final reserve: 1003 kg
90% reserve requirement: 903 kg
Landing fuel: 700 kg

Result: insufficient fuel reserves
```

<Warning>
Insufficient fuel reserves is treated as a major fuel-management issue. When it applies, it deducts 2.00 points from the flight score.
</Warning>

The flight report can show:

- Landing fuel.
- Required landing fuel.
- OFP final reserve fuel.
- Estimated reserve minutes remaining.
- The reserve requirement that was not met.

### Taxi speed

FlyHub checks taxi speed during taxi out and taxi in.

The check uses ground speed while the aircraft is on the ground.

Taxi-out scoring is also protected around the takeoff roll. If the aircraft is clearly accelerating for takeoff, FlyHub stops treating that speed as taxi speed while the phase detector transitions from taxi out to takeoff. If a takeoff is rejected and the aircraft returns to taxi out, normal taxi speed monitoring resumes.

Taxi-in scoring does not start immediately at touchdown or during high-speed runway rollout. After landing, FlyHub waits until the aircraft has slowed to taxi speed once before it can score taxi-in speed. This prevents normal rollout and runway-vacating speed from being treated as taxiing.

The violation starts when:

- The aircraft is in taxi out before the takeoff roll, or is in taxi in after the post-landing slowdown has occurred.
- The aircraft is on the ground.
- Ground speed is above 32 knots.

The violation clears when:

- The aircraft leaves taxi out or taxi in.
- The aircraft is no longer on the ground.
- Ground speed drops to 28 knots or below.

The scored taxi limit is 30 knots. The 32-knot start threshold and 28-knot stop threshold are used as hysteresis to avoid false triggers from brief speed fluctuations.

FlyHub requires at least 5 seconds above the trigger threshold before the taxi-speed penalty can register.

The flight report can show:

- Maximum ground speed observed during the taxi violation.
- Taxi-out violation time.
- Taxi-in violation time.
- Chargeable violation time after the grace period.
- The UTC time when the violation first started.

### Career departure punctuality

Career Mode flights can be scored for departure punctuality.

FlyHub compares the planned SimBrief OUT time against the actual departure detected by FlyHub.

This check always uses real UTC time. It does not use the simulator clock, because pilots may intentionally fly with a different simulator time of day.

The planned time comes from the SimBrief OFP scheduled OUT time when available. If that is unavailable, FlyHub can use the OFP estimated OUT time.

Actual departure is captured when FlyHub detects the flight leaving the gate or beginning departure movement, such as pushback, taxi out, takeoff, climb, or ground movement with engines running.

Departures have a 15-minute grace window on either side of the OFP OUT time.

If you leave more than 15 minutes before or after the OFP OUT time, FlyHub scores only the full minutes beyond that allowance at 0.05 points per minute.

The departure punctuality penalty is capped at 2.50 points.

Example:

<CodeGroup>
```text On time
Planned OUT: 1930Z
Actual departure: 1944Z
Deviation: 14 minutes
Scored minutes: 0 minutes
Penalty: 0.00 points
```

```text Late
Planned OUT: 1930Z
Actual departure: 1946Z
Late departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```

```text Early
Planned OUT: 1930Z
Actual departure: 1914Z
Early departure: 16 minutes
Scored minutes: 1 minute
Penalty: 0.05 points
```
</CodeGroup>

The flight report can show:

- Planned OUT time in UTC.
- Actual departure time in UTC.
- Whether the departure was early or late.
- Total minutes off schedule.
- Scored minutes after the 15-minute grace window.
- Penalty per minute.
- Maximum departure punctuality penalty.

<Info>
This penalty is Career Mode only. It does not apply to regular Free Flight tracking.
</Info>

### Operational event markers

Operational penalties can create event markers on the logbook map.

Markers are designed to show the first point where a penalty registered. They are not created repeatedly every telemetry sample.

FlyHub can create these operational marker types:

| Marker | When it appears |
| :--- | :--- |
| Weight exceedance | First confirmed ZFW, takeoff-weight, or landing-weight exceedance. |
| Takeoff fuel | First confirmed takeoff fuel shortfall. |
| Taxi speed | First confirmed taxi-speed violation after the grace period. |
| Fuel reserve | Landing or taxi-in point where insufficient reserves are confirmed. |
| Departure time | Career departure point where planned OUT and actual departure differ enough to create a penalty. |
| Aircraft limit | First confirmed flap, configuration, tailstrike, wing/pod-strike, tailwind, or crosswind limit violation. |

For weight penalties, the marker shows when the exceedance first registered. The final flight report can show the maximum telemetry value that was actually scored. These can be different if the aircraft became even heavier after the first trigger.

Each operational marker type is emitted only once per applicable rule for a flight. For example, a flight can have one maximum ZFW marker, one maximum takeoff-weight marker, and one maximum landing-weight marker, but it will not create a new marker every second while overweight.

## Lights scoring

FlyHub checks common aircraft light procedures during online tracking.

| Light | Expected behavior |
| :--- | :--- |
| Beacon | Should be on while engines are running and during pushback. |
| Strobe | Should be on while airborne and during runway operations. |
| Navigation lights | Should be on during aircraft operations. |

If a required light is off for a monitored period, FlyHub records the violation duration and applies a penalty. Longer violations are usually worse than brief mistakes.

## Gear scoring

Gear procedure is scored during online flights when gear data is available.

FlyHub can penalize:

- Retracting the landing gear too late after liftoff.
- Flying with the gear extended above safe limits when gear overspeed is detected.
- Landing with the gear up.

Gear penalties are shown in the flight report when FlyHub detects the issue.

## Altimeter scoring

FlyHub checks the altimeter during online tracking to confirm that the aircraft is using a reasonable pressure setting.

The check is normally made around:

- Takeoff.
- Final touchdown.

FlyHub compares the aircraft altimeter setting against the best available ambient pressure source. That can include simulator weather and VATSIM METAR data when available.

The normal tolerance is about **2 hPa**, or about **0.059 inHg**.

If the altimeter is outside tolerance during the monitored window, FlyHub can apply an altimeter penalty. The flight report can show the set pressure, the expected pressure, the source used, and the deviation.

## Stable approach scoring

FlyHub monitors the final approach, especially below about 1000 feet AGL.

Unstable approach penalties can be triggered by sustained problems such as:

- Excessive vertical speed.
- Excessive bank.
- Excessive pitch.
- Speed deviation.
- Repeated or severe instability close to landing.

A single small correction should not be treated the same as a sustained unstable approach. FlyHub looks for meaningful instability over the monitored part of the approach.

## Light aircraft

Light aircraft are flown differently from airliners, so they have their own rules. They apply in Free Flight, Career Mode and Virtual Airlines to light types such as the C172, PA28, SR22, DA40, DA42, DA62, Bonanza, Baron, TBM, King Air 350 and PC-6.

| Rule | Light aircraft | Airliners |
| --- | --- | --- |
| Stable approach | Monitored from 500 feet above the runway. | Monitored from 1,000 feet. |
| Best touchdown | Anywhere from the runway numbers to the first third of the runway, up to about 450 m in. | Around the touchdown zone markers. |
| Long landing | Only past half the runway, or with less than 450 m of runway left, whichever comes first. | Past the touchdown zone. |

On a short strip, a light aircraft is never judged more strictly than an airliner would be.

## Bounce scoring

FlyHub can detect landing bounces when telemetry shows the aircraft touching down, becoming airborne again, and touching down again.

Bounce penalties depend on how many bounces were detected and how severe the landing sequence was. A bounce can reduce the final score even if the first touchdown looked acceptable.

## Crash detection

<Warning>
Crash detection forces the flight score and XP to 0.
</Warning>

FlyHub can treat a flight as a crash when the landing or flight data shows severe unsafe behavior, such as:

- Extremely hard impact.
- Extreme descent rate at touchdown.
- Bank over 20° at ground contact.
- Pitch over +20° or below -3° at ground contact. A pitch below -3° is reported as a **Nose-wheel-first landing**.
- Positive vertical rate at ground contact.
- Severe aircraft attitude at touchdown.
- Crash signals from the simulator.
- Other telemetry that indicates the aircraft did not complete a safe flight.

If a crash is detected, the flight report will show the crash result instead of treating the flight as a normal low-score landing.

## Cheating and invalid telemetry

FlyHub can detect telemetry that is not physically plausible.

Examples include:

- Slew behavior.
- Teleporting.
- Large position jumps that cannot be flown normally.
- Telemetry manipulation that makes the route impossible.

Cheating detection can force the score to 0 and remove XP for the flight.

## Difficult conditions compensation

Some flights are harder than others. FlyHub records the conditions present at touchdown and applies limited landing leniency when any of these conditions are detected:

- A crosswind component of 10 knots or more.
- A headwind component of 15 knots or more.
- A wet, puddled, snowy, or icy runway reported by the simulator, when that simulator provides runway-surface telemetry.
- An active windshear window.

In normal conditions, the full-rating centerline allowance remains 4 meters. Under difficult conditions it increases to 8 meters. The landing-score bands also become slightly more forgiving: a landing remains in the great range up to 1.50g instead of 1.40g, and in the good range up to 1.80g instead of 1.70g. The measured touchdown G-force is not changed; only the scoring band is adjusted.

Centerline penalty is calculated only beyond the applicable allowance and is capped. An active windshear window suppresses the centerline precision penalty completely. Missing simulator data does not invent a difficult-condition trigger.

In the flight report, a conditions banner names what made the landing harder in plain words, such as crosswind, windshear, or a slippery runway. When leniency applied, it says **Easier scoring** and shows the wider centerline allowance, the firmer touchdown allowed, and any points saved. If your landing was clean anyway, it says no help was needed. The raw wind, runway-surface, and trigger data is under **Technical data**.

<Note>
This does not erase unsafe flying. Runway excursions, overruns, aircraft strikes, crashes, and aircraft wind-limit violations are still assessed normally.
</Note>

## Online tracking score review

After an online flight, open the flight entry from your logbook to review the score.

You can review:

- Final score.
- Original landing score.
- XP earned.
- Touchdown G-force.
- Touchdown vertical speed.
- Penalties and bonuses.
- Takeoff and landing runway analysis.
- Event markers.
- Telemetry graphs.
- Recorded flight path.

See [Your Profile and Logbook](/profile-logbook) for how to open a flight entry.

## Offline scoring

Manual and Offline Mode is for console pilots, simulator setups without telemetry, or users who choose not to track live simulator data.

Offline flights are not scored like online telemetry flights because FlyHub cannot directly verify the full flight path, aircraft state, lights, gear, altimeter, G-force, or runway alignment.

Instead, offline scoring uses:

- Required check-ins during the flight.
- Required route checkpoints when the flight type includes them.
- Final debrief inputs.
- Landing quality selected by the user.
- Reported issues such as unstable approach or other problems.
- Flight time and route plausibility.
- Punctuality.
- Trust score.

### Offline check-ins matter

Offline flights are not just entered at the end.

You are expected to progress through the flight in FlyHub and complete the required check-ins as you fly. Depending on the flight, this can include:

- Preflight.
- Pushback or departure preparation.
- Takeoff.
- Enroute checkpoints.
- Landing.
- Parked or completed.

Missing check-ins, unrealistic timing, or skipping the expected flow can reduce trust and XP.

### Offline debrief

At the end of an offline flight, FlyHub asks for the debrief information it needs to score the flight.

This can include:

- Actual flight time.
- Landing quality.
- Operational issues.
- Any supporting information requested by the flight flow.

<Warning>
The debrief should match what actually happened. Entering a perfect debrief for every flight will not automatically protect the score if timing, checkpoints, or route plausibility do not make sense.
</Warning>

### Offline XP multiplier

Offline flights use a reduced XP multiplier for fairness.

The multiplier is affected by:

- Your offline trust score.
- Whether the check-ins were completed properly.
- Whether the flight time is plausible.
- Whether the route progress makes sense.
- Punctuality.
- Debrief quality.

Higher-trust offline flights can earn more XP than low-trust offline flights, but offline XP is still capped below a fully verified online flight.

See [Manual and Offline Mode](/manual-mode) for the step-by-step offline tracking guide.

## SimRate and time compression

FlyHub can reduce XP when a flight is completed much faster than expected.

For online flights with enough plan data, FlyHub compares:

- Planned airborne time.
- Actual airborne time.

If the actual airborne time is too short, FlyHub treats the flight as time-compressed and reduces XP. The larger the time compression, the larger the reduction.

This check is meant to keep XP fair between pilots who fly the route normally and pilots who speed through it.

## Network bonus

FlyHub can award a +10% XP bonus for verified VATSIM or IVAO flights.

To receive the bonus:

- Add your VATSIM CID or IVAO VID in Settings.
- Fly online on that network.
- Make sure FlyHub can match your network account to the flight.
- Stay connected for at least 80% of the flight.

If the network ID is missing, wrong, or not online for enough of the flight, the bonus may not apply.

## Ranks

XP increases your Free Flight pilot rank.

| Rank | XP needed |
| :--- | :--- |
| Cadet | 0 |
| Junior First Officer | 2,500 |
| First Officer | 7,500 |
| Senior First Officer | 17,500 |
| Junior Captain | 35,000 |
| Captain | 65,000 |
| Senior Captain | 115,000 |
| Training Captain | 190,000 |
| Chief Pilot | 300,000 |
| Fleet Captain | 475,000 |
| Legend | 750,000+ |

Ranks are shown on your profile and may also affect badges, profile display, and community status.

## Common scoring mistakes

These are the most common reasons a flight scores lower than expected:

- Landing softly but too far down the runway.
- Floating to chase a smooth touchdown.
- Touching down off-center.
- Leaving the runway during rollout.
- Forgetting beacon, strobe, or navigation lights.
- Leaving the gear down too long after takeoff.
- Departing with aircraft weight above the OFP limits.
- Taking off with less fuel than the OFP required.
- Landing below the OFP reserve fuel requirement.
- Taxiing too fast during taxi out or taxi in.
- Departing early or late in Career Mode.
- Flying an unstable approach below 1000 feet AGL.
- Bouncing the landing.
- Setting the wrong altimeter.
- Using SimRate or completing the route unrealistically fast.
- Missing offline check-ins.
- Entering offline debrief data that does not match the route or timing.

<Tip>
The best way to improve your score is to fly the full procedure cleanly: plan the flight, use the correct tracking mode, fly stable, manage the aircraft systems, land in the touchdown zone, stay on the runway, and review the flight report afterward.
</Tip>

## Related

<CardGroup cols={2}>
  <Card title="Your Profile and Logbook" icon="book-open" href="/profile-logbook">
    Open a flight entry and review its report.
  </Card>
  <Card title="Manual and Offline Mode" icon="clipboard-check" href="/manual-mode">
    Step-by-step offline tracking and check-ins.
  </Card>
  <Card title="Leaderboard" icon="trophy" href="/leaderboard">
    See how your XP and scores rank.
  </Card>
  <Card title="SimBrief OFP" icon="file-text" href="/simbrief-ofp-generation">
    Generate the OFP used for weight and fuel checks.
  </Card>
</CardGroup>
