# Cakrawala

Kabar dari luar dan bahan dari dalam, bertemu di satu isu. Demo untuk holding fiktif dengan 27 perusahaan: https://yonaa.github.io/cakrawala/

Semua perusahaan, orang, media, dan angka di sini rekaan. Yang Anda ubah hanya tersimpan di browser Anda.

Tampilan dan datanya tersedia dalam bahasa Indonesia dan Inggris; tombol EN / ID ada di bilah atas.

## Masalahnya

Dua alat yang terpisah masing-masing punya puluhan layar: satu memantau berita dan media sosial, satu lagi menyimpan dokumen dan rekaman. Orang harus menghubungkan keduanya sendiri. Di sini penghubungnya adalah **isu**.

    kabar luar  ->  isu  <-  bahan dalam
                     |
          tanya, tunjuk pemegang, laporan pagi

## Dari sekitar 80 layar menjadi 10 halaman

| Halaman | Menjawab | Menggantikan |
|---|---|---|
| Hari ini | Apa yang perlu saya tangani? | Dasbor, indeks ancaman berita dan media sosial |
| Isu | Apa kata orang, apa yang kita tahu, apa yang belum cocok? | Baru: penghubung kedua bagian |
| Nama | Siapa, lembaga, tempat, dan produk apa yang disebut? | Dua layar pengenalan entitas (NER) |
| Kabar | Kabar mana, dan kenapa nilainya segitu? | Penjelajah, klasifikasi, tren sentimen, kutipan pembicara, ujaran kebencian, detail |
| Hubungan | Siapa membicarakan apa, dan apa yang menghubungkan antarisu? | Dua layar analisis jaringan (SNA): jalur tiga kolom, dan jaringan 2D atau 3D |
| Bahan | Apa isi dokumen, rekaman, catatan, dan tabel kita? | Pustaka teks, dokumen, audio dengan transkrip, folder, gabung berkas, database, API |
| Tanya | Apa jawabannya, dan dari mana? | Chat, pemilih sumber, templat pertanyaan, gaya jawaban, berbagi percakapan |
| Laporan | Apa yang disampaikan ke pimpinan? | Laporan, tinjauan draf, riwayat versi, arsip, templat, jadwal |
| Analitik | Apa yang dicari orang, dan bahan apa yang kurang? | Aktivitas pengguna, penilaian jawaban, pemakaian pengetahuan |
| Pengaturan | Apa yang dikumpulkan, dari mana, dan siapa boleh apa? | Crawler, kata kunci, jadwal, pipeline, kamus, impor CSV, database dan API, ruang kerja, pengguna, peran, matriks izin, log masuk, profil, fitur |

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
- Kategori ujaran kebencian adalah label contoh, bukan hasil deteksi. Bagian yang menyerang disamarkan.
- Rekaman tidak punya berkas suara; teksnya dibacakan suara komputer kalau browser punya suara Indonesia.
- Riwayat pertanyaan di Analitik adalah contoh, ditambah yang ditanyakan di demo ini. Terjawab atau tidaknya dihitung dari bahan yang ada.
- Berbagi jawaban hanya berlaku di browser yang sama.
- Pengaturan bagian pengelola adalah contoh: jadwal, uji koneksi, catatan pengambilan, dan riwayat masuk tidak menghubungi sistem sungguhan. Hak akses hanya dijaga di browser.
- Sengaja tidak dibuat: halaman masuk dan lupa kata sandi, pengelolaan model AI, dark web, dan pelacakan akun pribadi.
- Tidak dibuat di demo ini: masuk, lupa sandi, pengaturan model, pemantauan dark web, dan pelacakan akun pribadi.

## Mengerjakannya

```sh
sh build.sh                                   # src/* -> demo/index.html
JSDOM_PATH=/path/to/jsdom node smoke.js       # membuka semua halaman dan alur
PLAYWRIGHT=/folder/berisi/playwright node check.mjs   # bahasa Inggris, di Chrome
```

Peta: Natural Earth (domain publik).
