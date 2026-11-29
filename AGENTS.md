# AGENTS.md

## Repository shape

- **Firmware**: one compiled translation unit, `src/main.cpp`. All modules (`ble_scale.h`, `display.h`, `portal.h`, `storage.h`) are header-only with `static` state in `include/`; there are no `.cpp` files besides `main.cpp`.
- **Companion app**: `app/` — Vite + React 19 + TypeScript + Capacitor 8 (web/iOS/Android from one codebase).
- **Web flasher**: static site in `web-flasher/`. `make flasher-build` regenerates `web-flasher/firmware/*.bin` (gitignored) and `web-flasher/app/` (a committed copy of `app/dist`, so refresh it when frontend output changes).
- Start with `README.md`, `docs/architecture.md`, and `docs/ble_protocol.md` before touching behavior.

## Commands

Firmware (PlatformIO env `esp32-c3-devkitm-1`):

```bash
make build-firmware            # or: pio run
make flash PORT=/dev/cu.usbmodemXXXX
make monitor
make flash-monitor
```

Artifacts land in `.pio/build/esp32-c3-devkitm-1/{bootloader,partitions,firmware}.bin`.

App (run in `app/`, or use the `make app-*` wrappers):

```bash
npm ci                         # postinstall patches the Capacitor iOS Swift plugin; don't skip or revert it
npm test                       # hand-rolled suite via app/src/test/runner.ts
npm run lint                   # oxlint
npm run build                  # tsc -b && vite build
cd app && npx tsx src/services/bleService.test.ts   # single test file
```

Full gate: `make ci` = firmware build + app lint + app test + app build. CI also validates internal markdown links and required governance files, so moving/deleting docs breaks it.

## Firmware gotchas

- `ENABLE_MOCK_SCALE` defaults to **`true`** in `include/config.h`. A hardware build will simulate weights and skip the setup portal; set it to `false` for real HX711/load-cell runs (see `docs/mock_mode.md`).
- Keep `loop()` non-blocking: no `delay()`. Gate work on `millis()` intervals (`INTERVAL_BLE_NOTIFY_MS`, `INTERVAL_DISPLAY_MS`). Blocking waits are acceptable in `setup()`.
- Pins, calibration, timing, and UUIDs live in `include/config.h`; runtime overrides persist in NVS namespace `scale_cfg` through `include/storage.h`. Pin values are validated to ESP32-C3 GPIO 0–21.
- `platformio.ini` forces `-std=gnu++17` and native USB CDC (`ARDUINO_USB_MODE`, `ARDUINO_USB_CDC_ON_BOOT`). Don't revert to `gnu++11`.

## App gotchas

- Tests are plain `node:assert` scripts executed by `app/src/test/runner.ts` — not Vitest/Jest. A new `*.test.ts` must be registered in that runner or it never runs.
- `tsconfig.app.json` excludes `*.test.ts`, so `npm run build` does not typecheck tests.
- `tsx` is fetched by `npx --yes tsx` and is not a declared dependency; `npm test` needs network on a clean machine.
- BLE UUIDs are duplicated in `include/config.h` and `app/src/services/bleService.ts`; `bleService.test.ts` asserts they match the firmware. Change both.
- i18n has 8 locales (`tr` is the base) with identical key sets. `i18n/index.test.ts` fails on any missing or empty key — add new strings to all 8.
- `vite.config.ts` uses `base: './'` for GitHub Pages subpath hosting and proxies Open Food Facts under `/api/off-*` in dev.

## Conventions

- Conventional Commits are required (`feat(ble): ...`); Release Please derives versions and bumps `app/package.json` from them.
- Never commit `.pio/`, `app/dist/`, `web-flasher/firmware/*.bin`, or `release_packages/`.
- `docs/hukuk-denetim-raporu.md` is local-only and gitignored.
- Web Serial requires Chrome/Edge over HTTP: use `make flasher-dev` (port 8080), not `file://`.
