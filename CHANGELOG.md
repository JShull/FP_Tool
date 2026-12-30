# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.5] - 2026-12-30

### Fixed

- Water and bean trigger callbacks now read contacts without writing particle structs back. Unity removes particles when they leave a receiver. This prevents corrupt lifetimes, velocities and renderer bounds seen in Unity 6000.7.0f1.
- Extended Play Mode coverage for native exit removal, overlapping receivers and bounded particle data.

## [0.6.4] - 2026-11-06

### [0.6.4] Added

- Toaster Rigidbody enter/exit events with collider-owned body references retained
  for departure, compound/overlapping-region deduplication, documentation, and tests.

- Destination-transfer regions and a bread/final-surface receiver interface for
  jar-to-tool-to-destination workflows, partial acceptance, automatic tool reset,
  source metadata snapshots, and contact/received events with regression tests.
- Finite jar contents with interface-driven reverse-trigger extraction into tools,
  content identity/portion metadata, entry/exit/transfer events, optional existing
  tip-controller pouring, and a bottom-anchored normalized fill mesh visual.
- Example spoon/knife receiver, custom receiver contract, setup documentation, and
  Edit Mode/Play Mode tests for jar transfer, contact tracking, pouring, and visuals.
- Fillable cups with three classified particle inputs, a single shared volume,
  sticky Mixed state, generic/typed/mixed full and empty events, reset to None,
  and finite pouring through the existing tip controller.
- 2026-11-08: Electric kettle with timed heating, retained hot/cold water and timed
  cooling, volume/temperature/condition events, and finite-volume tipped pouring.
- Kettle target support in the existing water particle refill region, setup notes,
  and Edit Mode/Play Mode regression coverage.
- Coffee maker `OnCupRemoved` departure event for idle and brewing visual feedback,
  alongside the existing cup-arrival and missing-cup events.
- Coffee maker `OnEnoughWater` / `OnWaterFull` threshold events with initial-supply
  notification and independent re-arming, particle-based water inlet receivers,
  and a documented stationary Water Refill sample.
- Coffee maker `OnEnoughBeans` and `OnBeansFull` threshold events, initial-supply
  notification, independent re-arming after consumption/depletion, and regression tests.
- Coffee maker `OnCupPresent` arrival event, re-armed after removal, for both the
  configured cup region and existing manual detectors.
- `FP_EquipmentToaster` with a normalized toast setting, timed heat transfer to
  contained energy-reactive items, entry/exit, start/toasting/progress/finish/cancel
  events, empty-slot rejection, and break/repair commands.
- `FP_ToasterContainmentVolume` with trigger enter/exit tracking, child and compound
  colliders, overlapping slot volumes, and disabled/destroyed contact cleanup.
- Toaster setup documentation and Edit Mode/Play Mode coverage.

### [0.6.4] Changed

- Jar fill visuals now support signed local-axis scale weights and matching edge
  anchoring for adjustable removal/squeezing; existing Y/bottom behavior remains the default.

- Jar/tool/destination food classification now supports Type1, Type2, Type3, and
  sticky Mixed with typed filled/empty, mixed, and type-change events. Content IDs
  remain metadata; destination ID filters and one-ID-only acceptance are removed.
  Receiver mixtures reset to None when empty; existing jars default to Type1.

- Full cups now evaluate incoming liquid types even at capacity: a different type
  triggers Mixed/MixedFilled without increasing volume or repeating generic fill events.
- Water particle triggers classify cup inputs, and the shared fill region can
  target cups as well as coffee makers/kettles. Existing water targets retain their behavior.
- `FP_TipParticlePour` accepts an optional supply gate; standalone bean pouring
  remains allowed by default.
- Coffee maker supply shortages now publish existing `OnNoBeans` / `OnNoWater`
  events after brew completion/cancellation when the next recipe is unavailable,
  without another start attempt. Mid-brew refills clear pending notifications;
  idle depletion reports once when a threshold is crossed downward.
- Package version updated to `0.6.4`.
- `FP_EquipmentTickableBase.Tick` is virtual so timed equipment can transfer heat
  for the final partial tick before completing. Existing base behavior is preserved.

## [0.6.3] - 2026-11-06

### [0.6.3] Added

- Tip-controlled bean particle pouring, hopper particle-trigger receivers, and a
  documented `Samples/BeanPour/FP_BeanPourPrototype.prefab` with wired references.
- `FP_Cup` and `FP_CupRegion` for automatic coffee-maker cup detection, a referenced
  region used only when Require Cup is enabled, compound cup colliders, and
  stationary-cup/lifecycle handling with Edit Mode and Play Mode tests.
- `FP_EquipmentCoffeeMaker` with timed brewing, beans/water quantities and refills,
  optional cup gating, start/brewing/progress/finish/cancel/shortage/condition events,
  existing command support, and Edit Mode/Play Mode tests.
- `FP_EquipmentScale`, `FP_WeightedItem`, and `FP_ScaleContainmentVolume` for
  event-driven multi-item weight totals, compound colliders, overlapping volumes,
  and contact cleanup. Uses existing equipment commands without a tick dependency.
- `FP_ScaleDisplay` TextMeshPro binding, scale setup documentation, and Edit Mode tests.
- A scale creation menu with a wired world-space UI panel, plus a Play Mode
  physics/display integration test.

### [0.6.3] Changed

- Sink tests use direct lifecycle invocation to avoid Unity 6.6 Edit Mode
  `SendMessage` assertions.

## [0.6.2] - 2026-10-26

### [0.6.2] Added

- `FP_EquipmentSink` with independent hot/cold knobs, flow and condition events,
  existing equipment commands, explicit liquid/item fill state, and Edit Mode tests.

## [0.6.2] - 2026-06-04

### 0.6.2 Added

- [@JShull](https://github.com/jshull)
  - License Updates

## [0.6.1] - 2026-03-24

### 0.6.1 Changed

- [@JShull](https://github.com/jshull)
  - FP_PanMove.cs
    - Updated `DeactivateToolFromUI()` to override the base implementation for Unity 6.4 compatibility

## [0.6.0] - 2026-02-02

### 0.6.0 Added

- [@JShull](https://github.com/jshull)
  - Samples Updated to include SamplesEquip
  - FP_EnergyReactiveItem.cs
    - Allows a way to pass information from our equipment to something that might want to know based on trigger collision enter/exit

## [0.5.0] - 2026-01-27

### 0.5.0 Added

- [@JShull](https://github.com/jshull)
  - FP_EquipmentBase.cs
  - FP_EquipmentData.cs
  - FP_EquipmentMicrowave.cs
  - FP_EquipmentTickableBase.cs
    - Equipment Concept Added that relies on the FP_TickSystem as well as harnessing a binder architecture

### 0.5.0 Modified

- [@JShull](https://github.com/jshull)
  - FPToolUtility.cs
    - Interface/enums to support Equipment

## [0.4.0] - 2025-07-01

### 0.4.0 Added

- [@JShull](https://github.com/jshull)
  - FP Installer Support

## [0.1.0] - 2025-03-28

### 0.1.0 Added

- [@JShull](https://github.com/jshull)
  - Moved all test files to a Unity Package Distribution
  - Setup the ChangeLog.md

### 0.1.0 Changed

- None... yet

### 0.1.0 Fixed

- Setup the contents to align with Unity naming conventions

### 0.1.0 Removed

- None... yet
