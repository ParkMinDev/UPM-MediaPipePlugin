# Changelog

## [0.5.6] - 2026-12-21

### Changed
- Require UGUI 16.3.2.

## [0.5.5] - 2026-12-03

### Changed
- Align exact package dependencies to UGUI 16.3.1, Foundation 12.0.2.

## [0.5.4] - 2026-10-31

### Changed
- Align the exact UGUI dependency to 16.3.0 for optional-Canvas UIActivator support and inspector utilities.

## [0.5.3] - 2026-10-31

### Changed
- Align the exact UGUI dependency to 16.2.0, including ContentSizeFitter2 and its Unity UI 2.6.0 requirement.

## [0.5.2] - 2026-10-27

### Changed
- Align exact dependencies to ugui 16.1.2, foundation 12.0.1. No runtime code changes.

## [0.5.1] - 2026-10-26

### Changed
- Align exact dependencies to Foundation 12.0.0 and UGUI 16.1.1. No runtime code changes.

## [0.5.0] - 2026-10-19

### Added
- Added SkeletonAngleView and per-angle options to create and reuse child AngleGraphics for configured landmark triplets.
- Added SkeletonLandmarkAnchor for positioning arbitrary UI targets relative to tracked landmarks, with matching display rotation, mirroring and confidence thresholds.
- Added configurable hidden landmarks and exposed the generated angle graphics for external label composition.

### Changed
- Replaced fixed skeleton sizes with smoothed torso-relative joint and connection sizes, configurable limits and simplified Inspector sections.
- Declared UGUI 16.1.0, which provides the AngleGraphic and AngleGraphicOptions APIs used by the new runtime assembly reference.

## [0.4.0] - 2026-10-04

### Changed
- Breaking: moved namespaces and assembly names from `ParkMinPackages.MediaPipePlugin` to `ParkMinDev.UPM.MediaPipePlugin` while preserving namespace suffixes and asset GUIDs.
- Updated package references, assembly friend declarations, serialized type identifiers, and final dependency versions.
- Added previous type-location metadata where applicable and preserved existing MovedFrom history.

## [0.3.7] - 2026-10-04

### Changed
- Updated the NativeRuntime Git URL to MediaPipeNativeRuntime and synchronized its dependency version to 0.1.6.

## [0.3.6] - 2026-10-04

### Changed
- Updated NativeRuntime package discovery and dependency metadata to `com.parkmindev.mediapipenativeruntime.upm` version 0.1.5.

## [0.3.5] - 2026-10-04

### Changed
- Standardized package identity and display name as `com.parkmindev.upm.mediapipeplugin` / `ParkMinDev.UPM.MediaPipePlugin`.
- Synchronized own-package dependency versions for this release; C# namespaces and assembly names remain unchanged.

## [0.3.4] - 2026-10-04

### Changed
- Updated the native runtime dependency to 0.1.3 and its Git package path to /UPM.
- Updated native runtime installation documentation without changing runtime APIs.

## [0.3.3] - 2026-10-04

### Changed
- Renamed the repository to UPM-MediaPipePlugin and updated repository links without changing the Unity package identity, namespaces, assemblies, or asset GUIDs.
- Updated ParkMin dependency repository URLs and synchronized their final release versions in parkmin-upm.json.

## [0.3.2] - 2026-10-04

### Changed
- Moved repository links and dependency URLs to ParkMinDev while preserving the package identity.
- Replaced repository dependency metadata with parkmin-upm.json and aligned ParkMin dependency release versions.

## [0.3.1] - 2026-10-01

### Fixed
- Aligned ParkMin dependency declarations with the release versions: com.parkminpackages.foundation 10.1.2.

## [0.3.0] - 2026-09-17

### Changed
- Moved VideoSkeletonRunner serialization into the reusable VideoSkeletonRunner.Setting type.
- Constructed each VideoSkeletonRunner with independent runtime state while copying configuration from its Setting.
- Added inspector support for serialized VideoSkeletonRunner.Setting fields.

## [0.2.1] - 2026-09-12

### Fixed
- Released VideoSkeletonRunner subscriptions and owned frame textures without stopping the injected VideoPlayer during disposal.
- Destroyed the owned WebCamTexture during disposal without querying playback state or calling Stop; explicit Close behavior is unchanged.

## [0.2.0] - 2026-08-30

- Added native Pose Landmarker bindings for image and video inference.
- Added project settings, model importing, model loading, and build-time model inclusion.
- Added reusable Skeleton, SkeletonCollection, landmark, and pose result APIs.
- Added image, video, and web camera Skeleton runners and source utilities.
- Added Skeleton, video, and web camera UGUI views with rotation, mirroring, and aspect-ratio support.
- Added largest-person and center-nearest Skeleton selectors.
- Added Foundation, R3, UniTask, UGUI, and Unity Video dependency declarations.

## [0.1.0] - 2026-08-27

- Added the initial Unity package structure.
- Added Runtime and Editor assembly definitions.
- Added the ParkMinPackages native runtime dependency declaration.
- Configured the native runtime dependency to install from its `UPMPackage` subdirectory.
