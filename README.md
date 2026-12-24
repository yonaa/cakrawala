# Cakrawala

Kabar dari luar dan bahan dari dalam, bertemu di satu isu. Demo untuk holding fiktif dengan 27 perusahaan: https://yonaa.github.io/cakrawala/

Semua perusahaan, orang, media, dan angka di sini rekaan. Yang Anda ubah hanya tersimpan di browser Anda.

## Masalahnya

Dua alat yang terpisah masing-masing punya puluhan layar: satu memantau berita dan media sosial, satu lagi menyimpan dokumen dan rekaman. Orang harus menghubungkan keduanya sendiri. Di sini penghubungnya adalah **isu**.

    kabar luar  ->  isu  <-  bahan dalam
                     |
          tanya, tunjuk pemegang, laporan pagi

## Dari sekitar 80 layar menjadi 9 halaman

| Halaman | Menjawab | Menggantikan |
|---|---|---|
| Hari ini | Apa yang perlu saya tangani? | Dasbor, indeks ancaman berita dan media sosial |
| Isu | Apa kata orang, apa yang kita tahu, apa yang belum cocok? | Baru: penghubung kedua bagian |
| Nama | Siapa, lembaga, tempat, dan produk apa yang disebut? | Dua layar pengenalan entitas (NER) |
| Kabar | Kabar mana, dan kenapa nilainya segitu? | Penjelajah, klasifikasi, tren sentimen, kutipan pembicara, detail |
| Hubungan | Siapa membicarakan apa, dan apa yang menghubungkan antarisu? | Dua layar analisis jaringan (SNA): jalur tiga kolom, dan jaringan 2D atau 3D |
| Bahan | Apa isi dokumen, rekaman, catatan, dan tabel kita? | Pustaka teks, dokumen, audio, database, API |
| Tanya | Apa jawabannya, dan dari mana? | Chat dan pemilih sumber |
| Laporan | Apa yang disampaikan ke pimpinan? | Laporan, tinjauan draf, arsip, templat, jadwal |
| Pengaturan | Sumber, kata risiko, dan hak siapa? | Crawler, kamus, pengguna, peran, matriks izin |

## Yang membuatnya mudah

1. Satu isu menampilkan kabar luar dan bahan dalam berdampingan, lengkap dengan yang belum cocok dan sarannya.
2. Nilai risiko bisa dijelaskan: jumlah bobot kata yang ditandai di kalimatnya. Ubah satu bobot, semua nilai ikut berubah.
3. Teks yang diragukan komputer tidak dipakai untuk menjawab sebelum diperiksa orang.
4. Laporan pagi tersusun sendiri dari tiga isu paling berisiko. Orang tinggal memeriksa dan menyetujui.
5. Hak tiap peran benar-benar berlaku, bukan hanya tabel.
6. Istilah sehari-hari: "kata risiko", bukan "kamus ancaman"; "sumber berhenti", bukan "crawler gagal".
7. Tersambung dua arah dengan [Simpul](https://yonaa.github.io/simpul/): isu membuka angka perusahaan di sana, dan Simpul menampilkan status isu dari sini.

## Batasnya

- Hasil cek kutipan (cocok atau tidak cocok) adalah contoh yang disiapkan, bukan hitungan otomatis.
- Arsip hari-hari lalu disusun ulang dari kabar dan bahan yang sudah ada saat itu. Laporan yang Anda setujui disimpan persis seperti saat disetujui.
- Jadwal dan penerima hanya contoh; demo ini tidak mengirim pesan ke siapa pun.
- Jawaban disusun dengan aturan, bukan model AI.
- Nilai risiko hanya menghitung kata. Sindiran dan konteks tidak terbaca, jadi orang tetap perlu memeriksa.
- Hanya kabar umum tentang perusahaan. Nama penulis unggahan tidak disimpan.
- Kategori di jaringan memakai enam bidang perusahaan, bukan lima kategori di rancangan awal. Tabelnya tidak punya alamat situs, karena kabarnya contoh.
- Pengenalan nama memakai daftar dan pola, bukan model. Orang hanya dikenali dari perannya; nama pribadi tidak dikumpulkan.
- Belum dibuat dari rancangan awal: kategori ujaran kebencian, jadwal pengumpulan, log crawler dan pipeline, pengaturan koneksi database dan API, gabung dokumen, templat prompt, berbagi percakapan, analitik pemakaian, pengelolaan ruang kerja dan pengguna.
- Tidak dibuat di demo ini: masuk, lupa sandi, pengaturan model, pemantauan dark web, dan pelacakan akun pribadi.

## Mengerjakannya

```sh
sh build.sh                                   # src/* -> demo/index.html
JSDOM_PATH=/path/to/jsdom node smoke.js       # membuka semua halaman dan alur
```

Peta: Natural Earth (domain publik).
