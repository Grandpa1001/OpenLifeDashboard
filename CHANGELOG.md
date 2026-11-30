# Changelog

## [0.1.2](https://github.com/Grandpa1001/OpenLifeDashboard/compare/v0.1.1...v0.1.2) (2026-11-30)


### Bug Fixes

* D10 start the rig clock at the real time in the tests that call the auth library ([ef57096](https://github.com/Grandpa1001/OpenLifeDashboard/commit/ef57096d9e26c87616d722b937d466bb3f8b5031))
* D35.3 wait for the live stream in the lost answer designer tab test so a late re-read cannot overwrite the typed title ([6ae3461](https://github.com/Grandpa1001/OpenLifeDashboard/commit/6ae3461232d04605dc19d40badfe41ef1ab0d2f6))
* D61.4 read the product version in the updates e2e test so every release keeps CI green ([fc49779](https://github.com/Grandpa1001/OpenLifeDashboard/commit/fc49779ce534b4e4c3c6448ea3a66ac61e77f34f))

## [0.1.1](https://github.com/Grandpa1001/OpenLifeDashboard/compare/v0.1.0...v0.1.1) (2026-11-20)


### Bug Fixes

* D61.4 ([223cc34](https://github.com/Grandpa1001/OpenLifeDashboard/commit/223cc344903482a67dbd437a965189211b62f330))

## 0.1.0 (2026-11-19)


### Features

* D62.1 rewrite the README for users with a Polish guide and a test that keeps it true to the installers ([2b9bfd8](https://github.com/Grandpa1001/OpenLifeDashboard/commit/2b9bfd8f471cf0092e092d9b82fdca60891d0a53))
* publish the app and the updater images of a release ([c5ccef4](https://github.com/Grandpa1001/OpenLifeDashboard/commit/c5ccef44bceb892b2d7442dadb5c465574aa1a45))


### Bug Fixes

* D61.1 give the publication test the time a cold build needs ([9410438](https://github.com/Grandpa1001/OpenLifeDashboard/commit/94104386cbf1187ca05e468e636e796fa7d54069))
* D61.3 ([2e9cfaf](https://github.com/Grandpa1001/OpenLifeDashboard/commit/2e9cfaf6a84eed81615aa8775055bd8cd2a3e2ee))
* D61.4 read the product version in tests so the 0.1.0 release keeps CI green ([7566b5a](https://github.com/Grandpa1001/OpenLifeDashboard/commit/7566b5a97222b2b19a85e837e29b19c0e6e93d19))
* D61.4 start the first release at 0.1.0 and move the commit check past the title without a type ([1a9f85b](https://github.com/Grandpa1001/OpenLifeDashboard/commit/1a9f85be2c9eccb6d02eb8129f0dbbea3e104871))
* do not let a connection that sent nothing hold the server stop ([fb167d6](https://github.com/Grandpa1001/OpenLifeDashboard/commit/fb167d65c74887af13ba95d38597159639e5af9d))
* do not let a connection that sent nothing hold the server stop ([fb167d6](https://github.com/Grandpa1001/OpenLifeDashboard/commit/fb167d65c74887af13ba95d38597159639e5af9d))
* **test:** identify the container process by its command line ([da403c2](https://github.com/Grandpa1001/OpenLifeDashboard/commit/da403c23b9319e968a53ca588114d3bc799d861b))
* the enrollment test used a TOTP code computed again after the clock crossed a time step; it now reuses the code that confirmed the enrollment. ([c7518b9](https://github.com/Grandpa1001/OpenLifeDashboard/commit/c7518b97d34e884caa209e39e5b79242848282eb))
