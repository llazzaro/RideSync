# RideSync — ESP32 motorcycle camera remote and GPS ride logger

[Project website](https://llazzaro.github.io/RideSync/)

RideSync is an open-source Bluetooth remote for action cameras and a GPS data
logger for motorcycles. The firmware targets the **LILYGO TTGO T-A7670E R2**
and uses its built-in GNSS receiver to log timestamped GPS data to microSD.
The handlebar button is designed to start recording on one press and stop on
the next. An optional IMU adds experimental motion logging.

An isolated ESP32 bench test observed three remote start/stop cycles on the
**Insta360 X5**. The firmware also has experimental adapters for **Insta360 GO
3S, Insta360 ONE RS, GoPro HERO12 Black, and DJI Osmo**. See the
[camera compatibility and test results](#current-status) for observed capabilities
by model. The combined firmware still needs physical qualification.

- [Insta360 X5 Bluetooth remote setup](docs/x5_serial_milestone.md) for the
  single-camera ESP32 bench workflow.
- [Handlebar button wiring](#board-pinout) and the
  [camera and GPS bench setup](docs/bench_test_version.md) for the combined firmware.
- [GPS data logging to microSD](docs/log_format.md#gps-csv-version-1-and-storage-ownership)
  and [GPS ride export to GPX](docs/ride_log_export.md#implemented-cli-usage--october-13-2026)
  for working with recorded ride data.

## Board pinout

![LILYGO T-A7670E board pinout with separate Record and Highlight / Mark buttons: proposed GPIO32 recording input and an unassigned, qualified GPIO for one bookmark per press](docs/images/t-a7670e-recording-button.png)

Annotated overview based on the official [LILYGO T-A7670E pin diagram](https://wiki.lilygo.cc/products/t-sim-series/t-a7670/)
([unmodified original image](https://wiki.lilygo.cc/products/t-sim-series/t-a7670/index/image/t-a7670e-3.jpg)).
The external, normally-open recording button is shown between **GPIO32 and GND**,
using an internal pull-up and active-low input. This is a **proposed connection**:
verify the fitted PCB and pin conflicts before enabling the qualified button
configuration; the illustration does not enable GPIO32 in firmware.
The separate **Highlight / Mark** button saves one timestamped bookmark per
debounced press, with no repeat while held. Its GPIO is **not yet assigned**:
the illustrated pull-up wiring requires an unused, independently qualified
pull-up-capable input. Both inputs remain subject to fitted-board and pin-conflict
checks. See [dedicated Mark button setup](docs/bookmarks.md#dedicated-highlight--mark-button).

The fitted board has an ESP32-WROVER-E module and a **V1.4** PCB marking;
compare the header labels with the
[V1.4 schematic](https://github.com/Xinyuan-LilyGO/LilyGo-Modem-Series/blob/51b988a99740ee0387a70c06bc3bd6ca26eedd69/schematic/esp32/T-A7670X-V1.4.pdf)
before wiring accessories. GPIO numbers are not physical header positions.

For the proposed **SparkFun BMI270 Qwiic** IMU, the candidate I²C connections
are **3V3 → 3V3, GND → GND, SDA → GPIO21, SCL → GPIO22**. Use 3.3 V power
and logic, never 5 V for this module. These pins still need confirmation against
the actual board and existing wiring; IMU activation and hardware testing remain
pending. See [hardware qualification](docs/hardware.md) and
[raw IMU support](docs/raw_imu.md).

## Current status

**Software modules are implemented; hardware qualification is incomplete.**
The [composed bench image](docs/bench_test_version.md) now brings configured X5,
ONE RS, GO 3S, HERO12 and DJI adapters into one group/control/logging owner. It starts
the declared GNSS/SD route and optional button/LED/IMU from private commissioning,
with explicit serial commands for testing before motorcycle installation.
Use `bench_application` for this workflow; the single-X5 serial image remains a
smaller diagnostic milestone. Closed component tickets do not mean every camera
capability or motion accuracy goal is supported.
Native tests cover camera/group state machines, button and LED behavior, session
time, A7670E GNSS parsing/transport, bounded GPS/raw-IMU storage, configuration
persistence, health supervision, the shared BLE central, the HERO12 adapter and
correlated camera-event logging, opt-in static MotionV4 telemetry and the pure
source-backed BE80 GPS encoder and pure recording-request codecs.
The retained ESP32 builds link the real BLE host and HERO12 composition. These
checks establish software behavior and build compatibility; they do not prove
camera or sensor operation on the motorcycle.

The default firmware provides serial diagnostics and health supervision, and
loads configuration when SDK admission permits. A bounded startup barrier fixes
worker policies before supervision and admits the commissioned optional runtime
only after the dedicated watchdog subscription succeeds. Camera control, GNSS,
SD, IMU and external controls remain disabled by default until wiring, identities,
firmware/API and required store evidence are qualified. The handlebar and local
telemetry workflows are composed and tested synthetically; physical bench
validation remains open. Qualified static force/rate and externally referenced
roll/pitch now have [runtime logging](docs/motion_logging.md#implemented-static-motion-logging-v4).
The [experimental dynamic estimator](docs/dynamic_motion_estimator.md) computes
bounded gyro attitude and gravity-free body acceleration in both offline replay
and opt-in live MotionV5 diagnostics. Its numeric outputs remain Unreliable,
require external stationary initialization and declared timing, and expire after
the bounded horizon. MotionV4 trusted dynamic results remain invalid.
Dynamic linear acceleration/lean still needs independent reference validation;
Insta360 GPS forwarding still needs stored-footage metadata confirmation.
X5 recording and opt-in wake/recovery
software are implemented; composed hardware qualification remains pending.
Opt-in HERO12 recovery now has a
bounded discovery/connect/query/conditional-REC software path, with physical
sleep/wake behavior still untested. The retained camera/group logging route now
records admitted requests, validated wire ACKs and accepted state observations
as distinct facts in [CameraV3 logs](docs/log_format.md). Owner-receipt and storage
admission times are separate; radio receipt and camera acquisition remain unknown.
Configuration handoff, durable session IDs, local/control composition and
supervised startup have software implementations tracked in [#38](https://github.com/llazzaro/RideSync/issues/38)–[#42](https://github.com/llazzaro/RideSync/issues/42).

A factory-firmware bench probe confirmed board/modem startup and GNSS enable,
but acquired no position fix. Isolated RideSync diagnostics subsequently observed
[X5 CE80 pairing/subscription](docs/hardware-results/2026-10-09-x5-pairing.md)
and [one owner-confirmed wake](docs/hardware-results/2026-10-09-x5-wake.md#owner-requested-repeat-observed-wake).
After installing a camera card, the owner reported firmware **1.11.10** and
confirmed a playable clip after manual stop. A later probe session completed
[three camera-observed remote Start/Stop cycles and reconnect](docs/hardware-results/2026-10-09-x5-pairing.md#three-remote-recording-cycles--owner-confirmed).
The production X5 adapter and evidenced typed recording-state decoder are
implemented; their final composed camera check remains pending. Remaining camera
checks are consolidated in
[#46](https://github.com/llazzaro/RideSync/issues/46). See
[bring-up results](docs/hardware-results/2026-10-07-bringup.md).
This is not yet ride-ready firmware. The matrix below reports **hardware support**;
passing synthetic tests does not promote a camera to Confirmed.

| Feature | Insta360 | GoPro | DJI Osmo |
|---|---|---|---|
| BLE connect | X5: Observed (isolated CE80 probe); ONE RS: Observed (isolated 4K Boost trial); GO 3S: Not tested | Not tested | Not tested |
| Start recording | X5: Observed in three cycles (isolated probe, 1.11.10); ONE RS: Observed (one successful isolated legacy cycle); GO 3S: Not tested | Not tested | Not tested |
| Stop recording | X5: Observed in three cycles (isolated probe, 1.11.10); ONE RS: Observed (one successful isolated legacy cycle); GO 3S: Not tested | Not tested | Not tested |
| Saved-clip playback | X5: Observed; ONE RS: Observed after the successful Start/Stop cycle; GO 3S: Not tested | Not tested | Not tested |
| Reconnect without recording replay | X5: Observed; ONE RS: Observed after wake (fresh normal remote session); GO 3S: Not tested | Not tested | Not tested |
| Wake | X5: Observed once (isolated probe); ONE RS: Observed once (isolated wake-only trial); GO 3S: Not tested | Not tested | Outside scope |
| GPS telemetry | Not tested | Outside scope | Outside scope |

Tested cameras (isolated probes):

- **Insta360 X5**: BLE pairing/subscription, three remote Start/Stop cycles and
  reconnect on firmware **1.11.10**, plus one observed wake. Final composed
  hardware qualification remains pending.
- **Insta360 ONE RS Core + 4K Boost Lens**, firmware **v2.0.11.4**:
  discovery/connection, one successful remote Start/Stop cycle and saved-clip
  playback observed in the isolated legacy CE80 trial. An earlier Stop check
  produced a camera error and link timeout; its cause remains unresolved.
  Three complete cycles and production qualification remain pending. See the
  [ONE RS hardware report](docs/hardware-results/2026-10-14-one-rs-4k-pairing.md).
  One powered-off wake was also observed with Bluetooth Wakeup enabled; the
  brief wake connection timed out. Reconnection to a fresh normal remote session
  was then observed without automatic recording. Recording control after that
  reconnect remains unverified.

The Insta360 column covers X5, GO 3S and ONE RS; the GoPro column covers HERO12 Black.
The DJI column covers [Osmo Action 4, Action 5 Pro, Action 6 and Osmo 360](docs/dji_camera_profile.md).

### Timecode support

Camera features below are manufacturer-documented capabilities, not verified
RideSync support. Ordinary date/time synchronization and GPS timestamps do not
establish frame-accurate timecode alignment. Reviewed October 12, 2026.

| Brand | Camera | Native camera timecode | RideSync timecode synchronization |
|---|---|---|---|
| Insta360 | X5 | [Documented](https://onlinemanual.insta360.com/x5/en-us/operating_tutorials/step/tc): system time, manual alignment or external generator | Not implemented; BLE route unresolved in [#50](https://github.com/llazzaro/RideSync/issues/50) |
| Insta360 | GO 3S / ONE RS | No native timecode support established in the reviewed documentation | Not implemented; outside current timecode scope |
| GoPro | HERO12 Black | [Documented](https://www.youtube.com/watch?v=kr1POn9i6bQ): Quik timecode sync via QR | Not implemented; [BLE route unresolved](docs/gopro_timecode.md) in [#51](https://github.com/llazzaro/RideSync/issues/51) |
| DJI Osmo | Action 4 / Action 5 Pro / Action 6 | [Documented](https://repair.dji.com/help/content?customId=01700007306&lang=en&paperDocType=ARTICLE&re=US&spaceId=17): model/mode restrictions apply | Not implemented; [BLE route unresolved per model](docs/dji_timecode.md) in [#52](https://github.com/llazzaro/RideSync/issues/52) |
| DJI Osmo | Osmo 360 | Native timecode support not established in the reviewed sources | Not implemented; [separate assessment](docs/dji_timecode.md) in #52 |

The [X5 investigation](docs/x5_timecode.md) records SDK leads, transport differences
and the capture/footage evidence needed before implementing BLE synchronization.
The [GoPro](docs/gopro_timecode.md) and [DJI](docs/dji_timecode.md) investigations
inspect existing GitHub clock-setting solutions and distinguish their transport
and precision from native timecode synchronization. GoPro's manual QR workflow
is documented; conditional RideSync BLE implementation remains unresolved.
For GO 3S, [app clock synchronization](https://onlinemanual.insta360.com/goultra/en-us/operating_tutorials/step/time-language)
is documented; it is distinct from native timecode. See the
[ONE RS manual](https://onlinemanual.insta360.com/oners/en-us) for that model's features.

Optional [BE80 GPS forwarding](docs/gps_forwarding.md) is implemented as a
default-off experimental ONE RS source-profile component using the real encoder,
central and optional composed GNSS producer. Actual footage metadata stays
untested in #46; this does not complete ONE RS recording support or enable X5 CE80.

Observed probe results do not establish production support or firmware-qualified
compatibility. X5 recording/state decoding and the composed opt-in wake/reconnect
path are implemented. The three-cycle smoke evidence is reused; the declared
power-state and final composed camera observations remain pending in #46.
Support remains Experimental
([serial wake contract](docs/x5_serial_milestone.md#optional-bounded-wakerecovery-9)).

The experimental [ONE RS BE80 command profile](docs/one_rs_profile.md) uses the
licensed explicit StartVideo/Stop candidate with declared ONE RS Core, ordinary
360 Lens and firmware. The upstream route was tested on ONE R and only proposed
for ONE RS. Completed writes establish ATT delivery, with recording Unknown and
Query/Wake Unsupported. Actual ONE RS operation remains Not tested in #46/#22;
this candidate does not inherit X5 observations or confirm group recording.

The experimental [GO 3S BE80 profile](docs/go3s_profile.md) implements sync,
strict authorization and explicit normal-video Start/Stop. Source-backed ACKs
complete commands while observed recording stays Unknown; Query/Wake/GPS remain
Unsupported. The shared-host ESP32 component is opt-in; actual camera/Pod
firmware, pairing and recording verification remain Not tested in #46.

The experimental [DJI profile](docs/dji_camera_profile.md) adds Osmo Action 4,
Action 5 Pro, Action 6 and Osmo 360 using the pinned official controller demo's
protocol. It implements camera-approved pairing, explicit REC/STOP and decoded
status/query in the same mixed group. GPS/wake and automatic mode switching are
unsupported. All DJI models remain physically Not tested; #46 holds execution.

GoPro HERO12 Black is the first implemented GoPro profile. Its opt-in adapter
uses [Open GoPro](https://gopro.github.io/OpenGoPro/) for initial pairing/control,
identity/API qualification and explicit start/stop with observed Encoding
confirmation. Its tests use schema-derived synthetic host packets; physical
pairing, recording and wake remain untested. External GPS/IMU injection into GoPro
is not assumed; local microSD ride logging remains independent. See [GoPro plan](docs/gopro_plan.md).

The [pure GPS encoder](docs/gps_protocol.md#implemented-pure-encoder-29) has a
source-backed experimental 71-byte binary path with independent byte/error tests.
The encoder itself does not transmit or enable GPS on any camera. The optional
forwarding component completed #14 software scope; actual stored metadata
qualification remains open in #46/#22.

These statuses refer to RideSync, not claims made by upstream projects.
See [protocol research](docs/insta360_protocol.md) and
[limitations](docs/known_limitations.md).

DJI Osmo Action 4, Action 5 Pro, Action 6 and Osmo 360 integration is in progress.
The initial scope is pairing authorization, explicit Start/Stop, observed status
and shared group/logging integration. Software acceptance and physical camera
qualification are pending; DJI wake and GPS forwarding are outside this initial
adapter scope.

## Build, flash, and monitor

Use Python 3.11 for the same host environment as CI. PlatformIO Core and the
ESP32 platform, Arduino framework, toolchain and build tools are pinned.
Firmware dependencies include commit-pinned NimBLE-Arduino and SparkFun BMI270
with its Bosch driver; see [sources and notices](docs/sources.md). A checked build
patch guards the pinned NimBLE empty-store restore case. Host tests use the pinned
PlatformIO native platform 1.2.1 and Unity 2.6.1 (the system C++ compiler is
provided by macOS developer tools or Ubuntu 24.04 in CI).

```sh
git clone https://github.com/llazzaro/RideSync.git
cd RideSync
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-dev.txt
pio run -e lilygo_t_a7670e_r2
pio device list
pio run -e lilygo_t_a7670e_r2 -t upload --upload-port /dev/your-port
pio device monitor --port /dev/your-port --baud 115200
```

Confirm the exact board variant before flashing; see [hardware](docs/hardware.md).
The default firmware does not enable the modem or drive external control pins.

### Composed camera and telemetry bench

For the complete experimental workflow, follow the
[bench commissioning guide](docs/bench_test_version.md) and create the ignored
`include/bench_commissioning.local.h` with actual camera, board and SD namespace
qualifications. X5 also needs its private identity/store provider. Without the
bench provider, this image refuses startup and starts no board peripherals.
Retain the full-flash backup and existing SD session ledger before uploading.

```sh
pio run -e bench_application
pio run -e bench_application -t upload --upload-port /dev/your-port
pio device monitor --port /dev/your-port --baud 115200
```

Send one uppercase command per line and wait for its report: `STATUS`, `CONNECT`,
`REC`, `STOP`, `QUERY`, `WAKE` or `SHUTDOWN`. Boot and reconnect send no recording
intent. `SHUTDOWN` drains local logging but does not stop camera recording; use
`STOP` first when needed. Status separates command delivery from observed
recording, and unsupported per-model capabilities remain explicit.

Optional IMU/button/LED and live MotionV5 diagnostics require their own declared
qualification. `STATIONARY` initializes one bounded experimental motion window
from a stationary fixture; its numerical results remain Unreliable. Complete the
camera and local logging bench observations before motorcycle installation.

## Optional code navigation

The offline Python 3.11 [GPX exporter](docs/ride_log_export.md#implemented-cli-usage--october-13-2026)
accepts GPS rows in GpsV1 through MotionV5. Run `python3.11 scripts/export_gpx.py
--input ride.csv --output ride.gpx --report ride-report.json` (on one command
line). It preserves source logs, refuses existing outputs and reports time/loss
limits. [Synthetic software evidence](docs/software-results/2026-10-13-gpx-export/README.md)
records two segments; the [observed QGIS import](docs/software-results/2026-10-13-qgis-import/README.md)
verified four points and two disconnected spans. Track points preserve missing
elevation/time as null; QGIS/GDAL Tracks geometry fills missing Z with zero, so
use the Track points `ele` field to determine elevation availability.
Untimed GPX is useful for mapping; FIT remains deferred and video-editor
compatibility remains unresolved.

[Graphify setup](docs/graphify.md) provides a project-scoped Codex skill and a
local C/C++ knowledge graph for queries about symbols and relationships.

## Configuration and controls

[examples/cameras.example.json](examples/cameras.example.json) records the planned
configuration shape for four cameras, including HERO12 Black. It is **not loaded
by firmware**. All example targets are disabled until their addresses and address
types are known. Source settings use the typed `SourceConfig` API in
[include/config.h](include/config.h); no JSON parser is implemented. Replace null
identifiers with measured BLE addresses, set public/random address type, then
enable only qualified profiles through their documented commissioning API.
[NVS persistence](docs/configuration.md) publishes owned validated settings to
the application startup barrier. A separately commissioned provider supplies
qualified resources and frozen opaque peer mappings; saved settings alone grant
no hardware admission. See [supervised startup](docs/supervision.md).
The [parked USB setup wizard](docs/setup_wizard.md) edits validated camera
preferences through the explicit `serial_setup_application` image, reports durable
save outcomes and supports read-only recovery. Qualified discovery and commissioning
prerequisites remain separate from saved preferences; optional Wi-Fi is disabled.
The configurable registry capacity is 1–8 cameras; the shared central currently
admits at most four peer slots and explicitly refuses a fifth. Neither bound is
a measured BLE connection limit. See
[camera contracts](docs/camera_contracts.md) for lifecycle and adapter rules.

The tested button state machine produces configurable short, long and optional
double-press events. The intended application mapping is group recording,
wake/reconnect and state resynchronization respectively. The tested status
renderer provides green ready, red recording, blinking amber partial availability,
blue recovery and fast red error. Physical GPIO qualification and complete
button-to-camera wiring remain open.

## Implementation plan

The [local bookmark implementation](docs/bookmarks.md) provides an opt-in serial
`MARK` command, explicit double-press mapping and [offline marker export](docs/bookmark_export.md).
An optional [dedicated Highlight / Mark button](docs/bookmarks.md#dedicated-highlight--mark-button)
creates one bookmark per debounced press, including camera-free local sessions,
while preserving the record button's existing gestures. Its separate GPIO remains
disabled until commissioned and hardware-qualified.
[Optional HERO12 HiLights](docs/hero12_hilight.md) keep local admission, wire ACK
and saved-clip confirmation separate; physical support remains unqualified.

[Experimental camera health alerts](docs/camera_health_runtime.md) provide opt-in
unexpected-stop/stale-evidence alerts and qualified HERO12 resource status through
coherent serial/LED output and versioned logs. The [investigation](docs/camera_health_alerts.md)
retains protocol evidence and limitations; physical qualification remains pending.

The [implementation plan](docs/superpowers/plans/2026-10-07-ridesync.md)
contains 39 focused work packages plus maintenance fixes, dependencies and
acceptance criteria, tracked in [roadmap #16](https://github.com/llazzaro/RideSync/issues/16). See the
[issue review](docs/issue_review.md) for scope splits:

1. Verify board/protocol evidence and build the shared camera abstraction.
2. Prove single-camera X5 and HERO12 Black recording control independently.
3. Add ONE RS, GO 3S and mixed-brand group control with partial-success status.
4. Implement debounced controls and verify per-model wake behavior.
5. Acquire A7670E GPS and log it independently to microSD.
6. Add an IMU, raw motion logging and validated acceleration/lean estimates.
7. Verify optional Insta360 GPS forwarding, then complete recovery and field tests.

The roadmap includes implemented software and outstanding protocol, integration
and hardware work. Each issue records its remaining acceptance; promote physical
support only with hardware evidence.

## Support RideSync

[Buy me a coffee on Ko-fi](https://ko-fi.com/llazzaro) to help with firmware
development, camera compatibility research, hardware testing and documentation.
RideSync is experimental; support helps development and does not promise
compatibility with a particular camera or ESP32 board.

You can also help by reporting reproducible issues, contributing code or sharing
hardware test results. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Development

```sh
python -m unittest discover -s test -v
pio test -e native
python scripts/check_format.py
```

GitHub Actions builds firmware and runs repository checks, native source
configuration/lifecycle tests with fake clocks and transports, and C++ formatting.
Native suites exercise software contracts, schema-derived protocol packets and
SDK fault boundaries. CI also links the opt-in BLE central and HERO12 runtime
with activation disabled. None of those checks validates physical camera behavior.

See [CONTRIBUTING.md](CONTRIBUTING.md), [research sources](docs/sources.md),
[GPS protocol](docs/gps_protocol.md), and the [original brief](docs/project_brief.md).
RideSync-authored files are MIT licensed. Pinned dependencies and retained source
fixtures have component-specific licenses/notices; see
[sources](docs/sources.md) and [NimBLE fixture notices](test/fixtures/nimble/NOTICE-Apache-NimBLE).
Synthetic protocol fixtures are not physical camera captures.

Start with the [initial X5 test version](docs/initial_test_version.md) for build,
private commissioning and the bounded camera check in #46. Open later
compatibility and release tickets do not block this first bench stage.

The [single-X5 serial milestone](docs/x5_serial_milestone.md) provides a privately
commissioned production CE80 route with explicit CONNECT/REC/STOP/QUERY/STATUS/
DISCONNECT commands. Default activation remains off; observations, command
outcomes and transport acceptance are reported separately.
