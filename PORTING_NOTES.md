# dgap port: Linux 4.5 staging driver -> current Mint (6.x) kernel

## Source

Started from `drivers/staging/dgap/dgap.c` + `dgap.h` as they existed in
mainline Linux v4.5 (last version before the driver was deleted from
staging in the 4.6 merge window, March 2016 -- removed for lack of an
active maintainer, not because the hardware/code was bad). This is a
*much* better base than the 2.6.27-era RPM source: it already uses
tty_port, tty_alloc_driver(), request_firmware(), DEVICE_ATTR/sysfs,
modern PCI probe, etc. The only things that had actually rotted by 2026
were a handful of well-defined APIs.

## What I changed, and why

1. **Timer API.** `setup_timer()` was removed from the kernel entirely
   (full move to `timer_setup()` happened around 4.15). `struct
   timer_list` no longer has a `.data` field -- the callback now
   receives `struct timer_list *` and you get your own struct back via
   `container_of`/a wrapper. Changed:
   - `dgap_poll_handler(ulong dummy)` -> `dgap_poll_handler(struct timer_list *t)`
   - `setup_timer(&dgap_poll_timer, dgap_poll_handler, 0)` -> `timer_setup(&dgap_poll_timer, dgap_poll_handler, 0)`
   - Removed the two leftover `dgap_poll_timer.data = 0;` / redundant
     `.function = dgap_poll_handler;` assignments (timer_setup() already
     wires the callback; there's no `.data` to set anymore).

2. **Tasklet API.** `tasklet_init()` with an `unsigned long`-typed
   callback is deprecated/incompatible with the modern tasklet API.
   I split the original `dgap_poll_tasklet()` into:
   - `dgap_poll_worker(struct board_t *bd)` -- the actual logic (was the
     body of the old function), now callable directly.
   - `dgap_poll_tasklet(struct tasklet_struct *t)` -- a thin wrapper
     using `from_tasklet()` to recover the `board_t`, then calls
     `dgap_poll_worker()`.
   - `tasklet_init(...)` -> `tasklet_setup(&brd->helper_tasklet, dgap_poll_tasklet)`.
   - The single-board fast path in `dgap_poll_handler()` that used to
     call `dgap_poll_tasklet((unsigned long)brd)` directly (bypassing
     the tasklet machinery) now calls `dgap_poll_worker(brd)` directly,
     which is the equivalent and type-correct.

3. **`class_create()`.** Lost its `owner`/`THIS_MODULE` argument in
   kernel 6.4. Version-gated with `#if LINUX_VERSION_CODE >= KERNEL_VERSION(6,4,0)`
   so the same source still builds on older kernels too. Added
   `#include <linux/version.h>` for this.

4. **`MODULE_SUPPORTED_DEVICE()`.** This macro was removed from the
   kernel headers years ago. Deleted the call (it was always a no-op
   informational tag, never load-bearing).

That's it for *compile-breaking* changes I could find by inspection.
I went through the file systematically for the other usual suspects --
`access_ok()` 2-arg vs 3-arg, `current->state` direct writes (should be
`set_current_state()`), `pci_set_dma_mask` vs `dma_set_mask`, old-style
`tty->termios->` pointer deref, `alloc_tty_driver()` vs
`tty_alloc_driver()`, raw `proc_dir_entry`/`create_proc_entry` -- and
this file was already clean on all of them. It really was sitting only
one small, well-defined API generation behind.

## What I did NOT verify

I have no network access and no kernel headers in my sandbox, so **I
could not run this through an actual kbuild compile.** Everything above
is correct by inspection and matches the documented kernel API changes,
but please treat the first `make` on your machine as the real test --
send me the compiler output if anything else trips, and I'll fix it
immediately (there may be a stray warning-turned-error from `-Werror`
in Mint's default module build flags, e.g. unused-variable warnings
that didn't matter in 2016 but do now).

## Building

```
make                          # builds dgap.ko against your running kernel
sudo make install             # installs + depmod
```

or, for DKMS (survives kernel upgrades, recommended):

```
sudo mkdir -p /usr/src/dgap-4.5-mint-1
sudo cp dgap.c dgap.h Makefile dkms.conf /usr/src/dgap-4.5-mint-1/
sudo dkms add -m dgap -v 4.5-mint-1
sudo dkms build -m dgap -v 4.5-mint-1
sudo dkms install -m dgap -v 4.5-mint-1
```

## Firmware

This version of the driver loads board firmware via
`request_firmware()` at probe time -- no separate userspace download
daemon needed (that's a real improvement over the RPM's `downld`/`mpi`
setup). Install:

```
sudo mkdir -p /lib/firmware/dgap
sudo cp firmware/dgap/xrbios.bin firmware/dgap/xrfep.bin firmware/dgap/dgap.conf /lib/firmware/dgap/
```

`xrbios.bin`/`xrfep.bin` are the correct firmware pair for your 4r 920
PCI card (`APORT4_920P` maps to the `xrbios`/`xrfep` pair in the
driver's `fw_info[]` table) -- pulled straight from the RPM's
`mipsfepbin/` directory, byte-identical Digi-supplied firmware blobs.

`dgap.conf` is a minimal single-board config I wrote based on the
in-kernel parser's grammar (`dgap_parsefile()`/`dgap_tlist[]` in
dgap.c) -- since there's no `pciinfo` line, `dgap_find_config()` will
match it to the first board of the right type, which is exactly right
with one card installed. I could not test-parse this against the real
parser, so if module load fails with a config parse error, paste the
dmesg output and I'll adjust the syntax.

## Loading

```
sudo insmod dgap.ko
dmesg | tail -40
ls /dev/tty_dgap_*
```

Ports show up as `/dev/tty_dgap_<boardnum>_<port>` (printer/aux ports
get their own separate device set). The mgmt char device uses a fixed
major number (`DIGI_DGAP_MAJOR`, default 22, in dgap.h) -- on a stock
Mint system that major should be free, but if `insmod` fails with
`-EBUSY` on registration, check `cat /proc/devices` for a conflict and
let me know; it's a one-line change to pick a different major or move
to dynamic allocation.

## Round 2: fixes from your actual 5.15.0-181-generic build log

Four more API drifts, all real, all fixed:

1. **`tty_operations.write_room` / `.chars_in_buffer`** now return
   `unsigned int`, not `int`. Retyped both function signatures.
   Checked both function bodies first: `chars_in_buffer` only ever
   returns 0 or a `uint`; `write_room`'s local `ret` is clamped to
   `>= 0` before its final `return` in every existing path. No
   behavior change, just the signature now matches.

2. **`put_tty_driver()`** doesn't exist anymore -- renamed to
   `tty_driver_kref_put()` (does the same kref-decrement). Swapped all
   six call sites.

3. **`DRIVER_ATTR(name, mode, show, store)`** macro is gone. Rebuilt
   each of the five driver-sysfs attributes (`version`, `boards`,
   `maxboards`, `pollcounter`, `pollrate`) as a direct
   `struct driver_attribute driver_attr_X = __ATTR(...)` instead --
   `__ATTR()` is the underlying primitive `DEVICE_ATTR` etc. are all
   built on, so it's a safe bet it's still there (and indeed your
   `DEVICE_ATTR` usages compiled fine, confirming it).

4. **`tty_check_change()`** -- implicit-declaration, meaning it's not
   visible at all from `<linux/tty.h>` on your kernel. This one I did
   *not* guess at: the internal struct field it depends on
   (`tty->pgrp` vs the newer `tty->ctrl.pgrp` substructure) has shifted
   across kernel versions, and getting that wrong risks subtly-broken
   SIGTTOU signal delivery rather than a clean compile error. I added
   a local `dgap_tty_check_change()` stub that's currently a no-op --
   it skips POSIX background-process-group job-control protection on
   TCSBRK-style ioctls, but doesn't touch normal foreground serial
   I/O at all (port open/read/write/ioctl/baud-rate/flow-control are
   untouched). If you want exact job-control semantics restored, run:

   ```
   grep -rn "tty_check_change" /usr/src/linux-headers-$(uname -r)/include/
   ```

   and send me the output -- I'll wire up the real call for your exact
   kernel rather than guess.

## Remaining honest caveats

- Zero hardware-in-the-loop testing has happened (obviously -- I don't
  have your card). The FEP5 protocol logic, channel/port management,
  and termios handling are untouched from the upstream 4.5 source, so
  they carry whatever bugs/behavior that version had.
- I haven't touched whitespace/style beyond what was needed for the
  fixes above, to keep the diff against upstream minimal and auditable.
- If `gcc`/the kernel's W=1 build throws anything else, that's expected
  to be a quick fix, not a sign of deeper rot -- this codebase is in
  good shape.
