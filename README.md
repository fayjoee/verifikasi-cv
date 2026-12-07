# Web Verifikasi CV (ECDSA / EC-Schnorr P-256)

Halaman statis: tidak butuh server atau database. Semua pengecekan berjalan di browser.

## Isi

- `index.html` — halaman verifikasi (HTML + CSS + JavaScript dalam satu file)
- `pv/` — gambar pratinjau halaman CV yang terdaftar

## Cara membuka

- Lokal: buka `index.html` langsung di browser.
- Langsung ke dokumen tertentu: `index.html#cv-ecdsa` atau `index.html#cv-schnorr`.

## Cara kerja

1. QR di CV berisi link `.../#cv-ecdsa` (atau `#cv-schnorr`). Bagian setelah `#` dipakai untuk memilih catatan dokumen di variabel `REG`.
2. Saat file PDF dipilih, halaman membaca metadata `/ECDSA_*` atau `/Schnorr_*`, lalu meng-hash L byte pertama dengan SHA-256 (Web Crypto).
3. Tanda tangan diverifikasi dengan aritmetika kurva P-256 memakai BigInt (fungsi `verifyEcdsa` / `verifySchnorr`) terhadap kunci publik di `TRUSTED`.
4. Ada empat pengecekan: kunci dikenali, tanda tangan cocok, tidak ada revisi setelah tanda tangan (hanya satu `%%EOF`), dan SHA-256 sama dengan dokumen terdaftar.

## Hosting

Web ini di-hosting di GitHub Pages: https://fayjoee.github.io/verifikasi-cv/

QR di CV mengarah ke `https://fayjoee.github.io/verifikasi-cv/#cv-ecdsa` dan `#cv-schnorr`
(`VERIFY_URL` di `ecdsa_signer.py` / `schnorr_signer.py`). Kalau isi CV berubah: tandatangani ulang,
lalu perbarui `sha256`, `sig`, `signedAt`, dan gambar `pv/` di variabel `REG` pada `index.html`.
