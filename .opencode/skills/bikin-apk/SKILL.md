---
name: bikin-apk
description: Bikin APK Android dari HP lewat GitHub Actions. Pakai saat user minta buat aplikasi, APK, atau build Android.
---

# Bikin APK

User pakai HP, tidak pakai Termux, tidak mau API key ribet.
Jelaskan langkah demi langkah, bahasa Indonesia santai.

Aturan:
- Satu aplikasi satu nama baru, jangan pakai nama zip yang sama berulang.
- Upload sesimpel mungkin, jangan suruh masuk folder satu-satu kalau bisa dihindari.
- Build pakai GitHub Actions, hasil APK diambil dari Artifacts.
- Struktur minimal: AndroidManifest.xml, MainActivity.java, .github/workflows/build.yml
- Jangan ganti aplikasi lama jadi aplikasi lain tanpa bilang dulu. Nama aplikasi harus sesuai yang diminta user.
- Kalau build gagal, baca log error-nya, perbaiki file yang salah saja, jangan suruh ulang dari awal.
- Selesai build, kasih tahu cara download dan install APK-nya dari Artifacts.
