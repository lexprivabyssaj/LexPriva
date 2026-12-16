# LexPriva

Website LexPriva oleh SSAJ & Associates: Asesmen Kepatuhan Singkat dan PDP Starterpack by LexPriva.

Website ini statis (HTML, CSS, dan JavaScript dalam satu berkas `index.html`). Tidak memerlukan server, basis data, atau proses build.

## Cara Mengaktifkan di GitHub Pages

1. Buat repository baru di GitHub, misalnya `lexpriva`. Pilih **Public** (GitHub Pages gratis hanya untuk repository publik pada akun gratis).
2. Unggah seluruh isi folder ini ke akar (root) repository: `index.html`, `.nojekyll`, `README.md`, dan folder `aset`. Caranya: buka repository, pilih **Add file > Upload files**, seret semua berkas, lalu tekan **Commit changes**.
3. Buka **Settings > Pages**. Pada **Build and deployment**, pilih **Source: Deploy from a branch**, lalu **Branch: main** dan folder **/(root)**. Tekan **Save**.
4. Tunggu satu sampai dua menit. Alamat website akan muncul di halaman yang sama, dengan format `https://NAMA-AKUN.github.io/lexpriva/`.

## Domain Sendiri (Opsional)

Apabila ingin memakai domain sendiri (misalnya `lexpriva.id`), isi kolom **Custom domain** di **Settings > Pages**, lalu atur DNS domain sesuai petunjuk GitHub (CNAME ke `NAMA-AKUN.github.io`). Centang **Enforce HTTPS** setelah sertifikat aktif.

## Hal yang Perlu Diketahui

- Jawaban asesmen hanya tersimpan di peramban pengunjung (localStorage) dan tidak dikirim ke server mana pun.
- Tombol **Unduh hasil (PDF)** memuat pustaka jsPDF dari cdnjs.cloudflare.com saat ditekan, sehingga memerlukan koneksi internet.
- Huruf memakai Google Fonts. Tanpa internet, peramban memakai huruf pengganti.
- Tautan pembelian saat ini mengarah ke folder Google Drive. Untuk menggantinya, cari `drive.google.com` di `index.html` dan ganti seluruh tautannya.
- Mengubah isi: sunting `index.html` langsung di GitHub (ikon pensil), lalu commit. Perubahan tayang dalam satu sampai dua menit.
