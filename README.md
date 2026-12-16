# Click Metrology Pro V2.0

VK-X3000 Viewer desktop automation for single-point, three-layer autofocus. This repository is the existing application's source baseline for further UI/UX refactoring.

## Stage 1 source import

The Stage 1 source is distributed as `ClickMetrologyPro_V2_0_Stage1.zip`. Upload this exact ZIP **at the repository root** using GitHub → Add file → Upload files. The [import workflow](.github/workflows/restore-stage1.yml) automatically expands the original Python source tree into the repository and commits the result.

Do not unzip the project into an extra nested folder when uploading manually. The workflow handles Chinese Windows batch-script file names.

## Stage 1 functions

- Brightness targets: Z1=3500, Z2=7360, Z3=12000 (VK-X3000 Viewer values, not percentages).
- Screen ROI setup, Tesseract OCR, brightness slider closed-loop adjustment.
- Z-position OCR, directional step calibration and three-layer autofocus.
- Red-mask area peak detection, demo mode, error/cancel protection, CSV/Excel result export.
- The original code archive contains ten passing core unit tests; **actual VK-X3000 hardware operation still requires supervised validation**.

## Design convention for Codex

See [AGENTS.md](AGENTS.md). UI/UX design must follow [Bingo Tool Software Design Skill](https://github.com/imbingo/tool-software-design-skill). Refactor the existing code, do not rewrite the measurement engine from scratch.

## Safety

Live machine control requires validated button/ROI mapping, motion-direction calibration, configured Z bounds, and human supervision. Software stop is not a hardware emergency stop.
