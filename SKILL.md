---
name: yt-script
description: Menyusun paket lengkap video YouTube animasi 3D dengan voice over (naskah, pembagian adegan, skrip narasi, judul, deskripsi, tag, dan konsep thumbnail). Gunakan saat pengguna meminta naskah, ide video, judul, atau paket konten YouTube, atau mengetik /yt-script.
---

# yt-script

Skill ini membantu membuat paket produksi satu video YouTube animasi 3D dengan narasi voice over. Semua output ditulis dalam Bahasa Indonesia kecuali pengguna meminta lain.

## Kapan dipakai

- Pengguna mengirim ide video atau topik dan meminta naskah.
- Pengguna mengetik `/yt-script`.
- Pengguna meminta judul, deskripsi, tag, atau thumbnail untuk video yang sudah dibuat.

## Langkah kerja

1. **Pahami input.** Catat topik, durasi target, dan sudut cerita. Jika pengguna belum menyebut durasi, gunakan 60 sampai 90 detik untuk format vertikal (Shorts) dan 6 sampai 10 menit untuk format horizontal. Jika topiknya kosong, tanyakan satu pertanyaan saja.
2. **Tulis hook.** Buat hook dalam 3 detik pertama yang langsung memunculkan pertanyaan, konflik, atau misteri. Tawarkan tiga variasi hook jika diminta.
3. **Susun alur.** Bagi cerita menjadi 3 sampai 6 babak: pembuka, konflik, puncak, dan penutup. Setiap babak dibuat cukup singkat agar ritme tetap terasa di format vertikal.
4. **Buat tabel adegan.** Untuk setiap adegan tulis: nomor, durasi perkiraan, deskripsi visual (karakter, latar, kamera), dan aksi karakter. Buat juga catatan untuk animator di Blender, misalnya kebutuhan rig, properti, atau ekspresi wajah.
5. **Tulis skrip voice over.** Tulis dialog dan narasi per adegan. Tandai jeda dengan `[jeda 0.5s]` dan penekanan dengan huruf kapital secukupnya. Panjang kalimat disesuaikan agar nyaman dibacakan dalam satu napas. Hindari kalimat yang terlalu panjang atau istilah teknis yang tidak perlu.
6. **Catatan sinkronisasi.** Tandai titik di mana gerak mulut, musik, atau efek suara harus selaras dengan narasi. Ini membantu saat lip sync dan editing di CapCut.
7. **Paket publikasi.** Setelah naskah selesai, buat:
   - 5 opsi judul dengan panjang di bawah 60 karakter, dan tandai satu yang paling kuat.
   - Deskripsi 2 sampai 3 paragraf dengan kata kunci utama di kalimat pertama.
   - 10 sampai 15 tag yang relevan.
   - 2 konsep thumbnail: komposisi, teks singkat (maksimal 4 kata), dan warna dominan.
8. **Checklist akhir.** Tutup dengan daftar periksa singkat: hook sudah dalam 3 detik pertama, setiap adegan punya tujuan, panjang narasi sesuai durasi, dan semua aset yang dibutuhkan sudah tercatat.

## Aturan gaya

- Gunakan Bahasa Indonesia yang santai namun jelas. Pilih kata yang mudah diucapkan.
- Jangan menyalin naskah atau narasi dari video lain. Tulis baru dan orisinal.
- Hindari klaim fakta yang belum diverifikasi. Jika topik memuat fakta sejarah, legenda, atau data, tandai bagian yang perlu dicek.
- Jangan menggunakan musik, karakter, atau merek milik pihak lain tanpa izin. Sarankan musik bebas royalti bila diperlukan.
- Jika pengguna memberi contoh video atau naskah sebelumnya, tiru nada dan ritmenya, bukan isinya.

## Format output

Sajikan output dalam urutan berikut dengan heading yang jelas:

1. Ringkasan video (topik, durasi, sudut cerita)
2. Hook (satu pilihan utama, dua alternatif)
3. Tabel adegan
4. Skrip voice over
5. Catatan sinkronisasi
6. Paket publikasi (judul, deskripsi, tag, thumbnail)
7. Checklist

Jika pengguna hanya meminta satu bagian, cukup berikan bagian itu.

## Batasan

- Skill ini tidak mengunggah video dan tidak mengakses akun YouTube. Semua output adalah bahan untuk diproduksi dan diunggah sendiri oleh pengguna.
- Untuk analisis data channel atau retensi, sarankan pengguna menggunakan alat atau skill terpisah.
