# Root Advan Tab VX (1013) — Unlock Bootloader & Magisk v31.1

Panduan berbahasa Indonesia untuk **Advan Tab VX (model 1013, Unisoc UMS512 / Tiger T618, Android 11, build 62720)**.

Repo ini menyediakan:

- Panduan ramah pemula untuk root dan restore.
- Panduan operasional yang tegas untuk agen AI / pengguna teknis.
- Gambar boot siap pakai yang sudah diverifikasi di perangkat nyata:
  - `magisk_patched_boot_a_resigned.img` — boot `boot_a` yang sudah dipatch Magisk v31.1 dan ditandatangani ulang dengan kunci AVB stock.
  - `boot_a_stock.img` — dump stock `boot_a` 64 MiB untuk kembali ke kondisi semula.
- `SHA256SUMS.txt` untuk verifikasi unduhan.

> **Peringatan:** Semua tindakan di sini mengubah partisi boot dan dapat menyebabkan bootloop, kehilangan data, atau hilangnya garansi. Lakukan dengan risiko sendiri. Jangan menulis partisi lain selain `boot_a` kecuali Anda benar-benar paham.

---

## Ringkasan perangkat yang diuji

| Item | Nilai |
|---|---|
| Produk | Advan Tab VX (`TAB_VX`), model `1013` |
| SoC / board | Unisoc UMS512 (Tiger T618), `ums512_1h10` |
| Android | 11 (`RP1A.201005.001`) |
| Build / incremental | `62720` |
| Fingerprint | `ADVAN/TAB_VX/ADVAN_TAB_VX:11/RP1A.201005.001/62720:user/release-keys` |
| Slot aktif saat pengujian | `_a` (A/B, dynamic partitions) |
| Bootloader | Sudah unlocked saat pengujian (`ro.boot.vbmeta.device_state=unlocked`, `verifiedbootstate=orange`) |
| Root | Magisk v31.1 (`31.1:MAGISK:R`, `31.1:MAGISKSU`) |
| Status boot akhir | `verifiedbootstate=orange`, `veritymode=enforcing` |

**Penting:** Gambar boot di Release hanya untuk fingerprint/build di atas. Jika build perangkat Anda berbeda, **jangan flash gambar siap pakai**; backup dan patch boot Anda sendiri.

---

## Unduhan

Halaman Release:
`https://github.com/hillz2/advan-tab-vx-root/releases/tag/v1.0`

| Berkas | Ukuran | SHA-256 |
|---|---:|---|
| `magisk_patched_boot_a_resigned.img` | 67,108,864 byte (64 MiB) | `b0c7683f556d393d3223e90e1a6b9d081a77f57f1c17c36e9aaaff3d7e4ab8c2` |
| `boot_a_stock.img` | 67,108,864 byte (64 MiB) | `a405897987b7a92b608b5a7995f3aad47158f9d9e83045f8dcc22077a4e64a80` |

Magisk APK resmi (tidak di-host di repo ini):
`https://github.com/topjohnwu/Magisk/releases/download/v31.1/Magisk-v31.1.apk`
SHA-256: `89cefac0a318afa39fb3880c45c87b036c05bc1ebf02a7a715b7f8d7c26ac6e7`

Verifikasi checksum setelah mengunduh:

```bash
sha256sum -c SHA256SUMS.txt
```

atau:

```bash
echo 'b0c7683f556d393d3223e90e1a6b9d081a77f57f1c17c36e9aaaff3d7e4ab8c2  magisk_patched_boot_a_resigned.img' | sha256sum -c -
echo 'a405897987b7a92b608b5a7995f3aad47158f9d9e83045f8dcc22077a4e64a80  boot_a_stock.img' | sha256sum -c -
```

Repo ini **tidak** menyertakan private key penandatanganan (`rsa4096_boot.pem`), FDL, cookie, maupun data pribadi.

---

# 1. Panduan Pemula (langkah demi langkah)

Panduan ini memakai gambar boot yang sudah jadi, jadi Anda tidak perlu mem-patch atau menandatangani ulang sendiri. Panduan utama diuji di **Linux**. Alat `spd_dump` untuk Windows ada di upstream, tetapi tidak diuji di sini.

## 1.1 Yang Anda butuhkan

- Tablet Advan Tab VX model 1013 dengan build **62720** dan bootloader sudah **unlocked**.
- PC Linux dengan `adb`, `python3`, `curl`/browser, dan kabel USB yang bagus.
  - Disarankan port USB langsung di PC, bukan hub.
