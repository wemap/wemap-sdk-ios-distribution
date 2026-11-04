# Change Log

The Wemap SDKs for iOS. Each section is the notes of the [release](https://github.com/wemap/wemap-sdk-ios-distribution/releases)
with the same tag. The sample apps keep their own log, in
[wemap-sdk-sample-apps-ios](https://github.com/wemap/wemap-sdk-sample-apps-ios).

---

## [1.0.0-beta.2](https://github.com/wemap/wemap-sdk-ios-distribution/releases/tag/1.0.0-beta.2)

### Breaking changes

**Coming from `1.0.0-beta.1`, these stop your project compiling; the
[migration guide](https://developers.getwemap.com/docs/ios-native/1.x/migration-v1) covers each one.**

* SDKs: iOS 15.5 or later is required, raised from 15.0 with MapLibre 7
* SDKs: CocoaPods is no longer supported, `1.0.0-beta.1` is the last pod — install through Swift Package Manager
* SDKs: every public `Bool` reads as a statement about what owns it, see *Migrating to v1*
  * Core: `SessionConfig`'s `itineraryRecalculationEnabled`, `userLocationProjectionOnItineraryEnabled` and
    `userLocationProjectionOnGraphEnabled` → `isItineraryRecalculationEnabled`,
    `isUserLocationProjectionOnItineraryEnabled` and `isUserLocationProjectionOnGraphEnabled`
  * Core: `SessionConfig.InternalConfig.includeProjectionDistanceIntoAccuracy` →
    `includesProjectionDistanceIntoAccuracy`
  * Core: `NavigationOptions.stopWhenArrivedAtDestination` → `stopsWhenArrivedAtDestination`
  * Core: `SimulationOptions.inLoop` → `repeats`, `restartDelay` → `repeatDelay`, `simulateAttitude` →
    `simulatesAttitude`
  * Core: `UseTags.active` → `isActive`, `clickable` → `isClickable`
  * Map: `MapViewConfig.switchLevelsAutomaticallyOnUserMovements` → `switchesLevelsAutomaticallyOnUserMovements`
  * Map: `UserLocationViewStyles.pulseEnabled` → `isPulseEnabled`
  * GeoAR: `GeoARViewConfig.InternalConfig.visualDebuggingEnabled` → `isVisualDebuggingEnabled`
  * Pos(VPS): `VPSControllerConfig.useGrayscaleImageForVPS` → `usesGrayscaleImageForVPS`, `useJPGImageForVPS` →
    `usesJPGImageForVPS`
  * Pos(VPS): `UserLocalizationUpdate.backgroundScan` → `isFromBackgroundScan`
* Core: `PointOfInterestManaging.filterByTag(_:)`, `filterByTags(_:matchMode:)`, `removeFilters()` and
  `TagMatchMode` removed — use `tagFilter`, see *Migrating to v1*
* Map: `MapView.mapView(_:didChange:animated:)` removed — `zoomWhileFollowing` is now applied by
  `setUserTrackingMode(_:animated:completionHandler:)`
* Map+GeoAR: `addPOI(_:)`, `addPOIs(_:)`, `removePOI(_:)` and `removePOIs(_:)` are on
  `ARPointOfInterestManaging` only — the map never drew custom POIs, and reported success anyway

### Added

* SDKs: the SDKs send usage analytics to Wemap — opt out with `SessionConfig.isAnalyticsEnabled`
* SDKs: a privacy manifest (`PrivacyInfo.xcprivacy`) in every framework, declaring the data sent to Wemap
  and the required-reason APIs used
* Docs: *Declaring App Privacy Details*, what to declare in App Store Connect for the data the SDKs send to Wemap
* Core: `PointOfInterest.creationDate` and `PointOfInterest.modificationDate`, when the POI was created and last
  edited on the Wemap platform
* Core: `PointOfInterestManaging.tagFilter`, one `PointOfInterestTagFilter` combining tags with nested `all` and
  `any`, which replaces the previous one and also applies to POIs added later; a selected POI stays drawn whatever
  the filter
* Core: `Tag.isFeatured`, whether the map's editor features the tag
* Core: `PointOfInterestManaging.visibilityUpdates` and `getVisiblePOIs()` — the POIs shown, minus those hidden
  or filtered out, each time that set changes
* Pos(VPS): `VPSARKitLocationSourceError.cameraAccessDenied`, reported on `errors` when the source runs without
  camera access — the source stays stopped, and `start()` works once the user grants access

### Changed

* Core: itineraries are requested from `routing.getwemap.com` — an app that restricts outgoing hosts must allow it
* Core+Pos(VPS): VPS requires an HTTPS endpoint — on a map without one, `isVPSEnabled` is `false` and
  `VPSARKitLocationSource` throws `noVPSEndpoint`

### Fixed

* Map: applying a `tagFilter` took twice as long as lifting one — it now updates the map's POIs once
* Map: after a level switch, the user location indicator took up to a second to show whether the user is on the
  displayed level, and kept the old styling while no new position arrived — it now updates at once
* Pos(VPS): `distanceToVPSCoverage(from:)` no longer reports a point inside the VPS coverage as outside it when
  the coverage has overlapping areas
* Map: a building that lists one level id twice offered that level twice in `Building.levels`, so stepping
  `activeLevelIndex` could land on the same floor — each id now appears once
* Map: VoiceOver could not reach views added on top of a `MapView` — a levels rail or itinerary form attached
  into it, or an app's own buttons; it now reads them after the map's own controls
* Core: itineraries, navigation and POI distances are computed for the session's map again, with its routing
  rules and settings, instead of as if no map were given
* Pos(VPS): an escalator detected without position extrapolation is reported once, as `notPositioning` with
  reason `conveyingDetected`, instead of being followed a frame later by `notPositioning` with reason `none`
* Map: starting a navigation, or following the user, from a map zoomed out below `zoomWhileFollowing` no longer
  leaves the user location indicator over the wrong place until the map is touched
* Map: releasing a `MapView` while its points of interest are still downloading no longer crashes the app
* Map: a location source error such as a failed VPS coverage download no longer hides the user location
  indicator and stops following the user, as if location permission had been denied
* Core: a very long itinerary, such as a 700 km walk, took seconds to arrive after the routing response — about
  7.5 s on an iPhone 12 Pro — and froze the app for as long when created on the main thread
* GeoAR: starting AR navigation on a very long itinerary blocked the app for a third of a second, and walking it
  kept the main thread busy every second
* Core: on an offline map, an itinerary between two points on the same stretch of path went to the end of that
  stretch and back — a destination a few meters away could get a route hundreds of meters long, or none at all on a
  one-way path; distances to such destinations were inflated the same way

### Security

* SDKs: verbose logging no longer prints the livemap access token

### Dependencies

* Core
  * Turf 4.0.0 -> 4.1.0
* Map
  * MapLibre 6.30.0 -> 7.0.0
