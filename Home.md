<img src="https://github.com/dermot-murphy/EmbeddedTestBench/raw/main/assets/brand/png/logos/logo_compact.png" alt="Embedded Test Bench" width="240">

# EmbeddedTestBench — `benchtools`

Bench test tooling: instrument drivers, a debug probe driver, a BLE dongle with
its own firmware, analysis of captured records, and a declarative test runner
that drives a bench and produces pass/fail evidence.

**No VISA installation required, and no vendor Python package.** VXI-11 and GDB/MI
are implemented directly on the Python standard library, so the package has **no
mandatory third-party dependencies** — checked by a test that parses every module,
not just asserted here.

```bash
pip install -e ".[spec,plot]"
benchtools run specs/clock_skew.yaml --simulate --markdown report.md
```

Everything below runs with no hardware: `sim://` and `--simulate` drive in-process
instrument models.

**New here?** Start with the [User Manual](User-Manual): installing, a first
run on the simulated bench, the real bench and its safety limits, and a section
for Claude Code sessions.

---

## User Guide

- [[User Manual|User-Manual]]
- [[Bench Runner Guide|Bench-Runner-Guide]]
- [[Bench Self-Check Setup|Bench-Self-Check-Setup]]
- [[Robot Keyword Catalogue|Robot-Keyword-Catalogue]]
- [[Embedded Test Bench Monitor|Embedded-Test-Bench-Monitor]]
- [[Documentation Overview|Documentation-Index]]

## Instruments

- [[GPD-3303D Power Supply|GPD3303D-Notes]]
- [[TTi 1604 Multimeter|TTi1604-Notes]]
- [[SEGGER J-Link|JLink-Integration-Notes]]
- [[S2-LP Development Kit|S2LP-Devkit-Notes]]
- [[Nordic BLE Dongle|BLE-Dongle-Notes]]
- [[Pico 2 + SHT30-D Thermometer|Pico-SHT30-Notes]]
- [[TDS3014B Oscilloscope (VISA)|VISA-Determination-Report]]

## ASPICE CL2 Documentation

- [[ASPICE Documentation Index|ASPICE-Index]]

## Elsewhere

- [Home page](https://dermot-murphy.github.io/EmbeddedTestBench/)
- [Full README](https://github.com/dermot-murphy/EmbeddedTestBench/blob/main/README.md)
- [Latest release](https://github.com/dermot-murphy/EmbeddedTestBench/releases/latest)

---

*Generated from the `main` branch by `scripts/publish_docs.py`. The repository holds the controlled copies; these pages are not edited by hand.*
