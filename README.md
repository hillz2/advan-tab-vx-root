# Root Advan Tab VX (1013) — Bootloader Unlock & Magisk v31.1

English guide for the **Advan Tab VX (model 1013, Unisoc UMS512 / Tiger T618, Android 11, build 62720)**.

This repo provides:

- A beginner-friendly walkthrough for rooting and restoring.
- A strict operational runbook for AI agents / technical users.
- Ready-to-flash boot images verified on a real device:
  - `magisk_patched_boot_a_resigned.img` — `boot_a` patched with Magisk v31.1 and re-signed with the stock AVB key.
  - `boot_a_stock.img` — 64 MiB stock `boot_a` dump to restore the original state.
- `SHA256SUMS.txt` for download verification.

> **Warning:** Everything here modifies the boot partition and can cause a bootloop, data loss, or void your warranty. Proceed at your own risk. Do not write any partition other than `boot_a` unless you fully understand what you are doing.

---

## Tested device summary

| Item | Value |
|---|---|
| Product | Advan Tab VX (`TAB_VX`), model `1013` |
| SoC / board | Unisoc UMS512 (Tiger T618), `ums512_1h10` |
| Android | 11 (`RP1A.201005.001`) |
| Build / incremental | `62720` |
| Fingerprint | `ADVAN/TAB_VX/ADVAN_TAB_VX:11/RP1A.201005.001/62720:user/release-keys` |
| Active slot during testing | `_a` (A/B, dynamic partitions) |
| Bootloader | Already unlocked during testing (`ro.boot.vbmeta.device_state=unlocked`, `verifiedbootstate=orange`) |
| Root | Magisk v31.1 (`31.1:MAGISK:R`, `31.1:MAGISKSU`) |
| Final boot state | `verifiedbootstate=orange`, `veritymode=enforcing` |

**Important:** The boot images in the Release are only for the fingerprint/build above. If your device has a different build, **do not flash the prebuilt images**; back up and patch your own boot image.

---

## Downloads

Release page:
`https://github.com/hillz2/advan-tab-vx-root/releases/tag/v1.0`

| File | Size | SHA-256 |
|---|---:|---|
| `magisk_patched_boot_a_resigned.img` | 67,108,864 bytes (64 MiB) | `b0c7683f556d393d3223e90e1a6b9d081a77f57f1c17c36e9aaaff3d7e4ab8c2` |
| `boot_a_stock.img` | 67,108,864 bytes (64 MiB) | `a405897987b7a92b608b5a7995f3aad47158f9d9e83045f8dcc22077a4e64a80` |

Official Magisk APK (not hosted in this repo):
`https://github.com/topjohnwu/Magisk/releases/download/v31.1/Magisk-v31.1.apk`
SHA-256: `89cefac0a318afa39fb3880c45c87b036c05bc1ebf02a7a715b7f8d7c26ac6e7`

Verify checksums after downloading:

```bash
sha256sum -c SHA256SUMS.txt
```

or:

```bash
echo 'b0c7683f556d393d3223e90e1a6b9d081a77f57f1c17c36e9aaaff3d7e4ab8c2  magisk_patched_boot_a_resigned.img' | sha256sum -c -
echo 'a405897987b7a92b608b5a7995f3aad47158f9d9e83045f8dcc22077a4e64a80  boot_a_stock.img' | sha256sum -c -
```

This repo **does not** include the signing private key (`rsa4096_boot.pem`), FDL files, cookies, or personal data.

---

# 1. Beginner's Guide (step by step)

This guide uses the prebuilt boot images, so you do not need to patch or re-sign anything yourself. The main guide was tested on **Linux**. A Windows `spd_dump` build exists upstream, but it was not tested here.

## 1.1 What you need

- Advan Tab VX model 1013 with build **62720** and an already **unlocked** bootloader.
- A Linux PC with `adb`, `python3`, `curl`/a browser, and a good USB cable.
  - A direct USB port on the PC is recommended; avoid hubs.
- The two image files from the Release above.
- The Magisk v31.1 APK from the official GitHub release.
- Tablet battery at least 50–70%.
- Back up your important data first.

Quick check from the PC:

```bash
adb devices
adb shell getprop ro.product.model
adb shell getprop ro.boot.slot_suffix
adb shell getprop ro.build.version.incremental
adb shell getprop ro.build.fingerprint
adb shell getprop ro.boot.vbmeta.device_state
adb shell getprop ro.boot.verifiedbootstate
```

Expected output:

- model `1013`
- slot `_a`
- incremental `62720`
- fingerprint `ADVAN/TAB_VX/ADVAN_TAB_VX:11/RP1A.201005.001/62720:user/release-keys`
- device state `unlocked`
- verified boot state `orange`

