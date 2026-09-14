# Running on real hardware

What a first install on a Raspberry Pi Zero 2 WH turned up. Most of it is about DietPi
differing from Raspberry Pi OS, and some of it is about telling a working device from a
broken one.

## The console shows boot output, not a prompt

This is the one that looks most like a failure and is not.

The autologin shell draws its prompt the moment it starts, and boot messages then land on
the console on top of it. readline only draws a prompt when it begins reading a line, so
what you are left looking at is output with nothing underneath it. The shell is alive the
whole time: type `echo hello` blind and it runs, prints `hello`, and leaves a prompt
behind. Any keypress fixes the display.

Before deciding a device is hung, try pressing Enter.

## Bluetooth needs firmware DietPi does not ship

The Tesla BLE feature could not work at all on a fresh DietPi install: the kernel asks for
`brcm/BCM43430A1.raspberrypi,model-zero-2-w.hcd`, does not find it, and the adapter never
comes up. The file comes from **`bluez-firmware`**, which Raspberry Pi OS installs by
default and DietPi does not, which is why upstream's package list never needed it.

Setup now installs `bluez`, `bluez-firmware` and `pi-bluetooth` where the platform has
them. `hciconfig hci0` should report `UP RUNNING`.

## Emergency mode after the root goes read-only

teslausb removes DietPi-RAMlog so it can own `/var/log` itself. RAMlog is what recreates
directories inside `/var/log` at each boot, so when it goes, `/var/log/nginx` goes with it,
and the fstab entry that mounts a tmpfs there has nothing to mount. That fails
`local-fs.target`, and the device drops into emergency mode: no network, no ssh, and with
no keyboard, no way in.

Both nginx mounts now carry `nofail` and the mount point is recreated while the root is
still writable. The same applies to the swap entry, which is removed along with the swap
file rather than left pointing at a file that no longer exists.

If you ever do land in emergency mode, the console is the only way in, which is why the
autologin and the display settings below matter.

## Shutdown used to hang on the cam disk

The mass-storage gadget holds `/backingfiles/cam_disk.bin` open for as long as it is
configured, so systemd cannot unmount `/backingfiles`: it waits for its timeout and gives
up with `failed unmounting backingfiles.mount`, leaving the cam filesystem to be repaired
on the next boot. `teslausb.service` now releases the gadget when it stops.

## An attached display going to sleep

DietPi ships `hdmi_blanking=1`, which its own `config.txt` describes as letting the display
go into standby after ten minutes without input. With no keyboard attached, nothing wakes it
again, so the screen goes dark and tells you nothing. The card is prepared with
`hdmi_blanking=0`, which blanks the output without switching it off and is the firmware's
own default.

## The root filesystem is small, and DietPi wants to expand it

DietPi ships a 767 MB root with about 140 MB free, and expands it over the whole card on
first boot. teslausb needs that space for recordings, so it creates
`/dietpi_skip_partition_resize` to stop the expansion. The consequence is worth knowing:
the same branch in DietPi's `fs_partition_resize.sh` also imports `dietpi.txt` and
`dietpi-wifi.txt` from the boot partition, so that import never runs here. The flashable
image handles configuration with DietPi's `Automation_Custom_PreScript.sh` hook instead,
which runs before DietPi configures the network.

A root that small is also tight for DietPi's own updates later, so setup warns below 3 GB.
The release images ship 4 GB; if you prepare a card yourself, growing the root partition
before first boot saves doing it afterwards.

## Configuration has to go where DietPi looks

Raspberry Pi images mount the FAT partition at `/boot/firmware`, and DietPi reads its own
settings from `/boot` on the **root filesystem**, which is ext4 and invisible to Windows
and macOS. teslausb's own config goes on the FAT partition, where `/teslausb` points.

`tools/prepare-boot-partition.sh` writes each file to the right partition, finds the root
filesystem by reading the partition table rather than assuming a number, and refuses rather
than guessing if it cannot.

## Things that cost a boot cycle

- **The write-protect slider on an SD adapter.** The device boots, runs, and silently
  writes nothing. If setup appears to do nothing at all and leaves no log, check the slider
  before anything else.
- **A card prepared from an old copy of the config.** Settings that were working the day
  before quietly disappear. The config on the card is the one that counts.

## What a healthy device looks like

```
systemctl --failed              # nothing
systemctl is-active teslausb    # active
findmnt -no OPTIONS /           # starts with ro
hciconfig hci0                  # UP RUNNING
cat /sys/kernel/config/usb_gadget/teslausb/functions/mass_storage.*/lun.*/file
                                # /backingfiles/cam_disk.bin
curl -o /dev/null -w '%{http_code}' http://teslausb.local/   # 200
```

Two bits of noise are expected and harmless: `systemd-tmpfiles` cannot create
`/var/log/wtmp` and friends on a read-only root, and `usb-link-watchdog.service` shows as
inactive because it is a timer-driven oneshot. Check `usb-link-watchdog.timer` instead.
