# SPMB SMAIT Al-Ittihad Pekanbaru — v4.0 (GitHub Pages, 3 portal)

Tiga portal punya **index masing-masing**, tetapi memakai **satu server Google Apps Script** dan **satu database Google Sheet** yang sama.

```
/                         index.html   → Index utama (landing / pemilih portal)
/portal-1-panitia/        index.html   → Portal 1: Absensi · Pewawancara · tombol Login Panitia
/portal-1-panitia/        panitia.html → Dashboard Panitia & Pimpinan (ADMIN, OPERATOR, KETUA, PIMPINAN, VIEWER)
/portal-2-siswa/          index.html   → Portal 2: Calon Siswa & Orang Tua
/portal-3-cbt/            index.html   → Portal 3: Tes Akademik CBT
                 │ fetch POST (text/plain JSON)
                 ▼
   https://script.google.com/macros/s/AKfycbwBd38WE0Fa4VPQShopZU_bidwWzbr76K5RjIbHuO818kzmnTAX5zZ3SZBViYU4puDbqg/exec  →  Code.gs + Code_V4_Extension.gs  →  DATABASE SPMB
   Google Sheet database: https://docs.google.com/spreadsheets/d/1FEvEUGGXJ50I8Td5ee9_ue8DxTqWhSRrMaBJLprFdMw/edit
```

## Nama file saat diunduh dari chat

File yang dikirim per satu diberi nama unik. Saat diunggah ke GitHub, letakkan dan **ganti namanya** sesuai tabel berikut:

| File yang diterima | Taruh di repository sebagai |
|---|---|
| `index.html` | `index.html` (root) |
| `portal-1-panitia__index.html` | `portal-1-panitia/index.html` |
| `portal-1-panitia__panitia.html` | `portal-1-panitia/panitia.html` |
| `portal-2-siswa__index.html` | `portal-2-siswa/index.html` |
| `portal-3-cbt__index.html` | `portal-3-cbt/index.html` |

Folder bisa dibuat di GitHub lewat **Add file → Create new file**: ketik `portal-2-siswa/index.html` di kolom nama, lalu tempel isinya. Cara lain: **Upload files** dengan menyeret folder yang sudah disusun di komputer.

## Langkah

1. **Siapkan server:** Code.gs, Code_V4_Extension.gs, Index, dan Portal di Apps Script. Jalankan `setup`, lalu Deploy dengan akses **Anyone** (lihat PANDUAN_INSTALASI.md). Uji `…/exec?action=ping` → `"version":"4.3.1"`.
2. **Buat repository** (mis. `spmb-smait`). **Upload files** dengan menyeret seluruh isi folder ini, termasuk ketiga folder portal, lalu **Commit**.
3. **Settings → Pages → Deploy from a branch → main / (root) → Save.**
4. **URL server sudah tertanam** di kelima file (`window.SPMB_API_URL` di bagian atas). Tidak perlu diisi lagi, dan pengguna tidak akan pernah diminta menempel URL GAS. Setiap portal langsung membuka layar masuknya. Bila server sementara tidak terjangkau, yang muncul hanya pita kuning *"Server SPMB belum dapat dihubungi"* dengan tombol **Coba lagi**, dan halaman menyambung ulang otomatis tiap 15 detik.
   - Ganti baris itu hanya bila Anda membuat deployment Apps Script **baru** (URL `/exec` berubah). *Deploy → Manage deployments → Edit → New version* tidak mengubah URL.
5. **Daftarkan alamat website** di Dashboard Panitia → **Kontrol Operasional → Website Hosting** (khusus ADMIN). Isi alamat Portal Siswa, Portal CBT, Portal Panitia, dan Halaman Utama, atau buka dashboard dari GitHub Pages lalu klik **Isi otomatis dari alamat ini**. Setelah disimpan, semua link yang dibagikan memakai alamat GitHub Pages, bukan URL GAS. Ini mencakup pesan WA panduan siswa, link verifikasi kelulusan, tombol antarportal, dan daftar link.

Hasilnya:

| Bagikan ke | Alamat |
|---|---|
| Semua | `https://<akun>.github.io/spmb-smait/` |
| Petugas presensi | `…/portal-1-panitia/?portal=absensi` |
| Pewawancara | `…/portal-1-panitia/?portal=interviewer` |
| Panitia & pimpinan | `…/portal-1-panitia/panitia.html` |
| Calon siswa & orang tua | `…/portal-2-siswa/` |
| Ruang ujian CBT | `…/portal-3-cbt/` |

Ketiga portal juga bisa diletakkan di **repository terpisah** (mis. `spmb-siswa`, `spmb-cbt`). Salin folder portal sebagai root repo baru (URL server sudah tertanam), lalu daftarkan alamat barunya di **Website Hosting**. Untuk Portal 1, sertakan `panitia.html` di folder yang sama.

## Catatan

- Kamera scanner QR membutuhkan HTTPS (GitHub Pages sudah HTTPS). Izinkan akses kamera di browser HP/laptop petugas.
- Data tidak tersimpan di repository. Semua data ada di Google Sheet dan dilindungi login/PIN/tanggal lahir di server.
- Setelah memperbarui Apps Script, selalu **Deploy → New version**. URL `/exec` tetap sama.
