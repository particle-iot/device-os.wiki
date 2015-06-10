
- Edit user/inc/particle_version.h to bump the `PARTICLE` version constant.
- Ensure the module versions have been bumped if there were changes. 
 - bump `SYSTEM_PART1_MODULE_VERSION` in `modules/photon/system-part1/import.mk` if there were changes to any of these libraries: communications, services, LED handling (in platform), WICED wifi resources 
 - bump `SYSTEM_PART2_MODULE_VERSION` in `modules/photon/system-part2/import.mk` for changes to hal, platform, WICED
 - bump `USER_PART_MODULE_VERSION` in `modules/photon/user-part/import.mk` if the default user application (tinker) changes.
 - after bumping versions, perform a clean build of the modules directory:
```
cd modules
make PLATFORM=photon clean all
```

- edit `hal/src/photon/wiced_test_mfg_combined.mk`, bumping `VERSION=` and `VERSION_STRING=` 
 - be sure to follow the instructions at the top of that file on setting up the photon-wiced repo and switching to the correct branch
- on OSX, `cd hal/src/photon` and run `./make_combined.sh PLATFORM_ID=6` this will produce the release artefacts in `build/target/release-<VERSION>/`
- in order to produce the latest `wl.exe` for USI (which reports the firmware version), run `make -f wiced_test_mfg_combined.mk PLATFORM_ID=6` should on Windows.


