# AGENTS.md

## Aturan wajib

Aturan ini berlaku untuk semua pekerjaan, revisi, dan perbaikan di proyek ini.

### AUDIT PENUH (default)

- Bagian yang diubah diuji di:
  - `360x640`
  - `390x844`
  - `412x915`
  - `768x1024`
  - `820x1180`
  - `1024x768`
  - `1280x800`
  - `1920x1080`
  - landscape `844x390`
- Kondisi:
  - teks 130%
  - font dasar 20px
  - Google Fonts diblokir
  - cache kosong
  - gambar lambat
  - resize dan rotasi
  - emulasi sentuh
- Semua card, slide, dan popup yang terdampak diperiksa.
- Regresi semua section lain.
- Tiap kasus punya timeout. Satu kasus gagal diulang maksimal sekali. Tidak ada batas total waktu.
- Tutup browser context setelah tiap kasus.
- Tampilkan progres.
- Jika internet terputus atau script usang, bedakan dari bug website.
- Laporkan `lolos`, `gagal`, atau `belum diuji` dan yang perlu dicek di perangkat asli.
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
- Error console harus 0.
- Lihat screenshot jika mampu; jika tidak, nyatakan jelas bahwa screenshot tidak dilihat.
- Jangan klaim sudah diuji jika belum.
- Jangan commit tanpa diminta.

### Implementasi wajib

- Jangan mengunci tinggi konten teks.
- Hati-hati dengan `overflow:hidden` dan posisi `absolute`.
- Gunakan `dvh` dengan fallback `vh` dan `safe-area`.
- Perbarui `?v=` pada CSS dan JS jika file berubah.
- Nama file aset harus sama persis dengan huruf besar/kecil yang ada di filesystem.

### Aturan teks dari user

Wajib: setiap teks dari user untuk dimasukkan ke web, jarak antarbagian cukup 1 baris kosong, walaupun teks sumbernya memakai 2 baris kosong atau lebih. Jangan menambah jarak ganda lewat br, margin, atau white-space. Hapus baris kosong di awal dan akhir. Isi, urutan, dan susunan daftar tidak diubah.

### Pemakaian skill

- Jika aturan skill bertentangan dengan file ini, ikuti file ini.
- `ponytail`: saat implementasi gunakan level `lite` atau `full`. Jangan gunakan `ultra` untuk pekerjaan desain.
- `caveman`: hanya untuk tanya jawab dan debugging singkat. Jangan gunakan untuk laporan atau dokumen, termasuk `docs/AUDIT.md` dan laporan hasil uji.
- `ui-ux-pro-max`: responsive dan aksesibilitas tidak boleh dikorbankan demi kode yang pendek.
- Penghematan token tidak boleh mengurangi cakupan AUDIT PENUH.
