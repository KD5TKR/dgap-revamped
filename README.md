# dgap — Digi International Multiport Serial Driver for Modern Linux

Out-of-tree Linux kernel module for Digi International FEP5-based multiport serial cards. Ported from the Linux 4.5 staging tree (`drivers/staging/dgap`) to build and run on modern kernels (5.15–6.x), with particular attention to Linux Mint.

## Background

The dgap driver was removed from mainline Linux at the 4.6 merge window (March 2016) solely due to lack of an active maintainer — not because of any hardware or code quality issue. The 4.5 staging version is a solid base: it already uses `tty_port`, `tty_alloc_driver()`, `request_firmware()`, proper PCI probe, and DEVICE_ATTR/sysfs. Only a handful of kernel APIs had changed in the intervening years.

## Supported Hardware

All Digi International AccelePort PCI cards using the FEP5 firmware interface:

| Card | Ports |
|------|-------|
| AccelePort Xr920 2 port | 2 |
| AccelePort Xr920 4 port | 4 |
| AccelePort Xr920 8 port | 8 |
| AccelePort Xr920 8 port (HP) | 8 |
| AccelePort Xr | 8 |
| AccelePort Xr (PLX) | 8 |
| AccelePort Xr 422 | 8 |
| AccelePort Xr (IBM) | 8 |
| AccelePort Xr (SAIP) | 8 |
| AccelePort Xr (BULL) | 8 |

## Requirements

- Linux kernel 5.15 or newer (tested through 6.x)
- Kernel headers for your running kernel
- `gcc`, `make`
- For DKMS: `dkms` package

## Building

```bash
make
sudo make install   # installs module + runs depmod
```

Or with an explicit kernel tree:

```bash
make KDIR=/lib/modules/6.8.0-50-generic/build
```

## DKMS (Recommended)

DKMS rebuilds the module automatically on kernel upgrades.

```bash
sudo mkdir -p /usr/src/dgap-4.5-mint-1
sudo cp dgap.c dgap.h Makefile dkms.conf /usr/src/dgap-4.5-mint-1/
sudo dkms add -m dgap -v 4.5-mint-1
sudo dkms build -m dgap -v 4.5-mint-1
sudo dkms install -m dgap -v 4.5-mint-1
```

## Firmware

The driver uses `request_firmware()` to load board firmware at probe time — no separate userspace download daemon is needed. Place the firmware files in `/lib/firmware/dgap/`:

```bash
sudo mkdir -p /lib/firmware/dgap
sudo cp firmware/dgap/xrbios.bin firmware/dgap/xrfep.bin /lib/firmware/dgap/
```

`xrbios.bin` and `xrfep.bin` are the firmware pair for FEP5 cards (AccelePort Xr/Xr920). These are the Digi-supplied binary blobs from the original driver distribution.

## Configuration

Copy the provided `dgap.conf` to `/lib/firmware/dgap/`:

```bash
sudo cp firmware/dgap/dgap.conf /lib/firmware/dgap/
```

The config file uses the grammar parsed by `dgap_parsefile()` in the driver. The provided `dgap.conf` is a minimal single-board configuration that matches the first board of a compatible type found by the PCI subsystem. If you have multiple boards or need non-default port numbering, edit `dgap.conf` before loading the module — paste any parse errors from `dmesg` into an issue and they can be diagnosed quickly.

## Loading

```bash
sudo insmod dgap.ko
dmesg | tail -40
ls /dev/tty_dgap*
```

Ports appear as `/dev/tty_dgap_<boardnum>_<portnum>` (zero-indexed). Printer/aux units get a separate device set with the same numbering scheme. The management character device uses major number 22, which Digi was allocated for this purpose. If `insmod` fails with `-EBUSY`, check `cat /proc/devices` for a conflict on major 22.

## What Was Ported

All changes from the 4.5 source are documented in [PORTING_NOTES.md](PORTING_NOTES.md). In summary:

- **Timer API**: `setup_timer()` → `timer_setup()`, updated callback signature
- **Tasklet API**: `tasklet_init()` with `unsigned long` callback → `tasklet_setup()` + `from_tasklet()`; split `dgap_poll_tasklet` into worker + wrapper
- **`class_create()`**: version-gated to drop `THIS_MODULE` argument on kernel ≥ 6.4
- **`write_room` / `chars_in_buffer`**: return type changed to `unsigned int`
- **`put_tty_driver()`**: renamed to `tty_driver_kref_put()`
- **`DRIVER_ATTR()`**: macro removed; rebuilt as `struct driver_attribute` + `__ATTR()`
- **`tty_check_change()`**: replaced with a local stub (see PORTING_NOTES for details)
- **`TTY_DO_WRITE_WAKEUP`** and direct `ldisc->ops->write_wakeup` call: removed in 5.14; replaced with `tty_wakeup()`
- **sysfs `show` callbacks**: `snprintf(buf, PAGE_SIZE, ...)` → `sysfs_emit()` / `sysfs_emit_at()` throughout
- **`dgap_set_firmware_event()`**: fixed pre-existing copy-paste bug where `UN_EMPTY` path checked `UN_LOW` instead

The FEP5 protocol logic, channel/port management, IRQ handling, and termios processing are unchanged from the upstream 4.5 source.

## Status

- Builds cleanly against Linux 5.15 and 6.x kernels
- No hardware-in-the-loop testing has been performed by the porter — the FEP5 logic is unmodified upstream code that worked in 4.5
- If you have one of these cards and test it, please open an issue with your results

## License

GPL v2 — see source file headers. Original driver copyright 2003 Digi International / Scott H. Kilau.
