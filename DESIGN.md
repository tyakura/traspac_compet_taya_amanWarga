# AmanWarga --- Design System

**Versi:** 1.0\
**Status:** Visual foundation / draft\
**Produk:** AmanWarga --- Community Hazard Reporting System

------------------------------------------------------------------------

## 1. Design Direction

AmanWarga menggunakan identitas visual yang terinspirasi dari alam,
lingkungan, dan rasa aman. Karakter desain yang dituju:

-   **Trustworthy:** terlihat dapat dipercaya dan tertata.
-   **Clean:** informasi mudah dipindai.
-   **Accessible:** mudah digunakan oleh masyarakat dengan tingkat
    literasi digital beragam.
-   **Data-driven:** peta, statistik, dan status menjadi elemen penting.
-   **Consistent:** seluruh role menggunakan bahasa visual yang sama.

Desain harus mengutamakan keterbacaan dan fungsi. Warna identitas tidak
boleh mengalahkan informasi status atau peringatan.

## 2. Color Palette

Palet utama diambil dari gambar referensi yang diberikan. Nilai HEX
berikut merupakan nilai kerja yang dipakai dalam implementasi dan dapat
disesuaikan jika tersedia file warna asli.

### 2.1 Brand Colors

  Token            HEX         Fungsi
  ---------------- ----------- ----------------------------------
  `aw-primary`     `#163D07`   Identitas utama, header, sidebar
  `aw-secondary`   `#2A6214`   Tombol utama, navigasi aktif
  `aw-accent`      `#90B834`   Aksen, ikon, elemen aktif
  `aw-highlight`   `#E1E148`   Sorotan dan CTA terbatas

### 2.2 Neutral Colors

  Token             HEX         Fungsi
  ----------------- ----------- ------------------------
  `aw-background`   `#F7F9F3`   Latar halaman
  `aw-surface`      `#FFFFFF`   Card, modal, panel
  `aw-border`       `#E5E9DE`   Border dan divider
  `aw-text`         `#1C2818`   Teks utama
  `aw-muted`        `#687465`   Teks sekunder
  `aw-disabled`     `#A7B0A1`   Teks/komponen nonaktif

### 2.3 Semantic Colors

Warna status dibedakan dari warna brand agar pengguna tidak salah
mengartikan status laporan.

  Status             HEX         Makna
  ------------------ ----------- -------------------------
  Pending            `#CA8A04`   Menunggu tindakan
  Verified / Info    `#2563EB`   Terverifikasi/informasi
  In Progress        `#7C3AED`   Sedang diproses
  Completed          `#16A34A`   Selesai
  Rejected / Error   `#DC2626`   Ditolak/kesalahan

Selalu tampilkan label teks bersama warna status. Jangan mengandalkan
warna saja.

## 3. Typography

### Font

-   **Plus Jakarta Sans:** heading, judul halaman, navigasi.
-   **Inter:** body text, tabel, formulir, angka, dan informasi padat.

Gunakan fallback `sans-serif` jika font web tidak tersedia.

### Type Scale

  Token         Ukuran Weight   Penggunaan
  --------- ---------- -------- ---------------------------
  Display         36px 700      Hero atau halaman promosi
  H1              30px 700      Judul halaman
  H2              24px 700      Judul bagian
  H3              20px 600      Judul card
  H4              16px 600      Subjudul
  Body        14--16px 400      Isi utama
  Small           13px 400      Metadata
  Caption         12px 400      Keterangan tambahan

Gunakan line-height sekitar 1.5 untuk body text. Hindari paragraf
panjang pada dashboard.

## 4. Spacing, Sizing, dan Shape

Gunakan skala berbasis kelipatan 4px.

  Token          Nilai
  ------------ -------
  `space-1`        4px
  `space-2`        8px
  `space-3`       12px
  `space-4`       16px
  `space-5`       20px
  `space-6`       24px
  `space-8`       32px
  `space-10`      40px
  `space-12`      48px

  Komponen            Ukuran
  ------------------- ---------------
  Card padding        20--24px
  Card radius         12px
  Button radius       8px
  Input height        44px minimum
  Modal radius        16px
  Desktop sidebar     sekitar 250px
  Content max width   1440px

## 5. Buttons

