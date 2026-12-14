# Usability Panel report on rescheduling a booking

This fictional example shows what a spec review looks like. The feedback comes from eight simulated personas. No live site or real customers were involved.

**Verdict** Iterate. Four of the eight personas hit the same major issue. The threshold for an Iterate verdict in this panel was three personas.

## What changed

A customer can open an existing booking and select **Change time**. The next screen lists available slots and ends with a **Confirm change** button. The spec says the original booking stays in place until confirmation. That detail appears in the success message, after confirmation.

## Who was on the panel

Eight of 30 fictional personas were selected and all eight responded. Four handle bookings for a small team. Four manage their own appointments. Staff who only view appointments and people without an active booking were outside the flow. The panel reviewed the written spec without screenshots.

## Top themes

| Theme | Personas | Worst severity |
| --- | --- | --- |
| T1. Opening the time picker feels like giving up the current slot | 4 of 8 (P02, P03, P05, P07) | Major |
| T2. The picker shows a time without its time zone | 2 of 8 (P03, P06) | Minor |

> “If I tap Change time, am I giving up Friday before I know what else is open?” — P02, team booker

> “I’d keep the slot I have. The screen never says I can look and back out.” — P05, self-booker

Four personas liked seeing the available slots in one place.

| Segment | Positive | Neutral | Negative | Would use (yes / maybe / no) |
| --- | --- | --- | --- | --- |
| Team bookers | 1 | 1 | 2 | 1 / 2 / 1 |
| Self-bookers | 2 | 1 | 1 | 2 / 1 / 1 |

## Recommendations

1. **T1** Add “Your current booking stays in place until you confirm a new time” above the available slots.
2. **T1** Include both the old and new time on the confirmation screen.
3. **T2** Show the time zone next to the slot list.

The spec did not show loading, empty results, or failed confirmation. The panel could react to the described flow and copy. Layout, keyboard behavior, and actual completion would need a working preview.
