# Changelog

## [0.4.0](https://github.com/OcticHQ/telemetry/compare/python-v0.3.0...python-v0.4.0) (2026-12-09)


### Features

* **python:** add attest_key, and make sealed_input wait for the parameters ([b49aa75](https://github.com/OcticHQ/telemetry/commit/b49aa75b764c3a554f8de2bb725a5d0a430fc0cf))
* **python:** add fetch_data for Airlock's data-fetch runs ([97db8e8](https://github.com/OcticHQ/telemetry/commit/97db8e85a258e4e01dbeaf5feb71af695d7f582e))
* **python:** fetch_data takes the credentials alone, and data_fetch seals nothing ([0c39717](https://github.com/OcticHQ/telemetry/commit/0c397175b56a42ca475f8a38d75d38db2472a250))


### Documentation

* **python:** say what fetch_data does and does not wipe ([59a5e7c](https://github.com/OcticHQ/telemetry/commit/59a5e7ce65b2f92456bca93af5e3b1cc8a0ca5a2))

## [0.3.0](https://github.com/OcticHQ/telemetry/compare/python-v0.2.0...python-v0.3.0) (2026-11-12)


### Features

* **contract:** an agent receipt vocabulary and the spool's receipt files ([e344a48](https://github.com/OcticHQ/telemetry/commit/e344a48540307a6de69822ceb2cc719a8e814928))
* **contract:** name the Node SDK octichq-airlock-sdk-node in octic.sdk.name ([f185517](https://github.com/OcticHQ/telemetry/commit/f18551757205761bb5a67ff2cbb688bb2c2a21b1))
* **python:** record agent receipts and read the sealed input ([ef2a5f0](https://github.com/OcticHQ/telemetry/commit/ef2a5f08d58f85bb2f03a6b849b4594c1f750263))


### Bug Fixes

* **contract:** an org shape Go's regexp can compile ([aa2daaf](https://github.com/OcticHQ/telemetry/commit/aa2daafe1b82a57bb09eab2424c40f6faad88145))
* **python:** refuse a receipt value over 512 characters ([96369b3](https://github.com/OcticHQ/telemetry/commit/96369b3ecfac801619b7c8893eff4e35551b7842))
* **python:** refuse a receipt when the named spool directory is unsafe ([99f8450](https://github.com/OcticHQ/telemetry/commit/99f84502f94371e04fdddfbb08fa05b331467c6f))
* **python:** warn once per distinct receipt or sealed-input problem ([2f7d024](https://github.com/OcticHQ/telemetry/commit/2f7d024f94814f4a13c211feb5881067c307e7a5))


### Documentation

* **python:** add an instrumentation step to the consumer guide ([1e42cc7](https://github.com/OcticHQ/telemetry/commit/1e42cc78e934da041105e87d329c5b9edd97a7b4))
* **python:** link RECEIPTS.md under the OcticHQ org ([83ab7a1](https://github.com/OcticHQ/telemetry/commit/83ab7a17b07288faa347f8ebd530272e5e83dde9))

## [0.2.0](https://github.com/OcticHQ/telemetry/compare/python-v0.1.0...python-v0.2.0) (2026-09-23)


### ⚠ BREAKING CHANGES

* **python:** install `octichq-airlock-sdk` instead of `octic-telemetry`, and replace `from octic_telemetry import ...` with `from octichq_airlock_sdk import ...`.

### Features

* **python:** rename to octichq-airlock-sdk ([ba372e4](https://github.com/OcticHQ/telemetry/commit/ba372e487f1eb045fa8c6c5f0cbec7bc31da50f8))

## 0.1.0 (2026-09-22)


### Features

* **contract:** Added Python attribute generator ([#13](https://github.com/OcticHQ/telemetry/issues/13)) ([4424ddb](https://github.com/OcticHQ/telemetry/commit/4424ddbc75ea5d69af7215439e34d89793d4d1f0))
* **contract:** close octic.sdk.name to the SDKs that exist ([4fad2e0](https://github.com/OcticHQ/telemetry/commit/4fad2e00664760de760976f3351ee3bab4241caa))
* **python:** default content capture to none, and stop requiring an endpoint ([a9cc52a](https://github.com/OcticHQ/telemetry/commit/a9cc52a7ed1ba6224125ba670e51e7922a3908c8))
* **python:** the SDK core — scopes, annotations, content policy, encoder ([0302576](https://github.com/OcticHQ/telemetry/commit/030257650a06f6a54306691f9280ae924b6f4959))
* **python:** the spool, init(), and the guards around them ([b073ee5](https://github.com/OcticHQ/telemetry/commit/b073ee50176e73c08184025ac8fe3e3a7a6f7d54))


### Bug Fixes

* **python:** keep ruff's formatter off the generated contract ([0027d68](https://github.com/OcticHQ/telemetry/commit/0027d689d0077bbdca9efd4bf6536927b2220f56))


### Documentation

* teach the Python SDK, and stop docs/ being written in one language ([da4c35a](https://github.com/OcticHQ/telemetry/commit/da4c35a3d42de2a2a9584f8f2467c509f4befb2d))
