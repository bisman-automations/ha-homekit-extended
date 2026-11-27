# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.3.1] - 2026-11-27

### Changed

- **Fewer disk writes on restart.** Restarting Home Assistant, or reloading an accessory, no longer rewrites its stored HomeKit IDs when nothing new was added. They're still saved whenever a new zone, outlet or button gets an ID.

## [3.3.0] - 2026-11-21

### Added

- **Device updates show in Apple Home.** When the device an accessory stands for gets new firmware, or its model, manufacturer, serial number or MAC address changes, Apple Home shows the new details within moments. Before, they only updated after a restart or a reload.

### Fixed

- **Remotes show No Response when they're offline.** A Buttons accessory now shows **No Response** in Apple Home when every one of its button entities is unavailable, like the other accessory types. A button that hasn't been pressed yet still counts as there.
- **One entity in two fields.** When the same entity is picked for two fields (for example as both the motion and the occupancy sensor of a multi-sensor, or of an air purifier or air quality monitor), both services in Apple Home now follow it. Before, one of them stopped updating.

### Changed

- **Diagnostics leave out more private details.** Besides the pairing code, downloaded diagnostics now hide the serial number you typed, the device you picked, and every serial number shown to HomeKit, which is often the device's MAC address. Diagnostics also download for an entry that isn't running, instead of failing.
- **Less work when you change a run time in Apple Home.** Saving a run time or turning a zone on or off in Apple Home no longer looks up every zone's device details again.

## [3.2.4] - 2026-11-21

### Changed

- **Ruff 0.17.6.** Linting uses the current Ruff release. Nothing changes for you.

## [3.2.3] - 2026-11-14

### Changed

- **Renaming an entity keeps it running.** From Home Assistant 2026.11, when you change one of this integration's entity IDs, the entity moves to its new ID in place instead of being removed and added again, as Home Assistant now expects. Everything keeps working the same.

## [3.2.2] - 2026-11-13

### Changed

- **Smoother updates.** Each kind of entity now tells Home Assistant how many updates it can take at once, as Home Assistant recommends. Nothing changes in how anything looks or works.

## [3.2.1] - 2026-11-10

### Changed

- **Install from the Marketplace by searching for HomeKit Extended.** Home Assistant 2026.11 renames HACS to the Marketplace, so the install steps start by searching the Marketplace. Searching HACS stays for Home Assistant 2026.10 and older, and adding the repository as a custom repository remains the fallback.
- **Ruff 0.17.4.** Linting uses the current Ruff release.

## [3.2.0] - 2026-11-07

### Added

- **Child lock on air purifiers.** Pick a child lock (a switch or a lock) under **Entities** when setting up or configuring an Air Purifier, and Apple Home shows its **Physical Controls** (child lock) toggle. Locking or unlocking it in Apple Home turns the child lock on or off, and a change made in Home Assistant or on the purifier shows in Apple Home. When you pick the purifier's device, its child lock is found for you. Thanks to @kandevis ([#4](https://github.com/bisman-automations/ha-homekit-extended/pull/4)).

## [3.1.0] - 2026-11-06

### Added

