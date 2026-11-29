# AGENTS.md

## Aturan wajib

Aturan ini berlaku untuk semua pekerjaan, revisi, dan perbaikan di proyek ini.

### Responsif wajib

- Kerjakan mobile dan tablet bersamaan dengan desktop; belum selesai jika baru benar di desktop.
- Uji penuh hanya section yang diubah, di viewport berikut:
  - `360x640`
  - `390x844`
  - `768x1024`
  - `1280x800`
  - landscape `844x390`
- Kondisi tambahan cukup di `360x640` dan `768x1024`:
  - teks 130%
  - font dasar 20px
  - resize dan rotasi
- Regresi section lain cukup smoke test sekali: muat, console, 404, overflow.
- Jangan jalankan script audit lama kecuali section-nya berubah.
- Timeout 15 detik per kasus. Total maksimal 10 menit. Jika terlampaui, berhenti dan laporkan yang belum diuji.
- Satu kasus gagal diulang maksimal sekali.
- Periksa hal berikut:
  - tidak ada overflow horizontal
  - tidak ada tumpang tindih
  - tidak ada konten, border, atau shadow terpotong
  - semua slide carousel dicek, bukan hanya slide pertama
  - popup muat di layar
  - tombol popup utuh
  - ikon popup berada di tengah
  - scroll halaman tidak berubah
  - area sentuh minimal 44px
- Jangan mengunci tinggi konten teks.
- Hati-hati dengan `overflow:hidden` dan posisi `absolute`.
- Gunakan `dvh` dengan fallback `vh` dan `safe-area`.
- Perbarui `?v=` pada CSS dan JS jika file berubah.
- Nama file aset harus sama persis dengan huruf besar/kecil yang ada di filesystem.

### Verifikasi dan laporan

- Cek regresi section lain.
- Error console harus 0.
- Lihat screenshot jika mampu; jika tidak, nyatakan jelas bahwa screenshot tidak dilihat.
- Jika ada yang gagal, perbaiki lalu uji ulang sebelum melapor.
- Laporan harus memuat:
  - file dan baris yang diubah
  - tabel hasil per viewport dengan status `lolos`, `gagal`, atau `belum diuji`
  - hal yang perlu dicek di perangkat asli
- Jangan klaim sudah diuji jika belum.
- Jangan commit tanpa diminta.
