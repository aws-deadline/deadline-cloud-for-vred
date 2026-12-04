## 0.1.9 (2026-12-03)

### Bug Fixes
* Artists who reach a farm only through queue or fleet membership now see that farm in the submitter. Previously their farm list was empty. The fix comes from raising the minimum deadline dependency to 0.60.12. (`57a065a`)
* When VRED can't check out a license, the error now explains the cause, tells you what to check for your bring-your-own-license (BYOL) setup, and links to the documentation. Previously it only said "License error detected". (#161)
## 0.1.8 (2026-09-23)

### Bug Fixes
* AWS Console sign-in now authenticates correctly from the VRED submitter. (#159)
## 0.1.7 (2026-08-21)

### Features
* The VRED render submitter now runs pre-GUI hooks before opening the submission dialog. Studios can use hooks sourced from `DEADLINE_HOOKS_DIR` to pre-populate shared settings fields (job name, description, priority, max failed tasks/retries, initial status) and Conda/queue parameters automatically. (#148)
## 0.1.6 (2026-06-24)

### Features
* The submitter now uses the deadline-cloud-v2 conda channel, ensuring workers get the latest compatible packages when running VRED render jobs. (`8a2a65d`)
* The submitter now notifies you when a newer version of the submitter plug-in is available, helping you stay up to date. (#133)
## 0.1.5 (2025-10-07)


### Features
* add CLI-based installer for VRED in-app submitter (#85) ([`f588334`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/f5883346bead4e5b8f2f3f9bb338f7c192b5a20b))


## 0.1.4 (2025-09-23)



### Bug Fixes
* Add license error detection in VRED job rendering (#76) ([`7d78b93`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/7d78b933087765d21e6af14e9ff967b94e51c3cb))

## 0.1.2 (2025-09-08)



### Bug Fixes
* prevent multiple tasks when region rendering is not enabled (#72) ([`86eac7c`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/86eac7cad325757eeec02097ebeb6ee653207230))

## 0.1.1 (2025-08-25)


### Features
* Adds sticky settings to the submitter (#65) ([`d6e9908`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/d6e9908240cba2154e27d6927c6a3a7da1747118))
* improve tile rendering setup and usability ([`d74b3e8`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/d74b3e80fd3d703306e03ce7f4e17ff014b7bee3))


## 0.1.0 (2025-08-06)


### Features
* Public release


## 0.0.3 (2025-08-05)




## 0.0.2 (2025-08-05)


### Features
* Add submitter installer (#43) ([`d2804f1`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/d2804f1e698550e1cd4caa27a9bbb0b218425799))
* Add VRED submitter installer ([`d2804f1`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/d2804f1e698550e1cd4caa27a9bbb0b218425799))
* local-automated QA test suite for worker render tests and tiling (#27) ([`810efe5`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/810efe5893f8168ddab20f78fbbdd4228529c647))
* default job bundle template and associated render script (#9) ([`6200d0a`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/6200d0a462e85cff8129d4cc3a3001e8433c88f3))
* File Referencing support (submitter) for supplemental scene file dependencies to be included, remapped, and reloaded (#19) ([`b41093c`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/b41093ce65005e98397e340547ea744043763441))
* **ci**: add additional GitHub workflows for Python build ([`c94587f`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/c94587f69ad54f26fccfbe8b8ca76249ad403768))
* skeleton definition of the data model that's used by the VRED submitter. (#6) ([`1fcb913`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/1fcb913f54e602b7af2ef5dcc8c3c30be494390c))
* Core submitter (non-UI) host for lower-level Deadline Cloud UI, job bundle creation, piping render parameters. ([`5f5fc9d`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/5f5fc9d62f8afa36d2d59363bbe75ea4aa55ed94))
* add Qt-based Widget UI design definition of render settings for "Job-specific settings" dialog (#15) ([`c880e60`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/c880e60a64b9f67c25e3f9dddeb76d6533606866))
* utilities modules (for invoking VRED API, Qt, and general purpose functions) (#16) ([`33a2592`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/33a259290220823819f5fecfdb047a7eaf671185))

### Bug Fixes
* visual UX improvements to keep Standalone UI consistent with in-app Submitter UI (#22) ([`bf73f7e`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/bf73f7e2fe657b4045695dff0aa84b4ad89859f5))
* visual UX improvements and support to respect existing stock render options values (#21) ([`1ac3a27`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/1ac3a27a23fba96a501606980c5567d869d1f1c4))
* improve end-user workflow, code-level documentation, output verbosity, security enhancements for the submitter and render script (#20) ([`4f54008`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/4f540087f7a67852d2e09a0123ea1ec394cd7d88))
* Core submitter (non-UI) host for lower-level Deadline Cloud UI and associated client plug-in (#18) ([`1ef97cf`](https://github.com/aws-deadline/deadline-cloud-for-vred/commit/1ef97cf23908375042d0cdd347eb39a5441fdc58))

