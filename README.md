# Framework Measurements

![Cover](cover.png)

Capture and validate with pass/fail criteria.

## What's Inside

- `procedure.yaml`: defines two phases with measurement validators
- `phases/measure_voltage.py`: records output voltage (4.8–5.2 V)
- `phases/measure_temperature.py`: records ambient temperature (20–30 °C)
- `pyproject.toml`: uv-managed Python project

## Get Started

1. Sign up for a free TofuPilot account at [tofupilot.app](https://www.tofupilot.app/auth/signup).
2. Open the **New Procedure** flow in the dashboard and clone this template.
3. Follow the dashboard's instructions to set up a station and run the procedure.

For deeper guides, see the [TofuPilot docs](https://www.tofupilot.com/docs/framework).

## Structure

```
.
├── procedure.yaml
├── phases/
│   ├── measure_voltage.py
│   └── measure_temperature.py
├── pyproject.toml
└── README.md
```
