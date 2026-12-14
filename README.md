# Cikidang on Trip v1.0.0

Aplikasi kas perjalanan mobile-first, tanpa akun dan tanpa server. Data awal kosong; iuran default Rp300.000, dapat diubah. Data tersimpan di IndexedDB perangkat/browser.

## Deploy GitHub Pages
1. Buat repository GitHub, misalnya `cikidang-on-trip` (public jika menggunakan GitHub Free).
2. Upload seluruh isi folder ini ke root repository, termasuk folder `icons`. Jangan upload ZIP saja.
3. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save.
4. Buka alamat Pages yang ditampilkan GitHub. Muat aplikasi sekali dengan internet.
5. Android Chrome: menu ⋮ > Install app / Add to Home screen. iPhone Safari: Share > Add to Home Screen.
6. Buka aplikasi sekali lagi, kemudian uji mode pesawat. PWA perlu HTTPS (GitHub Pages menyediakannya); membuka index.html langsung bukan cara instal PWA.

## Pemakaian
- Peserta > Tambah banyak: tempel satu nama per baris. Catat patungan melalui + Bayar; pembayaran bisa bertahap.
- Pengeluaran: pilih kategori atau tambah kategori baru; tanggal, nominal, catatan, foto bukti opsional.
- Beranda: pemasukan tambahan, saldo, ringkasan, dan riwayat.
- Laporan: rekap patungan, pemasukan, pengeluaran, dan kas dalam PNG. Laporan panjang dibagi halaman; bagikan melalui menu berbagi perangkat atau simpan PNG lalu kirim ke WhatsApp. Pembuatan PNG offline; pengiriman WA membutuhkan koneksi.
- Pengaturan: backup JSON seluruh perjalanan, restore (mengganti seluruh data lokal), buat perjalanan baru, ubah iuran default. CSV transaksi dapat dibuka di Excel; bukan XLSX asli.

## Penting
Satu perangkat sebagai bendahara utama. Tidak ada sinkronisasi antarperangkat. Backup berkala, terutama sebelum menghapus data browser atau mengganti HP. Backup mengandung data dan foto bukti; simpan secara privat. GitHub hanya menyimpan kode, jangan upload backup atau data peserta. Foto bukti transfer disimpan lokal dan tidak otomatis dimasukkan ke laporan PNG. Pembayaran perlu diverifikasi bendahara.

Untuk pengembangan lokal: `python -m http.server 8000`, buka `http://localhost:8000/`. Tanpa dependensi eksternal atau build.
