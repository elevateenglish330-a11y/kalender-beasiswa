# Kalender Beasiswa

Kalender tenggat beasiswa luar negeri untuk pelamar Indonesia. Situs statis, gratis selamanya di GitHub Pages.

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Seluruh halaman. Jarang perlu disentuh. |
| `data.json` | **Satu-satunya file yang kamu update rutin.** Semua beasiswa ada di sini. |
| `.nojekyll` | Mematikan pemrosesan Jekyll di GitHub Pages. Biarkan saja. |
| `README.md` | File ini. Tidak tampil di situs. |

## Cara menerbitkan pertama kali

1. Pakai akun GitHub yang terpisah dari akun risetmu (R1-AK). Jangan pernah mendorong repo bisnis ke sana.
2. **Rapikan username dulu, sebelum repo dibuat.** Username masuk ke alamat situs dan tampil di setiap link yang kamu bagikan. Akhiran acak seperti `-a11y` yang disarankan GitHub membuat alamatnya terbaca seperti akun asal jadi. Ganti di Settings, Account, Change username. Gratis. Lakukan sekarang, karena setelah link tersebar penggantian akan merusak semua link lama.
3. Buat repository baru bernama `kalender-beasiswa`. Set **Public**. Jangan centang "Add a README".
4. Di halaman repo kosong itu, klik **uploading an existing file**. Seret keempat file dari folder ini. Klik **Commit changes**.
5. Masuk ke **Settings**, menu kiri **Pages**. Di bagian Source pilih **Deploy from a branch**, Branch `main`, folder `/ (root)`. Klik **Save**.
6. Tunggu satu sampai dua menit. Alamatnya jadi:

   ```
   https://<username>.github.io/kalender-beasiswa/
   ```

7. Buka alamat itu. Kalau masih 404, tunggu semenit lagi dan refresh.

## Cara update isi kalender

Jangan mengetik JSON dengan tangan. Satu koma salah dan seluruh halaman kosong.

1. Buka situsmu dengan menambahkan `#edit` di belakang alamatnya:

   ```
   https://<username>.github.io/kalender-beasiswa/#edit
   ```

   Simpan alamat ini sebagai bookmark. Pengunjung biasa tidak melihat tombol edit apa pun.

2. Klik **Edit kalender**. Ubah, tambah, atau hapus beasiswa lewat formulir.
3. Klik **Salin data.json**. Seluruh data tersalin ke clipboard.
4. Buka repo GitHub, klik file `data.json`, klik ikon pensil di kanan atas.
5. Pilih semua isi file (Ctrl+A), tempel (Ctrl+V), lalu **Commit changes**.
6. Tunggu sekitar satu menit. Situs terbit ulang otomatis.

Kalau clipboard gagal, tombol **Unduh** memberi file `data.json` yang bisa kamu unggah menggantikan yang lama di repo.

## Tiga tampilan

- **Kalender**: garis waktu 12 bulan mulai bulan ini. Satu baris satu beasiswa, batangnya = periode pendaftaran. Warna batang = status (hijau dibuka, merah tutup dalam 14 hari, oranye belum dibuka, abu sudah tutup). Batang bergaris putus-putus = tanggal perkiraan. Klik baris untuk melihat syarat di panel kanan. Panah geser 3 bulan.
- **Daftar**: tabel urut tenggat terdekat. Klik baris untuk membuka syarat.
- **Peta**: peta dunia asli (Leaflet, peta dasar Esri Light Gray, gratis tanpa API key). Negara diwarnai biru muda sampai tua sesuai jumlah beasiswa, angka di lingkaran = jumlah. Klik negara untuk menyaring kartu di bawah peta.

Semua tampilan memakai satu tombol **Filter** yang sama (negara, status, jenjang, pendanaan, penyelenggara, keandalan tanggal).

## Menambah negara baru ke peta

Kalau kamu menambah beasiswa dengan negara yang belum pernah ada, beasiswanya tetap tampil di Kalender dan Daftar, tapi di Peta masuk ke baris "Tidak terikat satu negara". Untuk memberinya titik di peta, buka `index.html`, cari `var NEG = {`, lalu tambahkan satu baris: nama negara persis seperti di data, kode bendera 2 huruf, kode angka ISO 3166, lintang, bujur.

```js
"Vietnam":["vn",704,16.0,107.8],
```

Kode angka ISO bisa dicari di https://en.wikipedia.org/wiki/ISO_3166-1_numeric

## Mengubah bagian promo (paket IELTS, engIELTS, produk Notion)

Isinya ada di `data.json`, bagian `"penawaran"`. Bagian ini tidak ada di formulir edit, jadi ubah langsung di GitHub (klik `data.json`, ikon pensil). Hati-hati dengan tanda kutip dan koma.

- `paket`: kartu harga. Ganti `harga`, `fitur`, atau `unggulan: true` untuk kartu yang diberi pita emas.
- `produk`: kartu kecil (engIELTS dan produk Notion). Ganti `nama`, `teks`, `tombol`, `link`.
- `link`: tujuan tombol "Lihat semua produk" (lynk.id).

Setelah commit, buka situsnya dan pastikan halaman masih tampil. Kalau kosong, berarti ada koma atau kutip yang salah: buka lagi file-nya dan perbaiki.