### Primary

-   Background: `aw-primary`.
-   Text: putih.
-   Digunakan untuk aksi utama seperti **Buat Laporan** atau **Simpan**.

### Secondary

-   Background: putih.
-   Border: `aw-border`.
-   Text: `aw-primary`.
-   Digunakan untuk aksi pendukung.

### Accent

-   Background: `aw-highlight`.
-   Text: `aw-primary`.
-   Digunakan secara terbatas untuk CTA yang perlu terlihat.

### States

-   Default.
-   Hover: gunakan warna yang sedikit lebih gelap/terang.
-   Focus: tampilkan focus ring yang jelas.
-   Disabled: kurangi kontras secara terkontrol dan nonaktifkan
    interaksi.
-   Loading: tampilkan indikator proses dan cegah submit ganda.

Tombol harus memiliki label aksi yang jelas. Hindari label ambigu
seperti "Klik".

## 6. Form Elements

### Text Input

-   Tinggi minimum 44px.
-   Label selalu terlihat.
-   Placeholder hanya menjadi contoh, bukan pengganti label.
-   Tampilkan pesan validasi dekat field terkait.

### Select

Digunakan untuk kategori, urgensi, dan pilihan wilayah jika daftar
tersedia.

### Textarea

Digunakan untuk deskripsi laporan dan catatan penanganan.

### File Upload

-   Jelaskan format dan batas ukuran file.
-   Tampilkan preview foto sebelum dikirim.
-   Berikan opsi menghapus atau mengganti foto sebelum submit.
-   Validasi ulang file di server.

### Map Picker

-   Warga dapat memilih titik pada peta.
-   Sediakan tombol untuk menggunakan lokasi perangkat.
-   Tampilkan koordinat atau alamat ringkas untuk konfirmasi.
-   Sediakan cara manual jika izin lokasi ditolak.

## 7. Cards dan Data Display

### Report Card

Konten minimum: - Judul laporan. - Kategori. - Lokasi ringkas. - Waktu
laporan. - Badge status. - Tingkat urgensi. - Jumlah konfirmasi jika
tersedia. - Aksi untuk melihat detail.

### Statistic Card

Konten: - Label metrik. - Angka utama. - Perbandingan periode jika
datanya tersedia. - Ikon pendukung.

### Table

-   Header jelas.
-   Pagination.
-   Filter dan pencarian.
-   Empty state.
-   Loading state.
-   Aksi baris sesuai hak akses.

## 8. Status dan Urgency

### Status Laporan

  Status                  Label UI
  ----------------------- ---------------------
  `pending`               Menunggu Verifikasi
  `verified`              Terverifikasi
  `rejected`              Ditolak
  `awaiting_assignment`   Menunggu Penugasan
  `assigned`              Ditugaskan
  `in_progress`           Sedang Ditangani
  `completed`             Selesai
  `reopened`              Dibuka Kembali

### Tingkat Urgensi

  Nilai        Label UI   Warna
  ------------ ---------- -----------
  `low`        Rendah     `#16A34A`
  `medium`     Sedang     `#CA8A04`
  `high`       Tinggi     `#EA580C`
  `critical`   Kritis     `#DC2626`

Urgensi yang dipilih warga dapat ditinjau admin. Tingkat urgensi dan
status laporan adalah dua hal berbeda dan tidak boleh digabung menjadi
satu field.

## 9. Navigation dan Layout

### Public / Citizen

Navigasi yang disarankan: - Beranda. - Peta Masalah. - Laporan Saya. -
Buat Laporan. - Notifikasi. - Profil.

### Admin

Navigasi yang disarankan: - Dashboard. - Verifikasi Akun. - Manajemen
Laporan. - Peta Masalah. - Penugasan. - Kategori. - Wilayah. - Pengguna
dan Role. - Instansi. - Analitik. - Pengaturan.

### Petugas

Navigasi yang disarankan: - Ringkasan. - Penugasan Saya. - Detail
Penanganan. - Riwayat. - Profil.

Navigasi final harus mengikuti role dan izin pengguna.

## 10. Responsive Behavior

### Desktop

-   Sidebar tetap di kiri.
-   Konten utama menggunakan grid.
-   Tabel dapat menampilkan kolom lengkap.
-   Peta dan panel statistik dapat berdampingan.

