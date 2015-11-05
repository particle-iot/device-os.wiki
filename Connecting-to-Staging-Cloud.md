About
===

The Particle Staging Cloud is a place to check out features not yet released to production.
It includes:

- A Web IDE + cloud compiler: https://build.staging.particle.io/
- An API: https://staging-api.spark.io
- A staging device service: what cores connect to

To use all of these goodies you'll also need to know how to bind a core to the staging cloud instead of the regular production cloud. This document describes this.

Requirements
---

- `dfu-util` installed on your machine.
- Being on the Spark Team or Spark Elite. Talk to Joe if your production Sparkulator data does not show up in the Staging Cloud like you'd expect. Your user, core, and core key data should be configured to mirror periodically (note: currently it's a manual process, in sprint 10 or 11; will automate).
  - __Before proceeding__ confirm you can login to the [Staging Web IDE](https://spark-staging.herokuapp.com).

Steps to bind core to staging
---

### Flash the Staging Key

1. Get key: `curl -O https://s3.amazonaws.com/spark-website/staging-key-with-domain.pub.der`

2. Put Core into DFU Mode (blinking yellow)
  - Note: Core will need to be blinking yellow (in dfu mode) for this to work.

3. Flash the key to external flash:
  - Using the Spark CLI: `spark keys server staging-key-with-domain.pub.der`
  - Using dfu-util (the hard way): `dfu-util -d 1d50:607f -a 1 -s 0x1000 -D staging-key-with-domain.pub.der`

4. Reset the Core

5. Confirm it's connected by adding `"apiUrl": "https://staging-api.spark.io"` to `~/.spark/spark.config.json`, update your access token in that `.json` file, and do a `spark cloud list` to confirm it's connected.

6. Confirm that it works by flashing your core via staging Sparkulator.

7. Confirm you can interact via the api like `curl 'https://staging-api.spark.io/v1/devices?access_token=SOMETHING_HERE'`.

### Update firmware

__You probably don't need to do this__, if your core's firmware is newer 0.2.0 (> ~3/22/14), 

#### Internal Flash

    # grab a recent copy of tinker
    curl -O https://raw.githubusercontent.com/spark/core-firmware/master/build/core-firmware.bin
    # flash it
    dfu-util -d 1d50:607f -a 0 -s 0x8005000 -D core-firmware.bin

#### Flash Factory Reset binary (optional)

If the factory reset firmware is old and you want to guarantee it to honors the staging cloud settings

    dfu-util -d 1d50:607f -a 1 -s 0x20000 -D core-firmware.bin

* This will make the factory reset button sequence reload this binary rather than what was flashed at the factory. (NOTE: a factory reset is not a regular factory reset after you do this, :).

Re-bind the core to the production cloud
---
When you want bind the core to production again

    # get the production server key
    curl -O https://s3.amazonaws.com/spark-website/cloud_public.der

    # flash it
    dfu-util -d 1d50:607f -a 1 -s 0x1000 -D cloud_public.der

    # and tap the reset button!