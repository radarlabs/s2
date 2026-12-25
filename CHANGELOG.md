## Version 0.0.9-beta

- Support Node 26, minimum supported version is now 22
- Drop support for Node 20
- Report the native memory of CellUnion, Loop, Polygon and Polyline to V8, so that garbage collection frees it sooner
- Fix memory leaks in CellUnion#intersection and Polyline#nearlyCovers

## Version 0.0.8

- Fix the install failure in 0.0.7

## Version 0.0.7

- Deprecated: the install fails, use 0.0.8
- Ship the native binaries in the npm package, for Linux x64, Linux arm64 and macOS arm64
- Replace node-pre-gyp with prebuildify and node-gyp-build

## Version 0.0.6

- Support Node 22 & 24, minimum tested version is now 20
- Drop support for Node 16 & 18

## Version 0.0.5

- Support Node 18 & 20, minimum tested version is now 16
- Update node-pre-gyp, node-addon-api, and node-gyp

## Version 0.0.4

- Added CellId.rangeMin & CellId.rangeMax (thanks to @mast)
- Only test Node versions with LTS
- Update s2geometry C++ lib to a4dddf40647c68cd0104eafc31e9c8fb247a6308
- add Earth support (thanks to @looksgood)
- add Polyline support (thanks to @looksgood)
- add LatLng#approxEquals (thanks to @looksgood)

## Version 0.0.3

- Expose Cell.getCenter method
- Library upgrades
- Publish pre-compiled libraries

## Version 0.0.2

- Introduce s2.RegionCoverer.getRadiusCovering methods that take a lat/lng and radius and generates a covering
- Expose the Point & Cell class and Cell#getVertex method

## Version 0.0.1

- First release of @radarlabs/s2
