# Templat soal

Templat untuk Warkah: dokumen .docx biasa yang angkanya diganti lewat panel Formula, tab
**Inputs**. Soal dan kuncinya ikut terhitung ulang. Galeri yang menampilkan folder ini di dalam
aplikasi belum ada; untuk sekarang, buka berkasnya langsung.

| Berkas | Isi |
|---|---|
| `Latihan TKA Matematika.docx` | 4 soal uraian: nilai lomba, model linear, lintasan bola memantul, deret aritmetika |
| `Latihan TKA Fisika.docx` | 3 soal uraian: kalor campuran air, resultan perpindahan, gerak melingkar beraturan |
| `Latihan TKA Matematika Pilihan Ganda.docx` | 2 soal pilihan ganda (A–E): nilai lomba, deret aritmetika. Opsi dan huruf kuncinya ikut berubah bersama angkanya |

Semuanya **bahan uji**, bukan paket jadi: jumlah soalnya sedikit dan belum ditinjau guru.

## Cara memakai

1. Buka berkasnya di Warkah (versi yang memuat tab Inputs).
2. Buka **View ▸ Formula Pane**, lalu tab **Inputs**.
3. Ganti angkanya. Angka di luar batas ditolak dengan alasannya; angka yang tidak masuk akal
   bersama-sama (misalnya jawaban benar melebihi soal yang dijawab) diberi peringatan.
4. Halaman pertama berisi soal, halaman kedua kunci dan pembahasan beserta rumusnya.
5. Untuk paket A, B, C: di bawah tab Inputs ada **Question packets**. Pilih jumlahnya lalu
   **Make packets**. Hasilnya dokumen baru: soal yang sama dengan angka berbeda untuk tiap
   paket (paket A memakai angka templat), huruf paket di judul dan kaki halaman, dan satu tabel
   kunci di halaman akhir. Templatnya sendiri tidak berubah. Perlu versi Warkah yang memuat
   tombol itu.

Di Microsoft Word berkasnya terbuka dengan angka terakhir; hitung ulang hanya di Warkah.

## Pilihan ganda

Pada templat pilihan ganda, lima opsi tiap soal dihitung dari jawabannya: pengecoh yang
ditulis penulis sebagai rumus kesalahan umum (misalnya lupa membagi dua), lalu angka di
sekitar jawaban benar sampai genap lima. Letak jawaban benar diacak, dan tiap paket A, B, C
mendapat angka dan urutan opsi sendiri; tabel kuncinya berisi huruf. Perlu versi Warkah yang
memuat pilihan ganda; di versi sebelumnya opsinya tampil seperti saat disimpan dan tidak ikut
berubah.

## Cara dibuat

Keduanya ditulis oleh uji `problem_templates` di repo aplikasi
(`crates/engine/tests/it/problem_templates.rs`), yang juga memeriksa kuncinya:

```sh
WARKAH_WRITE_TEMPLATES=/path/ke/templates cargo test -p warkah-engine --test it problem_templates
```

Mengubah templat berarti mengubah uji itu dan menjalankannya lagi. Kalimat dan angkanya karya
proyek Warkah sendiri; tipe soalnya umum dipakai pada latihan TKA SMA.

Setiap templat di sini harus karya proyek Warkah sendiri atau berlisensi untuk disebarkan ulang.
