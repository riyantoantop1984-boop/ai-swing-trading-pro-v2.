# AI Swing Trading PRO V2

Aplikasi Android analisis swing trading, terpisah dari aplikasi lama.

## Strategi inti
- Swing TSL memakai candle yang sudah ditutup.
- Konfirmasi arah BBMA pada M15, H1, dan H4.
- Filter ADX minimum 20.
- Entry hanya setelah pullback ke EMA21 dan candle reclaim/konfirmasi.
- Deduplikasi agar notifikasi tidak berulang pada candle yang sama.

## Build APK
1. Buka tab **Actions**.
2. Pilih **Build Android APK**.
3. Tekan **Run workflow**.
4. Setelah selesai, unduh artifact **AI-Swing-PRO-V2-debug-apk**.

Paket aplikasi: `com.riyantoanto.aiswingpro2` (berbeda dari aplikasi lama).

## Catatan
Versi awal ini adalah kerangka Android yang siap dibangun. Koneksi market live, notifikasi background, dan pengujian strategi harus diverifikasi pada perangkat dan data broker sebelum dipakai untuk keputusan trading. Tidak ada klaim akurasi atau profit yang belum diuji.