### Tablet

-   Sidebar dapat diciutkan.
-   Grid berkurang menjadi dua kolom atau satu kolom.
-   Tabel dapat digulir horizontal jika diperlukan.

### Mobile

-   Gunakan navigasi ringkas atau bottom navigation untuk warga.
-   Formulir satu kolom.
-   Tombol utama mudah dijangkau.
-   Peta memiliki kontrol yang cukup besar.
-   Tabel kompleks diubah menjadi daftar/card.
-   Hindari informasi penting yang hanya muncul saat hover.

## 11. Iconography

Gunakan Lucide Icons dengan gaya outline yang konsisten.

  Kebutuhan    Icon
  ------------ --------------------------
  Beranda      `house`
  Peta         `map-pin`
  Laporan      `file-plus`
  Analitik     `chart-no-axes-combined`
  Pengguna     `users`
  Verifikasi   `shield-check`
  Penugasan    `clipboard-list`
  Pengaturan   `settings`
  Notifikasi   `bell`
  Foto         `image`

Gunakan ikon bersama label jika maknanya tidak langsung jelas.

## 12. Map Design

Peta merupakan komponen inti AmanWarga.

-   Gunakan Leaflet dengan OpenStreetMap sebagai opsi awal.
-   Marker dapat dibedakan berdasarkan kategori atau status.
-   Filter peta: kategori, status, urgensi, wilayah, dan periode.
-   Klik marker membuka ringkasan laporan.
-   Sediakan tampilan daftar sebagai alternatif peta.
-   Heatmap hanya menampilkan agregasi data yang cukup dan tidak
    membocorkan informasi pribadi.
-   Jangan menampilkan nama, nomor telepon, atau identitas pelapor di
    popup publik.

Periksa kebijakan penggunaan tile OpenStreetMap dan gunakan penyedia
tile yang sesuai ketika trafik meningkat.

## 13. Accessibility dan UX

-   Kontras teks dan latar harus memadai.
-   Semua input memiliki label.
-   Semua aksi dapat diakses dengan keyboard.
-   Focus state harus terlihat.
-   Status menyertakan teks, bukan warna saja.
-   Foto memiliki alt text jika relevan.
-   Pesan error menjelaskan cara memperbaiki input.
-   Gunakan bahasa Indonesia yang jelas dan konsisten.
-   Berikan konfirmasi sebelum aksi destruktif.

## 14. Tailwind CSS Theme

Contoh token untuk Tailwind CSS versi berbasis CSS theme:

``` css
@import "tailwindcss";

@theme {
  --color-aw-primary: #163D07;
  --color-aw-secondary: #2A6214;
  --color-aw-accent: #90B834;
  --color-aw-highlight: #E1E148;

  --color-aw-background: #F7F9F3;
  --color-aw-surface: #FFFFFF;
  --color-aw-border: #E5E9DE;

  --color-aw-text: #1C2818;
  --color-aw-muted: #687465;

  --font-sans: "Plus Jakarta Sans", Inter, sans-serif;
}
```

Contoh penggunaan:

``` html
<div class="min-h-screen bg-aw-background text-aw-text">
  <button class="rounded-lg bg-aw-primary px-4 py-2 text-white">
    Buat Laporan
  </button>
</div>
```

Sesuaikan sintaks konfigurasi dengan versi Tailwind yang dipakai proyek.

## 15. Design Principles

1.  **Clarity over decoration:** informasi laporan harus lebih menonjol
    daripada ornamen.
2.  **Consistency:** satu komponen memiliki perilaku dan tampilan yang
    konsisten.
3.  **Feedback:** pengguna selalu mendapat respons setelah aksi.
4.  **Accessibility:** warna, ukuran, dan navigasi mempertimbangkan
    berbagai pengguna.
5.  **Privacy by design:** data pribadi tidak tampil di peta atau
    halaman publik tanpa kebutuhan dan dasar yang jelas.
6.  **Responsive first:** alur pelaporan harus nyaman di ponsel.

------------------------------------------------------------------------

**Dokumen terkait:** `PRD.md` untuk kebutuhan produk dan `ERD.md` untuk
struktur database.
