# OnePlus 6 (`oneplus-enchilada`)

Snapdragon 845, on postmarketOS's mainline `linux-postmarketos-qcom-sdm845`
kernel. For the OnePlus 6 only: the 6T (`oneplus-fajita`) has another device tree.

## Before flashing

1. Update to the last OxygenOS (11.1.2.2) on both slots. The bootloader is the
   one piece of firmware ztOS does not bring.
2. Unlock the bootloader. **This erases the phone.** Turn on "OEM unlocking" in
   the developer options, then run `fastboot oem unlock`.
3. For fastboot, unplug USB and hold Power and Volume Up until START shows.

`flash.sh` erases `dtbo`, then writes `boot` and `userdata`. Without `dtbo`,
Android and TWRP no longer boot from that slot until it is flashed back.
If fastboot hangs or refuses, choose "Restart bootloader" and run it again.
Let it restart the phone by itself: the power button can cut a write short.

Installed so far over postmarketOS. The whole path from Android is **not tested yet**.

## State

| | |
|---|---|
| Works | Display, touch, GPU, Wi-Fi, Bluetooth, USB networking, speaker, headphones, bottom microphone, vibration, sleep |
| Partly | Front camera (nearly done), rear cameras (need work), motion, light and proximity sensors (served at boot, no compass) |
| Does not work | Flashlight, top and headset microphones, Android apps (the kernel has no binderfs) |
| To record | SIM, calls, SMS and mobile data |

Battery level: the maintainer's phone reads 65535. It read correctly until the
battery ran flat in the cold, so this may be that phone's gauge and not the
port. A second OnePlus 6 would tell.

## What the overlay carries

- `alsa/ucm2`: pmaports' `alsa-ucm-conf-sdm845`, with the amplifier's levels set
  and the two microphones that fail to open left out.
- `51-ztos-oneplus6-s16.conf`: 16-bit playback. In 24 bits this kernel plays
  far too quietly.
- `ztos-sdsp.service`: hexagonrpcd, which the sensor DSP needs to start its sensors.
- `70-ztos-camera-buffers.rules`: lets the user's session allocate camera frames.
- `vendor/ztos/coru-components`: what ztoscoru watches on this phone.
