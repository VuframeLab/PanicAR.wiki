# Changelog & Roadmap
## Roadmap

We are working on serveral features at the same time:

1. iOS 5 Support
2. iPad 2 Support
3. Sensor Improvements
4. API Extensions: more AR Object Types, including 3D Objects, Billboards

iOS 5 support will be ready in the next couple of days. Stay tuned.

## Panic AR Framework Changelog

### Development

**1.xx** (API Extensions, **coming soon**)

* add: several AR Object base types
* add: ARGeoObject, 3D object/model located at a geolocation
* add: ARFreeObject, 3D object/model positioned freely in 3D space
* add: ARRadialObject, 3D object/model positioned based on a radius and offset-angle in 3D space

**1.xx** (iPad 2 Support, **coming soon**)

[[Upgrade Guide]]

### Released

**1.05** (iOS 5 compatible hotfix)

* fix: loading view freeze on iOS 5 devices
* add: build target for highly optimized Release-Framework-Build (only for licensees, missing in public repository)

**1.04** (beta of iOS 5 compatible hotfix)

* fix: loading view freeze on iOS 5 devices
* fix: enableLoadingView not supported in iOS 5
* change: enableLoadingView set to 'NO' by default
* move: ARMarker to ARObjects/ARMarker
* add: pre-requisites for marker archetypes
* add: ARObjectDelegate Protocol to identify AR objects

**1.03b**

* fix: validateAPIKey: unrecognized selector sent to class
* fix: authorizationStatus is asked in 4.2 and later

**1.02b**

* fix: exception thrown in simulator and crashes on pre-iOS-4.0 devices (cf. Issues)
* add: fundamental performance and memory-footprint improvements
* add: new Marker types: ARGeoObject, ARFreeObject, ARRadialObject, ARBillboard
* add: ARMarker constructor to add location to marker
* add: ARController:addObject, ARController:removeObject, ARController:addObjects, ARController:numberOfObjects, ARController:clearObjects

* deprecated: ARController:addMarker, ARController:addMarkerAtLocation, ARController:removeMarker, ARController:addMarkers, ARController:numberOfMarkers, ARController:clearMarkers

**v1.01.08b**

* add: extensive handling of location manager errors (authorization, turned off/on)
* add: callback to delegate for update of info label content

**v1.01.07b**

* fix: setViewport bounds of main view
* fix: localization of distance units
* fix: camera view vanishes sometimes
* change: ARVector and make it public
* change: API for use with 3D objects in AR View

**v1.01.06b**

* fix: use lowercase representation of BundleID for validation of api key

**v1.01.05b**

* add: loading and resuming screen (enableLoadingView)
* fix: viewport frame (setViewport called more than once)
* add: enableMovieCapture

**v1.01.04b**

* fix: radar button visibility not correctly set (in showController)

**v1.01.03b**

* fix: radar positioning

**v1.01.02b**

* change: use NSAssert instead of C assert
* fix: viewport resizing
* add: update branding with viewport resizing

**v1.01.01b**

* add: Demo Version of Framework with Branding on Background and rendered Markers
* change: DefaultLabel to DefaultMarker (terminology globally changed from "Label" to "Marker")
* fix: window layout in non-modal mode
