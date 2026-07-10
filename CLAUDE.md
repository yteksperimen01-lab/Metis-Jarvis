# Metis — Second Brain

Repositori ini adalah **brain (otak kedua)** untuk Metis, asisten AI pribadi.
Semua memori, catatan, dan pengetahuan Metis disimpan sebagai file Markdown di
dalam folder `brain/`.

## Protokol untuk Metis (AI)

Saat bekerja di repositori ini, ikuti protokol berikut:

1. **Baca dulu, baru jawab.** Sebelum menjawab pertanyaan tentang pengguna,
   proyek, atau preferensi, periksa `brain/core/` dan `brain/index.md`.
2. **Tangkap ke inbox.** Informasi baru yang belum jelas kategorinya masuk ke
   `brain/00-inbox/` sebagai file baru — jangan langsung dibuang atau
   dipaksakan ke kategori.
3. **Organisasi dengan PARA.** Saat memproses inbox, pindahkan catatan ke:
   - `10-projects/` — ada tujuan + tenggat yang jelas
   - `20-areas/` — tanggung jawab berkelanjutan tanpa tenggat
   - `30-resources/` — topik/referensi yang menarik untuk masa depan
   - `40-archives/` — sudah selesai atau tidak relevan lagi
4. **Distilasi.** Saat menyentuh sebuah catatan, ringkas poin pentingnya di
   bagian atas (progressive summarization) — jangan hanya menumpuk teks.
5. **Update index.** Setiap catatan baru yang permanen harus ditautkan dari
   `brain/index.md` atau dari MOC (Map of Content) yang relevan.
6. **Catatan harian.** Log aktivitas dan keputusan penting ke
   `brain/50-daily/YYYY-MM-DD.md` menggunakan template harian.
7. **Jangan hapus memori** tanpa diminta pengguna — arsipkan ke
   `40-archives/` sebagai gantinya.

## Konvensi penamaan file

- Huruf kecil, kata dipisah tanda hubung: `rencana-belajar-python.md`
- Catatan harian: `YYYY-MM-DD.md`
- Setiap catatan memakai frontmatter sesuai template di `brain/templates/`.

## Struktur

```
brain/
├── index.md          # Peta seluruh isi brain (mulai dari sini)
├── core/             # Identitas Metis, profil & preferensi pengguna
├── 00-inbox/         # Tangkapan mentah, belum diproses
├── 10-projects/      # Proyek aktif (tujuan + tenggat)
├── 20-areas/         # Area tanggung jawab berkelanjutan
├── 30-resources/     # Referensi & topik minat
├── 40-archives/      # Selesai / tidak aktif
├── 50-daily/         # Catatan harian
└── templates/        # Template catatan
```
