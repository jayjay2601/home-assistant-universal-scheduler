# Home Assistant Universal Scheduler

A flexible Home Assistant automation blueprint for time-based control of lights, switches, plugs, and other entities.

> **Status:** Early development. The blueprint supports ten schedules and dashboard-controlled `input_boolean` helpers. Test it with a harmless switch before using it for important devices.

## Planned features

- Multiple independent schedule slots, each with its own target entities.
- Fixed clock times and sunrise/sunset triggers with positive or negative offsets.
- Individual weekday selection per schedule.
- Optional per-schedule seasonal restrictions: automatic Totensonntag-to-January-6 season or manual date range.
- Per-schedule and global dashboard enable/disable controls using `input_boolean` helpers.
- Overnight schedule windows.
- Overlap-safe control: an entity remains on while at least one enabled schedule requests it to be on.
- Clear documentation and practical examples.

## Project structure

- `blueprints/automation/` — Home Assistant automation blueprint(s).
- `docs/` — design notes, setup instructions, and examples.
- `tests/` — validation helpers and test cases as the project grows.

## Development

The design is documented in [docs/blueprint-design.md](docs/blueprint-design.md), with setup instructions in [docs/installation-and-usage.md](docs/installation-and-usage.md). The first blueprint is an early development version and should be tested with a harmless switch before being used for important devices.

## License

MIT. See [LICENSE](LICENSE).
