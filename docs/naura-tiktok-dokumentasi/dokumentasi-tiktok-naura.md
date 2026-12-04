# Dokumentasi Video TikTok — @nauraaqiqah

Akun: **Naura Aqiqah & Catering** (@nauraaqiqah)
Jumlah video: 11

> Isi sendiri bagian **Link video** pada tiap video.
> **Waktu post** diambil dari tanggal yang tertera di screenshot TikTok (jam posting tidak ditampilkan TikTok).
---

## Instruksi untuk AI Agent (logika tampilan Waktu post)

Tugas: saat file ini dipakai untuk membuat halaman web, tampilkan **Waktu post** setiap video sebagai tanggal pasti plus keterangan waktu relatif yang dihitung otomatis dari tanggal hari ini.

### 1. Data tanggal (sumber kebenaran)

Jangan mem-parsing teks "Waktu post" di bawah. Simpan tanggal dalam format ISO `YYYY-MM-DD`, lalu ubah formatnya hanya saat ditampilkan.

| Video | Tanggal (ISO) |
|---|---|
| 01, 02, 03 | 2026-08-03 |
| 04 | 2026-11-08 |
| 05 | 2026-06-17 |
| 06 | 2026-02-27 |
| 07 | 2025-11-14 |
| 08 | 2025-11-11 |
| 09 | 2025-11-10 |
| 10 | 2025-11-08 |
| 11 | 2025-11-07 |

Hanya tanggal yang tersedia. TikTok tidak menampilkan jam, jadi jangan menampilkan atau mengarang jam posting.

### 2. Format tampilan

Tampilkan dua bagian: tanggal pasti sebagai teks utama, waktu relatif sebagai keterangan kecil di sebelahnya.

Contoh: **3 Agustus 2026** · *3 bulan lalu*

- Tanggal pasti: `Intl.DateTimeFormat('id-ID', { day: 'numeric', month: 'long', year: 'numeric', timeZone: 'Asia/Jakarta' })`
- Waktu relatif: `Intl.RelativeTimeFormat('id', { numeric: 'auto' })`
- Jangan memakai library tambahan (moment, dayjs, date-fns, dan sejenisnya). API bawaan browser sudah cukup.
- Bungkus dengan `<time datetime="2026-08-03">` agar semantik dan aksesibel.

### 3. Logika waktu relatif

Hitung selisih berdasarkan **tanggal kalender** (bukan jam), dengan "hari ini" diambil dari `new Date()` di zona waktu `Asia/Jakarta`. Normalisasi kedua tanggal ke awal hari sebelum dibandingkan.

| Selisih | Keluaran |
|---|---|
| 0 hari | hari ini |
| 1 hari | kemarin |
| 2-6 hari | N hari lalu |
| 7-29 hari | N minggu lalu (selisih hari dibagi 7, dibulatkan ke bawah) |
| 30 hari sampai di bawah 12 bulan | N bulan lalu |
| 12 bulan atau lebih | N tahun lalu |

- Untuk bulan dan tahun, hitung dengan **selisih bulan kalender** (tahun x 12 + bulan), kurangi 1 jika hari-dalam-bulan tanggal hari ini lebih kecil dari tanggal posting. Jangan memakai `hari / 30` atau `hari / 365`.
- Jika tanggal posting berada di masa depan (misalnya jam perangkat pengguna salah), tampilkan tanggal pasti saja tanpa keterangan relatif.
- Jika tanggal tidak valid atau kosong, tampilkan "-" dan jangan melempar error.

### 4. Perilaku runtime

- Hitung ulang saat halaman dimuat. Jangan menyimpan hasil relatif sebagai teks statis, karena nilainya harus berubah mengikuti hari nyata.
- Opsional: hitung ulang saat tab kembali aktif (`visibilitychange`) atau saat lewat tengah malam.
- Fallback tanpa JavaScript: tanggal pasti harus tetap terbaca (render tanggal di HTML, relatif ditambahkan oleh script).

### 5. Contoh kerangka kode

