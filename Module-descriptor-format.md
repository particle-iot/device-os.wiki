## Describe Message Extension

In newer firmware the describe response is augmented with attributes that describe the platform and modules. This will be true for both modular and mono firmware. With mono firmware, dependencies are always empty. 

The user can fetch this info also by entering setup mode and sending `s` over serial.

```
"platform-id" : number
"modules": [
   {
      uuid: "uuid",
      function: "system" | "user" | "boot" | "res" | "mono",
      location: "main" | "backup" | "factory" | "temp"
      name: "...",   // distinguishes modules of the same scope. on the photon this is just an index, 1,2
      version: number, // the 16-bit version of this module. each release increments this. May be 0 for modules that are never dependents.
      max-size: number, // the maximum size for this module when OTA updating
      flags: number,    // flags for this module
      dependencies: [
          {  function: "user",  // as above
             name: "name",  // type + name are unique for all modules in the device
             version: number,
             validity_checks: number,  // flags for the validity checks that were performed
             validity_valid: number,   // the results of the validity checks.
         }, // ... more dependencies per module
      ]
   }, // ... more modules

]

(we can rework the names to be shorter to reduce message size.)

Shorter names:
- p: platform-id
- f: function  (only first letter is used, e.g. u for user, s for system)
- n: name (will be "0", "1", "2", since the modules aren't really named.)
- u: uuid
- v: version
- s: maximum module size
- d: list of dependencies
- l: location (main, backup, factory, temp), again only first letter is used (m = main)
- vc: validity checks (flags)
- vv: validity values (results - flags)
- b: flags - when not present all flags are 0. bit 0 (1) means the module is minimal. (Applies to system-part2 in Photon update-zero image.)

Validity flags
- 2: image integrity (crc32 check)
- 4: dependencies (dependences satisfied)
- 8: image address range (valid address range for the module)
- 16: image platform (matches expected platform)
- 32: image product (matches expected product)

The validity flags to test are set on `vc`. The results of the checks are stored in `vv`. When vv=vc then all checks were successful.
