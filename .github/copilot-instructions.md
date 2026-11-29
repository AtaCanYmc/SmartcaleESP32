# Smartcale ESP32 Repository Instructions

## Repository Layout

- `src/main.cpp`: firmware entry point and the cooperative `setup()` / `loop()` state machine.
- `include/config.h`: compile-time pins, timing, filter, mock-mode, OLED, BLE UUID, and storage defaults.
- `include/storage.h`: ESP32 NVS `Preferences` persistence in the `scale_cfg` namespace.
- `include/ble_scale.h`: BLE GATT server and characteristic callbacks.
- `include/portal.h`: SoftAP captive portal, DNS server, HTTP configuration routes, and factory reset.
- `include/display.h`: SH1106/U8g2 rendering.
- `app/`: React 19 + TypeScript companion app built with Vite and packaged for Android/iOS by Capacitor 8.
- `app/src/services/`: BLE, food database, meal diary, recipe, and barcode service implementations.
- `app/src/test/runner.ts`: custom aggregate test runner used by `npm test`.
- `web-flasher/`: browser Web Serial flasher and the generated firmware/app artifacts it serves.
- `docs/`: authoritative hardware, architecture, BLE protocol, provisioning, calibration, mock, and food API specifications.

## Build, Flash, Test, and Lint

Run firmware commands from the repository root:

```bash
pio run                         # compile the esp32-c3-devkitm-1 environment
pio run --target upload         # flash using the configured upload port
pio device monitor --baud 115200
pio check                       # PlatformIO static analysis
make build-firmware
make flash PORT=/dev/ttyACM0    # macOS/Linux example; omit PORT for auto-detection
make monitor
make ci                         # firmware build + app lint, tests, and build
```

Run companion-app commands from `app/` or through the Makefile:

```bash
npm ci
npm test                        # runs all 8 suites through src/test/runner.ts
npm run lint                    # oxlint
npm run build                   # tsc project build and Vite production bundle
npx cap sync                    # sync dist/ into Android and iOS projects
npx tsx src/utils/scaleMath.test.ts  # run one test file directly
```

The direct single-test form is `npx tsx src/<area>/<name>.test.ts`; replace the path with the relevant test file. The repository has no Jest/Vitest CLI filter.

Useful root Make targets:

```bash
make app-dev
make app-build
make app-test
make app-lint
make flasher-build
make flasher-dev
```

Before a firmware change with hardware impact, verify compilation and also account for the actual board/pins in `docs/hardware.md`; mock compilation alone does not validate HX711 or I2C behavior.

## High-Level Architecture

The ESP32 runs one cooperative loop. `setup()` loads NVS configuration, determines whether to enter SoftAP setup mode or normal scale mode, initializes peripherals, and returns immediately from `loop()` while in setup mode. Normal mode reads the HX711, applies processing, and refreshes BLE/display at separate millisecond intervals.

The measurement pipeline is:

1. `HX711.is_ready()` is polled asynchronously.
2. The raw reading is smoothed with EMA (`FILTER_ALPHA = 0.25`).
3. Values inside `DEADBAND_GRAMS = +/-0.4g` become exactly `0.0g`.
4. The result is rendered by OLED every 200 ms and notified by BLE every 100 ms.

Tare has one shared deferred path: the physical GPIO 2 ISR and BLE command callback set `g_tareRequested`; the main loop performs the HX711 operation. Do not move HX711 bus work into the ISR or BLE callback.

The BLE peripheral advertises `4fafc201-1fb5-459e-8fcc-c5c9c331914b`. Its notification and command UUIDs are:

- Weight: `beb5483e-36e1-4688-b7f5-ea07361b26a8`
- Command: `1c95d5e3-d8f7-413a-bf3d-7a2e5d7be87e`

Keep firmware UUID constants in `include/config.h` and the companion app copies in `app/src/services/bleService.ts` synchronized. Weight notifications are UTF-8 decimal strings at one-decimal-place precision; tare is `T`/`t`; calibration is `CAL:<factor>`.

The app is a single React shell whose UI state is mostly in `app/src/App.tsx`, with browser/native BLE behind `ScaleBleService`, data and integrations behind `services/*`, and pure computations behind `utils/*`. Meal data is persisted in localStorage by `mealService`. Food lookup supports Open Food Facts and an optional custom API.

## Repository-Specific Conventions

- Use monotonic `millis()` scheduling and avoid blocking `delay()` in normal firmware loops. `setup()` may retain its short sensor readiness timeout and portal hold check.
- Runtime configuration lives in NVS. Preserve the `scale_cfg` namespace and existing NVS key names unless migration behavior is intentionally added.
- `ENABLE_MOCK_SCALE` defaults to `true` in `include/config.h`. Mock mode permits serial weight injection and synthetic cycles without HX711 hardware; production builds should explicitly set it false through build configuration.
- Default GPIOs and runtime pin overrides must remain valid ESP32-C3 GPIOs (0-21). Update both compile-time defaults and portal/persistence behavior when adding or changing hardware pins.
- OLED support is optional at compile time and runtime. Display code should fail safely when the I2C probe finds no display.
- BLE calibration writes should be validated before scaling or persistence. Avoid persisting every BLE update: the firmware intentionally throttles NVS writes and only persists meaningful factor changes.
- The app test files are executable assertion scripts rather than a framework suite. They should emit success output and throw/assert on failure; the aggregate runner imports every suite.
- Cross-platform BLE behavior must be kept compatible with Web Bluetooth and Capacitor's BLE plugin. Browser-only APIs should be guarded before native builds.
- Generated artifacts (`.pio/`, `app/dist/`, `app/node_modules/`, native build outputs) are build products; edit source rather than generated copies.
- The web flasher is a separate static bundle under `web-flasher/`; `make flasher-build` copies the firmware binaries and `app/dist/` into it.
- Commit messages and PRs use Conventional Commits (`feat`, `fix`, `refactor`, `docs`, `ci`, plus `test` where appropriate) with a scope such as `ble`, `firmware`, or `app`.

When changing behavior covered by a specification, update the corresponding file in `docs/` and keep UUIDs, pin assignments, timing constants, and payload formats synchronized across firmware, app, and documentation.
