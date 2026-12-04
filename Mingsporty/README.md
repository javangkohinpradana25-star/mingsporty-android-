# Mingsporty Android — MVP 0.2.0

Konsep: aplikasi aktivitas outdoor Walking + Cycling dengan route builder, GPS tracker, Local AI Coach, AI online opsional, profil dan community preview.

## Fitur yang tersedia pada source ini
- UI dark sporty dengan identitas lime Mingsporty.
- Mode Walking dan Cycling.
- Peta OpenStreetMap, penambahan waypoint manual, undo dan hapus.
- Rute otomatis multi-waypoint via OpenRouteService (API key milik pengguna).
- Simpan rute lokal dan ekspor rute GPX.
- GPS tracker saat aplikasi aktif; jarak, durasi, kecepatan rata-rata, jumlah titik GPS.
- Simpan aktivitas lokal, ringkasan dashboard dan Local AI Coach berbasis statistik aktivitas.
- Koneksi AI online opsional melalui endpoint chat-completions kompatibel OpenAI.
- Profil, feed aktivitas dan leaderboard contoh untuk preview komunitas.

## Build APK
1. Ekstrak ZIP.
2. Buka folder `Mingsporty` di Android Studio.
3. Gunakan JDK 17 dan Android SDK Platform 35; tunggu Gradle Sync.
4. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. APK debug biasanya ada di `app/build/outputs/apk/debug/app-debug.apk`.

## Integrasi dan batasan penting
- Ini adalah source project Android, bukan APK yang sudah dikompilasi.
- Peta dan Leaflet memerlukan internet. Ikuti kebijakan penggunaan tile OpenStreetMap.
- Rute otomatis memerlukan akun/API key OpenRouteService; kuota dan syarat dapat berubah.
- Local AI Coach berjalan di perangkat dan gratis, tetapi berupa analisis aturan/statistik sederhana, bukan model generatif penuh.
- AI online opsional memerlukan endpoint dan API key sendiri; biaya/kuota bergantung penyedia. Jangan menanam API key pribadi dalam APK yang dibagikan. Untuk produksi, panggilan AI harus melalui backend aman.
- Community saat ini adalah preview lokal pada satu perangkat. Teman, login, like, komentar, leaderboard global, cloud sync memerlukan backend, autentikasi dan database.
- GPS tracking saat ini aktif ketika aplikasi digunakan dan layar tetap menyala. Background tracking saat layar mati memerlukan Android foreground service, notifikasi persisten dan pengujian izin tambahan.
- Belum termasuk turn-by-turn voice navigation, peta offline, sinkronisasi multi-perangkat, elevation profile yang bersumber dari DEM, atau publikasi Play Store.

## Langkah produksi berikutnya
1. Implementasi foreground service untuk GPS background.
2. Backend akun dan komunitas (mis. Supabase/Firebase) dengan privasi dan moderasi.
3. Backend proxy AI agar API key tidak tersimpan di aplikasi.
4. Turn-by-turn navigation, elevation data, offline maps dan pengujian perangkat.