```js
const fmtDate = new Intl.DateTimeFormat('id-ID', { day: 'numeric', month: 'long', year: 'numeric', timeZone: 'Asia/Jakarta' });
const rtf = new Intl.RelativeTimeFormat('id', { numeric: 'auto' });

function relativeLabel(isoDate, now = new Date()) {
  const [y, m, d] = isoDate.split('-').map(Number);
  const todayJkt = new Date(now.toLocaleString('en-US', { timeZone: 'Asia/Jakarta' }));
  const t0 = Date.UTC(todayJkt.getFullYear(), todayJkt.getMonth(), todayJkt.getDate());
  const p0 = Date.UTC(y, m - 1, d);
  const days = Math.round((t0 - p0) / 86400000);
  if (days < 0) return '';                       // masa depan: tanpa keterangan relatif
  if (days < 2) return rtf.format(-days, 'day'); // hari ini / kemarin
  if (days < 7) return rtf.format(-days, 'day');
  if (days < 30) return rtf.format(-Math.floor(days / 7), 'week');
  let months = (todayJkt.getFullYear() - y) * 12 + (todayJkt.getMonth() - (m - 1));
  if (todayJkt.getDate() < d) months -= 1;
  if (months < 12) return rtf.format(-Math.max(months, 1), 'month');
  return rtf.format(-Math.floor(months / 12), 'year');
}
```

### 6. Yang tidak boleh diubah

- Jangan mengubah isi caption, link video, atau foto di file ini.
- Kolom "Link video" boleh kosong dan harus tetap aman saat dirender (sembunyikan tombol atau tautan jika kosong).

---

---

## Video 01

