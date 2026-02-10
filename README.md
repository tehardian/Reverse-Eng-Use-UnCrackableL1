# 🔐 Reverse Engineering Android – UnCrackable Level 1

## 📌 Overview

Repository ini berisi dokumentasi **praktik Reverse Engineering Android** menggunakan studi kasus **OWASP UnCrackable Level 1**. Praktik dilakukan untuk tujuan **edukasi keamanan aplikasi Android** dengan fokus pada analisis statik, modifikasi logika aplikasi, dan bypass proteksi sederhana.

> ⚠️ **Disclaimer**
> Seluruh aktivitas dalam repository ini dilakukan **hanya untuk pembelajaran dan riset keamanan** pada aplikasi yang memang disediakan untuk tujuan latihan (OWASP Crackmes).

---

## 🧰 Tools & Environment

* **Kali Linux** (Bare-metal)
* **VirtualBox**
* **Genymotion** (Android Emulator)
* **ADB (Android Debug Bridge)**
* **JADX** – Static analysis & Java decompiler
* **APKTool** – Smali editing & rebuild APK
* **dex2jar** – APK signing

---

## ⚙️ Environment Setup

### 1️⃣ Virtualisasi & Emulator

1. Install **VirtualBox**
2. Install **Genymotion Desktop**
3. Atur **Network Adapter → Bridged Adapter** melalui VirtualBox

Tujuan konfigurasi ini agar emulator dan host berada dalam satu jaringan sehingga ADB dapat terhubung.

---

## 🔐 UnCrackable Level 1 Setup

### Langkah-langkah:

1. Kunjungi website OWASP Crackmes
   👉 [https://mas.owasp.org/crackmes/](https://mas.owasp.org/crackmes/)
2. Download **UnCrackable Level 1 (APK)**
3. Buat direktori kerja:

   ```bash
   mkdir ~/OWASP_V1
   ```
4. Pindahkan APK ke direktori kerja:

   ```bash
   mv ~/Downloads/UnCrackable-Level1.apk ~/OWASP_V1/
   ```
5. Hubungkan ADB ke emulator:

   ```bash
   adb connect <IP_Genymotion>
   ```
6. Install APK ke emulator:

   ```bash
   adb install UnCrackable-Level1.apk
   ```

---

## 🧩 Static Analysis menggunakan JADX

### Langkah-langkah:

1. Download JADX dari GitHub release resmi
   👉 [https://github.com/skylot/jadx/releases](https://github.com/skylot/jadx/releases)
2. Extract file ZIP
3. Jalankan GUI:

   ```bash
   ./jadx-gui
   ```

   (file berada di dalam folder `jadx/bin/`)
4. Buka APK **UnCrackable-Level1.apk**
5. Analisis source code hasil dekompilasi
6. Temukan string terenkripsi (Base64)
7. Decode string:

   ```bash
   echo "<encoded_string>" | base64 -d > decoded.txt
   ```
8. Lakukan dekripsi AES melalui website:
   👉 [http://aes.online-domain-tools.com/](http://aes.online-domain-tools.com/)

   * Masukkan hasil decode
   * Masukkan key yang ditemukan dari source code

---

## 🛠️ Modifikasi Aplikasi menggunakan APKTool

### Langkah-langkah:

1. Install **APKTool** sesuai dokumentasi resmi
   👉 [https://apktool.org/docs/install](https://apktool.org/docs/install)
2. Decode APK:

   ```bash
   apktool d UnCrackable-Level1.apk -o level1_smali
   ```
3. Masuk ke direktori smali:

   ```bash
   cd level1_smali/smali/sg/vantagepoint/uncrackable1/
   ```
4. Edit file utama:

   ```bash
   nano MainActivity.smali
   ```
5. Ubah logika kondisi validasi:

   * `if-eqz` ➜ `if-nez`
   * `if-nez` ➜ `if-eqz`
6. Build ulang APK:

   ```bash
   apktool b level1_smali -o level1_new.apk
   ```

---

## ✍️ Signing & Instalasi APK

### Langkah-langkah:

1. Install dex2jar:

   ```bash
   apt-get install dex2jar
   ```
2. Sign APK hasil modifikasi:

   ```bash
   d2j-apk-sign level1_new.apk
   ```
3. Install APK ke emulator:

   ```bash
   adb install level1_new-signed.apk
   ```

---

## ✅ Result

* ✅ Berhasil melakukan **static analysis** menggunakan JADX
* ✅ Berhasil mengidentifikasi logika validasi aplikasi
* ✅ Berhasil memodifikasi **smali code**
* ✅ Berhasil melakukan **bypass proteksi password**
* ✅ Aplikasi dapat dijalankan tanpa validasi awal

---

## 🎯 Learning Outcome

* Pemahaman dasar **Reverse Engineering Android**
* Analisis Java & Smali code
* Penggunaan tools pentesting Android
* Proses rebuild & signing APK

---

## 📖 References

* [https://mas.owasp.org/](https://mas.owasp.org/)
* [https://github.com/skylot/jadx](https://github.com/skylot/jadx)
* [https://apktool.org/](https://apktool.org/)

---

## 👤 Author

**Teguh Hardiansyah**
Cyber Security / Network Security Enthusiast
