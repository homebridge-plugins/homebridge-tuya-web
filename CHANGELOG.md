# Changelog

All notable changes to this project will be documented in this file. This project uses [Semantic Versioning](https://semver.org/)

Releases before v1.1.5 predate this file — see the [GitHub releases](https://github.com/homebridge-plugins/homebridge-tuya-web/releases) for that history.

## v1.1.7 (Pending Release)

### Changed

- chore: allow dependency install scripts by package name rather than pinned version, so a version bump cannot silently block a native build
- docs: show the Certified by Homebridge badge

## v1.1.6 (2026-07-31)

### Changed

- chore(deps): bump axios from 1.5.1 to 1.6.0
- chore(deps): bump serialize-javascript and mocha
- chore(deps): bump axios from 1.6.0 to 1.7.4
- chore(deps-dev): bump braces from 3.0.2 to 3.0.3
- chore(deps): bump ip and homebridge
- chore(deps-dev): bump lodash from 4.17.21 to 4.17.23
- fix: compile against the service types in the current hap-nodejs
- chore(github): replace the workflows with the shared org ones, and drop the credentials-only test
- chore: publish under the homebridge plugins org
- fix: add request timeout to Tuya Web API calls (@insainty)
- chore: ignore the jetbrains ide folder
- chore: approve the fsevents install script to silence the npm install warning
- chore(deps): update prettier and reformat to match its new style
- chore(deps): update every dependency to its latest, moving to typescript 6 and eslint 10

## v1.1.5 (2023-10-08)

### Changed

- Last release published by the original maintainer, before the plugin moved to the Homebridge Plugins org.
