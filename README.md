<div align="center">

<img src="assets/logo-800.png" alt="Komodo Source License (KSL) — Indonesian Pride" width="420">

# Komodo Source License (KSL)

**Lisensi source code milik Indonesia.** Bebas dipakai siapa saja, selama tetap tertib.

<img src="assets/badge-ksl.svg" alt="License: KSL 1.0">&nbsp;
<img src="https://img.shields.io/badge/versi-1.0.0-red" alt="Versi 1.0.0">&nbsp;
<img src="https://img.shields.io/badge/Indonesian-Pride-white?labelColor=red" alt="Indonesian Pride">

🇮🇩 **Dibuat dengan bangga di Indonesia** · [English version](README.en.md)

</div>

---

## Apa itu KSL?

**Komodo Source License (KSL)** adalah lisensi yang dipakai project buatan Indonesia, fungsinya seperti "hak cipta" yang menandai bahwa project itu berasal dari Indonesia. Orang dari negara mana pun boleh membuat versinya sendiri, dengan syarat **tetap memakai KSL dengan tertib**.

Singkatnya: **pakai bebas, jual boleh, tapi sumbernya harus tetap terbuka dan tetap berlisensi KSL.**

## Aturan Singkat

| Situasi | Apa yang harus dilakukan |
|---|---|
| Dipakai sendiri / internal (tidak dibagikan) | Boleh tertutup. Tetap sertakan file `LICENSE` KSL dan notice hak cipta asli. |
| Dibagikan, diunggah, atau **dijual** | Wajib **buka source code** dan lisensikan dengan **KSL yang sama**. |
| Dijadikan website, aplikasi, bot, SaaS, atau API untuk orang lain | Sama seperti dibagikan: wajib buka source + KSL, sediakan tautan unduh source. |
| Membuat versi / fork / port sendiri | Boleh, wajib tetap KSL, sebut Karya asli dan penciptanya. |
| Mengaku sebagai pencipta asli | **Dilarang.** |
| Menambah syarat yang membatasi pengguna lain | **Dilarang.** |

Ringkasan ini hanya panduan. Yang mengikat adalah teks lengkap di [`LICENSE`](LICENSE).

## Tiga Pilar KSL

1. **Copyleft** — Siapa pun yang menyebarkan atau menjual Karya (atau turunannya) wajib membuka source code dengan KSL yang sama. Berlaku juga untuk website dan aplikasi (gaya AGPL).
2. **Identitas Indonesia** — Tanda KSL berarti Karya dibuat oleh orang Indonesia, atau oleh pihak yang menandainya dengan lisensi milik Indonesia ini. Setiap turunan wajib menampilkan notice **"Berlisensi Komodo Source License (KSL) — Indonesian Pride"**.
3. **Terbuka untuk dunia** — Tidak ada pembatasan kewarganegaraan atau bidang usaha. Pemakaian komersial diperbolehkan.

## Cara Memakai KSL di Project Kamu

1. Salin berkas [`LICENSE`](LICENSE) ke root project (utuh, jangan diubah).
2. Salin [`NOTICE`](NOTICE) dan isi nama pemegang hak cipta serta nama project.
3. Tempel header dari [`templates/HEADER.txt`](templates/HEADER.txt) di setiap file source (opsional tapi disarankan).
4. Tambahkan badge dan notice ke README project kamu (contoh di [`templates/README-snippet.md`](templates/README-snippet.md)).
5. Untuk website atau aplikasi, tampilkan notice di halaman "Tentang" atau footer (contoh: [`templates/FOOTER.html`](templates/FOOTER.html)).

## Menggunakan Logo

Logo KSL (`assets/logo.png`) boleh dipakai untuk menandai Karya yang **benar-benar** berlisensi KSL. Jangan dipakai di karya yang tidak berlisensi KSL, atau dengan cara yang menyiratkan dukungan resmi tanpa izin tertulis (Pasal 5.5).

## Tanya Jawab

**Apakah KSL itu "open source"?**
KSL terbuka dan copyleft, tetapi memuat syarat atribusi/identitas khusus, sehingga tidak akan lolos sebagai lisensi resmi Open Source Initiative (OSI). Sebut saja sebagai *source-available copyleft license*.

**Bolehkah kode berlisensi MIT/BSD/Apache dimasukkan ke project KSL?**
Boleh, selama notice lisensi aslinya dipertahankan (Pasal 4.3).

**Bolehkah kode KSL dimasukkan ke project GPL/AGPL/MIT?**
Umumnya tidak, karena KSL mewajibkan seluruh turunan tetap berlisensi KSL dan melarang pembatasan tambahan. Periksa kompatibilitas sebelum menggabungkan.

**Aku jual hasil modifikasi, boleh?**
Boleh. Harga bebas, tetapi source code wajib dibuka di bawah KSL dan pembeli boleh membagikannya lagi.

**Aku pakai di perusahaan saja, tidak dibagikan. Wajib buka source?**
Tidak. Pemakaian internal boleh tertutup (Pasal 3), tetapi file LICENSE KSL tetap harus menyertai.

**Apakah KSL sudah ditinjau ahli hukum?**
Belum. Ini lisensi buatan komunitas. Jika project kamu bernilai komersial tinggi atau berskala internasional, sebaiknya minta tinjauan ahli hukum.

## Struktur Repository

```
KSL/
├── LICENSE              # Teks lisensi (Indonesia + Inggris)
├── NOTICE               # Notice atribusi
├── README.md            # Dokumen ini
├── README.en.md         # English version
├── CONTRIBUTING.md      # Panduan kontribusi
├── CHANGELOG.md         # Riwayat versi
├── RELEASE_NOTES.md     # Catatan rilis
├── VERSION              # Nomor versi
├── assets/              # Logo dan badge
├── templates/           # Header, notice, snippet README, footer
└── .github/workflows/   # Workflow rilis
```

## Lisensi

Repository ini (teks lisensi, dokumentasi, template, dan aset) berlisensi **KSL 1.0**. Lihat [`LICENSE`](LICENSE).

> **Indonesian Pride** — Dibuat dengan bangga di Indonesia 🇮🇩
