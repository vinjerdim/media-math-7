# Media Matematika Kelas 7

Media pembelajaran interaktif untuk Matematika kelas 7, tahun ajaran 2027/2028.
Isinya mengikuti rencana pertemuan di dokumen "Matematika Kelas 7" (Step 5).

## Cara memakai

- Setiap media adalah **satu file HTML** tanpa pustaka luar. Unduh file atau folder unitnya, lalu buka dengan browser (Chrome, Edge, Firefox). Tidak perlu internet.
- Tombol **Layar proyektor** memperbesar huruf untuk ditampilkan di kelas. Pilihan ini diingat oleh browser.
- Semua tombol dibuat besar agar nyaman di layar sentuh dan HP siswa.
- Mulai dari `index.html` untuk melihat daftar unit.

## Isi

| Unit | Media |
|---|---|
| 1 · Bilangan Bulat | Kuis Review Harian, Garis Bilangan Suhu, Keping Pasangan Nol, Mesin Pola Perkalian, Target 0, Ubin Persegi, Kas Kelas Bergerak |

Kuis Review Harian adalah templat untuk semua unit: guru mengetik soal, menampilkannya di proyektor, mencatat jumlah jawaban benar, dan bisa membagikan tautan agar siswa mengerjakan sendiri di HP. Data kuis tersimpan di browser (localStorage) perangkat guru.

## Struktur

```
index.html            daftar unit
unit-1/index.html     daftar media Unit 1
unit-1/*.html         satu file per media
```
