# TofuPilot Framework Measurements

![Cover](cover.png)

Two-phase TofuPilot Framework procedure that records measurements and validates them against limits.

## What's Inside

- `procedure.yaml`: defines two phases with measurement validators
- `phases/measure_voltage.py`: records output voltage (4.8–5.2 V)
- `phases/measure_temperature.py`: records ambient temperature (20–30 °C)
- `pyproject.toml`: uv-managed Python project

## Use This Template

Clone it from the **New Procedure** flow in TofuPilot. TofuPilot creates the repository in your account, links a procedure, builds the first deployment, and pushes it to a station.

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

## Key Concepts

- **Measurements**: named values with units (V, °C, A, …)
- **Validators**: declare expected ranges with operators (`>=`, `<=`)
- **Outcome**: a phase passes when every validator passes

## Next Steps

See the [TofuPilot guides](https://www.tofupilot.com/guides) for more templates.