- **Separate fan control for air purifiers.** The extra Fan on an air purifier is now a setting, off for new purifiers. With it, Siri counted the purifier as a fan, so "turn off the fan" in a room with a separate fan turned the purifier off too ([#2](https://github.com/bisman-automations/ha-homekit-extended/issues/2)). Purifiers set up before 3.1.0 keep their Fan until you switch it off in **Configure → Entities**; switching it off removes only the Fan. The purifier keeps its room, name and automations in Apple Home; a scene or automation that used the Fan itself needs the purifier instead.

## [3.0.1] - 2026-11-06

### Added

- **PM10 sensor on Air Purifier.** An Air Purifier accessory can now expose a PM10 particulate matter sensor (`PM10Density` characteristic) alongside or instead of PM2.5. Overall air quality is rated by the highest (worst) pollutant level when only particulate sensors are set.

### Fixed

- **Air quality sensors showing as "Unknown" in Apple Home.** Air quality sensors reporting text states (such as `Excellent`, `Good`, `Fair`, `Inferior`, `Poor` from HomeKit or `homekit_controller`) are now mapped to HomeKit's standard integer values instead of failing numeric parsing and remaining in the `Unknown` state.

## [3.0.0] - 2026-11-04

### Removed

- **Adding an accessory to a HomeKit Bridge.** HomeKit Extended used to publish an accessory inside one of Home Assistant's HomeKit Bridges by calling that integration's private code and writing its accessory IDs. That mode is gone. Every accessory is published on its own port, with its own pairing code, which is how standalone accessories already worked. There is no automatic move from a bridge to a standalone accessory. An entry that was added to a HomeKit Bridge fails to set up and raises a repair that explains how to delete it and add it again. Deleting the entry does not change the HomeKit Bridge. A leftover accessory in that bridge is cleared by reloading the HomeKit Bridge entry, or by resetting the HomeKit Bridge integration. Apple Home needs the new accessory paired, and rooms, scenes and automations that used the old copy need setting up again.

### Changed

- HomeKit Extended no longer uses the HomeKit Bridge integration, including its instance-ID and accessory-ID storage. Those IDs are stored by this integration in the same files as before (`.storage/homekit_extended.<entry>.iids` and `.aids`). Accessories already paired keep their IDs, so they do not need pairing again.
- A single valve, including one zone of a controller, is its own accessory with its own port and pairing code. An irrigation entry can still publish every zone as its own accessory inside that entry's bridge, which is one pairing code.
- Finding the zones, outlets or buttons under a controller you pick during setup uses Home Assistant's public device-registry helper for that controller's config entry.

## [2.6.1] - 2026-10-30

### Changed

- **Install from the Marketplace.** The README now explains how to install from the Marketplace that replaces HACS in Home Assistant 2026.11, with its own button. The HACS steps stay for Home Assistant 2026.10 and older, and an install you already have moves over by itself.

## [2.6.0] - 2026-10-30

### Changed

- **Requires Home Assistant 2026.8 or newer.**
- Finding the zones under a controller you pick no longer uses a device registry call Home Assistant is removing in 2027.9.
- The integration icon has a dark-mode version.
- The README follows the same layout as the other bisman-automations integrations: a button that opens it in HACS, a button that starts setup, and troubleshooting steps for debug logs and diagnostics.
- Each release now includes `homekit_extended.zip` for installing without HACS.
- The changelog no longer keeps an Unreleased section, and the agent notes follow the updated shared release rules.

## [2.5.3] - 2026-10-18

### Changed

- The tests against Home Assistant's development version run again: the test
  harness looks for a helper that Home Assistant 2026.11 moved, so a small
  runner (`scripts/run_upcoming_tests.py`) points it to the new place before
  the tests start.

### Fixed

- The firmware version accessories show in Apple Home (when it isn't set in
  their accessory information) was still 2.5.1 in 2.5.2. It now matches the
  release, and a test keeps the two in step.

## [2.5.2] - 2026-10-18

### Changed

- The HACS check now runs every validation, including the brand icon, so the
  integration can be listed in the HACS catalog.

## [2.5.1] - 2026-10-17

### Changed

- Checked against Home Assistant 2026.11 (dev): no deprecations affect this
  integration, and the tests pass from 2025.3 through 2026.11.
- CI tests the current Home Assistant release on Python 3.14, which it has
  needed since 2026.9; on 3.13 the job had quietly tested an older version.
- The script that generates the config flow's text is now in the repository
  (`scripts/gen_strings.py`), and `CLAUDE.md` describes how the repository is
  maintained.

### Fixed

- The pairing QR code view reads Home Assistant from its typed application key
  instead of the plain `"hass"` key that aiohttp is phasing out, ready for
  Home Assistant 2026.11 and later.

## [2.5.0] - 2026-10-10

### Added

- **Linked devices.** An accessory's device now shares the MAC address of the
  device it represents, so Home Assistant lists them under each other's
  **Linked devices**: the Rain Bird controller's page shows the HomeKit
  Extended irrigation system, the way it already shows UniFi's. For Rain Bird
  zones, the controller's MAC address is used. This needs Home Assistant
  2026.9 or newer; on older versions a shared MAC address would merge the two
  devices, so nothing changes there.

## [2.4.0] - 2026-10-07

### Added

- **Resume a paused run from Apple Home.** When a run of all zones was paused
  on the controller (Rain Bird Extended 1.4's **Pause** button), the Irrigation
  System shows as off, and turning it on presses **Resume** instead of
  starting over, so it carries on where it stopped.

## [2.3.0] - 2026-10-07

### Added

- **The Irrigation System's switch uses the controller's own "run all zones".**
  When the controller has **Run all zones** and **Stop irrigation** buttons and
  an **Irrigating** sensor (Rain Bird Extended 1.2 and newer), turning the
  system on in Apple Home presses Run all zones, so the zones run in the order
  and with the cycle and soak set in the controller's options, and turning it
  off presses Stop irrigation. The system shows as running whenever the
  controller is irrigating, including its own programs and schedules, with the
  time left on the current zone. Without these entities, run all zones works
  as before. Turn it off with **Use the controller's run times and countdown**.

## [2.2.0] - 2026-10-06

### Added

- **Irrigation zones as separate accessories.** The new **Zone layout** choice
  replaces the **Zones as separate valves** switch and adds a third option:
  - **Irrigation System** (default) and **Separate valves** work as before.
  - **Separate accessories** publishes one accessory per zone, so each zone
    gets its own room, name and icon in Apple Home. A standalone irrigation
    system is published as a HomeKit bridge with the zones inside it (still
    one pairing code); in a HomeKit Bridge, each zone joins that bridge as an
    accessory of its own. Each zone keeps a stored accessory ID, so adding or
    removing zones doesn't disturb the others, and a zone shows No Response
    when its valve is unavailable.
  - One zone at a time, the pump, run times and controller countdowns work
    the same in every layout.

### Changed

- Entries with 2.1.0's **Zones as separate valves** switched on keep that
  layout and show it as **Separate valves** in the options.

## [2.1.0] - 2026-10-06

### Added

- **Irrigation zones as separate valves.** A new **Zones as separate valves**
  option publishes each zone as a numbered valve instead of zones inside an
  Irrigation System. It stays one accessory with one pairing code, standalone
  or in a HomeKit Bridge, and Apple Home can show each valve as its own tile
  (**Show as Separate Tiles**) so zones can go in different rooms. Run times,
  enabling zones, one zone at a time, the pump and controller countdowns work
  as before; there's no system switch to run every zone in turn.

## [2.0.0] - 2026-10-06

### Added

- **Add accessories to a HomeKit Bridge.** Instead of its own port and pairing
  code, an accessory can now join one of the bridges from Home Assistant's
  HomeKit Bridge integration, so it appears in a bridge you've already paired
  with no extra pairing. Choose **Publish as** when adding an accessory, or
  move an existing one under **Configure → Bridge, port and pairing code**.
  - The accessory's ID comes from the bridge's own storage, so Apple Home keeps
    its room, scenes and automations across restarts.
  - It is added before the bridge is announced at startup, rejoins when the
    bridge reloads, and is added or removed live when you change it, without
    restarting the bridge.
  - Repairs explain when the bridge also publishes the same entities (they
    would show up twice), when the bridge is deleted, disabled or switched to
    accessory mode, and when it already has HomeKit's maximum of 150
    accessories. Setup also warns about duplicates before you finish. When the
    bridge is enabled again or switched back, the accessory rejoins by itself.
  - A problem adding one of these accessories never stops the bridge itself
    from starting.
  - The **Paired** sensor shows whether the bridge is paired, and diagnostics
    show which bridge the accessory is in.
- **Stable instance IDs.** Every service and characteristic keeps a stored ID,
  using the same storage as the core HomeKit Bridge, so adding or removing
  zones, outlets, buttons or sensors no longer shifts the IDs Apple Home
  already knows. Accessories paired with an earlier version keep their current
  IDs.
- **No Response when unavailable.** Apple Home shows an accessory as not
  responding when every entity it mirrors is unavailable, the same as core
  HomeKit accessories.
- CI now also runs the tests against the oldest supported Home Assistant
  version (2025.3) and against the beta and development versions, so changes
  to core HomeKit show up before they're released. A new
  end-to-end test runs the real HAP servers and pairs with them using
  aiohomekit, the library behind Home Assistant's HomeKit Device integration.
  The tests pass on 2025.3 (the oldest supported version), 2026.2, 2026.10
  beta and 2026.11 dev.

### Changed

- HomeKit Extended now depends on Home Assistant's HomeKit Bridge integration
  and reuses its code for instance IDs. Nothing needs to be set up in it unless
  you want to add accessories to a bridge.

### Fixed

- On older Home Assistant versions (2025.3, for example) the suggested port
  and pairing code under **Connection** were left empty when adding an
  accessory. They're filled in on every version now.

## [1.5.0] - 2026-10-06

### Added

- **Accessory information follows the device.** Manufacturer, model, serial
  number and firmware left empty now use the details Home Assistant already has
  for the device the accessory represents, instead of "HomeKit Extended".
  - The device is the one picked during setup or, for existing accessories, the
    device of their entities.
  - Zone devices are followed up to their controller, so a Rain Bird irrigation
    system shows the controller's model (for example ARC8) and firmware.
  - When the device has no serial number, its MAC address is used.
  - The accessory information screen lists what each empty field will use.

### Changed

- Setup no longer copies the device's details into the accessory information
  fields. They stay empty and follow the device, so a firmware update on the
  device shows up in Apple Home without editing anything. Values typed in still
  take priority.

## [1.4.1] - 2026-10-06

### Fixed

- The run-times screen no longer says every zone runs "up to 3600 seconds; 0
  runs until stopped". It now lists which zones are set on the controller,
  with the controller's real limits (for Rain Bird, 1 minute to 24 hours in
  1-minute steps), and which zones are stored by HomeKit Extended.

## [1.4.0] - 2026-10-06

### Added

- **Controller run times and countdowns for irrigation and showers.** When a
  valve's device also has a run-time `number` and a time-remaining timestamp
  `sensor`, the zone uses them. This is the same pattern as core HomeKit's
  linked valve duration and end time, and
  [Rain Bird Extended](https://github.com/bisman-automations/ha-rainbird-extended)
  creates these for every Rain Bird zone.
  - A zone's run time in Apple Home shows and changes the controller's
    run-time entity, within its limits. A Rain Bird zone, for example, runs from
    1 minute to 24 hours in 1-minute steps.
  - The countdown comes from the controller's time-remaining sensor, and the
    controller ends each run itself, so this integration doesn't keep a timer
    that could disagree with it.
  - "Run all zones" moves on when the controller finishes each zone.
  - The run-times step and **Configure → Run times** write to the
    controller's entities for those zones.
  - Controller timers are on by default. Turn them off with **Use the
    controller's run times and countdown** under Entities.
- **Picking a controller finds its zones.** Picking a device during setup now
  also finds the entities on devices connected through it. For example, picking
  a Rain Bird controller selects all of its zone valves.

## [1.3.0] - 2026-10-06

### Added

- **Accessory information** can now be changed: the manufacturer, model,
  serial number and firmware that Apple Home shows under an accessory's details.
  - If you pick a device during setup, these are filled in from that device;
    firmware such as `v3.2.1-beta` becomes `3.2.1`.
  - Change them later under **Configure → Accessory information**. Changes
    apply right away, without pairing again.
  - Empty fields use the defaults: "HomeKit Extended", the accessory type, a
    unique ID and the integration's version.
  - HomeKit rules are checked: firmware must look like 1, 1.2 or 1.2.3; the
    serial number needs at least 2 characters; each field is limited to 64
    characters.
  - "HomeKit Certified" can't be changed. Apple shows Yes only for certified
    hardware.

## [1.2.0] - 2026-10-06

**Upgrading:**

- A Buttons accessory that uses a multi-button entity gets new buttons, so
  remove it from Apple Home and add it again: **Configure → Pairing → Reset
  pairing**.

### Added

- **Advertise without ID suffix** connection option. An accessory is
  discovered in Apple Home and Home Assistant as "Irrigation System" instead of
  "Irrigation System 8D111D". If another device on the network already uses that
  name, the suffix is kept. The option is off by default, and turning it on
  doesn't require pairing again.
- **Multi-button event entities are split.** Some integrations put a whole
  remote on one `event` entity, with event types like `button_1_single`,
  `button_2_hold` or `single_left`. Each physical button now becomes its own
  HomeKit button, worked out from the event types the entity reports.
  Single-button entities, including Hue's `short_release` and `long_press`,
  work as before.

### Fixed

- The minimum Home Assistant version is now 2025.3, which 1.1.0 already needed.
  HACS offered 1.1.0 to 2025.1 and 2025.2, where it failed to load.

## [1.1.0] - 2026-10-06

**Upgrading:**

- Existing accessories keep their pairing. Because their services gained new
  characteristics, Apple Home may show them as "No Response" until you remove
  and re-add them. You can do this from **Configure → Pairing → Reset pairing**.

### Added

- Six new accessory types:
  - Ceiling fan with light
  - Buttons and remotes from `event` entities (single, double and long press)
  - Multi-sensor
  - Air quality monitor
  - Power strip
  - Shower or faucet
- **Set up from a device.** Pick the device an accessory represents and its
  entities are filled in, and the accessory is named after it. The port and
  pairing code move into a collapsed **Connection** section and are chosen
  automatically.
- **Pairing QR code.** A notification shows a QR code to scan in Apple Home
  until the accessory is paired.
- **Manage accessories from Configure.** The menu has Entities, Run times, Port
  and pairing code, and Pairing, where you can show the QR code or reset
  pairing.
- **Device page.** Each accessory has a device in Home Assistant with a
  **Paired** sensor, plus downloadable diagnostics.
- **Irrigation, all native HomeKit behavior:**
  - Each zone has its own run time, and run times changed in Apple Home are
    saved.
  - Turning the system on runs every enabled zone in turn.
  - Zones turned off in Apple Home are skipped.
  - One zone at a time, on by default.
  - Optional pump or master valve, which turns off 5 seconds after the last
    zone.
  - A zone shows a fault when its valve is unavailable.
- Changing run times or enabled zones takes effect right away, without
  restarting the accessory.

### Changed

- Turning the Irrigation System off now closes only the zones that are running.
- Accessories now report "HomeKit Extended" as the manufacturer.

### Fixed

- When an accessory's port was already in use, Home Assistant marked the entry
  as failed instead of retrying it. The cleanup after a failed start crashed and
  hid the real error. The entry now shows "Retrying setup".
- The setup flow now also rejects ports used by the old `homekit_irrigation`
  and `homekit_air_purifier` integrations, or by anything else on the host.

## [1.0.0] - 2026-10-06

First stable release. It merges `homekit-air-purifier` and `homekit-irrigation` into a
single `homekit_extended` integration.

### Added

- The setup flow now starts with a menu where you pick the accessory type: an
  air purifier or an irrigation system.
- Both accessory types now share one HAP driver lifecycle, and the HomeKit
  address is advertised on the network interfaces configured in Home Assistant.
- Irrigation zones now close automatically when their HomeKit run time ends.
- The pairing code is randomly generated, and the setup flow rejects codes the
  HomeKit spec forbids, including the old default `123-45-678`.
- The setup flow suggests a free port and catches port conflicts with other
  HomeKit Extended accessories and with HomeKit Bridge entries.
- Removing an entry now deletes its stored pairing state.
- Added a test suite, plus hassfest, HACS, ruff and pytest checks in CI.
- Added the HomeKit Extended icon, shown in Home Assistant 2026.3 and later, and an
  "Open in HACS" button in the README.

### Changed

- Irrigation remaining time is now calculated when HomeKit reads it, instead of
  being pushed every second.
- Run times are now capped at HomeKit's maximum of 3600 seconds.
- Valves are now picked with an entity selector, and zone names follow the
  valve's friendly name in Home Assistant.
- Accessory names now come from the integration entry's title.

### Fixed

- Irrigation setup no longer breaks when no valve entities exist yet.
- Clearing an optional air purifier sensor in the options now removes it.

[3.3.1]: https://github.com/bisman-automations/ha-homekit-extended/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v3.2.4...v3.3.0
[3.2.4]: https://github.com/bisman-automations/ha-homekit-extended/compare/v3.2.3...v3.2.4
[3.2.3]: https://github.com/bisman-automations/ha-homekit-extended/compare/v3.2.2...v3.2.3
[3.2.2]: https://github.com/bisman-automations/ha-homekit-extended/compare/v3.2.1...v3.2.2
[3.2.1]: https://github.com/bisman-automations/ha-homekit-extended/compare/v3.2.0...v3.2.1
[3.2.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v3.1.0...v3.2.0
[3.1.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v3.0.1...v3.1.0
[3.0.1]: https://github.com/bisman-automations/ha-homekit-extended/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.6.1...v3.0.0
[2.6.1]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.6.0...v2.6.1
[2.6.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.5.3...v2.6.0
[2.5.3]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.5.2...v2.5.3
[2.5.2]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.5.1...v2.5.2
[2.5.1]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v1.5.0...v2.0.0
[1.5.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/bisman-automations/ha-homekit-extended/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/bisman-automations/ha-homekit-extended/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/bisman-automations/ha-homekit-extended/releases/tag/v1.0.0
