# Blueprint design

## Goal

Provide one reusable Home Assistant automation blueprint that can coordinate several independent schedules. Each schedule slot owns its target entities and can be configured without changing the blueprint source.

## Schedule slot

Each slot is intended to support:

- Enabled/disabled toggle.
- One or more target entities.
- Start and end trigger modes: fixed time, sunrise, or sunset.
- Sun offsets in minutes (negative values mean earlier; positive values mean later).
- Weekday selection.
- Optional season restriction: all year, manual date range, or automatic Monday after Totensonntag through January 6.
- Windows that cross midnight.

The initial blueprint will use a fixed number of configurable slots because Home Assistant blueprint inputs are declared statically.

## Seasonal eligibility

Each schedule can optionally be limited to a season. The automatic Christmas season starts on the Monday after Totensonntag (the Sunday before the first Sunday of Advent) and includes January 6. The manual mode uses inclusive configured start and end dates; for a range crossing New Year, select an end date in the following calendar year. Season eligibility is evaluated independently from the daily time window and weekday selection.

## Global behavior

- A global enable switch pauses all schedule actions.
- Disabled slots do not request entities to be on.
- The scheduler calculates the union of entities requested by all currently active slots.
- It turns on entities in that union.
- It turns off only entities managed by the blueprint that are not requested by any active slot.

This aggregation is essential: one slot ending must not turn off an entity that another active slot still needs.

## Time and weekday semantics

- A schedule's active interval is evaluated using local Home Assistant time.
- Overnight intervals (for example 22:00–06:00) belong to the weekday on which the interval starts, unless implementation testing demonstrates a better explicit option.
- Sunrise/sunset calculations use Home Assistant's sun integration and configured offsets.
- Daylight-saving transitions and missing/invalid sun events need explicit tests and documented behavior.

## Implementation plan

1. Finalize the input model and interval semantics.
2. Implement the automation blueprint.
3. Validate YAML and Home Assistant blueprint schema.
4. Add examples for weekday/weekend, sun offsets, and overlapping slots.
5. Document installation and troubleshooting.

## Safety and limitations

The blueprint should only turn off entities explicitly assigned to its schedule slots. It should not attempt to infer ownership of unrelated devices or override manual control without clearly documenting that behavior.
