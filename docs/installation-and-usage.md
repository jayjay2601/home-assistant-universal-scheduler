# Installation and first use

> The blueprint is an early development version. Validate it in a test automation before relying on it for important devices.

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

A negative sun offset means before the event; a positive offset means after it. Fixed-time fields are used only when the corresponding trigger is set to **Fixed time**.

## Important behavior

- The automation recalculates the schedule every minute and after Home Assistant starts.
- An entity requested by at least one active schedule is turned on.
- An entity is turned off only when it is assigned to an enabled slot but no enabled slot currently requests it. This prevents overlapping enabled schedules from switching an entity off too early.
- The master enable toggle turns off entities currently managed by enabled slots.
- Disabling an individual slot removes it from the managed set. It therefore stops controlling its entities but does not forcibly turn them off. Turn the entities off manually if needed.
- The blueprint controls power state only; it does not restore previous states or arbitrate with manual actions and unrelated automations.
- Sun-based schedules require Home Assistant's Sun integration (`sun.sun`).

## Current limitations / testing

This is the first implementation. Test the imported blueprint with a harmless test switch before assigning important devices. In particular, verify sunrise/sunset offsets, overnight windows, daylight-saving changes, and your desired manual-control behavior. Report any Home Assistant validation or runtime errors so they can be fixed.
