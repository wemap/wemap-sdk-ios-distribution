# Change Log

The Wemap SDKs for iOS. Each section is the notes of the [release](https://github.com/wemap/wemap-sdk-ios-distribution/releases)
with the same tag. The sample apps keep their own log, in
[wemap-sdk-sample-apps-ios](https://github.com/wemap/wemap-sdk-sample-apps-ios).

---

## [1.1.0](https://github.com/wemap/wemap-sdk-ios-distribution/releases/tag/1.1.0)

### Added

* Map: `MapPointOfInterestManaging` highlights several POIs at once in the map style's highlighted layers, with
  `highlightPOIs`, `unhighlightPOIs`, `unhighlightAllPOIs()` and `getHighlightedPOIs()`
* Map: a collection of POIs gives its `coordinateBounds`, to frame them on the map
* Core+Map: `PackdataServicing.startPackdataDownload()` returns an `OperationHandle` that reports the bytes received
  and the size of a packdata download, gives the `Packdata` and cancels the download

### Changed

* Core: a map loads up to 2000 of its POIs instead of 1000

### Fixed

* Map: two downloads of one map's packdata that end at the same time no longer fail one another
* Map: a touch on a view laid inside the map view, a widget's card included, no longer pans or zooms the map,
  selects the POI drawn under it or reports a touch on the map; a view meant to let the map's gestures through
  sets `isUserInteractionEnabled` to `false`
* Map: the room of a POI is drawn as selected as soon as the POI is selected, not at the next level change
* Map: the room of a selected, hidden or filtered-out POI stays drawn after a level change

## [1.0.0](https://github.com/wemap/wemap-sdk-ios-distribution/releases/tag/1.0.0)

### Breaking changes

* SDKs: `Itinerary`, `Leg`, `Destination`, `CoordinateWithItineraryInfo`, `PointOfInterestWithItineraryInfo`,
  `Packdata`, `Segment`, `LegSegment`, `Heading` and `Step.Direction(fromAngle:)` can no longer be
  created outside the SDK; build an itinerary from your own map with `Itinerary(origin:destination:segments:)`
* Core: `CoordinateSpan` is no longer public
* Core: `PointOfInterestType`, `Incline`, `Step.Direction` and `TravelMode.Preference` are no longer
  `RawRepresentable`; `init(rawValue:)` is non-failable and maps a value the SDK does not know to `.unknown`
* SDKs: a request a Wemap backend answers with a failed HTTP status throws
  `WemapError.requestFailed(statusCode:reason:)` instead of `URLError(.badServerResponse)`
* SDKs: conforming your own type to a manager, service or provider protocol such as `PointOfInterestManaging` is
  not supported; these protocols may gain requirements in a 1.x minor release
* Pos(VPS): `VPSARKitLocationSourceError.tiltTooHigh` is gone from `errors`, where it was reported on every
  rejected camera frame; `scanIssue` / `scanIssues` report `ScanIssue.devicePointedTooLow` while a foreground scan
  points too low, and `ScanIssue.none` once it no longer does. `errors` carries events only, one value per failure. Seen
  as an `NSError`, `failedToCalculateDistanceToVPSCoverage` is now code 7 and `cameraAccessDenied` code 8
* Core: a `LocationSource` of your own implements `startUpdating(delegate:)` and `stopUpdating()`, which the SDK calls,
  reports to the `LocationSourceDelegate` passed to `startUpdating` instead of a `delegate` property the SDK sets, with
  `didUpdate(coordinate:)`, `didUpdate(attitude:)` and `didFail(with:)`, and names the `coreSession` it reports to; what
  it reports is projected on the itinerary or the graph like the SDK's own sources, and the SDK keeps `isStarted`. Apps
  keep calling `start()` and `stop()` and reading `coordinates`, `attitudes` and `errors`, now provided by the SDK for
  every source. `isAvailable` is no longer a protocol requirement; each source keeps its own
* Core: `Segment` and `LegSegment` are structs whose properties are read-only, and a `LegSegment` is no longer a
  `Segment`; read its distance, levels and bearing from `segment`
* SDKs: the models are no longer `Codable`: `Itinerary`, `Leg`, `Step`, `Destination`, `ItineraryInfo`,
  `PointOfInterest`, `PaginationContainer`, `Category`, `Tag`, `UseTags`, `Coordinate`, `Attitude`, `TravelMode`,
  `Step.Kind`, `Step.Direction`, `Incline`, `PointOfInterestType`, `ItinerarySearchRules`, `Level` and `Packdata`
* SDKs: `CLLocationCoordinate2D`, `simd_quatd` and `simd_float3x3` no longer conform to `Codable`
* Core: `PointOfInterest.externalData` is the raw JSON `String?` instead of Turf's `JSONValue`
* Core: `NavigationError.failedToRetriveUserLocation` is renamed `failedToRetrieveUserLocation`, and
  `NavigationError.unknown(error:)`, which the SDK never threw, is removed
* Pos(VPS): `GeoJsonItinerary` and `Itinerary.toGeoJsonItinerary()` are no longer public; use
  `Itinerary(origin:destination:segments:transitMode:)`
* Pos(VPS): `VPSARKitLocationSource.cameraTrackingStates` emits `ARCamera.TrackingState` instead of
  `ARCamera`
* SDKs: `Bundle.core`, `.map`, `.mapLibre`, `.geoAR` and `.positioningVPSARKit`, and the `version`, `build`, `name`
  and `displayName` the SDK added to every `Bundle`, are removed; read the SDKs' version from
  `WemapSDKs.version`
* SDKs: the SDK no longer adds public members or conformances to Apple, MapLibre and Turf types:
  `CLLocationCoordinate2D: Hashable`, `MLNCoordinateBounds: Equatable, Hashable` and `span`,
  `MLNUserTrackingMode.isFollowing`, `UIInterfaceOrientation.description`, the `CLLocation` initializers, `copy(…)`,
  `hasAltitude` and `hasDirection`, `BoundingBox.center` and `toCoordinateBounds()`, and the `Double3` and
  `Quaternion` math helpers
* Core: the `Float3`, `MatD4x4` and `QuaternionF` typealiases and `Logger.logInit`, `logDeinit` and `logFun` are no
  longer public
* Map: `MapView` no longer conforms to `MLNMapViewDelegate`; set `mapLibreDelegate` instead of overriding its
  delegate methods in a subclass
* Pos(GPS): `GPSLocationSource` is `final` and no longer conforms to `CLLocationManagerDelegate`
* Pos(GPS): `GPSLocationSource` is no longer an `NSObject`, so it is no longer `Equatable` or `Hashable`;
  compare instances with `===`
* Core: two `Itinerary` instances are equal only when they are the same instance, so removing an itinerary from the
  map needs the instance you added
* GeoAR: `ShaderTypes.h`'s `BufferIndices`, `TextureIndices`, `VertexAttributes` and `k*` constants are no longer
  public
* Core: recalculation and projection onto the itinerary are options of each navigation:
  `NavigationOptions.recalculation` (`RecalculationOptions.disabled` turns it off) and `projection`
  replace the two `SessionConfig` flags, and `userPositionThreshold` and `navigationRecalculationTimeInterval` are
  `RecalculationOptions.indoorOffRouteDistance` and `minimumInterval`
* Map: the automatic level switch and the stale timeout are settable `UserLocationManager` properties,
  `switchesLevelsAutomatically` and `staleStateTimeout`, applied from the next fix, so they can follow a location
  source swapped at runtime; `MapViewConfig` is no longer public, and `MapView`, `configure(with:)` and the SwiftUI
  `Map` take no `config`
* GeoAR: how the AR view draws a navigation is an `ARNavigationStyle` set on `ARNavigationManaging.style`, which can
  change at any time and applies to the navigation already shown; `navigationVisibilityDistance` is
  `visibilityDistance`, the arrow's `xPercentageOfView` and `yPercentageOfView` are `horizontalPosition` and
  `verticalPosition`, `GeoARViewConfig` is no longer public, and `GeoARView`, `configure(with:)` and the SwiftUI
  `GeoAR` take no `config`
* SDKs: public names match the Android SDK: `Coordinate.direction(to:)` and `coordinate(at:facing:)` are
  `bearing(to:)` and `destination(distance:bearing:)`, `Segment.direction` is `bearing`, `Attitude.copy(…)` is
  `with(…)`, `Step.Kind.exitRondabout` is `exitRoundabout`, `getAllPOIs()` is `getPOIs()`,
  `MapView.zoomWhileFollowing` is `zoomWhileTracking`, `UserLocationViewStyles.outOfActiveLevelOpacity` is
  `outOfActiveLevelAlpha`, and `MapProxy.visibleCoordinateBounds` is `visibleBounds`
* Pos(VPS): `VPSControllerConfig.cameraImageMaxSizeSmallerSide` is an `Int`, and a camera image that cannot
  be encoded is reported as `VPSARKitLocationSourceError.unknown(cause:)`; `failedToConvertUIImageToData` is
  removed
* SDKs: `GPSLocationSource.session` and `SimulatorLocationSource.session` are no longer public
* Core: how the user's location is projected onto a route is a `ProjectionOptions` — `NavigationOptions.projection`
  for the itinerary, and `SessionConfig.graphProjection`, which replaces `isUserLocationProjectionOnGraphEnabled`,
  for the venue's graph
* Core: `Coordinate`'s `==` is exact, so a `Set` or `Dictionary` of coordinates finds every one it holds; compare
  within a tolerance with `isApproximatelyEqual(to:)`
* Map: the SwiftUI `Map` binds a `MapCameraPosition` with `cameraPosition(_:)` in place of `camera(_:frequency:)`
  and `userTrackingMode(_:)`, and `initialCamera(_:)` is `initialCameraPosition(_:)`
* Map: `MapCameraState` equality is exact rather than tolerant

### Added

* Core: `RecalculationOptions.outdoorOffRouteDistance`, the distance beyond which an outdoor user is off route,
  50 meters by default as before
* GeoAR: `GeoARView` is `open`, so an app can subclass it as it can `MapView`
* Core: `PointOfInterest.ExtraMedia(type:url:)`, for a point of interest created in code
* Core: `WemapSDKs.version`, the SDKs' release version with its pre-release suffix
* Core: `DirectionsServiceError` is `Hashable`
* Map: `BuildingError`, emitted on `BuildingManager.errors` for a building with invalid data
* Map: `Map.onCameraChange(frequency:_:)` delivers the camera; a camera position written inside `withAnimation`
  moves the camera animated
* Map: `MapCameraState` is `Hashable` and `Codable`, so a camera can be saved and restored
* SDKs: the *What v1 Covers* guide says what every 1.x release keeps, what a minor release may add, and which
  `Info.plist` keys each framework needs

### Changed

* SDKs: a 1.x minor release may raise the minimum Xcode and Swift, and its CHANGELOG says so; a patch release never
  does, and iOS 15.5 stays the minimum until 2.0
* SDKs: every public stream finishes when its owner is deallocated — a view, a manager or a location source —
  and the location streams `coordinates`, `attitudes` and `errors` when the session is
* SDKs: `focusedBuildings`, `UserLocationManager.locationStates`, `MapView.cameraStates(frequency:)` and
  `VPSARKitLocationSource.cameraTrackingStates` replay the current value to a new consumer
* SDKs: a state stream delivers only its newest value to a consumer that falls behind; `visibilityUpdates` and
  `navigationInfoUpdates` keep the 8 most recent for it
* SDKs: `coordinates` and `attitudes` no longer replay the last value of a location source that has stopped or
  been replaced
* Core: the user's location is projected onto the itinerary or the graph only within a maximum distance, 15 meters
  indoors and 50 outdoors by default (`ProjectionOptions.indoorMaxDistance` and `outdoorMaxDistance`); beyond it the
  user indicator leaves the route, a location the itinerary does not project is tried on the graph, and the
  navigation info counts the distance between the user and the itinerary
* Pos(VPS): `VPSARKitLocationSource.forceUpdatePosition` is no longer deprecated and stays supported
* SDKs: analytics stays on by default for the whole 1.x line; set `isAnalyticsEnabled` to `false` to turn it off
* SDKs: any public enum but `LoadPhase` and `Levels` may gain a case in a 1.x minor release; switch over one with
  `@unknown default`
* Core: `LoadPhase` and `Levels` are `@frozen`, so a `switch` over either needs no `@unknown default`
* Pos(VPS): a minimum inclination angle below 50°, a `backgroundScanTimeInterval` below 10 s or a
  `backgroundScanFailureResetThreshold` above 20, from `VPSControllerConfig` or the map, is moved to that bound and
  logged
* Pos(VPS)+GeoAR: `cameraImageMaxSizeSmallerSide`, `jpgImageCompressionQuality`, the static detector's
  `windowDuration` and `visibilityDistance`, from the config or the map, are held to the range their documentation
  states, with a moved value logged
* SDKs: an out-of-range VPS distance threshold, tracking delay, location accuracy, conveyor buffer or exclusion,
  static geofence radius, AR arrow placement or `zoomWhileFollowing` is held to the range its documentation
  states, and a `notPositioningDistanceThreshold` below `degradedDistanceThreshold` is raised to it; a moved value
  is logged
* Map: tapping a POI recenters on it without changing the zoom, and `selectPOI` or `centerToPOI` without a `zoom`
  zooms in to 18 only when the map is further out, never out
* Core: `ItineraryProviding.itineraries` throws `DirectionsServiceError.noItinerariesFound` instead of returning an
  empty array
* Map+GeoAR: reading a `MapView` or `GeoARView` manager before a session is set says so ("before a session was
  set") instead of pointing to `awaitLoaded()`
* SDKs: the release zips no longer carry the frameworks' dSYMs, so crash reporters show the SDKs' frames as addresses
  and an App Store upload warns about their missing symbols; send the crash report to
  [Wemap](https://getwemap.com/contact) to have them symbolicated

### Fixed

* GeoAR: the AR navigation's directional arrow sometimes did not show, or sat off its place on the screen, when
  the AR view opened on a navigation already started
* GeoAR: without VPS, points of interest and the navigation sat off what they mark in the camera image, the more so
  toward the screen's edges
* GeoAR: after switching from VPS to another location source, the camera image could be stretched and points of
  interest sat off what they mark
* SDKs: `computeItineraries`, `sortPOIsByGraphDistance`, `sortPOIsByDuration` and the `ItineraryProviding` calls
  could wait indefinitely for a slow route; they now fail with `WemapError.timeout` after 30 seconds, or on an
  offline map once a computation longer than that ends. `startNavigation(timeout:)` no longer counts the wait for
  the user's location, and a `timeout` above 60 seconds is no longer cut short at 60. Every other request now fails
  after 20 seconds without data, down from 60, and a silent VPS backend is reported as `connectionTimeout`
* Core: stopping a navigation while it is being recalculated no longer emits a
  `NavigationError.failedToRecalculateNavigation` on `errors`
* SDKs: `startNavigation` with no origin no longer crashes when its session is torn down before the user's location
  arrives, and throws `CancellationError` when its task is cancelled while waiting for it
* Map: `cameraStates(frequency: .continuous)` never delivered the camera the map came to rest on
* GeoAR: `ARLocationManager.errors` missed the errors reported while no location source was set
* Pos(VPS): an itinerary assigned to `VPSARKitLocationSource` from your own segments projects the user's
  position onto it and detects escalators and elevators again
* Core: a response naming a POI type, travel mode, step direction or graph incline the SDK does not know no longer
  fails; the value reads as `.unknown`
* Core: offline routing no longer fails when its rules file holds a rule action the SDK does not know; that rule is
  skipped
* GeoAR: the AR navigation's directional arrow sometimes never appeared when navigation started with the user
  standing still
* Core: two `CLLocation`s in the app compared equal whenever their coordinate and altitude matched; they compare
  by identity again, as Apple's do
* Map: one building with invalid data no longer hides every building around it; it is shown on its level closest
  to 0, or left out when it has no levels, and reported on `BuildingManager.errors`
* Pos(VPS): walking through an elevator or escalator area could be taken for a conveyor ride; only a user
  standing still in it is
* SDKs: a `.never` or negative `pointsOfInterestLoadingTimeout`, `staleStateTimeout`, `slowConnectionTimeout`,
  conveying-detector `duration` or `navigationInfoUpdatesInterval` crashed the app; each is now held to the range
  its documentation states, and a moved value is logged
* Map: `MapSession(offlineZip:config:)` no longer depends on the zip's file name — a renamed zip broke it — and
  loads a zip with or without a top-level folder; each map's pack is extracted into a folder of its own that a newer
  pack of the same map replaces, rather than overlaying the previous one's files, and a zip entry whose path leads
  outside that folder is rejected
* Map: a map opened after its location source stopped showed no user location indicator while its levels
  switcher marked the user's last level as current; it now shows that last position stale, with
  `UserLocationManager.locationState` `.stale`, until the next fix
* Pos(VPS): `slowConnectionDetected` was also reported during the background rescans the user never
  started; it is now reported only during a scan started with `startScan()`
* Pos(VPS): with cellular data turned off for the app, or roaming off abroad, a scan kept retrying and
  reported `unknown(cause:)` on each attempt; it now stops with `notConnectedToInternet`
* Pos(VPS): stopping a scan while a VPS request was in flight reported `unknown(cause:)` on `errors`
* Core: a route the itinerary service could not compute could fail with a decoding error instead of the routing
  error
* Map: a building whose bounding box also gives altitudes was left out of the map
* Pos(VPS): some frames the VPS rejected were reported as `unknown(cause:)` on `errors` instead of being
  retried silently
* Core: a malformed itinerary or graph response from the backend could crash the app;
  `itinerariesInfoToMultipleDestinations` and `itinerariesInfoToMultiplePOIs` now return one entry per destination,
  in the order given
* SDKs: an offline map whose files the SDK could not locate crashed the app or quietly loaded its directions and
  points of interest online; creating its session now throws
* Map: opening the same offline map a second time while its first session was still alive deleted the files that
  session was reading
* Map: an offline map whose extraction was interrupted left its unzipped files on the device; a later extraction
  deletes them
* Map: a map view created from a xib or storyboard showed the MapLibre logo, drawn over the views placed on the map

### Dependencies

* Map
  * MapLibre 7.0.0 -> 7.1.0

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
