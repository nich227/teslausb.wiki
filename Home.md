This is the wiki for the [DietPi port of teslausb](https://github.com/nich227/teslausb). DietPi is the only supported base here; Raspberry Pi OS is not supported.

## Installing

There are two ways in, and they end up in the same place.

### The flashable image

Flash an image from a [release](https://github.com/nich227/teslausb/releases), edit `teslausb_setup_variables.conf` on the partition that appears in your file manager, and boot it. That is all of it: that partition is the one Windows and macOS both mount, so no Linux machine and no tooling are needed.

Set `SSID` and `WIFIPASS` to your network, and set `OS_PASSWORD`, or the device joins your network with DietPi's default password. Progress is written to `teslausb-headless-setup.log` on the same partition, so if it never appears on the network you can put the card back in a computer and read what happened. Anything you drop into the `teslausb-cam-root` folder there, such as a `LockChime.wav` or a `Boombox` folder, ends up in the root of the drive the car sees.

There is an image per board family and Debian release: `RPi234-ARMv8` covers the Pi Zero 2 W and the Pi 2 v1.2, 3, 4 and 400, `RPi5-ARMv8` covers the Pi 5. Bookworm is Debian 12 and the safer choice; Trixie is Debian 13. Both are the same teslausb. The original Zero and Zero W are ARMv6 and have no release image, so build one with `tools/build-image.sh RPi1-ARMv6 Bookworm` or prepare a card directly.

The image ships a 4 GB root filesystem rather than DietPi's 767 MB, and carries the source of the release it belongs to, so the device installs that version rather than whatever the branch happens to be that day.

### From an official DietPi image

Flash an official [DietPi image](https://dietpi.com/#download) for your board and run `tools/prepare-boot-partition.sh` against the card. This needs a Linux machine, and it is what you want if you would rather see exactly what gets written where, or you are installing from a branch rather than a release. `tools/build-image.sh <board> <Bookworm|Trixie>` builds a flashable image for any DietPi board, and needs no root.

### Which DietPi image

DietPi publishes one image per instruction set, and which one suits a board is not obvious from the name. These are DietPi's own recommendations, from their [supported hardware](https://dietpi.com/docs/hardware/) page:

| Board | Image | Bits |
| --- | --- | --- |
| Pi Zero, Zero W, Zero WH, Pi 1, CM1 | `DietPi_RPi1-ARMv6` | 32 |
| Pi 2 Model B v1.1 | `DietPi_RPi2-ARMv7` | 32 |
| **Pi Zero 2 W / WH**, Pi 2 v1.2, Pi 3, CM3/3+, Pi 4, CM4, Pi 400 | `DietPi_RPi234-ARMv8` | 64 |
| Pi 5, CM5, Pi 500 | `DietPi_RPi5-ARMv8` | 64 |

Two things that catch people out. The **Zero 2 W is a 64-bit board** and takes the ARMv8 image, despite having only 512 MB of RAM; the ARMv7 image is not a Zero 2 image, it is for the Pi 2 Model B v1.1. And a **Zero WH is not a Zero 2 WH**: the former is ARMv6, the latter ARMv8.

The ARMv6 image boots on every Pi, so choosing the wrong one usually works rather than failing, just with 32-bit packages. teslausb runs on either, and says which it found during setup: on a 64-bit capable board running a 32-bit image, it notes which image DietPi recommends and carries on. Picking 32-bit on a 512 MB board to save some memory is a legitimate choice, so it is never treated as an error.

* [Headless setup](https://github.com/nich227/teslausb/blob/main-dev/doc/OneStepSetup.md), which is the way to do it
* [Setting up the access point](./Setting-up-the-access-point), if you want the device to serve its own wifi network as well
* [Setting up a file share](https://github.com/nich227/teslausb/blob/main-dev/doc/SetupShare.md), [rsync](https://github.com/nich227/teslausb/blob/main-dev/doc/SetupRSync.md) or [rclone](https://github.com/nich227/teslausb/blob/main-dev/doc/SetupRClone.md) as the archive

### Naming the device

The device answers to `teslausb.local` out of the box, because avahi publishes
`<hostname>.local` and the hostname defaults to `teslausb`. Both are configurable:

```
export TESLAUSB_HOSTNAME=teslausb-Model3   # the machine's name, and its .local name
export TESLAUSB_MDNS_NAME=dashcam          # optional: advertise a different .local name
```

With only the first set, the device is `teslausb-Model3` and answers to
`teslausb-Model3.local`. Set both and it keeps the longer hostname while answering to
`dashcam.local`, which is less to type in a car. Names take letters, digits and
hyphens, not starting or ending with a hyphen; anything else is refused before the
card is even written, rather than leaving you with a device that never appears on the
network.

## What differs from the Raspberry Pi OS builds

If you have used teslausb before, these are the things that will surprise you:

* **There is no `pi` user.** Log in as `root` or `dietpi`, with the password you set as `OS_PASSWORD`.
* **SSH is OpenSSH.** DietPi ships dropbear, which teslausb replaces during setup, because the rsync archive backend runs rsync over ssh and dropbear provides no `ssh` client at all.
* **The access point runs on hostapd and dnsmasq**, alongside the normal wifi connection rather than instead of it, and needs no NetworkManager.
* **Wifi is required, not optional.** The device lives in a car with no ethernet, and DietPi cannot finish its own first boot without working credentials.
* **The pi-gen image pipeline is gone.** The images here are built from official DietPi images by `tools/build-image.sh`, and `tools/prepare-boot-partition.sh` prepares a card directly.
* **The console usually shows boot output, not a prompt.** The shell is running and will do whatever you type; the first keypress draws the prompt. See [Running on real hardware](./Running-on-real-hardware).

## Testing

Unusually for a project like this, the install is tested end to end: a VM installs itself from an official DietPi image and archives a clip to a second VM acting as a NAS, in about six minutes. See [Testing](./Testing).

## Running on real hardware

[What a first install on a Pi Zero 2 WH turned up](./Running-on-real-hardware): the things that are specific to DietPi, and the ones worth knowing before you decide something is broken.

## Hardware, power and troubleshooting

These are not specific to the DietPi port, and the upstream wiki remains the better source:

* [Hardware options](https://github.com/marcone/teslausb/wiki/Hardware)
* [Powering teslausb](https://github.com/marcone/teslausb/wiki/Power)
* [Troubleshooting](https://github.com/marcone/teslausb/wiki/Troubleshooting)
* [Frequently asked questions](https://github.com/marcone/teslausb/wiki/FAQ)
* [How a Tesla records Dashcam & Sentry footage](https://github.com/marcone/teslausb/wiki/How-a-Tesla-records-Dashcam-&-Sentry-footage)

## Credit

This is a fork of [marcone/teslausb](https://github.com/marcone/teslausb), which is where the project and nearly all of its ideas come from.
