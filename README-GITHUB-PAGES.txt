MUNCE UMRAH — VERSI GITHUB PAGES (STATIC)

ISI:
- index.html             Beranda
- paket.html             Daftar paket contoh
- detail-paket.html      Detail paket + formulir konsultasi
- tentang.html           Tentang MUNCE UMRAH
- kontak.html            Form kontak yang diteruskan ke WhatsApp
- assets/css/app.css     Tampilan responsive
- assets/js/config.js    Pengaturan WhatsApp, email, alamat
- assets/js/site.js      Navigasi dan interaksi halaman

PENTING:
GitHub Pages hanya menjalankan HTML, CSS, dan JavaScript. PHP, MySQL, login admin, dashboard, upload foto, dan penyimpanan pendaftaran tidak berjalan di GitHub Pages. Gunakan project PHP asli di XAMPP atau hosting PHP untuk fitur tersebut.

SEBELUM PUBLISH:
1. Buka assets/js/config.js.
2. Isi whatsapp dengan nomor resmi format internasional tanpa +, spasi, atau tanda baca.
   Contoh format: 62812xxxxxxxx (ganti dengan nomor resmi, jangan gunakan contoh ini).
3. Isi email dan address dengan data resmi, atau biarkan kosong.
4. Perbarui paket, harga, jadwal, hotel, maskapai, fasilitas, profil, dan legalitas berdasarkan data resmi. Kartu paket saat ini hanya contoh tampilan, bukan penawaran atau harga sebenarnya.

CARA PUBLISH KE GITHUB PAGES:
1. Ekstrak ZIP ini.
2. Masuk GitHub dan buat repository baru, misalnya munce-umrah.
3. Upload seluruh ISI folder munce-umrah-github ke root repository (index.html harus berada di root, bukan di dalam folder lain).
4. Buka Settings > Pages.
5. Pada Build and deployment pilih Deploy from a branch.
6. Pilih branch main dan folder /(root), lalu Save.
7. Tunggu proses selesai. URL biasanya https://USERNAME.github.io/munce-umrah/.

Untuk repository bernama USERNAME.github.io, URL biasanya https://USERNAME.github.io/.
