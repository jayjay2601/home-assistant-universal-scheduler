# Home Assistant Universal Scheduler

A flexible Home Assistant automation blueprint for time-based control of lights, switches, plugs, and other entities. German and English interface versions are provided.

> **Status:** Early development. The blueprint supports ten schedules and dashboard-controlled `input_boolean` helpers. Test it with a harmless switch before using it for important devices.

## Features

- Multiple independent schedule slots, each with its own target entities.
- Fixed clock times and sunrise/sunset triggers with positive or negative offsets.
- Individual weekday selection per schedule.
- Optional per-schedule seasonal restrictions: automatic Totensonntag-to-January-6 season or manual date range.
- Per-schedule and global dashboard enable/disable controls using `input_boolean` helpers.
- Overnight schedule windows.
- Overlap-safe control: an entity remains on while at least one enabled schedule requests it to be on.
- Clear documentation and practical examples.

## Language versions

Choose the interface language when importing the blueprint:

- **German:** [Universeller Zeitplaner](blueprints/automation/home-assistant-universal-scheduler/universal_scheduler.yaml)
- **English:** [Universal Scheduler](blueprints/automation/home-assistant-universal-scheduler/universal_scheduler_en.yaml)

Both versions provide the same scheduling features. The dashboard cards are available in [German](examples/universal-scheduler-dashboard-card.yaml) and [English](examples/universal-scheduler-dashboard-card-en.yaml). Technical entity IDs remain unchanged between languages.

## Project structure

- `blueprints/automation/` — Home Assistant automation blueprint(s).
- `docs/` — design notes, setup instructions, and examples.
- `tests/` — validation helpers and test cases as the project grows.

## Development

The design is documented in [docs/blueprint-design.md](docs/blueprint-design.md), with setup instructions in [docs/installation-and-usage.md](docs/installation-and-usage.md). The first blueprint is an early development version and should be tested with a harmless switch before being used for important devices.

## License

MIT. See [LICENSE](LICENSE).
