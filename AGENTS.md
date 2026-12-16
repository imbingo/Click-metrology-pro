# Codex / Agent instructions — Click Metrology Pro

## Mandatory design standard
Read and apply the repository below **before** making any UI/UX or workflow changes:
- https://github.com/imbingo/tool-software-design-skill
- https://raw.githubusercontent.com/imbingo/tool-software-design-skill/main/SKILL.md

This standard is maintained by Bingo and is authoritative for this project's UI, state machine, recipe handling, result validity, and QA. Do not replace it with generic dashboard conventions.

## Project baseline
This repository contains the existing Python Click Metrology Pro V2.0 Stage 1 implementation. **Modify the existing codebase incrementally; do not start a new app or replace the measurement engine with a static mockup.**

Default layer brightness values are Z1=3500, Z2=7360, Z3=12000 (Viewer display units, not percentages).

A single-point three-layer autofocus sequence is the current Stage 1 scope. The later 4×5 serpentine XY scan is an extension, not a reason to rewrite Stage 1.

## Safety
Device actuation must be disabled in demonstration mode; distinguish simulated and live data. Never bypass OCR validation, Z-axis movement bounds, directional calibration, stop/cancel handling or required operator confirmation for live operation. Software stop is not a hardware emergency stop. Real VK-X3000 integration is not certified by the automated unit tests.

## Validation and delivery
Before UI changes, run the existing test suite and capture a baseline UI screenshot where possible. After changes, rerun tests, inspect a demo screenshot at common Windows DPI settings, and document all remaining hardware verification requirements.