![Scene 01](foto-scene/scene_01.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7669849966705118485?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 3 Agustus 2026 (tertera di TikTok: 8-3)
- **Durasi:** 00:54
- **Isi scene:** Perempuan berhijab biru memegang box kemasan biru Naura bertuliskan "Ahlinya Aqiqah Kambing Jantan". Teks di video: "Ternyata ada loh paket Aqiqah Exclusive dengan Kambing Jantan".
- **Suara:** suara asli - Naura Aqiqah
- **Lokasi:** Naura Aqiqah & Catering Jakarta Barat · Jakarta

**Deskripsi (caption):**

> Ternyata ada lho paket Aqiqah Exclusive dengan Kambing Jantan yang sudah free ongkir dan lengkap banget di Naura Aqiqah & Catering! ✨
> Mulai dari Rp 2 jutaan, Ayah & Bunda sudah bisa dapatkan paket aqiqah praktis dengan packaging eksklusif yang sudah termasuk:
> Free kartu ucapan berisi nama & foto si buah hati
> Risalah Aqiqah
> Pilihan Paket Hemat & Exclusive (lengkap dengan sate, gulai/tongseng, nasi putih, kerupuk, buah, hingga souvenir cantik seperti mug foto dan boneka domba!)
> Mau pesan kambing mentah + masak atau paket nasi box juga ada loh!
> Soal rasa nggak perlu diragukan lagi: dagingnya empuk, bumbunya meresap pas, nggak alot, dan sama sekali nggak bau perengus! 🐐💯
> Yuk, wujudkan acara aqiqah buah hati tercinta dengan mudah bersama Naura Aqiqah!
> 📍 Alamat Cabang Kami:

---

## Video 02

![Scene 02](foto-scene/scene_02.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7669845645250792725?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 3 Agustus 2026 (tertera di TikTok: 8-3)
- **Durasi:** 00:36
- **Isi scene:** Close-up deretan nasi box aqiqah berisi nasi putih, sate dalam plastik, gulai dalam plastik oranye, dan gelas air. Watermark @nauraaqiqah di bagian bawah.
- **Suara:** suara asli - Naura Aqiqah
- **Lokasi:** Naura Aqiqah & Catering Jakarta Barat · Jakarta

**Deskripsi (caption):**

> Persiapan orderan paket aqiqah siap dikirim ke rumah Ayah & Bunda! ✨
> Di Naura Aqiqah & Catering, setiap pesanan disiapkan dengan penuh ketelitian, higienis, dan pastinya menggunakan kambing jantan pilihan yang sesuai syariat. Nggak perlu repot masak sendiri, tinggal terima beres!
> 🎁 Keunggulan Naura Aqiqah:
> Menu lengkap (Nasi putih, sate, gulai/tongseng, kerupuk, buah, alat makan, dan suvenir cantik)
> Lebih dari 13 tahun dipercaya melayani keluarga Indonesia
> Banyak pilihan paket hemat dan exclusive sesuai kebutuhan
> 📍 Kunjungi Cabang Kami:
> Tangerang: The Cluster Neroktog Pinang, Jl. Kavling DPR RI Blok C No. 110, Neroktog, Pinang, Kota Tangerang.
> Jakarta Barat: Jl. Kapuk Raya Gg. Kali Pasir Rt.004 Rw.011 No.38

---

## Video 03

![Scene 03](foto-scene/scene_03.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7669842957469601044?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 3 Agustus 2026 (tertera di TikTok: 8-3)
- **Durasi:** 00:40
- **Isi scene:** Tangan memegang box pink Naura. Teks "TENAAANG!!" dan logo Naura Aqiqah & Catering di atas video, watermark @nauraaqiqah di bawah.
- **Suara:** suara asli - Naura Aqiqah
- **Lokasi:** Naura Aqiqah & Catering Jakarta Barat · Jakarta

**Deskripsi (caption):**

> Bingung nyari layanan aqiqah terpercaya yang anti ribet di Tangerang? Percayakan pada Naura Aqiqah yang sudah berpengalaman lebih dari 13 tahun! 🐐💖
> ✅ Dijamin enak, higienis, dan sesuai syariat.
> ✅ Lengkap dengan nasi box, sate, gulai/tongseng, kerupuk, buah, hingga souvenir cantik!
> ✅ Harga ramah di kantong mulai dari 2 jutaan aja.
> Yuk, wujudkan aqiqah si buah hati dengan mudah bersama Naura Aqiqah!
> 📲 Hubungi WhatsApp kami sekarang: 0817-6656-999
> Instagram: @nauraaqiqah
> #aqiqahtangerang #nauraaqiqah #aqiqahjakarta #jasaaqiqah #aqiqahanak

---

## Video 04

![Scene 04](foto-scene/scene_04.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7705784360322026772?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 8 November 2026 (tertera di TikTok: 11-8)
- **Durasi:** 01:25
- **Isi scene:** Pria berhelm dan berjaket biru (kurir) di depan pagar, membawa kantong plastik berisi box pink sambil berbicara dan memegang ponsel.
- **Suara:** suara asli - Naura Aqiqah
- **Lokasi:** Naura Aqiqah & Catering Jakarta Barat · Jakarta (+1 lokasi lain)

**Deskripsi (caption):**

> Bingung nyari jasa aqiqah yang praktis, enak, dan terpercaya? Nggak usah pusing mikirin kambingnya, karena di Naura Aqiqah & Catering semuanya sudah siap saji dalam bentuk sate dan gulai yang lezat! 🍽️
> Tersedia berbagai pilihan paket:
> Paket Hemat
> Paket Eksklusif
> 🎁 Spesial Gebyar Milad ke-14 (Periode November 2026): Dapatkan promo menarik serta ekstra souvenir spesial untuk setiap pemesanan!
> Yuk, wujudkan aqiqah buah hati tercinta dengan mudah bersama Naura Aqiqah!
> #nauraaqiqah #aqiqahkeluarga #paketaqiqah #cateringmurah #GebyarMiladNaura

---

## Video 05

![Scene 05](foto-scene/scene_05.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7652359015556664596?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 17 Juni 2026 (tertera di TikTok: 6-17)
- **Durasi:** 00:26
- **Isi scene:** Besek bambu berisi kotak plastik transparan dengan lauk dalam plastik oranye dan sate dalam plastik.
- **Suara:** Perjalanan Kita - Bagastara
- **Lokasi:** Naura Aqiqah & Catering Jakarta Barat · Jakarta (+1 lokasi lain)

**Deskripsi (caption):**

> Catering Aqiqah Besek Bantu Exclusive #aqiqah #aqiqahtangerang #aqiqahjakarta #boxexclusive #besekbambu

---

## Video 06

![Scene 06](foto-scene/scene_06.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7611318338064665877?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 27 Februari 2026 (tertera di TikTok: 2-27)
- **Durasi:** 00:26
- **Isi scene:** Poster "Jumat Berkah Hari ke 9 Ramadhan — 27.02.2026 | 09 Ramadhan 1447" dengan teks "Do'aku Hari Ini" dan doa Kun Fayakun, di atas foto box makanan Naura. Footer: "Naura Aqiqah & Catering Jakarta Barat & Tangerang".
- **Suara:** suara asli - ummul_fakrie
- **Lokasi:** Naura Aqiqah & Catering Jakarta Barat · Jakarta (+1 lokasi lain)

**Deskripsi (caption):**

> Day 9 Ramadhan #catering #aqiqah #aqiqahjakarta #aqiqahtangerang #ramadhan

---

## Video 07

![Scene 07](foto-scene/scene_07.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7572219342570409223?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 14 November 2025 (tertera di TikTok: 2025-11-14)
- **Durasi:** 00:05
- **Isi scene:** Poster "Apa Kata Mereka Tentang Naura Aqiqah" menampilkan ulasan bintang 5 dari Miranti Dwi Daralia (order tahun 2018 & 2025, rasa tidak berubah, tidak bau kambing, pengiriman tepat waktu). Ilustrasi anak laki-laki dan perempuan bersama domba.
- **Suara:** original sound - @nauraaqiqah

**Deskripsi (caption):**

> Terima kasih banyak Kak Miranti Dwi Daralia 🥰
> Sejak 2018 sampai 2025 tetap percaya aqiqahnya di Naura, rasanya tetap sama, tidak bau kambing dan selalu datang tepat waktu. Testimoni seperti ini yang bikin Naura terus semangat menjaga rasa dan amanah di setiap porsi yang Bunda dan keluarga terima.
> Buat Bunda yang ingin aqiqah praktis, enak, dan terjamin kehalalannya, yuk serahkan pada Naura Aqiqah.
> 📞 Hubungi kami di 0817 6656 999
> 🌐 Atau langsung pesan lewat: www.nauraaqiqah.com / www.promo.nauraaqiqah.com
> Yuk, jadikan momen aqiqah si kecil lebih berkesan bersama Naura Aqiqah 💙🐐

---

## Video 08

![Scene 08](foto-scene/scene_08.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7570747207327141138?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 11 November 2025 (tertera di TikTok: 2025-11-11)
- **Durasi:** 00:30
- **Isi scene:** Poster "naura aqiqah — Spesial Kebahagiaan" berisi foto petugas di dalam mobil memegang piagam dan foto kambing berlabel nama, dengan ilustrasi pesawat. Teks "waktunya aqiqah di www.nauraaqiqah.com" dan "promo click the link in bio".
- **Suara:** suara asli - Naura Aqiqah

**Deskripsi (caption):**

> Pagi ini tim Naura Aqiqah mengantar paket aqiqah yang diniatkan sebagai sedekah jariyah untuk ananda Alm. Irzha Jumadi (Lampung, 14 Sept 2017 — wafat 15 Apr 2025), anak ke-2 dari Ayah Irdat Jumadi dan Ibu Fitri. Allahummaghfirlahū warhamhū. 🕊️
> 📍 Pengantaran: Jl. Kampung Nelayan RT 05/04 No. 23, Kamal Muara, Penjaringan, Jakarta Utara – semoga hidangan yang diolah dengan standar higienis dan proses sembelih syar'i ini membawa keberkahan bagi seluruh keluarga dan tetangga yang menikmatinya.
> Terima kasih banyak kepada keluarga yang telah mempercayakan momen penuh doa ini kepada Naura Aqiqah. Semoga pahala senantiasa mengalir untuk ananda dan menjadi penguat bagi Ayah, Ibu, serta seluruh keluarga. 🤲
> Ingin melaksanakan aqiqah yang rapi, syar'i, dan siap kirim?
> 👉 Cek promo di link di bio atau kunjungi www.nauraaqiqah.com

---

## Video 09

![Scene 09](foto-scene/scene_09.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7570747645958868242?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 10 November 2025 (tertera di TikTok: 2025-11-10)
- **Durasi:** 00:59
- **Isi scene:** Poster "Aqiqah Penuh Cinta — Rasa Kaya Rempah" dengan foto pasangan suami istri memegang boneka domba pink dan biru.
- **Suara:** suara asli - Naura Aqiqah

**Deskripsi (caption):**

> Si kecil tertidur pulas, doa mengalun pelan, dan wangi rempah memenuhi rumah—syukur terasa dekat. Hari ini, kita ingin merayakan dengan hangat: pelukan keluarga, senyum kerabat, dan hidangan yang dibuat sepenuh hati.
> Naura Aqiqah menyiapkan semuanya agar Ayah–Bunda fokus pada doa terbaik untuk buah hati: dari penyembelihan syar'i, domba empuk berbumbu kaya rempah, hingga paket hantaran yang rapi & siap dibagikan. Rasa yang lembut di lidah, rapi di mata, tenang di hati.
> Kenapa bersama Naura Aqiqah?
> - Rasa lezat, bumbu rempah khas
> - Proses syar'i & higienis
> - Paket lengkap, tinggal kirim
> - Konsultasi porsi & menu sampai cocok
> Terima kasih untuk setiap keluarga yang sudah mempercayakan momen.
> berharga ini kepada kami. Ingin dibuatkan juga? Chat kami sekarang, biar Naura yang urus detailnya—Ayah–Bunda tinggal memeluk, mendoakan, dan berbagi kebahagiaan.
> #NauraAqiqah #Aqiqah #AqiqahSyari #CateringAqiqah #AqiqahLezat #RasaKayaRempah #AqiqahTanpaRibet

---

## Video 10

![Scene 10](foto-scene/scene_10.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7570252158008921362?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 8 November 2025 (tertera di TikTok: 2025-11-8)
- **Isi scene:** Poster "Alhamdulillah telah diaqiqahkan — Yoshi Virendra", putra dari Bpk. Urip Nopiyanto & Ibu Anastasia Susiyani, penyembelihan 16 Agustus 2025, dengan foto bayi dan dokumentasi kambing berlabel nama.
- **Suara:** original sound - Naura Aqiqah

**Deskripsi (caption):**

> Alhamdulillah, hari ini Naura Aqiqah mendampingi syukuran aqiqah Yoshi Virendra, putra pertama Bapak Urip Nopiyanto dan Ibu Anastasia Susiyani. Paket aqiqah lengkap kami dimasak higienis dan diantar ke Kapuk RT 021/RW 012 No.102, Cengkareng – Jakarta Barat. 🤍🐐
> Terima kasih kepada keluarga atas kepercayaannya. Semoga Yoshi tumbuh sehat, cerdas, dan menjadi anak salih, penyejuk hati Ayah dan Bunda. Barakallahu fiikum. 🌿
> Ayah Bunda yang sedang merencanakan aqiqah, silakan klik link di bio untuk konsultasi paket & pemesanan—biar kami yang siapkan, Ayah Bunda tinggal menikmati kebahagiaannya bersama keluarga. ✨
> #NauraAqiqah #Aqiqah #SyukuranAqiqah #AqiqahSesuaiSunnah #KambingAqiqah
> #PaketAqiqah #CateringAqiqah

---

## Video 11

![Scene 11](foto-scene/scene_11.png)

- **Link video:** https://www.tiktok.com/@nauraaqiqah/video/7569639966804938002?is_from_webapp=1&sender_device=pc&web_id=7681571529633515029
- **Waktu post:** 7 November 2025 (tertera di TikTok: 2025-11-7)
- **Durasi:** 00:51
- **Isi scene:** Perempuan berhijab krem menunduk dengan tangan terkatup (berdoa), dengan overlay warna pink. Tertulis "Ustadz Adi Hidayat" dan footer "Ahlinya Aqiqah Kambing Jantan — www.nauraaqiqah.com".
- **Suara:** suara asli - Naura Aqiqah (editing dengan CapCut)

**Deskripsi (caption):**

> "Tambah dikit lagi, nanti juga tenang…"
> Itu yang Ardan ulang-ulang tiap lembur. Bonus naik, angka rekening bertambah, tapi aneh—dadanya justru makin sesak. Target tercapai, hati tetap kosong.
> Suatu malam, ia pulang larut. Di depan rumah, ibunya duduk menunggu sambil tersenyum, "Nak, rezeki itu bukan hanya yang masuk ke dompet, tapi yang membawa tenang di dada."
> Ardan terdiam. Selama ini, ia berlari mengejar angka—bukan makna. Niatnya kabur: kerja agar dipuji, agar gengsi naik, agar nafsu terpenuhi. Lelahnya jadi tak bernilai, karena arah tak tertata.
> Esoknya, Ardan mengubah hal kecil:
> Niatkan kerja "lillāh"—menunaikan amanah, bukan memuaskan nafsu.
> Sisihkan sedekah meski sedikit, agar harta dibersihkan.
> Pilih jujur meski lambat, karena barakah tidak datang lewat jalan pintas.
> Syukuri yang ada, daripada terus merasa kurang.
> Perlahan, ia merasakan beda: pekerjaan sama, tapi hatinya ringan.
> Gajinya mungkin belum melonjak, tapi rezekinya meluas—kesehatan,
> ketenangan, doa orang tua, hubungan yang membaik.
> Ia paham, bahaya mengejar rezeki demi nafsu bukan sekadar lelah tanpa akhir—tapi hilangnya barakah. Dan tanpa barakah, besar pun terasa hampa.
> Nabi mengajarkan, “Sesungguhnya amal itu bergantung pada niat.”
> Maka luruskan niat, jaga amanah, kejar ridha Allah—bukan sekadar angka. Karena rezeki terbaik adalah yang membuat kita makin dekat pada-Nya.
> 🎯 Simpan sebagai pengingat.
> 🤝 Bagikan ke sahabat yang sedang berjuang mencari nafkah.
> 🤲 “Ya Allah, cukupkan kami dengan rezeki yang halal dan berkah, jauhkan dari yang melalaikan.”
> #NiatKarenaAllah #BarakahBukanSekadarBanyak #KerjaIbadah #HijrahFinansial #AntiNafsuBerlebihan #RezekiBerkah #EdukasiIslami #MotivasiHijrah #Sedekah #Syukur
