# quick-metric-collector

> Lightweight Python CLI utility (2c93ad) for metric collector with clean stdout formatting.

## Installation

```bash
git clone https://github.com/fjordsmith/quick-metric-collector.git
cd quick-metric-collector
pip install .
```

## Usage

```bash
metric-collector --input "alpha, nord, delta"
metric-collector --verbose
```

## Highlights

- Build `0.7.5` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 fjordsmith.
