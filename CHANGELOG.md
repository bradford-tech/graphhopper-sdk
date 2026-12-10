# Changelog

## [0.2.1](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.2.0...graphhopper-sdk-v0.2.1) (2026-12-10)


### Bug Fixes

* **spec:** document unassigned reason codes 34 and -1 ([#65](https://github.com/bradford-tech/graphhopper-sdk/issues/65)) ([83632e5](https://github.com/bradford-tech/graphhopper-sdk/commit/83632e500beeb400f1ee9be78ef3b76257c00458))

## [0.2.0](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.1.7...graphhopper-sdk-v0.2.0) (2026-12-01)


### ⚠ BREAKING CHANGES

* **spec:** GeocodingResponse.took and the debug query parameter are removed. The provider query parameter is now "default" | "nominatim" | "opencagedata" instead of string, and GeocodingLocation.osm_type is now "N" | "W" | "R" instead of string. GeocodingPoint.lat and lng are now required.

### Features

* **spec:** expand geocoding types, remove took and debug ([#61](https://github.com/bradford-tech/graphhopper-sdk/issues/61)) ([cf1a525](https://github.com/bradford-tech/graphhopper-sdk/commit/cf1a525844c0eb18d41bcbf162f3831a7b5bf77e))

## [0.1.7](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.1.6...graphhopper-sdk-v0.1.7) (2026-11-20)


### Bug Fixes

* **spec:** note type is required for FeatureCollection bounds ([#57](https://github.com/bradford-tech/graphhopper-sdk/issues/57)) ([2ec5eac](https://github.com/bradford-tech/graphhopper-sdk/commit/2ec5eac68353ac16a26fc3bbe7fcf8d401565cc1))

## [0.1.6](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.1.5...graphhopper-sdk-v0.1.6) (2026-11-09)


### Features

* **spec:** add info field to isochrone response ([#52](https://github.com/bradford-tech/graphhopper-sdk/issues/52)) ([8ccf42b](https://github.com/bradford-tech/graphhopper-sdk/commit/8ccf42bfb40d150dc557989deeaed39172c4a2b6))

## [0.1.5](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.1.4...graphhopper-sdk-v0.1.5) (2026-11-08)


### Bug Fixes

* **spec:** document unassigned reason codes 52 and 53 ([#49](https://github.com/bradford-tech/graphhopper-sdk/issues/49)) ([6bada15](https://github.com/bradford-tech/graphhopper-sdk/commit/6bada15523996b3b750c3f9abce8e1ea379675c2))

## [0.1.4](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.1.3...graphhopper-sdk-v0.1.4) (2026-11-06)


### Bug Fixes

* **spec:** update GraphHopper OpenAPI spec ([#47](https://github.com/bradford-tech/graphhopper-sdk/issues/47)) ([b275f5d](https://github.com/bradford-tech/graphhopper-sdk/commit/b275f5db7398aa28ee8733fc11deabf5b1b10663))

## [0.1.3](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.1.2...graphhopper-sdk-v0.1.3) (2026-11-06)


### Bug Fixes

* **spec:** update GraphHopper OpenAPI spec ([#41](https://github.com/bradford-tech/graphhopper-sdk/issues/41)) ([2663276](https://github.com/bradford-tech/graphhopper-sdk/commit/2663276053b3f466b316456074b1ea81a463d083))

## [0.1.2](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.1.1...graphhopper-sdk-v0.1.2) (2026-10-27)


### Bug Fixes

* **spec:** update GraphHopper OpenAPI spec ([#38](https://github.com/bradford-tech/graphhopper-sdk/issues/38)) ([534ff72](https://github.com/bradford-tech/graphhopper-sdk/commit/534ff7231ddaaaada4d8f4f93f30ad6576268c57))

## [0.1.1](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.1.0...graphhopper-sdk-v0.1.1) (2026-10-09)


### Bug Fixes

* **spec:** update GraphHopper OpenAPI spec ([#34](https://github.com/bradford-tech/graphhopper-sdk/issues/34)) ([e48763f](https://github.com/bradford-tech/graphhopper-sdk/commit/e48763f42cf7d4ce60b8bd3e62075d83b4b752cd))

## [0.1.0](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.0.4...graphhopper-sdk-v0.1.0) (2026-10-01)


### ⚠ BREAKING CHANGES

* **spec:** ProfileResponse.bounds is now BBox | FeatureCollection instead of { bbox?: number[] }.

### Features

* **spec:** update GraphHopper OpenAPI spec ([#29](https://github.com/bradford-tech/graphhopper-sdk/issues/29)) ([5b0a57b](https://github.com/bradford-tech/graphhopper-sdk/commit/5b0a57b4393f1975b963418cc4ce9ff706ed1594))

## [0.0.4](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.0.3...graphhopper-sdk-v0.0.4) (2026-08-20)


### Features

* **spec:** add max_service_time and max_working_time ([#19](https://github.com/bradford-tech/graphhopper-sdk/issues/19)) ([d846911](https://github.com/bradford-tech/graphhopper-sdk/commit/d846911da8e8c347fdc62c80de6d552811a94938))

## [0.0.3](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.0.2...graphhopper-sdk-v0.0.3) (2026-06-26)


### Features

* **auth:** add setApiKey, createGraphHopper, and env auth ([a760304](https://github.com/bradford-tech/graphhopper-sdk/commit/a7603047ed2f88193aa5d37586a4ef134e2685fd))

## [0.0.2](https://github.com/bradford-tech/graphhopper-sdk/compare/graphhopper-sdk-v0.0.1...graphhopper-sdk-v0.0.2) (2026-06-25)


### Features

* **client:** generate SDK from GraphHopper API spec ([2b7a4de](https://github.com/bradford-tech/graphhopper-sdk/commit/2b7a4de486600703aac801b9cda51dd229f9d93c))
* **exports:** add package entry point ([3394fb3](https://github.com/bradford-tech/graphhopper-sdk/commit/3394fb3b44269621011cd8715dfc8285e9b70fff))