If the bootloader is still `locked` or the build differs, **stop here**. See [Unlock Bootloader](#2-unlock-bootloader-reference-only-upstream) and do not continue to flashing.

## 1.2 Create a working directory and download the files

```bash
mkdir -p ~/advan-root
cd ~/advan-root
```

Download from the GitHub Release page (with a browser or `curl -LO <url>`):

- `magisk_patched_boot_a_resigned.img`
- `boot_a_stock.img`
- `SHA256SUMS.txt`
- `Magisk-v31.1.apk` from the official Magisk v31.1 release

Verify checksums:

```bash
sha256sum -c SHA256SUMS.txt
sha256sum Magisk-v31.1.apk
# must be 89cefac0a318afa39fb3880c45c87b036c05bc1ebf02a7a715b7f8d7c26ac6e7
```

## 1.3 Prepare the Unisoc tools, FDL files, and USB permissions

1. Download the `spd_dump` Linux build from TomKing062 upstream:
   `https://github.com/TomKing062/spreadtrum_flash` (see the musl nightly build linked from the upstream README or nightly.link page).
2. Download `ums512_GIONEE_GT9.zip` from the upstream 1.72 release:
   `https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/releases/download/1.72/ums512_GIONEE_GT9.zip`
3. Download the Linux musl build 252 archive:
   `https://nightly.link/TomKing062/action_spd_dump_it/workflows/build-musl/main/spd_dump_it_main_252_ff4c2fa_x86_64-unknown-linux-musl.zip`
4. Extract the required files into the working directory:

```bash
cd ~/advan-root
unzip -o ums512_GIONEE_GT9.zip -d fdl_gionee
cp fdl_gionee/fdl1-dl.bin fdl_gionee/fdl2-dl.bin fdl_gionee/custom_exec_no_verify_3ee8.bin .
unzip -o spd_dump.zip
cp spd_dump-main-x86_64-unknown-linux-musl spd_dump
chmod +x spd_dump
sha256sum spd_dump
# must be 4492289eb0c8f2b3e46faae58fd2fd18f5f372f379c8b795baa8ee3ecbf198c1
```

5. Create `spd_dump_patched` (used during verification; works around a failure in a specific USB control-transfer check):

```bash
cp spd_dump spd_dump_patched
python3 - <<'EOF'
from pathlib import Path
p = Path('spd_dump_patched')
d = bytearray(p.read_bytes())
# Only for the upstream build: ver:252, git sha1 ff4c2fa..., size 1,575,752 bytes
assert len(d) == 1575752, len(d)
assert d[0xf0ac:0xf0ae] == bytes.fromhex('7824'), d[0xf0ac:0xf0ae].hex()
d[0xf0ac:0xf0ae] = bytes.fromhex('9090')
p.write_bytes(d)
EOF
chmod +x spd_dump_patched
sha256sum spd_dump_patched
# the same build must produce:
# 4f7a5cfde79b1e7b8ff6ca9db2ee73591e284aef6f7a1ebf1bed5033c2184457
```

If the size or the bytes at offset `0xf0ac` differ, **do not force the patch**; use the unmodified `spd_dump` or a matching build.

6. Grant USB access for the Unisoc vendor ID (`1782`):

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="1782", MODE="0666"' | sudo tee /etc/udev/rules.d/51-unisoc.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Unplug and replug the USB cable if necessary.

## 1.4 Put the tablet into Download Mode

The tablet must enter Unisoc BootROM mode. On Linux it appears as `1782:4d00` with `bcdDevice 2.02` (High Speed). The window is only about **18 seconds**, so prepare the flash command in a terminal before doing the physical steps.

Physical sequence:

1. Unplug the USB cable from the tablet.
2. Power the tablet off completely: hold **Power** for about 15–20 seconds until the screen is fully off.
3. Press and hold **Volume Down** (do not press Power).
4. While still holding Volume Down, plug the USB cable directly into the PC (not through a hub).
5. Keep holding Volume Down for about 10 seconds. The screen stays black.

On the PC terminal, you can monitor:

```bash
lsusb | grep '1782:4d00'
grep -h '^PRODUCT=1782/4d00' /sys/bus/usb/devices/*/uevent
```

`PRODUCT=1782/4d00/202` means BootROM version `2.02` has been detected. If it does not appear, repeat the physical steps (sometimes **Volume Up** or both volume buttons are needed).

> **Note:** If the tablet enters fastboot/logo mode instead and `fastboot` does not respond, do not use it. Hold Power for 15–20 seconds to force a shutdown, then enter Download Mode again.

## 1.5 Flash the Magisk boot image

Run the command below **before** starting the physical steps in 1.4, so the listener catches the BootROM as soon as it appears:

```bash
cd ~/advan-root

# Wait for any old 1782:4d00 device to disappear (if present)
while grep -q '^PRODUCT=1782/4d00/202$' /sys/bus/usb/devices/*/uevent 2>/dev/null; do sleep 0.1; done

echo "Waiting for BootROM 1782:4d00 bcd=2.02... Do the physical steps now."
while ! grep -q '^PRODUCT=1782/4d00/202$' /sys/bus/usb/devices/*/uevent 2>/dev/null; do sleep 0.1; done
sleep 0.2
echo "BootROM detected, flashing boot_a..."

./spd_dump_patched --wait 20 --verbose 1 \
  exec_addr 0x3ee8 \
  fdl fdl1-dl.bin 0x5500 \
  fdl fdl2-dl.bin 0x9efffe00 \
  exec timeout 30000 blk_size 0x8000 \
  partition_list partitions.xml \
  skip_confirm 1 g_w_force 0 rawdata 0 \
  write_part boot_a "$PWD/magisk_patched_boot_a_resigned.img" \
  reset
```

Signs of success:

- `Write Part Done: boot_a, target: 0x4000000, written: 0x4000000`
- The command exits with code `0` and the tablet reboots automatically.
- No repartitioning occurs; this command only writes `boot_a`.

If you see `find port failed`, `timeout`, or `LIBUSB_ERROR_IO` before the write, unplug the cable, force-shutdown the tablet, and repeat from step 1.4. Do not reuse a stuck FDL2 session.

## 1.6 Boot, install Magisk, and verify root

Wait for the tablet to boot into Android (this may take a few minutes). Once the lock screen appears, **unlock the screen** so user services become active.

Install the Magisk app (if not already installed):

```bash
cd ~/advan-root
adb install -r Magisk-v31.1.apk
```

Check root from the PC:

```bash
adb shell 'getprop ro.boot.verifiedbootstate; getprop ro.boot.veritymode'
adb shell 'magisk -v; magisk -V; su -v'
adb shell 'su -c id'
```

Expected output:

- `verifiedbootstate`: `orange`
- `veritymode`: `enforcing`
- `magisk -v`: `31.1:MAGISK:R`
- `magisk -V`: `31100`
- `su -v`: `31.1:MAGISKSU`
- `su -c id`: `uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0`

## 1.7 Grant root in the Magisk app (required for Magisk v31.1)

Magisk v31.1 **does not show a permission prompt when an app requests `su`**. Requests from apps/Shell that have not been granted access are rejected immediately (`Permission denied`). This does not mean root is broken.

How to grant access:

1. Open the **Magisk** app on the tablet (make sure the screen is unlocked).
2. Open the **Superuser** tab.
3. Tap **+** (Grant Superuser).
4. Find **Shell** / `com.android.shell` (for ADB) or the app you want.
5. Enable/allow it.

Repeat for every other root app you plan to use. Then test again:

```bash
adb shell 'su -c id'
```

If needed, check the Magisk policy list:

```bash
adb shell 'su -c "magisk --sqlite \"SELECT * FROM policies;\""'
# example row for Shell: uid=2000|policy=2|...
```

## 1.8 How to return to stock (unroot)

If you want to return to the original state, flash `boot_a_stock.img` the same way as in step 1.5 (change the file name in `write_part`). After the tablet boots into Android, uninstall the Magisk app if desired.

```bash
cd ~/advan-root
# Run the same BootROM wait loop as in 1.5, then:
./spd_dump_patched --wait 20 --verbose 1 \
  exec_addr 0x3ee8 \
  fdl fdl1-dl.bin 0x5500 \
  fdl fdl2-dl.bin 0x9efffe00 \
  exec timeout 30000 blk_size 0x8000 \
  partition_list partitions.xml \
  skip_confirm 1 g_w_force 0 rawdata 0 \
  write_part boot_a "$PWD/boot_a_stock.img" \
  reset
```

Signs of success: `Write Part Done: boot_a, target: 0x4000000, written: 0x4000000` and exit code `0`.

**Before an OTA update:** restore `boot_a_stock.img` first. OTA updates usually fail or remove root if the boot image is still modified.

## 1.9 Quick troubleshooting

| Symptom | Common cause | Fix |
|---|---|---|
| Tablet bootloops after flashing | Wrong boot image / AVB signature mismatch | Enter Download Mode, flash `boot_a_stock.img` |
| `su: Permission denied` | App/Shell not granted in Magisk v31.1 | Open Magisk → Superuser → + → select Shell/app |
| `Error type 3` / Magisk activity not found | Screen still locked (Direct Boot) | Unlock the screen, then open the Magisk app |
| `spd_dump` cannot find the port | Missed BootROM timing or USB permissions are wrong | Make sure the udev rule is installed, start the listener first, then repeat the physical steps |
| `LIBUSB_ERROR_IO` / timeout while reading/writing | Stuck FDL2 session | Unplug the cable, force-shutdown, re-enter Download Mode |
| Fastboot does not respond | The device's fastboot interface is broken | Do not use fastboot; use Download Mode + `spd_dump` |

---

# 2. Unlock Bootloader (reference only, upstream)

> **Status:** On the test device, the bootloader was **already unlocked** before rooting began (`ro.boot.vbmeta.device_state=unlocked`, `ro.boot.verifiedbootstate=orange`). The from-scratch unlock procedure below is based on TomKing062's upstream release (`ums512_GIONEE_GT9.zip` → `unlock.bat`) and **was not executed again** during this documentation session. Devices, ROMs, and risks may differ.

Check unlock status from Android:

```bash
adb shell getprop ro.boot.vbmeta.device_state   # must be unlocked
adb shell getprop ro.boot.verifiedbootstate     # must be orange
adb shell getprop ro.boot.flash.locked          # 0 if unlocked
```

## 2.1 Unlock requirements

- `spd_dump` (upstream `spreadtrum_flash`) and drivers/udev rules as in section 1.3.
- `ums512_GIONEE_GT9.zip` from:
  `https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/releases/download/1.72/ums512_GIONEE_GT9.zip`
- Official upstream guide: `https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/wiki`
- Back up important data: unlocking the bootloader usually wipes user data.

## 2.2 Summary of the `unlock.bat` flow

In the upstream archive, the TOS file is named `tos.bin`, while `unlock.bat` calls `trustos.bin`. Copy/rename `tos.bin` to `trustos.bin` or adjust the command. `chsize.exe` is a Windows binary; on Linux, compile `chsize.c` from the upstream repo or run it through Wine.

Upstream batch flow (run in a directory containing the FDL files and `custom_exec_no_verify_3ee8.bin`):

```bat
:: 1) Back up splloader, then erase both copies (enter BootROM download mode)
spd_dump --wait 300 exec_addr 0x3ee8 fdl fdl1-dl.bin 0x5500 fdl fdl2-dl.bin 0x9efffe00 exec r splloader e splloader e splloader_bak reset
chsize splloader.bin
rename "splloader.bin" "u-boot-spl-16k-sign.bin"

:: 2) Run the unlock (sometimes needs to be run twice)
spd_dump --wait 300 exec_addr 0x3ee8 fdl fdl1-boot.bin 0x5500 fdl fdl2-cboot.bin 0x9efffe00 fdl trustos.bin 0x9405fe00 fdl teecfg.bin 0x9403fe00 fdl sml.bin 0x93fffe00 exec

:: 3) Check unlock status in miscdata (64 bytes).
::    All 64 bytes zero = still locked.
::    32-byte string + 16-byte hash + 16-byte hash = unlocked.
spd_dump exec_addr 0x3ee8 fdl fdl1-dl.bin 0x5500 fdl fdl2-dl.bin 0x9efffe00 exec verbose 2 read_part miscdata 8192 64 m.bin reset

:: 4) Restore splloader
spd_dump exec_addr 0x3ee8 fdl fdl1-dl.bin 0x5500 fdl fdl2-dl.bin 0x9efffe00 exec w splloader u-boot-spl-16k-sign.bin reset
```

Notes:

- If you see a port-not-found error, close and repeat the batch/commands from the beginning.
- Newer `spd_dump` versions may save the `r splloader` result into a timestamped subdirectory; adjust the `splloader.bin` path before running `chsize`.
- `spd_dump` needs `custom_exec_no_verify_3ee8.bin` in the working directory for `exec_addr 0x3ee8`.
- After a successful unlock, continue to the root guide in section 1 or 3.

---

# 3. AI Agent Guide (operational runbook)

This section is written for AI agents or technical operators. Follow it exactly; **fail closed** if any assumption does not match.

## 3.1 Goal and constraints

Goal: install Magisk v31.1 on the Advan Tab VX build 62720 by writing **only** the `boot_a` partition.

Prohibitions:

- Do not write any other partition (`vbmeta*`, `splloader`, `boot_b`, `super`, `userdata`, etc.).
- Do not repartition, do not wipe (`rawdata 0`, `g_w_force 0`, `skip_confirm 1`).
- Do not use fastboot on this device: `fastboot getvar all` returns nothing / protocol error; flashing via fastboot is unreliable.
- Never publish the private key `rsa4096_boot.pem`, device serial, host paths, cookies, or tokens.
- Do not continue if the build/fingerprint/slot/hash does not match.
- Do not reuse a stuck FDL2 session; always start from a fresh BootROM (`1782:4d00`, `bcdDevice 2.02`, High Speed).

## 3.2 Target invariants (must be checked)

From `adb shell getprop`:

| Property | Required value |
|---|---|
| `ro.product.model` | `1013` |
| `ro.boot.hardware` | `ums512_1h10` |
| `ro.boot.slot_suffix` | `_a` |
| `ro.build.version.incremental` | `62720` |
| `ro.build.fingerprint` | `ADVAN/TAB_VX/ADVAN_TAB_VX:11/RP1A.201005.001/62720:user/release-keys` |
| `ro.boot.vbmeta.device_state` | `unlocked` |
| `ro.boot.verifiedbootstate` | `orange` |

If any value does not match, stop and report. Do not flash the release images.

## 3.3 Artifacts and checksums

| Artifact | SHA-256 |
|---|---|
| `magisk_patched_boot_a_resigned.img` | `b0c7683f556d393d3223e90e1a6b9d081a77f57f1c17c36e9aaaff3d7e4ab8c2` |
| `boot_a_stock.img` | `a405897987b7a92b608b5a7995f3aad47158f9d9e83045f8dcc22077a4e64a80` |
| `Magisk-v31.1.apk` (upstream) | `89cefac0a318afa39fb3880c45c87b036c05bc1ebf02a7a715b7f8d7c26ac6e7` |
| `spd_dump` upstream build 252 (`ff4c2fa`) | `4492289eb0c8f2b3e46faae58fd2fd18f5f372f379c8b795baa8ee3ecbf198c1` |
| `spd_dump_patched` (offset `0xf0ac`: `78 24` → `90 90`) | `4f7a5cfde79b1e7b8ff6ca9db2ee73591e284aef6f7a1ebf1bed5033c2184457` |

Asset URLs (tag `v1.0`):

```text
https://github.com/hillz2/advan-tab-vx-root/releases/download/v1.0/magisk_patched_boot_a_resigned.img
https://github.com/hillz2/advan-tab-vx-root/releases/download/v1.0/boot_a_stock.img
https://github.com/hillz2/advan-tab-vx-root/releases/download/v1.0/SHA256SUMS.txt
```

## 3.4 Tooling and directory layout

```bash
WORK="$HOME/advan-root"
mkdir -p "$WORK" && cd "$WORK"

curl -fL -O https://github.com/hillz2/advan-tab-vx-root/releases/download/v1.0/magisk_patched_boot_a_resigned.img
curl -fL -O https://github.com/hillz2/advan-tab-vx-root/releases/download/v1.0/boot_a_stock.img
curl -fL -O https://github.com/hillz2/advan-tab-vx-root/releases/download/v1.0/SHA256SUMS.txt
curl -fL -O https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/releases/download/1.72/ums512_GIONEE_GT9.zip
curl -fL -o Magisk-v31.1.apk https://github.com/topjohnwu/Magisk/releases/download/v31.1/Magisk-v31.1.apk
curl -fL -o spd_dump.zip https://nightly.link/TomKing062/action_spd_dump_it/workflows/build-musl/main/spd_dump_it_main_252_ff4c2fa_x86_64-unknown-linux-musl.zip

sha256sum -c SHA256SUMS.txt
unzip -o ums512_GIONEE_GT9.zip -d fdl_gionee
cp fdl_gionee/fdl1-dl.bin fdl_gionee/fdl2-dl.bin fdl_gionee/custom_exec_no_verify_3ee8.bin .
unzip -o spd_dump.zip
cp spd_dump-main-x86_64-unknown-linux-musl spd_dump
chmod +x spd_dump
sha256sum spd_dump   # 4492289eb0c8f2b3e46faae58fd2fd18f5f372f379c8b795baa8ee3ecbf198c1
```

The `spd_dump` Linux musl build 252 (`ver:252`, `sha1:ff4c2fa...`) can also be built from `https://github.com/TomKing062/spreadtrum_flash` (commit `67304bc`).

Patch:

```bash
cp spd_dump spd_dump_patched
python3 - <<'EOF'
from pathlib import Path
p = Path('spd_dump_patched')
d = bytearray(p.read_bytes())
assert len(d) == 1575752
assert d[0xf0ac:0xf0ae] == bytes.fromhex('7824')
d[0xf0ac:0xf0ae] = bytes.fromhex('9090')
p.write_bytes(d)
EOF
chmod +x spd_dump_patched
sha256sum spd_dump_patched   # 4f7a5cfde79b1e7b8ff6ca9db2ee73591e284aef6f7a1ebf1bed5033c2184457
```

USB permissions:

```bash
printf '%s\n' 'SUBSYSTEM=="usb", ATTR{idVendor}=="1782", MODE="0666"' | sudo tee /etc/udev/rules.d/51-unisoc.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## 3.5 Flash `boot_a` procedure (verified)

1. Make sure no other `spd_dump` is running and no old `1782:4d00` device is attached.
2. Run the listener + flash in a single shell. The shell waits for the old BootROM to disappear, then for a fresh `PRODUCT=1782/4d00/202` BootROM to appear.

```bash
cd "$HOME/advan-root"
while grep -q '^PRODUCT=1782/4d00/202$' /sys/bus/usb/devices/*/uevent 2>/dev/null; do sleep 0.1; done
while ! grep -q '^PRODUCT=1782/4d00/202$' /sys/bus/usb/devices/*/uevent 2>/dev/null; do sleep 0.1; done
sleep 0.2
./spd_dump_patched --wait 20 --verbose 1 \
  exec_addr 0x3ee8 \
  fdl fdl1-dl.bin 0x5500 \
  fdl fdl2-dl.bin 0x9efffe00 \
  exec timeout 30000 blk_size 0x8000 \
  partition_list partitions.xml \
  skip_confirm 1 g_w_force 0 rawdata 0 \
  write_part boot_a "$PWD/magisk_patched_boot_a_resigned.img" \
  reset
```

3. Instruct the human to perform the physical steps (only if the agent has no physical control):
   - Unplug USB, power off the tablet by holding Power for 15–20 seconds.
   - Hold Volume Down, plug USB directly into the PC, hold for ~10 seconds.
   - The BootROM window is only open for ~18 seconds.
4. Success criteria:
   - `Device is using slot a`
   - `file offset: 0x0, file size: 0x4000000`
   - `Write Part Done: boot_a, target: 0x4000000, written: 0x4000000`
   - exit code `0`, followed by an automatic reset.
5. Wait for `adb wait-for-device`; the first boot may take longer. Do not conclude bootloop before several minutes have passed.

## 3.6 Post-flash: Magisk app and verification

```bash
adb install -r "$HOME/advan-root/Magisk-v31.1.apk"
adb shell 'while ! dumpsys user 2>/dev/null | grep -q "State: RUNNING_UNLOCKED"; do sleep 1; done'
```

If the screen is locked, ask the human to unlock it; the Magisk activity cannot run until the user is unlocked (`RUNNING_UNLOCKED`).

Verify:

```bash
adb shell 'getprop ro.boot.verifiedbootstate; getprop ro.boot.veritymode'
adb shell 'magisk -v; magisk -V; su -v'
adb shell 'su -c id'
```

Success criteria:

- `orange`, `enforcing`
- `31.1:MAGISK:R`, `31100`, `31.1:MAGISKSU`
- `uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0`

**Magisk v31.1 has no permission prompt.** If `su` returns `Permission denied`, ask the human to open the Magisk app → **Superuser** → **+** → select **Shell** / the target app. Verify the policy:

```bash
adb shell 'su -c "magisk --sqlite \"SELECT * FROM policies;\""'
# Granted Shell: uid=2000|policy=2|...
```

Do not wait for a dialog to appear on screen; no dialog will appear in v31.1.

## 3.7 Restore stock `boot_a` (verified)

Use the same BootROM listener and change `write_part`:

```bash
./spd_dump_patched --wait 20 --verbose 1 \
  exec_addr 0x3ee8 \
  fdl fdl1-dl.bin 0x5500 \
  fdl fdl2-dl.bin 0x9efffe00 \
  exec timeout 30000 blk_size 0x8000 \
  partition_list partitions.xml \
  skip_confirm 1 g_w_force 0 rawdata 0 \
  write_part boot_a "$PWD/boot_a_stock.img" \
  reset
```

Success criteria: `Write Part Done: boot_a, target: 0x4000000, written: 0x4000000`, exit code `0`.

## 3.8 Stop conditions / error handling

- Port does not appear / `find port failed`: repeat the physical steps; make sure the listener is running before the BootROM appears.
- `CHECK_BAUD FAIL`, `usb_recv failed`, `LIBUSB_ERROR_IO`, or a timeout before `Write Part Done`: unplug USB, force-shutdown, re-enter Download Mode; do not retry on the same FDL2 session.
- `unexpected response (0x008b)` usually indicates a desynchronized session/device; reset and retry.
- Do not use `adb reboot bootloader`/fastboot on this device.
- Do not continue if `write_part` points to anything other than `boot_a` or the file does not match the required hash.

## 3.9 Back up your own `boot_a` (optional)

The Release already provides `boot_a_stock.img` for build 62720, so restore can use that file. If you still want to dump your own device before flashing, do a read-only dump via FDL2. Reading one large block at once failed (`LIBUSB_ERROR_IO`) on this device; the approach that worked was reading small chunks with `blk_size 0x8000`, then concatenating them and verifying the total size of 64 MiB:

```bash
mkdir -p backup
# Example command pattern for one 4 MiB chunk (repeat offsets 0x0, 0x400000, ... 0x3c00000):
./spd_dump_patched --wait 20 --verbose 1 \
  exec_addr 0x3ee8 \
  fdl fdl1-dl.bin 0x5500 \
  fdl fdl2-dl.bin 0x9efffe00 \
  exec timeout 30000 blk_size 0x8000 path "$PWD/backup" \
  read_part boot_a 0x0 0x400000 chunk_0.bin reset
```

For a full backup, complete all 16 chunks (0x0 through 0x3c00000) in the same session without an intermediate `reset`, concatenate them in order, then check the size is `67108864` bytes and save the checksum. Do not use a partial backup such as a file that stopped midway.

---

# 4. Technical Notes (why AVB re-signing is required)

## 4.1 Bootloop after patching Magisk

The Advan Tab VX boot image has an AVB (Android Verified Boot) footer using `SHA256_RSA4096`, with a chain partition in `vbmeta_a`:

- `vbmeta_a` requires the `boot` public key with SHA-1:
  `ea410c1b46cdb2e40e526880ff383f083bd615d5`
- Rollback index location `1`, rollback index `0`.
- Stock hash descriptor salt:
  `beaded3942e3869a040138675351f9b00cf9bfa4eed545300a9a3699fb346c84`

Patching Magisk changes the ramdisk, so the boot hash changes. If the image is merely repacked without being signed by a key trusted by `vbmeta_a`, AVB verification fails and the device bootloops. The fix: strip the old footer, then run `avbtool add_hash_footer` using the vendor RSA-4096 key that matches that hash.

## 4.2 Headless Magisk patch (used during verification)

The Magisk v31.1 APK contains `assets/boot_patch.sh`, `assets/util_functions.sh`, and arm64 libraries that can be run directly on the device:

```bash
unzip -q Magisk-v31.1.apk 'assets/*' 'lib/arm64-v8a/*' -d magisk_apk
adb shell 'rm -rf /data/local/tmp/magisk_patch && mkdir -p /data/local/tmp/magisk_patch'
adb push magisk_apk/assets/boot_patch.sh magisk_apk/assets/util_functions.sh /data/local/tmp/magisk_patch/
adb push magisk_apk/lib/arm64-v8a/libmagiskboot.so /data/local/tmp/magisk_patch/magiskboot
adb push magisk_apk/lib/arm64-v8a/libmagiskinit.so /data/local/tmp/magisk_patch/magiskinit
adb push magisk_apk/lib/arm64-v8a/libmagisk.so /data/local/tmp/magisk_patch/magisk
adb push magisk_apk/lib/arm64-v8a/libinit-ld.so /data/local/tmp/magisk_patch/init-ld
adb push boot_a_stock.img /data/local/tmp/magisk_patch/boot.img
adb shell 'cd /data/local/tmp/magisk_patch && chmod 755 * && KEEPVERITY=true KEEPFORCEENCRYPT=true BOOTMODE=true sh boot_patch.sh boot.img'
adb pull /data/local/tmp/magisk_patch/new-boot.img magisk_patched_boot_a.img
```

The `Failed to patch` line in the patch log is an additional kernel patch check that is not relevant here and still produces `new-boot.img`.

## 4.3 Re-sign with the vendor key

The key matching the public key hash above is publicly available from TomKing062 upstream (do not commit it to the repo):

```text
https://raw.githubusercontent.com/TomKing062/vendor_sprd_proprietories-source_packimage/main/sign_image/config-unisoc/rsa4096_boot.pem
```

Extract the public key and confirm its SHA-1 matches:

```bash
curl -fL -o rsa4096_boot.pem https://raw.githubusercontent.com/TomKing062/vendor_sprd_proprietories-source_packimage/main/sign_image/config-unisoc/rsa4096_boot.pem
avbtool extract_public_key --key rsa4096_boot.pem --output rsa4096_boot.pub
sha1sum rsa4096_boot.pub
# must be ea410c1b46cdb2e40e526880ff383f083bd615d5
```

Strip the Magisk footer and re-sign:

```bash
cp magisk_patched_boot_a.img boot_new.img
avbtool erase_footer --image boot_new.img
# result size must be 28,844,032 bytes

avbtool add_hash_footer \
  --image boot_new.img \
  --partition_name boot \
  --partition_size 67108864 \
  --key "$PWD/rsa4096_boot.pem" \
  --algorithm SHA256_RSA4096 \
  --salt beaded3942e3869a040138675351f9b00cf9bfa4eed545300a9a3699fb346c84 \
  --prop 'com.android.build.boot.fingerprint:ADVAN/TAB_VX/ADVAN_TAB_VX:11/RP1A.201005.001/62720:user/release-keys' \
  --prop 'com.android.build.boot.os_version:11' \
  --rollback_index 0
```

Verify against the `vbmeta_a` chain (avbtool looks for a file named `boot.img` in the image directory):

```bash
mkdir -p verify
ln -sf "$PWD/boot_new.img" verify/boot.img
(cd verify && avbtool verify_image --image boot.img \
  --expected_chain_partition boot:1:"$PWD/../rsa4096_boot.pub")
```

Expected output:

```text
vbmeta: Successfully verified footer and SHA256_RSA4096 vbmeta struct in boot.img
boot: Successfully verified sha256 hash of boot.img for image of 28844032 bytes
```

The re-signed image is published as `magisk_patched_boot_a_resigned.img` (SHA-256 `b0c7683f...`).

## 4.4 Published image details

| Property | `boot_a_stock.img` | `magisk_patched_boot_a_resigned.img` |
|---|---|---|
| Partition size | 67,108,864 bytes | 67,108,864 bytes |
| Original image size | 28,631,040 bytes | 28,844,032 bytes |
| VBMeta offset | `0x1b4e000` | `0x1b82000` |
| AVB algorithm | `SHA256_RSA4096` | `SHA256_RSA4096` |
| Public key SHA-1 | `ea410c1b46cdb2e40e526880ff383f083bd615d5` | `ea410c1b46cdb2e40e526880ff383f083bd615d5` |
| Rollback index / location | `0` / `0` | `0` / `0` |
| Kernel & DTB | stock | byte-for-byte identical to stock |
| Ramdisk | stock | stock + Magisk overlay (`magisk.xz`, `init-ld.xz`, `.backup`) |

Stock `vbmeta_a` (SHA-256 `9323c85b1cfca09f9aed282e99994fc4488763d56600b069ffe881b32221bfbd`) is unchanged.

---

# 5. Privacy and Security

Audit of the contents of both published boot images:

- **No** device serial, personal email, account name, host path, cookie, token, or private key was found.
- `boot_a_stock.img` is a generic firmware dump of build 62720 (kernel + DTB + stock ramdisk + AVB footer). The only email strings are driver maintainer addresses inside the Linux kernel (for example `linux-usb@vger.kernel.org`, `appro@openssl.org`, driver contributor addresses) and generic kernel test paths (`/tmp/FWCCTest.csv`, `/root/initrd`), which come from public kernel source code, not user data.
- `magisk_patched_boot_a_resigned.img` uses the exact same kernel and DTB as stock. The stock ramdisk only has the Magisk overlay and `.backup/.magisk` added, containing patch configuration and the stock boot SHA-1 (`e69b26ee4c0370355b386d52c7c89e2e0b32ef6a`). The AVB footer contains only the public key hash, not the private key.
- The private key `rsa4096_boot.pem` is **not** included in the repo or Release. It is only linked to the upstream source.

**Conclusion:** `boot_a_stock.img` is safe to publish as a generic restore backup for build 62720; it contains no personal information. `magisk_patched_boot_a_resigned.img` is also safe to publish.

When reporting issues on GitHub, do not include your device serial, `miscdata` dumps, full logs containing personal paths/accounts, or other personal backup files.

---

# 6. Credits and References

- TomKing062 — `spreadtrum_flash` / `spd_dump`: `https://github.com/TomKing062/spreadtrum_flash`
- TomKing062 — CVE-2022-38694 bootloader unlock: `https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader`
- TomKing062 — vendor signing key archive (public reference): `https://github.com/TomKing062/vendor_sprd_proprietories-source_packimage`
- Topjohnwu — Magisk v31.1: `https://github.com/topjohnwu/Magisk`
- NCC Group — Unisoc BootROM vulnerability research (CVE-2022-38694): `https://research.nccgroup.com/2022/09/02/theres-another-hole-in-your-soc-unisoc-rom-vulnerabilities/`

## Disclaimer

Guides and files are provided "as is" without warranty. You are fully responsible for your device, data, and any legal consequences of your actions. Rooting may void your warranty and risks damaging your device.
