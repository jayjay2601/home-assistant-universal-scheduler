# Installation and first use

> The blueprint is an early development version. Validate it in a test automation before relying on it for important devices.

## Sprache auswählen

Es gibt zwei gleichwertige Sprachversionen mit denselben Funktionen:

- **Deutsch:** [Universeller Zeitplaner](../blueprints/automation/home-assistant-universal-scheduler/universal_scheduler.yaml)
- **English:** [Universal Scheduler](../blueprints/automation/home-assistant-universal-scheduler/universal_scheduler_en.yaml)

Wähle beim Import die gewünschte Datei. Die technischen Entity-IDs und Helper-Namen bleiben in beiden Versionen gleich. Die Dashboard-Karten gibt es ebenfalls auf [Deutsch](../examples/universal-scheduler-dashboard-card.yaml) und [Englisch](../examples/universal-scheduler-dashboard-card-en.yaml).

## Import

1. Open the raw YAML file:
   [universal_scheduler.yaml](../blueprints/automation/home-assistant-universal-scheduler/universal_scheduler.yaml)
2. In Home Assistant, open **Settings → Automations & scenes → Blueprints**.
3. Choose **Import Blueprint** and provide the raw GitHub URL of the YAML file.
4. Create an automation from the imported blueprint.

## Configure a schedule

Each of the ten slots has its own:

- Enable toggle.
- Target entity list.
- Weekday selection.
- Start trigger: fixed time, sunrise, or sunset.
- End trigger: fixed time, sunrise, or sunset.
- Start and end sun offsets in minutes.
- Season mode: all year, automatic Christmas season, or manual date range.

A negative sun offset means before the event; a positive offset means after it. Fixed-time fields are used only when the corresponding trigger is set to **Fixed time**.

## Configure a season

Each schedule has its own **Season** setting:

- **All year** (default): no date restriction.
- **Monday after Totensonntag to January 6**: calculates the Christmas season automatically each year. Totensonntag is the Sunday before the first Sunday of Advent; the season starts on the following Monday. January 6 is included.
- **Manual date range**: choose a start and end date with the date selectors. Both dates are included. For a season that crosses New Year, choose an end date in the following year (for example, November 20, 2026 through January 6, 2027).

Season restrictions are independent for each slot. A schedule must pass its season, weekday, and daily time checks before it can request its entities to be on. The dashboard enable switch still works as the separate manual on/off control.

## Create the dashboard switches

The blueprint uses Home Assistant `input_boolean` helpers for live dashboard control. Create these helpers first under **Settings → Devices & services → Helpers → Create helper → Toggle**.

Create eleven toggle helpers and use the following entity IDs (set the suggested entity ID in each helper's settings):

| Purpose | Suggested entity ID |
|---|---|
| Master scheduler | `input_boolean.universal_scheduler_enabled` |
| Schedule 1 | `input_boolean.universal_scheduler_schedule_1` |
| Schedule 2 | `input_boolean.universal_scheduler_schedule_2` |
| Schedule 3 | `input_boolean.universal_scheduler_schedule_3` |
| Schedule 4 | `input_boolean.universal_scheduler_schedule_4` |
| Schedule 5 | `input_boolean.universal_scheduler_schedule_5` |
| Schedule 6 | `input_boolean.universal_scheduler_schedule_6` |
| Schedule 7 | `input_boolean.universal_scheduler_schedule_7` |
| Schedule 8 | `input_boolean.universal_scheduler_schedule_8` |
| Schedule 9 | `input_boolean.universal_scheduler_schedule_9` |
| Schedule 10 | `input_boolean.universal_scheduler_schedule_10` |

For a safe first test, leave the master and all schedule helpers **off**. When creating the automation from the blueprint, select the matching helper in **Master enable helper** and in each **Schedule N – enable helper** field. These helper selectors are separate from the schedule's times and target entities.

### Add the switches to a dashboard

Add a **Manual card** to a dashboard and paste this YAML:

```yaml
type: entities
title: Universal Scheduler
show_header_toggle: false
entities:
  - entity: input_boolean.universal_scheduler_enabled
    name: Scheduler master
  - type: section
    label: Individual schedules
  - entity: input_boolean.universal_scheduler_schedule_1
    name: Schedule 1
  - entity: input_boolean.universal_scheduler_schedule_2
    name: Schedule 2
  - entity: input_boolean.universal_scheduler_schedule_3
    name: Schedule 3
  - entity: input_boolean.universal_scheduler_schedule_4
    name: Schedule 4
  - entity: input_boolean.universal_scheduler_schedule_5
    name: Schedule 5
  - entity: input_boolean.universal_scheduler_schedule_6
    name: Schedule 6
  - entity: input_boolean.universal_scheduler_schedule_7
    name: Schedule 7
  - entity: input_boolean.universal_scheduler_schedule_8
    name: Schedule 8
  - entity: input_boolean.universal_scheduler_schedule_9
    name: Schedule 9
  - entity: input_boolean.universal_scheduler_schedule_10
    name: Schedule 10
```

Changing any of the eleven helper switches triggers an immediate recalculation; the one-minute timer remains as a backup and for schedule-boundary updates.

## Important behavior

- The automation recalculates after any dashboard helper changes, every minute, and after Home Assistant starts.
- An entity requested by at least one active schedule is turned on.
- An entity is turned off only when it is assigned to an enabled slot but no enabled slot currently requests it. This prevents overlapping enabled schedules from switching an entity off too early.
- The master helper turns off entities currently managed by enabled slots. Turning an individual schedule helper off removes that slot from control but does not forcibly turn its entities off.
- Disabling an individual slot removes it from the managed set. It therefore stops controlling its entities but does not forcibly turn them off. Turn the entities off manually if needed.
- The blueprint controls power state only; it does not restore previous states or arbitrate with manual actions and unrelated automations.
- Sun-based schedules require Home Assistant's Sun integration (`sun.sun`).

## Current limitations / testing

This is the first implementation. Test the imported blueprint with a harmless test switch before assigning important devices. In particular, verify sunrise/sunset offsets, overnight windows, daylight-saving changes, and your desired manual-control behavior. Report any Home Assistant validation or runtime errors so they can be fixed.
