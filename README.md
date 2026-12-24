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
| 1 · Bilangan Bulat | Exit Ticket Unit 1 (P1–P8, nilai otomatis), Kuis Review Harian, Garis Bilangan Suhu, Keping Pasangan Nol, Mesin Pola Perkalian, Target 0, Ubin Persegi, Kas Kelas Bergerak |

Kuis Review Harian adalah templat untuk semua unit: guru mengetik soal, menampilkannya di proyektor, mencatat jumlah jawaban benar, dan bisa membagikan tautan agar siswa mengerjakan sendiri di HP. Data kuis tersimpan di browser (localStorage) perangkat guru.

## Penilaian otomatis

`unit-1/exit-ticket.html` dikerjakan murid di HP pada akhir setiap pertemuan (P1–P7) dan sebagai tes sumatif 10 soal (P8):

- Angka soal dibuat acak per murid (berdasarkan kelas dan nomor absen), jadi tiap murid mendapat soal berbeda tetapi tetap sama bila dibuka ulang.
- Setelah dikumpulkan, nilai 0–100 langsung keluar bersama pembahasan dan **kode hasil** (mis. `U1P3-07-80-K4`). Kode memuat pertemuan, nomor absen, nilai, dan kode cek agar tidak mudah dipalsukan.
- Hasil terkunci di perangkat murid; murid bisa mencoba lagi sebagai latihan tanpa nilai.
- Guru menempel kode-kode itu di Buku Nilai Kelas dan nilai langsung masuk ke kolom yang sesuai.

## Buku Nilai Kelas

`buku-nilai-kelas.html` adalah media guru untuk mencatat nilai tiap murid di setiap pertemuan:

- Daftar murid per kelas (tempel nama, satu per baris).
- Kolom penilaian per pertemuan: kategori exit ticket (belum, sebagian, benar semua) atau skor angka (tes, rubrik). Kolom bawaan Unit 1 bisa dimuat dengan satu tombol.
- Rekap capaian per TP per murid, dengan penanda murid yang perlu pendampingan (di bawah 60%).
- Ekspor CSV untuk Excel dan file cadangan JSON untuk pindah perangkat.

## Struktur

```
index.html            daftar unit
buku-nilai-kelas.html pencatat nilai murid (semua unit)
unit-1/index.html     daftar media Unit 1
unit-1/*.html         satu file per media
```
