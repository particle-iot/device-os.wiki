# Testing

- build `TEST=wiring/api` and verify the build succeeds. (No need to flash this to a device.)
- build `TEST=wiring/no_fixture`, flash to a Core and a Photon and verify all tests pass. Connect serial, press 't' to start tests. (When building on the core, clean all COMPILE_LTO=y is needed for the code to fit into available flash.)
- build `TEST=wiring/networking`, flash and verify.

# Release Checklist

- create a new release branch `release/X.Y.Z` based on develop and check out that branch.
- Bump module versions in preparation for the release. The versions are deliberately not bumped until the
 actual release so that users who were building from source will also get the updated release when it is available in the cloud.
  - bump `SYSTEM_PART1_MODULE_VERSION` in `modules/shared/stm32f2xx/import.mk` 
  - bump `SYSTEM_PART2_MODULE_VERSION` in `modules/shared/stm32f2xx/import.mk` 
  - bump `USER_PART_MODULE_VERSION` in `modules/photon/user-part/import.mk` if the default user application (tinker) changes.
- update https://github.com/spark/firmware/blob/develop/system/system-versions.md 
- update `system/inc/system_version.h`, adding defines for the new version
- perform a clean build of the modules directory:
```
cd modules
make PLATFORM=photon clean all
```

- view `hal/src/photon/wiced_test_mfg_combined.mk`
 - be sure to follow the instructions at the top of that file on setting up the photon-wiced repo and switching to the correct branch in that repo
- on OSX, `cd hal/src/photon` and run `./make_combined.sh PLATFORM_ID=6` this will produce the release artefacts in `build/target/release-<VERSION>/`  (you may need to edit `make_combined.sh` to set the location if the firmware and photon-wiced repo.) 
- in order to produce the latest `wl.exe` for USI (which reports the firmware version), run `make -f wiced_test_mfg_combined.mk PLATFORM_ID=6` on Windows.

Add tags for this release candidate in the format `vX.Y.Z-rc.N`, e.g. v0.4.5-rc.2 for the 2nd push to staging.

In the `develop` branch prepare for the next release:

 - Edit system/inc/system_version.h to bump the `PARTICLE_VERSION` version constant to reflect the next version.
 - Edit `build/version.mk`, bumping `VERSION=` and `VERSION_STRING=` to the next version 


Release Tags and Branches

- When all the features required for a release are merged into develop, create a new release branch `release/vX.Y.Z`. The branch is feature-frozen and only critical fixes, docs go into that branch.
- When the release branch is ready for releasing to staging, tag with a release candidate. e.g. `v0.4.3-rc.1`
- Iterate on the release, fixing any bugs that are found, and tagging new release candidates for pushing to staging.
- Once the release passes all tests on staging, tag with the final release number X.Y.Z and push to production. 
- merge the release branch back into master and develop and delete the release branch.