# Changelog

## [0.3.0](https://github.com/firejune/sticky-tether/compare/v0.2.0...v0.3.0) (2026-12-24)


### ⚠ BREAKING CHANGES

* sticky-tether no longer ships a CommonJS build. `require('sticky-tether')` needs a Node version that can require ES modules (22.12 or later); use `import` otherwise.

### Features

* ship ESM only and build with tsc on TypeScript 7.1 ([#34](https://github.com/firejune/sticky-tether/issues/34)) ([f51f792](https://github.com/firejune/sticky-tether/commit/f51f792a00c19e00d5b24e04ee2567b8123742e9))

## [0.2.0](https://github.com/firejune/sticky-tether/compare/v0.1.1...v0.2.0) (2026-11-05)


### Features

* **ci:** deploy interactive demo showcase to GitHub Pages ([#23](https://github.com/firejune/sticky-tether/issues/23)) ([#24](https://github.com/firejune/sticky-tether/issues/24)) ([a6b1e51](https://github.com/firejune/sticky-tether/commit/a6b1e51d732d2aa1aee694248cf4d219d9987b07))
* **demo:** 4-row browser frame showcase and container offset fix ([#17](https://github.com/firejune/sticky-tether/issues/17)) ([#18](https://github.com/firejune/sticky-tether/issues/18)) ([a14dd21](https://github.com/firejune/sticky-tether/commit/a14dd21db98813a9b10f03b9bc3ffea5c6952902))
* **demo:** add 3-sidebar UX comparison playground ([#12](https://github.com/firejune/sticky-tether/issues/12)) ([#13](https://github.com/firejune/sticky-tether/issues/13)) ([fd35d47](https://github.com/firejune/sticky-tether/commit/fd35d47c949c743479b6c1546c0144a5720067a1))
* **demo:** add GitHub repository link to demo header ([#27](https://github.com/firejune/sticky-tether/issues/27)) ([#28](https://github.com/firejune/sticky-tether/issues/28)) ([aa2e1c4](https://github.com/firejune/sticky-tether/commit/aa2e1c41bb68a6d140a6e59f53ed20d7b04c8672))
* **demo:** refine row spacing, add blog footer, and add docs active guard toggle ([#21](https://github.com/firejune/sticky-tether/issues/21)) ([#22](https://github.com/firejune/sticky-tether/issues/22)) ([f13ef6f](https://github.com/firejune/sticky-tether/commit/f13ef6fad84cfe6bda4c428c079c74be7088bec5))
* improve dogfooding DX with state telemetry, runway guard, and baseTop retention ([#29](https://github.com/firejune/sticky-tether/issues/29)) ([#30](https://github.com/firejune/sticky-tether/issues/30)) ([898f1f3](https://github.com/firejune/sticky-tether/commit/898f1f3b2ce166e60e436aa1b3d41718d5dc16dd))


### Bug Fixes

* **demo:** lock sticky bottom boundary and use generic Blog/Docs/Chart cases ([#19](https://github.com/firejune/sticky-tether/issues/19)) ([#20](https://github.com/firejune/sticky-tether/issues/20)) ([b807245](https://github.com/firejune/sticky-tether/commit/b8072452ba5bcad64deab194988c306290f3144c))

## [0.1.1](https://github.com/firejune/sticky-tether/compare/v0.1.0...v0.1.1) (2026-11-05)


### Bug Fixes

* **build:** configure named CJS exports and pin release-please bootstrap SHA ([#1](https://github.com/firejune/sticky-tether/issues/1)) ([#2](https://github.com/firejune/sticky-tether/issues/2)) ([6648762](https://github.com/firejune/sticky-tether/commit/6648762d0f12b4438c8830e5d079eddbf90efb0f))
