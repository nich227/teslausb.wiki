This is the wiki for the [DietPi port of teslausb](https://github.com/nich227/teslausb). DietPi is the only supported base here; Raspberry Pi OS is not supported, and there is no prebuilt teslausb image to download.

## Installing

Flash an official [DietPi image](https://dietpi.com/#download) for your board, put one config file on the boot partition, and the device installs itself on first boot.

* [Headless setup](https://github.com/nich227/teslausb/blob/main-dev/doc/OneStepSetup.md), which is the way to do it
* [Setting up the access point](./Setting-up-the-access-point), if you want the device to serve its own wifi network as well
* [Setting up a file share](https://github.com/nich227/teslausb/blob/main-dev/doc/SetupShare.md), [rsync](https://github.com/nich227/teslausb/blob/main-dev/doc/SetupRSync.md) or [rclone](https://github.com/nich227/teslausb/blob/main-dev/doc/SetupRClone.md) as the archive

## What differs from the Raspberry Pi OS builds

If you have used teslausb before, these are the things that will surprise you:

* **There is no `pi` user.** Log in as `root` or `dietpi`, with the password you set as `OS_PASSWORD`.
* **SSH is OpenSSH.** DietPi ships dropbear, which teslausb replaces during setup, because the rsync archive backend runs rsync over ssh and dropbear provides no `ssh` client at all.
* **The access point runs on hostapd and dnsmasq**, alongside the normal wifi connection rather than instead of it, and needs no NetworkManager.
* **Wifi is required, not optional.** The device lives in a car with no ethernet, and DietPi cannot finish its own first boot without working credentials.
* **The pi-gen image pipeline is gone.** `tools/prepare-boot-partition.sh` prepares the card instead.

## Testing

Unusually for a project like this, the install is tested end to end: a VM installs itself from an official DietPi image and archives a clip to a second VM acting as a NAS, in about six minutes. See [Testing](./Testing).

## Hardware, power and troubleshooting

These are not specific to the DietPi port, and the upstream wiki remains the better source:

* [Hardware options](https://github.com/marcone/teslausb/wiki/Hardware)
* [Powering teslausb](https://github.com/marcone/teslausb/wiki/Power)
* [Troubleshooting](https://github.com/marcone/teslausb/wiki/Troubleshooting)
* [Frequently asked questions](https://github.com/marcone/teslausb/wiki/FAQ)
* [How a Tesla records Dashcam & Sentry footage](https://github.com/marcone/teslausb/wiki/How-a-Tesla-records-Dashcam-&-Sentry-footage)

## Credit

This is a fork of [marcone/teslausb](https://github.com/marcone/teslausb), which is where the project and nearly all of its ideas come from.
