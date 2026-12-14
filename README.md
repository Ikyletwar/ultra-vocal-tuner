# Ultra Stabilized Vocal Tuner

Tuner vokal real-time yang berjalan sepenuhnya di browser. Deteksi nada, jarak cents dari nada target, rentang suara yang sudah dinyanyikan, dan estimasi tipe suara — tanpa library eksternal, tanpa server, tanpa upload audio.

**Demo langsung:** https://ikyletwar.github.io/ultra-vocal-tuner/

## Fitur

| Fitur | Keterangan |
|---|---|
| Deteksi nada | Nama not (C, C#, D, ...) dari autocorrelation pada sinyal mikrofon |
| Frekuensi | Nilai Hz aktual, diperbarui tiap frame |
| Meter cents | Jarum bergerak −/+ 50 cents dengan garis tengah hijau saat tepat |
| Status | Indikator "TERLALU RENDAH / PAS / TERLALU TINGGI" |
| Rentang vokal | Nada terendah & tertinggi yang tercatat sejak tombol reset |
| Estimasi tipe suara | Bass, Baritone, Tenor, Alto, Mezzo-Soprano, Soprano |
| Noise gate | Slider 0.01–0.08 untuk menyaring gema dan kebisingan ruangan |
| Smoothing | Rata-rata 5 frame + faktor 0.22 supaya jarum tidak bergetar |

## Cara pakai

1. Buka demo, klik **Mulai Deteksi Vokal**, izinkan akses mikrofon.
2. Nyanyikan nada rendah ke tinggi dengan stabil.
3. Panel bawah menampilkan nada terendah, tertinggi, dan tipe suara hasil estimasi.
4. Kalau ruangan berisik, naikkan **Filter Gema / Kebisingan**.
5. **Reset Rentang** menghapus riwayat nada.

## Catatan teknis

- Autocorrelation pada `AnalyserNode` (`fftSize` kecil, buffer float) untuk mendapat pitch dari domain waktu, bukan FFT.
- Estimasi tipe suara memakai batas MIDI: Bass ≤43, Baritone ≤47, Tenor ≤52, Alto ≤56, Mezzo ≤60, sisanya Soprano.
- Hold frame + silence frame mencegah nilai lompat saat jeda napas.
- Semua pemrosesan lokal; tidak ada audio yang dikirim ke mana pun.

## Stack

HTML + CSS + JavaScript vanilla. Web Audio API. Satu file, tanpa build step.

## Lisensi

MIT.
