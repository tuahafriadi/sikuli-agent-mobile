<div align="center">
  <img src="assets/sikuli-logo.png" alt="Sikuli Agent Android" width="144" height="144">
  <h1>Sikuli Agent — Android</h1>
  <p><sub><strong>🇮🇩 Bahasa Indonesia</strong> · <a href="#unduh-rilis-terbaru">Unduh</a> · <a href="#spesifikasi--kompatibilitas-perangkat">Spesifikasi</a> · <a href="#fitur-utama">Fitur</a> · <a href="#keamanan--privasi-uu-pdp">Keamanan</a> · <a href="#troubleshooting--faq">FAQ</a></sub></p>
  <p>
    <a href="https://github.com/tuahafriadi/sikuli-agent-mobile/releases/latest"><img src="https://img.shields.io/github/v/release/tuahafriadi/sikuli-agent-mobile?label=release&color=10b981&style=flat-square" alt="Latest release"></a>
    <a href="https://github.com/tuahafriadi/sikuli-agent-mobile/releases"><img src="https://img.shields.io/github/downloads/tuahafriadi/sikuli-agent-mobile/total?label=downloads&color=0ea5e9&style=flat-square" alt="Total downloads"></a>
    <img src="https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3ddc84?style=flat-square&logo=android&logoColor=white" alt="Android 7.0+">
    <img src="https://img.shields.io/badge/Signing-PKCS12%20Verified-6366f1?style=flat-square" alt="Signed Release APK">
    <a href="https://serojalabs.sbs/project/sikuli-agent-app/"><img src="https://img.shields.io/badge/website-serojalabs.sbs-0f172a?style=flat-square" alt="Website Seroja Labs"></a>
  </p>
  <p>
    <a href="https://github.com/tuahafriadi/sikuli-agent-mobile/releases/latest/download/Sikuli-Agent-v1.1.2.apk"><img src="assets/download-android.svg" alt="Download Sikuli Agent Android APK" height="48"></a>
    &nbsp;
    <a href="https://github.com/tuahafriadi/sikuli-agent-desktop/releases/latest"><img src="https://img.shields.io/badge/Windows%20Desktop-v1.0.1--beta-0f172a?style=for-the-badge&logo=windows11&logoColor=38bdf8" alt="Sikuli Agent Desktop for Windows" height="48"></a>
  </p>
  <p><strong>Asisten akademik Android native untuk mahasiswa Universitas Muhammadiyah Riau (UMRI): pantau jadwal, tugas, skor kehadiran UAS, Smart Presensi, dan Forum Samar langsung dari perangkat Anda.</strong></p>
</div>

**Sikuli Agent Android** dibangun 100% native menggunakan Kotlin & Jetpack Compose untuk terhubung langsung ke portal `sikuli.umri.ac.id` dan `saira.umri.ac.id` dari perangkat Anda. Kredensial portal kampus disimpan terenkripsi lokal melalui **Android KeyStore AES-256-GCM** dan tidak pernah dikirim ke server perantara.

> **Repositori Distribusi Publik:** Repositori ini hanya memuat informasi rilis, berkas **Signed Release APK**, dan verifikasi integritas `SHA256SUMS.txt` (**0 source code**).

---

## Unduh Rilis Terbaru