- Dua berkas gambar dari Release di atas.
- Aplikasi Magisk v31.1 APK dari GitHub resmi.
- Baterai tablet minimal 50–70%.
- Cadangkan data penting Anda terlebih dahulu.

Cek cepat di PC:

```bash
adb devices
adb shell getprop ro.product.model
adb shell getprop ro.boot.slot_suffix
adb shell getprop ro.build.version.incremental
adb shell getprop ro.build.fingerprint
adb shell getprop ro.boot.vbmeta.device_state
adb shell getprop ro.boot.verifiedbootstate
```

Hasil yang diharapkan:

- model `1013`
- slot `_a`
- incremental `62720`
- fingerprint `ADVAN/TAB_VX/ADVAN_TAB_VX:11/RP1A.201005.001/62720:user/release-keys`
- device state `unlocked`
- verified boot state `orange`

Jika bootloader masih `locked` atau build berbeda, **berhenti dulu**. Lihat bagian [Unlock Bootloader](#2-unlock-bootloader-referensi-upstream) dan jangan lanjut ke flash.

## 1.2 Buat folder kerja dan unduh bahan

```bash
mkdir -p ~/advan-root
cd ~/advan-root
```

Unduh dari halaman Release GitHub (browser atau `curl -LO <url>`):

- `magisk_patched_boot_a_resigned.img`
- `boot_a_stock.img`
- `SHA256SUMS.txt`
- `Magisk-v31.1.apk` dari rilis resmi Magisk v31.1

Verifikasi checksum:

```bash
sha256sum -c SHA256SUMS.txt
sha256sum Magisk-v31.1.apk
# harus 89cefac0a318afa39fb3880c45c87b036c05bc1ebf02a7a715b7f8d7c26ac6e7
```

## 1.3 Siapkan tool Unisoc, FDL, dan izin USB

1. Unduh `spd_dump` Linux dari upstream TomKing062:
   `https://github.com/TomKing062/spreadtrum_flash` (lihat nightly build musl di README upstream atau halaman nightly.link yang dirujuk di sana).
2. Unduh arsip `ums512_GIONEE_GT9.zip` dari Release 1.72 upstream:
   `https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/releases/download/1.72/ums512_GIONEE_GT9.zip`
3. Ekstrak dan salin berkas yang diperlukan ke folder kerja:

```bash
cd ~/advan-root
unzip -o ums512_GIONEE_GT9.zip -d fdl_gionee
cp fdl_gionee/fdl1-dl.bin fdl_gionee/fdl2-dl.bin fdl_gionee/custom_exec_no_verify_3ee8.bin .
# salin binary spd_dump hasil unduhan menjadi ./spd_dump, lalu:
chmod +x spd_dump
```

4. Buat `spd_dump_patched` (dipakai saat verifikasi; menghindari kegagalan pada pengecekan control-transfer USB tertentu):

```bash
cp spd_dump spd_dump_patched
python3 - <<'EOF'
from pathlib import Path
p = Path('spd_dump_patched')
d = bytearray(p.read_bytes())
# Hanya untuk build upstream: ver:252, git sha1 ff4c2fa..., ukuran 1,575,752 byte
assert len(d) == 1575752, len(d)
assert d[0xf0ac:0xf0ae] == bytes.fromhex('7824'), d[0xf0ac:0xf0ae].hex()
d[0xf0ac:0xf0ae] = bytes.fromhex('9090')
p.write_bytes(d)
EOF
chmod +x spd_dump_patched
sha256sum spd_dump_patched
# build yang sama harus menghasilkan:
# 4f7a5cfde79b1e7b8ff6ca9db2ee73591e284aef6f7a1ebf1bed5033c2184457
```

Jika ukuran atau byte di offset `0xf0ac` berbeda, **jangan paksa patch**; gunakan `spd_dump` biasa atau build yang sesuai.

5. Beri izin akses USB untuk vendor Unisoc (`1782`):

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="1782", MODE="0666"' | sudo tee /etc/udev/rules.d/51-unisoc.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Cabut dan pasang kembali USB bila perlu.

## 1.4 Masukkan tablet ke Download Mode

Tablet harus masuk mode BootROM Unisoc. Di Linux akan terlihat sebagai `1782:4d00` dengan `bcdDevice 2.02` (High Speed). Jendelanya hanya sekitar **18 detik**, jadi siapkan perintah flash lebih dulu di terminal sebelum melakukan langkah fisik.

Urutan fisik:

1. Cabut kabel USB dari tablet.
2. Matikan tablet sepenuhnya: tahan **Power** sekitar 15–20 detik sampai layar benar-benar mati.
3. Tekan dan tahan **Volume Down** (jangan tekan Power).
4. Sambil tetap menahan Volume Down, colokkan kabel USB langsung ke PC (bukan lewat hub).
5. Tahan Volume Down sekitar 10 detik. Layar tetap hitam.

Di terminal PC, Anda bisa memantau:

```bash
lsusb | grep '1782:4d00'
grep -h '^PRODUCT=1782/4d00' /sys/bus/usb/devices/*/uevent
```

`PRODUCT=1782/4d00/202` berarti BootROM versi `2.02` sudah terdeteksi. Jika tidak muncul, ulangi langkah fisik (kadang perlu coba **Volume Up** atau kedua tombol volume).

> **Catatan:** Jika tablet malah masuk mode fastboot/logo dan `fastboot` tidak merespons, jangan dipakai. Tahan Power 15–20 detik untuk mematikan paksa, lalu ulangi masuk Download Mode.

## 1.5 Flash gambar boot Magisk

Jalankan perintah berikut **sebelum** memulai langkah fisik 1.4, supaya penunggu langsung menangkap BootROM saat muncul:

```bash
cd ~/advan-root

# Tunggu sampai perangkat 1782:4d00 lama hilang (jika ada)
while grep -q '^PRODUCT=1782/4d00/202$' /sys/bus/usb/devices/*/uevent 2>/dev/null; do sleep 0.1; done

echo "Menunggu BootROM 1782:4d00 bcd=2.02... Lakukan langkah fisik sekarang."
while ! grep -q '^PRODUCT=1782/4d00/202$' /sys/bus/usb/devices/*/uevent 2>/dev/null; do sleep 0.1; done
sleep 0.2
echo "BootROM terdeteksi, mulai flash boot_a..."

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

Tanda berhasil:

- `Write Part Done: boot_a, target: 0x4000000, written: 0x4000000`
- Perintah selesai dengan kode keluar `0` dan tablet otomatis reboot.
- Tidak ada repartisi; perintah ini hanya menulis `boot_a`.

Jika muncul `find port failed`, `timeout`, atau `LIBUSB_ERROR_IO` sebelum menulis, cabut kabel, matikan paksa tablet, lalu ulangi dari langkah 1.4. Jangan memakai sesi FDL2 yang sudah macet.

## 1.6 Nyalakan, instal Magisk, dan verifikasi root

Tunggu tablet boot ke Android (bisa beberapa menit). Setelah muncul layar kunci, **buka kunci layar** agar layanan pengguna aktif.

Instal aplikasi Magisk (jika belum):

```bash
cd ~/advan-root
adb install -r Magisk-v31.1.apk
```

Cek root dari PC:

```bash
adb shell 'getprop ro.boot.verifiedbootstate; getprop ro.boot.veritymode'
adb shell 'magisk -v; magisk -V; su -v'
adb shell 'su -c id'
```

Hasil yang diharapkan:

- `verifiedbootstate`: `orange`
- `veritymode`: `enforcing`
- `magisk -v`: `31.1:MAGISK:R`
- `magisk -V`: `31100`
- `su -v`: `31.1:MAGISKSU`
- `su -c id`: `uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0`

## 1.7 Beri izin root di aplikasi Magisk (wajib untuk Magisk v31.1)

Magisk v31.1 **tidak menampilkan dialog izin saat aplikasi meminta `su`**. Permintaan dari aplikasi/Shell yang belum diizinkan akan langsung ditolak (`Permission denied`). Ini bukan tanda root rusak.

Caranya:

1. Buka aplikasi **Magisk** di tablet (pastikan layar sudah dibuka kuncinya).
2. Buka tab **Superuser**.
3. Tekan **+** (Grant Superuser).
4. Cari **Shell** / `com.android.shell` (untuk ADB) atau aplikasi yang Anda inginkan.
5. Aktifkan/izinkan.

Ulangi untuk setiap aplikasi root lain yang akan dipakai. Setelah itu uji lagi:

```bash
adb shell 'su -c id'
```

Kalau perlu, cek daftar kebijakan Magisk:

```bash
adb shell 'su -c "magisk --sqlite \"SELECT * FROM policies;\""'
# contoh baris untuk Shell: uid=2000|policy=2|...
```

## 1.8 Cara kembali ke stock (unroot)

Jika ingin kembali seperti semula, flash `boot_a_stock.img` dengan cara yang sama seperti langkah 1.5 (ganti nama berkas di `write_part`). Setelah tablet boot ke Android, uninstall aplikasi Magisk bila diinginkan.

```bash
cd ~/advan-root
# jalankan loop penunggu BootROM yang sama seperti 1.5, lalu:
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

Tanda berhasil: `Write Part Done: boot_a, target: 0x4000000, written: 0x4000000` dan kode keluar `0`.

**Sebelum update OTA:** restore `boot_a_stock.img` dulu. Update OTA biasanya menolak atau menghapus root jika boot masih dimodifikasi.

## 1.9 Troubleshooting singkat

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| Tablet bootloop setelah flash | Gambar boot tidak cocok / tanda tangan AVB tidak cocok | Masuk Download Mode, flash `boot_a_stock.img` |
| `su: Permission denied` | Aplikasi/Shell belum diizinkan di Magisk v31.1 | Buka Magisk → Superuser → + → pilih Shell/aplikasi |
| `Error type 3` / activity Magisk tidak ditemukan | Layar masih terkunci (Direct Boot) | Buka kunci layar, baru buka aplikasi Magisk |
| `spd_dump` tidak menemukan port | Timing BootROM terlewat atau izin USB belum benar | Pastikan rule udev terpasang, mulai penunggu dulu, lalu ulangi langkah fisik |
| `LIBUSB_ERROR_IO` / timeout saat membaca/menulis | Sesi FDL2 macet | Cabut kabel, matikan paksa, masuk ulang Download Mode |
| Fastboot tidak merespons | Antarmuka fastboot perangkat ini bermasalah | Jangan pakai fastboot; gunakan Download Mode + `spd_dump` |

---

# 2. Unlock Bootloader (referensi upstream)

> **Status:** Pada perangkat uji, bootloader **sudah dalam keadaan unlocked** sebelum proses root dimulai (`ro.boot.vbmeta.device_state=unlocked`, `ro.boot.verifiedbootstate=orange`). Prosedur unlock dari nol di bawah ini mengacu pada rilis upstream TomKing062 (`ums512_GIONEE_GT9.zip` → `unlock.bat`) dan **tidak dijalankan ulang** pada sesi dokumentasi ini. Perangkat, ROM, dan risiko dapat berbeda.

Cek status unlock dari Android:

```bash
adb shell getprop ro.boot.vbmeta.device_state   # harus unlocked
adb shell getprop ro.boot.verifiedbootstate     # harus orange
adb shell getprop ro.boot.flash.locked          # 0 jika unlocked
```

## 2.1 Bahan unlock

- `spd_dump` (upstream `spreadtrum_flash`) dan driver/udev seperti bagian 1.3.
- `ums512_GIONEE_GT9.zip` dari:
  `https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/releases/download/1.72/ums512_GIONEE_GT9.zip`
- Panduan resmi upstream: `https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader/wiki`
- Backup data penting: unlock bootloader umumnya menghapus data pengguna.

## 2.2 Ringkasan alur `unlock.bat`

Di arsip upstream, nama berkas TOS adalah `tos.bin`, sedangkan `unlock.bat` memanggil `trustos.bin`. Salin/rename `tos.bin` menjadi `trustos.bin` atau sesuaikan nama di perintah. `chsize.exe` adalah biner Windows; di Linux kompilasi `chsize.c` dari repo upstream atau jalankan lewat Wine.

Alur batch upstream (jalankan di folder berisi FDL dan `custom_exec_no_verify_3ee8.bin`):

```bat
:: 1) Backup splloader lalu hapus kedua salinannya (siapkan BootROM download mode)
spd_dump --wait 300 exec_addr 0x3ee8 fdl fdl1-dl.bin 0x5500 fdl fdl2-dl.bin 0x9efffe00 exec r splloader e splloader e splloader_bak reset
chsize splloader.bin
rename "splloader.bin" "u-boot-spl-16k-sign.bin"

:: 2) Jalankan unlock (kadang perlu dua kali)
spd_dump --wait 300 exec_addr 0x3ee8 fdl fdl1-boot.bin 0x5500 fdl fdl2-cboot.bin 0x9efffe00 fdl trustos.bin 0x9405fe00 fdl teecfg.bin 0x9403fe00 fdl sml.bin 0x93fffe00 exec

:: 3) Cek status unlock di miscdata (64 byte).
::    Jika 64 byte nol semua = masih locked.
::    Jika 32 byte string + 16 byte hash + 16 byte hash = unlocked.
spd_dump exec_addr 0x3ee8 fdl fdl1-dl.bin 0x5500 fdl fdl2-dl.bin 0x9efffe00 exec verbose 2 read_part miscdata 8192 64 m.bin reset

:: 4) Restore splloader
spd_dump exec_addr 0x3ee8 fdl fdl1-dl.bin 0x5500 fdl fdl2-dl.bin 0x9efffe00 exec w splloader u-boot-spl-16k-sign.bin reset
```

Catatan:

- Jika muncul pesan gagal menemukan port, tutup dan ulangi batch/perintah dari awal.
- Versi `spd_dump` yang lebih baru dapat menyimpan hasil `r splloader` ke subdirektori berstempel waktu; sesuaikan path `splloader.bin` sebelum menjalankan `chsize`.
- `spd_dump` membutuhkan `custom_exec_no_verify_3ee8.bin` di direktori kerja untuk `exec_addr 0x3ee8`.
- Setelah unlock berhasil, lanjutkan ke panduan root di bagian 1 atau 3.

---

# 3. Panduan Agen AI (operational runbook)

Bagian ini ditulis untuk agen AI atau operator teknis. Ikuti persis; **fail closed** jika ada asumsi yang tidak cocok.

## 3.1 Tujuan dan batasan

Tujuan: memasang Magisk v31.1 pada Advan Tab VX build 62720 dengan menulis **hanya** partisi `boot_a`.

Larangan:

- Jangan menulis partisi lain (`vbmeta*`, `splloader`, `boot_b`, `super`, `userdata`, dll.).
- Jangan repartisi, jangan wipe (`rawdata 0`, `g_w_force 0`, `skip_confirm 1`).
- Jangan gunakan fastboot untuk perangkat ini: `fastboot getvar all` kosong / protocol error; flashing via fastboot tidak dapat diandalkan.
- Jangan pernah publikasikan private key `rsa4096_boot.pem`, serial perangkat, path host, cookie, atau token.
- Jangan meneruskan jika build/fingerprint/slot/hash tidak cocok.
- Jangan memakai sesi FDL2 yang macet; selalu mulai dari BootROM segar (`1782:4d00`, `bcdDevice 2.02`, High Speed).

## 3.2 Invarian target (wajib dicek)

Dari `adb shell getprop`:

| Properti | Nilai yang diwajibkan |
|---|---|
| `ro.product.model` | `1013` |
| `ro.boot.hardware` | `ums512_1h10` |
| `ro.boot.slot_suffix` | `_a` |
| `ro.build.version.incremental` | `62720` |
| `ro.build.fingerprint` | `ADVAN/TAB_VX/ADVAN_TAB_VX:11/RP1A.201005.001/62720:user/release-keys` |
| `ro.boot.vbmeta.device_state` | `unlocked` |
| `ro.boot.verifiedbootstate` | `orange` |

Jika salah satu tidak cocok, hentikan dan laporkan. Jangan flash gambar release.

## 3.3 Artefak dan checksum

| Artefak | SHA-256 |
|---|---|
| `magisk_patched_boot_a_resigned.img` | `b0c7683f556d393d3223e90e1a6b9d081a77f57f1c17c36e9aaaff3d7e4ab8c2` |
| `boot_a_stock.img` | `a405897987b7a92b608b5a7995f3aad47158f9d9e83045f8dcc22077a4e64a80` |
| `Magisk-v31.1.apk` (upstream) | `89cefac0a318afa39fb3880c45c87b036c05bc1ebf02a7a715b7f8d7c26ac6e7` |
| `spd_dump` upstream build 252 (`ff4c2fa`) | `4492289eb0c8f2b3e46faae58fd2fd18f5f372f379c8b795baa8ee3ecbf198c1` |
| `spd_dump_patched` (offset `0xf0ac`: `78 24` → `90 90`) | `4f7a5cfde79b1e7b8ff6ca9db2ee73591e284aef6f7a1ebf1bed5033c2184457` |

URL aset (tag `v1.0`):

```text
https://github.com/hillz2/advan-tab-vx-root/releases/download/v1.0/magisk_patched_boot_a_resigned.img
https://github.com/hillz2/advan-tab-vx-root/releases/download/v1.0/boot_a_stock.img
https://github.com/hillz2/advan-tab-vx-root/releases/download/v1.0/SHA256SUMS.txt
```

## 3.4 Tool dan layout direktori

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

`spd_dump` Linux musl build 252 (`ver:252`, `sha1:ff4c2fa...`) juga dapat dibangun dari `https://github.com/TomKing062/spreadtrum_flash` (commit `67304bc`).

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

Izin USB:

```bash
printf '%s\n' 'SUBSYSTEM=="usb", ATTR{idVendor}=="1782", MODE="0666"' | sudo tee /etc/udev/rules.d/51-unisoc.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

## 3.5 Prosedur flash `boot_a` (terverifikasi)

1. Pastikan tidak ada `spd_dump` lain berjalan dan tidak ada perangkat `1782:4d00` lama terpasang.
2. Jalankan listener + flash dalam satu shell. Shell akan menunggu BootROM lama hilang lalu BootROM baru `PRODUCT=1782/4d00/202` muncul.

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

3. Instruksikan manusia melakukan langkah fisik (hanya jika agen tidak punya kendali fisik):
   - Cabut USB, matikan tablet dengan menahan Power 15–20 detik.
   - Tahan Volume Down, colok USB langsung ke PC, tahan ~10 detik.
   - BootROM hanya terbuka ~18 detik.
4. Kriteria sukses:
   - `Device is using slot a`
   - `file offset: 0x0, file size: 0x4000000`
   - `Write Part Done: boot_a, target: 0x4000000, written: 0x4000000`
   - exit code `0`, diikuti reset otomatis.
5. Tunggu `adb wait-for-device`; boot pertama bisa lebih lama. Jangan langsung menyimpulkan bootloop sebelum beberapa menit.

## 3.6 Post-flash: aplikasi Magisk dan verifikasi

```bash
adb install -r "$HOME/advan-root/Magisk-v31.1.apk"
adb shell 'while ! dumpsys user 2>/dev/null | grep -q "State: RUNNING_UNLOCKED"; do sleep 1; done'
```

Jika layar terkunci, minta manusia membuka kunci layar; activity Magisk tidak dapat dijalankan sebelum user unlocked (`RUNNING_UNLOCKED`).

Verifikasi:

```bash
adb shell 'getprop ro.boot.verifiedbootstate; getprop ro.boot.veritymode'
adb shell 'magisk -v; magisk -V; su -v'
adb shell 'su -c id'
```

Kriteria sukses:

- `orange`, `enforcing`
- `31.1:MAGISK:R`, `31100`, `31.1:MAGISKSU`
- `uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0`

**Magisk v31.1 tidak memiliki prompt izin.** Jika `su` mengembalikan `Permission denied`, minta manusia membuka aplikasi Magisk → **Superuser** → **+** → pilih **Shell** / aplikasi target. Verifikasi kebijakan:

```bash
adb shell 'su -c "magisk --sqlite \"SELECT * FROM policies;\""'
# Shell yang sudah diizinkan: uid=2000|policy=2|...
```

Jangan menunggu dialog muncul di layar; dialog tidak akan muncul di v31.1.

## 3.7 Restore stock `boot_a` (terverifikasi)

Gunakan listener BootROM yang sama, ganti `write_part`:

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

Kriteria sukses: `Write Part Done: boot_a, target: 0x4000000, written: 0x4000000`, exit code `0`.

## 3.8 Stop conditions / error handling

- Port tidak muncul / `find port failed`: ulangi langkah fisik; pastikan listener sudah berjalan sebelum BootROM muncul.
- `CHECK_BAUD FAIL`, `usb_recv failed`, `LIBUSB_ERROR_IO`, atau timeout sebelum `Write Part Done`: cabut USB, matikan paksa, masuk ulang Download Mode; jangan mengulang pada sesi FDL2 yang sama.
- `unexpected response (0x008b)` biasanya tanda sesi/perangkat tidak sinkron; reset dan ulangi.
- Jangan menggunakan `adb reboot bootloader`/fastboot pada perangkat ini.
- Jangan lanjutkan jika `write_part` menunjuk selain `boot_a` atau berkas bukan hash yang diwajibkan.

## 3.9 Backup `boot_a` perangkat sendiri (opsional)

Release sudah menyediakan `boot_a_stock.img` untuk build 62720, sehingga restore bisa memakai berkas itu. Jika tetap ingin dump perangkat sendiri sebelum flash, lakukan read-only via FDL2. Pembacaan panjang sekaligus pernah macet (`LIBUSB_ERROR_IO`) pada perangkat ini; pendekatan yang berhasil adalah membaca per potongan kecil dengan `blk_size 0x8000`, lalu menggabungkannya dan memverifikasi ukuran total 64 MiB:

```bash
mkdir -p backup
# Contoh pola perintah untuk satu potongan 4 MiB (ulangi offset 0x0, 0x400000, ... 0x3c00000):
./spd_dump_patched --wait 20 --verbose 1 \
  exec_addr 0x3ee8 \
  fdl fdl1-dl.bin 0x5500 \
  fdl fdl2-dl.bin 0x9efffe00 \
  exec timeout 30000 blk_size 0x8000 path "$PWD/backup" \
  read_part boot_a 0x0 0x400000 chunk_0.bin reset
```

Jika ingin backup penuh, selesaikan seluruh 16 potongan (0x0 sampai 0x3c00000) dalam sesi yang sama tanpa `reset` di tengah, gabungkan berurutan, lalu cek ukuran `67108864` byte dan simpan checksum-nya. Jangan memakai backup parsial seperti file yang berhenti di tengah.

---

# 4. Catatan teknis (mengapa harus re-sign AVB)

## 4.1 Masalah bootloop setelah patch Magisk

Boot image Advan Tab VX memiliki footer AVB (Android Verified Boot) dengan algoritma `SHA256_RSA4096` dan chain partition di `vbmeta_a`:

- `vbmeta_a` mensyaratkan public key `boot` dengan SHA-1:
  `ea410c1b46cdb2e40e526880ff383f083bd615d5`
- Rollback index location `1`, rollback index `0`.
- Salt hash descriptor stock:
  `beaded3942e3869a040138675351f9b00cf9bfa4eed545300a9a3699fb346c84`

Patch Magisk mengubah ramdisk, sehingga hash boot berubah. Jika gambar hanya di-repack tanpa ditandatangani dengan kunci yang dipercaya `vbmeta_a`, verifikasi AVB gagal dan perangkat bootloop. Solusinya: strip footer lama lalu `avbtool add_hash_footer` memakai kunci vendor RSA-4096 yang cocok dengan hash tersebut.

## 4.2 Patch Magisk headless (yang dipakai saat verifikasi)

Magisk v31.1 APK berisi `assets/boot_patch.sh`, `assets/util_functions.sh`, dan library arm64 yang dapat dijalankan langsung di perangkat:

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

Baris `Failed to patch` pada log patch adalah pemeriksaan patch kernel tambahan yang tidak relevan dan tetap menghasilkan `new-boot.img`.

## 4.3 Re-sign dengan kunci vendor

Kunci yang cocok dengan public key hash di atas tersedia publik di upstream TomKing062 (jangan commit ke repo):

```text
https://raw.githubusercontent.com/TomKing062/vendor_sprd_proprietories-source_packimage/main/sign_image/config-unisoc/rsa4096_boot.pem
```

Ambil public key dan pastikan SHA-1-nya cocok:

```bash
curl -fL -o rsa4096_boot.pem https://raw.githubusercontent.com/TomKing062/vendor_sprd_proprietories-source_packimage/main/sign_image/config-unisoc/rsa4096_boot.pem
avbtool extract_public_key --key rsa4096_boot.pem --output rsa4096_boot.pub
sha1sum rsa4096_boot.pub
# harus ea410c1b46cdb2e40e526880ff383f083bd615d5
```

Strip footer Magisk dan tanda tangani ulang:

```bash
cp magisk_patched_boot_a.img boot_new.img
avbtool erase_footer --image boot_new.img
# Ukuran hasil harus 28,844,032 byte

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

Verifikasi terhadap rantai `vbmeta_a` (avbtool mencari berkas bernama `boot.img` di direktori gambar):

```bash
mkdir -p verify
ln -sf "$PWD/boot_new.img" verify/boot.img
(cd verify && avbtool verify_image --image boot.img \
  --expected_chain_partition boot:1:"$PWD/../rsa4096_boot.pub")
```

Hasil yang diharapkan:

```text
vbmeta: Successfully verified footer and SHA256_RSA4096 vbmeta struct in boot.img
boot: Successfully verified sha256 hash of boot.img for image of 28844032 bytes
```

Gambar hasil re-sign inilah yang dipublikasikan sebagai `magisk_patched_boot_a_resigned.img` (SHA-256 `b0c7683f...`).

## 4.4 Detail gambar yang dipublikasikan

| Properti | `boot_a_stock.img` | `magisk_patched_boot_a_resigned.img` |
|---|---|---|
| Ukuran partisi | 67,108,864 byte | 67,108,864 byte |
| Original image size | 28,631,040 byte | 28,844,032 byte |
| VBMeta offset | `0x1b4e000` | `0x1b82000` |
| AVB algorithm | `SHA256_RSA4096` | `SHA256_RSA4096` |
| Public key SHA-1 | `ea410c1b46cdb2e40e526880ff383f083bd615d5` | `ea410c1b46cdb2e40e526880ff383f083bd615d5` |
| Rollback index / location | `0` / `0` | `0` / `0` |
| Kernel & DTB | stock | identik byte-per-byte dengan stock |
| Ramdisk | stock | stock + overlay Magisk (`magisk.xz`, `init-ld.xz`, `.backup`) |

`vbmeta_a` stock (SHA-256 `9323c85b1cfca09f9aed282e99994fc4488763d56600b069ffe881b32221bfbd`) tidak diubah.

---

# 5. Privasi dan keamanan

Audit isi kedua gambar boot yang dipublikasikan:

- **Tidak ditemukan** serial perangkat, email pribadi, nama akun, path host, cookie, token, maupun private key.
- `boot_a_stock.img` adalah dump generik firmware build 62720 (kernel + DTB + ramdisk stock + footer AVB). String email yang ada hanya alamat maintainer driver di dalam kernel Linux (misalnya `linux-usb@vger.kernel.org`, `appro@openssl.org`, alamat kontributor driver) dan path uji generik kernel (`/tmp/FWCCTest.csv`, `/root/initrd`), yang berasal dari source code kernel publik, bukan data pengguna.
- `magisk_patched_boot_a_resigned.img` memakai kernel dan DTB yang identik dengan stock. Ramdisk stock hanya ditambah overlay Magisk dan `.backup/.magisk` yang berisi konfigurasi patch serta SHA-1 boot stock (`e69b26ee4c0370355b386d52c7c89e2e0b32ef6a`). Footer AVB hanya memuat hash public key, bukan private key.
- Private key `rsa4096_boot.pem` **tidak** disertakan dalam repo atau Release. Kunci tersebut hanya ditautkan ke sumber upstream.

**Kesimpulan:** `boot_a_stock.img` aman dipublikasikan sebagai cadangan restore generik untuk build 62720; tidak ada informasi pribadi di dalamnya. `magisk_patched_boot_a_resigned.img` juga aman dipublikasikan.

Saat melaporkan masalah di GitHub, jangan menyertakan serial perangkat, dump `miscdata`, log lengkap yang memuat path/akun pribadi, atau berkas backup pribadi lainnya.

---

# 6. Kredit dan referensi

- TomKing062 — `spreadtrum_flash` / `spd_dump`: `https://github.com/TomKing062/spreadtrum_flash`
- TomKing062 — CVE-2022-38694 unlock bootloader: `https://github.com/TomKing062/CVE-2022-38694_unlock_bootloader`
- TomKing062 — arsip vendor signing key (referensi publik): `https://github.com/TomKing062/vendor_sprd_proprietories-source_packimage`
- Topjohnwu — Magisk v31.1: `https://github.com/topjohnwu/Magisk`
- NCC Group — riset kerentanan BootROM Unisoc (CVE-2022-38694): `https://research.nccgroup.com/2022/09/02/theres-another-hole-in-your-soc-unisoc-rom-vulnerabilities/`

## Disclaimer

Panduan dan berkas disediakan "apa adanya" tanpa jaminan. Anda bertanggung jawab penuh atas perangkat, data, dan konsekuensi hukum dari tindakan yang Anda lakukan. Rooting dapat membatalkan garansi dan berisiko merusak perangkat.
