# Home Assistant Universal Scheduler

A flexible Home Assistant automation blueprint for time-based control of lights, switches, plugs, and other entities.

> **Status:** Initial project setup. The blueprint is being designed; do not install this repository yet.

## Planned features

- Multiple independent schedule slots, each with its own target entities.
- Fixed clock times and sunrise/sunset triggers with positive or negative offsets.
- Individual weekday selection per schedule.
- Per-schedule and global enable/disable controls.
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
