# MFS NAV Android Project — V1

Project wrapper untuk membungkus dashboard HTML sebagai aplikasi Android landscape.

## Sasaran peranti
- Android 9 Pie (API 28) atau lebih baharu
- Minimum SDK 23
- Landscape; sasaran paparan 1280 x 800

## Bina APK melalui GitHub Actions (telefon sahaja)
1. Extract ZIP ini.
2. Cipta repository GitHub baharu bernama `MFS-NAV`.
3. Upload semua kandungan folder projek ini ke root repository.
4. Buka tab **Actions** dan pilih workflow **Build MFS NAV APK**.
5. Tekan **Run workflow** (atau push ke branch `main`).
6. Bila selesai, buka run tersebut → **Artifacts** → `MFS-NAV-debug`.
7. Muat turun ZIP artifact, extract, kemudian pasang `app-debug.apk` pada player untuk ujian.

## Status fungsi V1
- Dashboard UI, jam dan tarikh: tersedia.
- Full-screen landscape WebView: tersedia.
- Permintaan kebenaran GPS WebView: disediakan.
- Paparan koordinat GPS: tersedia melalui butang Navigation jika peranti/browser memberikan lokasi.
- Peta sebenar, pengiraan waktu solat, notifikasi waktu solat, speedometer live, kawalan audio/Bluetooth native: BELUM disambungkan.

## Nota keselamatan dan ujian
- Ini debug APK untuk ujian, bukan release APK bertandatangan.
- Benarkan Location permission semasa diminta.
- Uji ketika kereta berhenti. Jangan kendalikan skrin semasa memandu.
- Jangan tetapkan sebagai launcher default dahulu.
- Sambungan internet diperlukan untuk ciri dalam talian yang akan ditambah kemudian.
