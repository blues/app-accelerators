# AGENTS.md

Guidance for AI coding agents helping someone copy, build or adapt a Blues
Application Accelerator: a reference IoT app built on Notecard and Notehub.
Each accelerator is firmware plus a write-up on dev.blues.io. To change this
repository itself, see [Working on this repository](#working-on-this-repository).

- Prefer retrieval to memory. Take every request, argument and response field
  name from the Notecard API reference or the Blues Expert MCP below, never
  from training data.
- Accelerators are proof-of-concept designs for specific hardware. Check the
  user's hardware against the write-up before reusing pins or sensors.

## Accelerators

Each folder is at `https://github.com/blues/app-accelerators/tree/main/<folder>`.
Its `README.md` links the full write-up (hardware, wiring, Notehub setup,
environment variables, routes) on dev.blues.io.

Host is the Blues Cygnet (STM32L433, usually on a Notecarrier CX) unless
marked: (Opta) Arduino Opta, (Swan) Blues Swan on a Notecarrier XI with
Starnote for Iridium, (nRF) Adafruit Feather nRF52840.

- Cold chain, pharma and health: 61-regulatory-grade-pharmacy-lab-cold-storage-audit-monitor,
  85-cellular-medication-adherence-pillbox, 87-post-discharge-vitals-relay-hub (nRF),
  88-reefer-trailer-cold-chain-door-event-monitor, 89-pallet-attached-cold-chain-logger
- Buildings and facilities: 51-rooftop-hvac-predictive-maintenance,
  54-multi-site-walk-in-cooler-energy-setpoint-monitor,
  56-commercial-plug-load-after-hours-waste-dashboard,
  58-commercial-grease-interceptor-level-monitor,
  81-commercial-tenant-sub-metering-bridge, 84-remote-cabinet-backup-battery-sentinel
- Energy and utilities: 55-demand-response-solar-battery-dispatcher (Opta),
  71-legacy-diesel-generator-fleet-performance-uplift (Opta),
  72-solar-array-string-level-performance-dashboard,
  79-utility-distribution-transformer-load-monitor,
  80-ev-charger-session-utilization-monitor, 83-off-grid-solar-battery-site-controller
- Water, agriculture and environment: 53-municipal-wastewater-lift-station-monitor,
  57-propane-lpg-tank-fill-telemetry,
  62-construction-site-environmental-noise-exposure-monitor,
  65-off-grid-livestock-water-tank-monitor, 66-remote-apiary-hive-health-monitor
- Industrial: 52-vfd-pump-predictive-maintenance (Opta),
  68-cnc-machine-spindle-load-cycle-time-tracker (Opta),
  69-injection-molding-shot-to-shot-process-monitor
- Fleet and asset tracking: 63-construction-equipment-anti-theft-tracker-with-immobilizer,
  70-trailer-manufacturer-connected-trailer-platform,
  74-returnable-container-tote-pool-tracker,
  75-heavy-equipment-hours-of-use-utilization-tracker,
  76-untethered-trailer-chassis-fleet-tracker (Swan),
  78-rail-car-condition-interchange-tracker,
  82-aerial-lift-rental-equipment-battery-health-monitor
- Worker safety: 60-lone-worker-panic-fall-detection-beacon

`accelerator-archive/` holds 01 to 50, older: PlatformIO, Zephyr, MicroPython
and CircuitPython firmware, some with a Next.js web app or JSONata routes.
Their `git submodule` steps no longer work: `.gitmodules` lists paths that do
not exist.

## Structure of an accelerator

```text
NN-name/
  README.md                      summary and link to the dev.blues.io write-up
  firmware/<sketch>/
    <sketch>.ino                 setup(), loop() and the header comment
    <sketch>_helpers.h/.cpp      PRODUCT_UID, constants, Notecard setup (most)
    cx_sleep.h or host_sleep.h   host sleep, woken by Notecard's ATTN pin (most)
    sketch.yaml                  default_fqbn: the board to build for
```

- Firmware is an Arduino sketch using the Blues Wireless Notecard library.
  There is no cloud code in the folder: Notehub project setup, routes and
  dashboards are described in the write-up.
- The sketch calls `hub.set` with `periodic` mode, registers `note.template`
  for each Notefile (`.qo`), queues Notes with `note.add`, and reads
  thresholds and intervals from Notehub environment variables with `env.get`,
  falling back to defaults in the firmware.
- Most sketches sleep the host between samples and `card.attn` wakes it. The
  rest, such as the Opta ones, stay awake; keep each sketch's pattern.

## Build and adapt one

1. Install the board core named in `sketch.yaml` and the libraries its
   `#include` lines need. The CI workflow
   [firmware_build.yml](https://github.com/blues/app-accelerators/blob/main/.github/workflows/firmware_build.yml)
   lists the core and library names.
2. Create a Notehub project, copy its ProductUID, and set `PRODUCT_UID`
   (in the helpers header or the sketch). Ask the user for it.
3. Build with `arduino-cli compile <sketch folder>`; the board comes from
   `sketch.yaml`. Flash from Arduino IDE or `arduino-cli upload`.
4. Set the environment variables the write-up lists in the Notehub project
   or device.
5. To adapt: change sensors and pins first, then Notefile names, template
   fields and thresholds, keeping each `note.add` body in step with its
   `note.template`.

Most sketches set `usb=none` so the host can sleep; debug output goes to a
UART. To reuse one, copy the whole sketch folder, including any sleep header
and `sketch.yaml`, and keep the Apache 2.0 license notice.

## Libraries

Every current accelerator uses
[note-arduino](https://github.com/blues/note-arduino) (`#include <Notecard.h>`),
which wraps [note-c](https://github.com/blues/note-c). Follow the AGENTS.md in
a library's repository for its API. The archive also uses
[note-python](https://github.com/blues/note-python),
[note-zephyr](https://github.com/blues/note-zephyr) and
[notehub-js](https://github.com/blues/notehub-js) (web apps).

## Requests and commands

A `req` always gets a reply from Notecard. A `cmd` gets none, by design, so
nothing reports whether it took effect; use it only when no one needs the
result. In firmware, `newRequest()` builds a `req`; `newCommand()` builds a
`cmd`. The accelerators use `newRequest()` and check replies with
`notecard.responseError()`.

```json
{"req":"note.add","file":"sensors.qo","body":{"temp":21.5}}
{"cmd":"note.add","file":"sensors.qo","body":{"temp":21.5}}
```

## Don't

- Don't make up a ProductUID or repeat one through the code. Define
  `PRODUCT_UID` once and ask the user for the value.
- Don't invent requests or arguments. If `api_docs` or the Notecard API
  reference doesn't list a name, it doesn't exist.
- Don't ship a build with `-DALLOW_EMPTY_PRODUCT_UID`. It exists only so CI
  can compile with an empty ProductUID.
- Don't copy pins or sensor scaling to another board without checking its
  datasheet.
- Don't treat the archive as current. Its calls and libraries may be old.

## Docs and tools

- Blues Expert MCP, `https://mcp.blues.io/expert/mcp` (no sign-in). Check
  every Notecard request you write or change with its `api_validate` tool
  before you put it in code, and read a request's arguments with `api_docs`.
- [Notecard API reference](https://dev.blues.io/api-reference/notecard-api.md).
- Accelerator write-ups: <https://dev.blues.io/example-apps/accelerators/>
  (no markdown twin). Related:
  [Arduino library](https://dev.blues.io/tools-and-sdks/firmware-libraries/arduino-library.md),
  [environment variables](https://dev.blues.io/guides-and-tutorials/notecard-guides/understanding-environment-variables.md),
  [routing data to cloud](https://dev.blues.io/guides-and-tutorials/routing-data-to-cloud.md).
- Other dev.blues.io pages have a markdown twin: append `.md` to the URL.
- Notehub MCP, `https://mcp.notehub.io/mcp` (requires signing in to Notehub),
  for a project's devices and events.
- Where sources disagree, the sketch's code decides what that accelerator
  does and the Notecard API reference decides request names and arguments.

## Working on this repository

Only when changing this repository's own files:

- Use the [pull request template](https://github.com/blues/app-accelerators/blob/main/.github/pull_request_template.md).
- CI compiles every sketch outside `accelerator-archive/` with the latest
  `arduino-cli`, cores and libraries. Each sketch sets its board in its own
  `sketch.yaml`.