Unduh berkas resmi dari halaman [GitHub Releases (`v1.1.2`)](https://github.com/tuahafriadi/sikuli-agent-mobile/releases/tag/v1.1.2):

| Berkas | Format | Ukuran | Verifikasi & Fungsi | Tautan |
| :--- | :--- | :--- | :--- | :--- |
| **`Sikuli-Agent-v1.1.2.apk`** *(Disarankan)* | Universal Release APK | 44,16 MB | APK bertanda tangan permanen (PKCS12), mendukung *in-app PackageInstaller self-update* | [Unduh APK](https://github.com/tuahafriadi/sikuli-agent-mobile/releases/latest/download/Sikuli-Agent-v1.1.2.apk) |
| **`SHA256SUMS.txt`** | Plain Text | < 1 KB | Hash SHA-256 resmi untuk memverifikasi keaslian APK sebelum dipasang | [Lihat Checksum](https://github.com/tuahafriadi/sikuli-agent-mobile/releases/latest/download/SHA256SUMS.txt) |

**SHA-256 Resmi (`v1.1.2`):**
```text
150bb6df300e52ff924b623899b10f5e3cdf7fdf605f5a6e19d63f36feec31dc  Sikuli-Agent-v1.1.2.apk
```

---

## Spesifikasi & Kompatibilitas Perangkat

Ringkasan dukungan perangkat keras, sistem operasi, dan arsitektur inti aplikasi:

| Komponen | Spesifikasi |
| :--- | :--- |
| **Sistem Operasi** | Android 7.0 Nougat (API 24) hingga Android 15 (Target SDK 34) |
| **Arsitektur** | Universal APK (`arm64-v8a`, `armeabi-v7a`, `x86_64`) |
| **UI Engine** | Jetpack Compose Material 3 + **Haze 1.3.1** (*real-time glassmorphism blur*) |
| **Koneksi Portal** | Direct `OkHttp 4` + `Jsoup` ke `sikuli.umri.ac.id` & `saira.umri.ac.id` (tanpa proxy portal) |
| **Keamanan Lokal** | Android KeyStore **AES-256-GCM** + Jetpack DataStore |
| **Smart Code OCR** | On-device Google ML Kit Text Recognition + deteksi clipboard lokal |
| **Self-Update** | `PackageInstaller` native dengan verifikasi otomatis **SHA-256** & signature konsisten |
| **Push & Alarm** | Firebase Cloud Messaging (FCM HTTP v1) + *High-Priority Attendance Alarm* & WorkManager |

---

## Fitur Utama

- **Smart Presensi:** pemantauan sesi presensi aktif, alarm presensi prioritas tinggi, ekstraksi otomatis kode presensi 5 karakter dari clipboard/screenshot (ML Kit on-device OCR), serta deteksi pertemuan terlewat.
- **Ruang Kuliah & Ruang Tugas:** jadwal mingguan akurat beserta dosen pengampu, rincian pertemuan, unggah tugas, dan ringkasan tenggat.
- **Skor Kehadiran & Info Akademik SAIRA:** grafik persentase kehadiran, indikator kelayakan syarat UAS (`>= 75%`), biodata mahasiswa, dan informasi prodi.
- **Forum Samar UMRI:** ruang diskusi kampus pseudo-anonim (kanal Publik, Fakultas, dan Prodi UMRI) dengan profil samar, avatar kustom, pencarian terpadu, dan pesan pribadi (P2P DM) — tanpa pernah mengekspos NIM asli ke pengguna lain.
- **3 Tema & Glass UI:** *Legacion (Legacy Dark)*, *Surfacer Light*, dan *Yumri Green* dengan navigasi *frosted glass* adaptif.

### Perbandingan Akses FREE & PRO

Satu APK universal untuk seluruh mahasiswa; status tier disinkronkan secara aman via kode redeem (`SRA-PRO-XXXXXX`):

| Fitur | FREE | PRO (Kode Redeem) |
| :--- | :--- | :--- |
| Sinkronisasi jadwal, tugas, skor kehadiran, info SAIRA, & Forum Samar | Termasuk | Termasuk |
| Akses pertemuan SIKULI | Minggu 1–8 | Minggu 1–16 penuh |
| Notifikasi jadwal & pengingat sesi aktif | Termasuk | Termasuk |
| Smart Presensi latar belakang & fitur lanjutan | Terbatas | Penuh |

---

## Panduan Instalasi

1. Unduh **`Sikuli-Agent-v1.1.2.apk`** dari tombol di atas.
2. *(Opsional namun disarankan)* Verifikasi hash SHA-256 berkas APK dengan `SHA256SUMS.txt`.
3. Buka berkas APK di ponsel Anda. Jika Android meminta izin, aktifkan **Izinkan dari sumber ini (*Install unknown apps*)** untuk browser/file manager Anda.
4. Selesaikan pemasangan dan masuk menggunakan akun SIKULI UMRI Anda.
5. Untuk rilis selanjutnya (`v1.1.3+`), pembaruan dapat dilakukan langsung dari dalam aplikasi (**Settings → Cek Pembaruan**) tanpa perlu menghapus versi lama.

---

## Keamanan & Privasi (UU PDP)

- **Kredensial Tidak Pernah Meninggalkan Perangkat:** Password SIKULI/SAIRA dan cookie sesi kampus Anda hanya disimpan terenkripsi lokal di **Android KeyStore AES-256-GCM**.
- **Tanpa Bypass CAPTCHA:** Autentikasi mengikuti mekanisme resmi portal SIKULI UMRI.
- **Komunikasi Data Center Terproteksi:** Sinkronisasi lisensi, notifikasi, dan laporan bug menggunakan HTTPS + tanda tangan kriptografi **HMAC-SHA256**.
- **Kepatuhan UU PDP No. 27/2022:** Kebijakan privasi dan hak subjek data tersedia transparan di [Kebijakan Privasi](https://serojalabs.sbs/privacy).

---

## Troubleshooting & FAQ

| Masalah / Pertanyaan | Solusi |
| :--- | :--- |
| **"Aplikasi tidak terpasang" (*App not installed / Signature conflict*) saat update dari versi uji coba lama.** | Versi uji coba sebelum `v1.1.2` masih memakai *debug keystore*. Hapus (*uninstall*) versi lama terlebih dahulu, lalu pasang `Sikuli-Agent-v1.1.2.apk`. Mulai `v1.1.2` ke atas, keystore rilis bersifat permanen sehingga update berikutnya bisa langsung menimpa tanpa uninstall. |
| **Android menampilkan peringatan *Play Protect* saat instalasi sideload.** | Wajar untuk APK yang didistribusikan di luar Google Play Store. Pastikan Anda mengunduh langsung dari `github.com/tuahafriadi/sikuli-agent-mobile`, cocokkan `SHA256SUMS.txt`, lalu pilih **Tetap pasang (*Install anyway*)**. |
| **Alarm / notifikasi Smart Presensi terlambat di HP Xiaomi/OPPO/Vivo/Samsung.** | Buka **Pengaturan HP → Baterai → Sikuli Agent** lalu pilih **Tanpa pembatasan (*Unrestricted*)** dan aktifkan izin **Notifikasi** & **Alarm presisi**. |
| **Self-update gagal mengunduh atau berhenti di verifikasi.** | Pastikan koneksi internet stabil dan ruang penyimpanan kosong minimal 150 MB. Aplikasi otomatis menolak pemasangan jika hash SHA-256 file tidak cocok demi keamanan Anda. |
| **Gagal sinkronisasi atau timeout saat membuka SIKULI/SAIRA.** | Cek terlebih dahulu apakah `sikuli.umri.ac.id` sedang padat atau maintenance di browser. Jika portal normal tetapi aplikasi gagal, kirim laporan via menu **Lapor Bug** di dalam aplikasi. |

Masih menemui kendala? [Buka Issue di repositori ini](https://github.com/tuahafriadi/sikuli-agent-mobile/issues) dengan menyertakan versi aplikasi (`v1.1.2`), tipe HP/versi Android, dan langkah kejadian *(jangan sertakan password atau data sensitif)*.

---

## Dokumentasi & Tautan Resmi

| Tautan | Keterangan |
| :--- | :--- |
| [Releases & Changelog](https://github.com/tuahafriadi/sikuli-agent-mobile/releases) | Daftar seluruh rilis APK bertanda tangan & catatan pembaruan |
| [Sikuli Agent Desktop (Windows)](https://github.com/tuahafriadi/sikuli-agent-desktop) | Aplikasi pendamping native Windows (Tauri 2 + Rust) |
| [Kebijakan Privasi (UU PDP)](https://serojalabs.sbs/privacy) | Kebijakan pengelolaan data pribadi sesuai UU PDP No. 27 Tahun 2022 |
| [Ketentuan Layanan & Etika Forum](https://serojalabs.sbs/terms) | Aturan penggunaan layanan, moderasi, pelaporan, dan takedown Forum Samar |
| [Portal Resmi Seroja Labs](https://serojalabs.sbs/project/sikuli-agent-app/) | Halaman informasi & status layanan Sikuli Agent |

---

## Lisensi & Pengembang

Hak Cipta © 2026 **Seroja Labs** — Ekosistem Mahasiswa Universitas Muhammadiyah Riau (UMRI).
Aplikasi didistribusikan gratis untuk penggunaan akademik pribadi mahasiswa. Penggunaan ulang, modifikasi biner, atau distribusi komersial tanpa izin tertulis dari Seroja Labs tidak diperkenankan.
