## [1.3.2](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v1.3.1...v1.3.2) (2026-12-22)

### Bug Fixes

* **deps:** update dev dependencies ([35b956f](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/35b956f40c3c9535680a235c4b260cc278ed3f8f))

## [1.3.1](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v1.3.0...v1.3.1) (2026-10-15)


### Bug Fixes

* **deps:** upgrade dependencies ([08b65c5](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/08b65c5673e2b3b8f1b8481ec467717a252763f2))

# [1.3.0](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v1.2.1...v1.3.0) (2026-10-15)


### Features

* report accessory manufacturer, model, serial number and firmware to HomeKit ([a8e65df](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/a8e65df9c9b5269dd0956c7fa6ac25da7ae7b042))

## [1.2.1](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v1.2.0...v1.2.1) (2026-09-30)


### Bug Fixes

* log which user been used to login ([0377973](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/0377973f2db2352033bfc0cf0d0e5ae100af5a36))

# [1.2.0](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v1.1.1...v1.2.0) (2026-09-30)


### Features

* support multipe account rotation as workaround for rate limit ([cbbaf6b](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/cbbaf6bbebbc528d97c034b342a48562a2eb5f29))

## [1.1.1](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v1.1.0...v1.1.1) (2026-09-23)


### Bug Fixes

* recover from websocket 429 rate limiting instead of looping forever ([e83331f](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/e83331f0a5da013a9d45aa46145ca21bd3271bf4))

# [1.1.0](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v1.0.0...v1.1.0) (2026-09-22)


### Bug Fixes

* avoid HomeKit-invalid parentheses in accessory name ([cacb411](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/cacb41179a1db46219cc5c5f9fca0bac248863e5))


### Features

* add a plugin-level debug logging toggle ([fec2716](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/fec27163cfedc2bf4028037a4511084f7e16ffaf))

# 1.0.0 (2026-09-22)


### Features

* build Mercedes-Benz HomeKit lock/status plugin ([a72d17f](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/a72d17f7ebb2b5ed5849781c8e47940f47fb81aa))

## [0.2.3](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v0.2.2...v0.2.3) (2026-09-22)


### Bug Fixes

* parse vehicle list from masterdata assignedVehicles/bookedVehicles ([2a0b12c](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/2a0b12c4d1b34efc0922a0643ecdeb44bb647c58))

## [0.2.2](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v0.2.1...v0.2.2) (2026-09-22)


### Bug Fixes

* send Mercedes app fingerprint headers on REST calls ([8a9ca7f](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/8a9ca7f29b31b8c010f97a6dbb80bfb048b4472e))

## [0.2.1](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v0.2.0...v0.2.1) (2026-09-22)


### Bug Fixes

* update test-login.ts for the new getVehicleStatus API ([731af14](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/731af1470cd74c5c96c8db19f8a2efbd59d2aeb9))

# [0.2.0](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v0.1.0...v0.2.0) (2026-09-22)


### Features

* add per-service toggles for HomeKit UI ([1eacd72](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/1eacd720323d90ecbffa65d2b8d2c941cce23572))

# [0.1.0](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/compare/v0.0.1...v0.1.0) (2026-09-22)


### Features

* add doors, windows, interior lights, and fuel/EV level to HomeKit ([011e731](https://github.com/kurt-guanwen-wang/homebridge-mercedes-lock/commit/011e731bb8997f02271c62ac017a4926b448ddbf))
