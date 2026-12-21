# AmanWarga --- Product Requirements Document (PRD)

**Versi:** 1.0-draft\
**Status:** Draft untuk validasi\
**Produk:** AmanWarga --- Community Hazard Reporting System\
**Cakupan awal:** Jawa Barat\
**Platform:** Web responsif untuk desktop, tablet, dan ponsel

------------------------------------------------------------------------

## 1. Ringkasan Produk

AmanWarga adalah platform pelaporan dan pengelolaan permasalahan
lingkungan yang menghubungkan masyarakat, admin, petugas lapangan, dan
instansi terkait. Warga dapat melaporkan kejadian seperti jalan rusak,
banjir, lampu jalan mati, kebersihan, dan titik berbahaya. Laporan
dilengkapi deskripsi, kategori, foto, lokasi, serta tingkat urgensi.

Admin memverifikasi laporan dan mengarahkan penanganannya kepada petugas
atau instansi terkait. Warga dapat memantau perkembangan laporan,
mengonfirmasi masalah serupa, dan memberikan penilaian setelah
penanganan selesai. Data laporan diolah menjadi peta, statistik, dan
rekomendasi prioritas.

AmanWarga dirancang sebagai sistem yang membantu pengelolaan laporan
secara transparan dan berbasis data. Sistem tidak menggantikan
kewenangan instansi atau layanan darurat.

## 2. Latar Belakang dan Masalah

Permasalahan lingkungan sehari-hari sering kali dilaporkan melalui kanal
yang tersebar. Akibatnya, warga kesulitan mengetahui apakah laporan
sudah diterima, siapa yang menanganinya, dan bagaimana hasilnya. Pihak
pengelola juga membutuhkan data terstruktur untuk melihat persebaran
masalah dan menentukan prioritas.

Masalah yang ingin dijawab: - Laporan warga tersebar dan sulit dipantau
dalam satu tempat. - Lokasi dan bukti kejadian terkadang tidak
terdokumentasi dengan baik. - Proses verifikasi dan penugasan belum
transparan bagi pelapor. - Pengelola kesulitan melihat masalah yang
paling sering muncul atau paling mendesak. - Riwayat penanganan dan
umpan balik warga belum terpusat.

## 3. Tujuan Produk

1.  Menyediakan kanal pelaporan masalah lingkungan yang mudah digunakan.
2.  Menyimpan laporan dengan data terstruktur, bukti foto, dan
    koordinat.
3.  Membantu admin memverifikasi dan menugaskan laporan.
4.  Memberikan transparansi status kepada warga.
5.  Menampilkan persebaran masalah melalui peta.
6.  Mengolah data laporan dan konfirmasi warga untuk membantu penentuan
    prioritas.
7.  Menyediakan informasi bagi instansi untuk evaluasi dan perencanaan.

### 3.1 Indikator Keberhasilan

Metrik yang dapat dipantau: - Jumlah laporan masuk, terverifikasi,
ditangani, selesai, dan ditolak. - Persentase laporan yang memiliki
lokasi dan bukti lengkap. - Waktu rata-rata dari laporan masuk hingga
verifikasi. - Waktu rata-rata dari penugasan hingga penyelesaian. -
Jumlah laporan berdasarkan kategori dan wilayah. - Jumlah konfirmasi
warga pada laporan. - Persentase laporan selesai yang memperoleh umpan
balik.

Target angka ditentukan setelah uji coba dan pengumpulan data awal.

## 4. Ruang Lingkup

### 4.1 Cakupan MVP

-   Registrasi dan login pengguna.
-   Verifikasi akun oleh admin.
-   Pengelolaan profil pengguna.
-   Pembuatan laporan dengan judul, deskripsi, kategori, urgensi,
    lokasi, dan foto.
-   Daftar dan detail laporan.
-   Verifikasi laporan oleh admin.
-   Penugasan laporan kepada instansi atau petugas.
-   Pembaruan status dan riwayat status.
-   Konfirmasi warga terhadap laporan yang sama.
-   Peta titik laporan.
-   Dashboard statistik dasar.
-   Notifikasi dalam aplikasi.
-   Umpan balik setelah laporan selesai.

### 4.2 Pengembangan Lanjutan

-   Heatmap dan analisis tren wilayah.
-   Perhitungan prioritas berbobot yang dapat dikonfigurasi.
-   Analisis waktu penyelesaian dan performa penanganan.
-   Ekspor laporan dan data untuk kebutuhan instansi.
-   Integrasi kanal notifikasi eksternal.
-   Progressive Web App (PWA), bila dibutuhkan.
-   Integrasi data wilayah atau layanan instansi.

### 4.3 Di Luar Cakupan MVP

-   Penanganan darurat secara langsung.
-   Dispatch otomatis ke seluruh instansi tanpa verifikasi admin.
-   Prediksi bencana atau klaim kecerdasan buatan yang belum divalidasi.
-   Pembayaran atau monetisasi.
-   Aplikasi native Android/iOS terpisah.

## 5. Pengguna, Peran, dan Hak Akses

  -----------------------------------------------------------------------
  Peran                               Tanggung jawab utama
  ----------------------------------- -----------------------------------
  Warga (`citizen`)                   Membuat laporan, melihat laporan,
                                      mengonfirmasi masalah, memantau
                                      status, memberi umpan balik.

  Admin (`admin`)                     Memverifikasi akun, memoderasi
                                      laporan, mengelola kategori,
                                      wilayah, pengguna, dan penugasan.

  Verifikator (`verifier`)            Memeriksa validitas laporan sesuai
                                      kewenangan yang diberikan.

  Petugas (`officer`)                 Melihat penugasan, memperbarui
                                      progres, dan mengunggah bukti
                                      penanganan.

  Admin instansi                      Mengelola anggota instansi dan
  (`institution_admin`)               memantau penugasan instansinya.
  -----------------------------------------------------------------------

Satu akun dapat memiliki lebih dari satu role jika memang diperlukan.
Hak akses harus diperiksa di sisi server melalui middleware/policy,
bukan hanya dengan menyembunyikan tombol di antarmuka.

## 6. Registrasi dan Verifikasi Akun

1.  Pengguna mengisi nama, email atau nomor telepon, kata sandi, dan
    data identitas yang diwajibkan.
2.  Sistem memvalidasi format dan keunikan data.
3.  Akun dibuat dengan status `pending`.
4.  Admin memeriksa permohonan akun.
5.  Admin menyetujui atau menolak dengan catatan.
6.  Pengguna menerima notifikasi hasil verifikasi.
7.  Akun yang disetujui dapat menggunakan fitur sesuai role.

**Keputusan yang masih perlu divalidasi:** jenis identitas. NIS adalah
identitas siswa dan tidak cocok dijadikan identitas wajib bagi seluruh
masyarakat Jawa Barat. Gunakan jenis identitas fleksibel atau mekanisme
verifikasi alternatif. Hindari mengumpulkan NIK jika tidak benar-benar
diperlukan; batasi akses dan lindungi data sensitif.

## 7. Kategori Laporan

Kategori dikelola admin agar dapat ditambah atau dinonaktifkan tanpa
mengubah kode aplikasi.

Contoh kategori awal: - Infrastruktur: jalan berlubang, jembatan
rusak. - Bencana dan lingkungan: banjir, longsor, pohon tumbang. -
Fasilitas umum: lampu jalan mati, fasilitas rusak. - Kebersihan: sampah
menumpuk, saluran tersumbat. - Keamanan lingkungan: titik rawan atau
kondisi berbahaya. - Sosial/lainnya: kategori tambahan sesuai kebijakan
pengelola.

Setiap kategori dapat memiliki deskripsi, status aktif, dan instansi
penanggung jawab yang disarankan.

## 8. Kebutuhan Fungsional

  -----------------------------------------------------------------------
  ID                      Kebutuhan               Prioritas
  ----------------------- ----------------------- -----------------------
  FR-01                   Pengguna dapat          Must
                          mendaftar dan login.    

  FR-02                   Admin dapat menyetujui  Must
                          atau menolak akun.      

  FR-03                   Pengguna dapat          Must
                          mengelola profil.       

  FR-04                   Warga dapat membuat     Must
                          laporan dengan seluruh  
                          data wajib.             

  FR-05                   Warga dapat menambahkan Must
                          satu atau lebih foto.   

  FR-06                   Lokasi laporan dapat    Must
                          dipilih pada peta atau  
                          melalui geolocation     
                          browser.                

  FR-07                   Warga dapat melihat     Must
                          daftar dan detail       
                          laporan yang boleh      
                          diaksesnya.             

  FR-08                   Admin/verifikator dapat Must
                          memverifikasi atau      
                          menolak laporan.        

  FR-09                   Admin dapat menugaskan  Must
                          laporan kepada instansi 
                          dan/atau petugas.       

  FR-10                   Petugas dapat           Must
                          memperbarui progres     
                          penanganan.             

  FR-11                   Sistem menyimpan setiap Must
                          perubahan status.       

  FR-12                   Warga dapat             Should
                          mengonfirmasi laporan   
                          serupa satu kali per    
                          laporan.                

  FR-13                   Sistem menampilkan peta Must
                          titik laporan.          

  FR-14                   Dashboard menampilkan   Must
                          statistik laporan dan   
                          penanganan.             

  FR-15                   Warga dapat memberi     Should
                          rating dan komentar     
                          setelah laporan         
                          selesai.                

  FR-16                   Sistem mengirim         Should
                          notifikasi dalam        
                          aplikasi atas perubahan 
                          penting.                

  FR-17                   Sistem menampilkan      Could
                          heatmap dan tren        
                          wilayah.                

  FR-18                   Sistem menghitung skor  Should
                          prioritas berdasarkan   
                          aturan yang             
                          terdokumentasi.         
  -----------------------------------------------------------------------

## 9. Alur Bisnis Utama

### 9.1 Alur Akun

`Daftar → Menunggu verifikasi → Ditinjau admin → Disetujui/Ditolak → Akun aktif/tidak aktif`

### 9.2 Alur Laporan

`Warga membuat laporan → Menunggu verifikasi → Admin memeriksa → Terverifikasi/Ditolak → Menunggu penugasan → Ditugaskan → Sedang ditangani → Selesai`

Status yang disarankan: - `pending`: menunggu verifikasi. - `verified`:
laporan terverifikasi. - `rejected`: laporan ditolak. -
`awaiting_assignment`: menunggu penugasan. - `assigned`: sudah
ditugaskan. - `in_progress`: sedang ditangani. - `completed`: selesai. -
`reopened`: dibuka kembali setelah evaluasi, jika fitur ini diaktifkan.

Perubahan status hanya boleh dilakukan oleh role yang berwenang. Setiap
perubahan harus menyimpan aktor, status lama, status baru, catatan, dan
waktu.

### 9.3 Alur Penugasan

1.  Admin memilih laporan yang sudah terverifikasi.
2.  Admin menentukan instansi dan/atau petugas.
3.  Sistem membuat catatan penugasan.
4.  Petugas/instansi menerima notifikasi.
5.  Petugas memperbarui progres dan bukti penanganan.
6.  Admin dapat memantau sampai selesai.

Model database mendukung beberapa penugasan untuk satu laporan.
Kebijakan apakah beberapa instansi boleh menangani satu laporan secara
bersamaan perlu dikonfirmasi sebelum implementasi final.

## 10. Konfirmasi Laporan Serupa dan Pencegahan Duplikasi

Warga dapat mengonfirmasi bahwa masalah pada laporan yang ada juga
terjadi atau masih berlangsung di lokasi tersebut. Satu pengguna hanya
boleh memberi satu konfirmasi aktif pada satu laporan.

Konfirmasi bukan laporan baru dan bukan bukti tunggal bahwa laporan
benar. Sistem dapat menampilkan jumlah konfirmasi sebagai salah satu
sinyal untuk admin.

Untuk MVP, sistem dapat memberi peringatan laporan serupa berdasarkan
kedekatan lokasi, kategori, dan rentang waktu. Keputusan menggabungkan
atau memisahkan laporan tetap dilakukan admin.

**Kebijakan duplikasi masih perlu dikonfirmasi:** apakah warga hanya
diarahkan untuk mengonfirmasi laporan yang ada, atau tetap boleh membuat
laporan baru setelah mendapat peringatan.

## 11. Sistem Prioritas

Prioritas membantu admin menyusun antrean pemeriksaan dan penanganan.
Prioritas tidak boleh sepenuhnya ditentukan oleh jumlah konfirmasi.

Faktor yang dapat dipertimbangkan: - Tingkat urgensi yang dipilih
pelapor. - Kategori dan karakteristik masalah. - Jumlah konfirmasi warga
yang valid. - Lama laporan belum ditangani. - Dampak atau cakupan
wilayah, jika datanya tersedia. - Hasil verifikasi petugas/admin.

Rumus, bobot, ambang level, dan aturan anti-penyalahgunaan harus diuji
menggunakan data contoh sebelum digunakan. Admin harus dapat melihat
alasan suatu laporan memperoleh skor tertentu. Skor adalah rekomendasi,
bukan keputusan otomatis yang menggantikan penilaian manusia.

## 12. Dashboard dan Analitik

Dashboard admin/instansi dapat menampilkan: - Total laporan. - Laporan
berdasarkan status. - Laporan berdasarkan kategori. - Laporan
berdasarkan tingkat urgensi. - Laporan berdasarkan wilayah. - Peta titik
masalah dan heatmap. - Rata-rata waktu verifikasi dan penyelesaian. -
Laporan tertua yang belum selesai. - Jumlah konfirmasi dan umpan
balik. - Tren laporan berdasarkan periode.

Dashboard warga menampilkan laporan miliknya, status, riwayat, dan
notifikasi. Petugas melihat penugasan yang menjadi kewenangannya.

## 13. Kebutuhan Non-Fungsional

### Keamanan dan Privasi

-   Kata sandi disimpan menggunakan hashing yang aman.
-   Validasi dan otorisasi dilakukan di server.
-   File unggahan divalidasi tipe, ukuran, dan isinya.
-   Batasi akses terhadap identitas dan data pribadi.
-   Gunakan HTTPS pada deployment.
-   Terapkan rate limiting untuk login, pendaftaran, dan pelaporan.
-   Catat aktivitas penting admin dan petugas.
-   Jangan mengekspos koordinat atau identitas sensitif yang tidak
    perlu.

### Kinerja

-   Gunakan pagination untuk daftar laporan.
-   Optimalkan gambar sebelum ditampilkan.
-   Gunakan indeks pada foreign key, status, kategori, wilayah, dan
    waktu.
-   Gunakan pemuatan data peta berdasarkan area/viewport jika data
    membesar.

### Usability dan Aksesibilitas

-   Antarmuka responsif untuk desktop, tablet, dan ponsel.
-   Formulir menggunakan label dan pesan validasi yang jelas.
-   Status tidak dibedakan hanya dengan warna; sertakan teks/ikon.
-   Peta memiliki alternatif tampilan daftar.
-   Gunakan bahasa Indonesia yang sederhana.

### Reliabilitas

-   Sediakan backup database.
-   Simpan riwayat perubahan status.
-   Tangani kegagalan unggah file dan koneksi dengan pesan yang jelas.

## 14. Teknologi

  Lapisan              Teknologi
  -------------------- -------------------------
  Backend              Laravel
  UI server-rendered   Blade
  Interaktivitas       Livewire
  Styling              Tailwind CSS
  Database             MySQL
  Peta                 Leaflet + OpenStreetMap
  Grafik               Chart.js
  Geolocation          Browser Geolocation API

React tidak wajib digunakan pada MVP. Jika kelak diperlukan, gunakan
untuk bagian frontend terpisah yang memang membutuhkan kompleksitas
interaksi lebih tinggi. Hindari menggabungkan React, Blade, dan Livewire
tanpa batas arsitektur yang jelas.

## 15. Asumsi dan Keputusan Terbuka

  -----------------------------------------------------------------------
  Topik                   Rekomendasi sementara   Status
  ----------------------- ----------------------- -----------------------
  Wilayah awal            Jawa Barat              Dipilih

  Login                   Wajib untuk membuat     Dipilih
                          laporan                 

  Verifikasi akun         Admin                   Dipilih

  Identitas akun          Jenis identitas         Perlu konfirmasi
                          fleksibel; jangan       
                          wajibkan NIS untuk      
                          publik                  

  Pengelola               Berbagai instansi dapat Dipilih sebagai arah
                          menggunakan sistem      produk

  Biaya                   Gratis selama pengujian Dipilih

  Platform                Web responsif semua     Dipilih
                          perangkat               

  Penugasan               Database mendukung      Perlu konfirmasi
  multi-instansi          banyak penugasan        kebijakan

  Duplikasi laporan       Deteksi kemiripan dan   Perlu konfirmasi
                          peringatan; keputusan   
                          admin                   

  Rumus prioritas         Skor transparan dan     Perlu validasi
                          dapat dikonfigurasi     

  Kategori                Dikelola admin          Rekomendasi
  -----------------------------------------------------------------------

## 16. Tahapan Pengembangan

1.  **Fondasi:** setup Laravel, MySQL, autentikasi, role, dan wilayah.
2.  **Pelaporan:** kategori, formulir laporan, unggah foto, dan
    koordinat.
3.  **Moderasi:** verifikasi akun/laporan dan riwayat status.
4.  **Penanganan:** organisasi, penugasan, dashboard petugas.
5.  **Partisipasi warga:** konfirmasi laporan dan feedback.
6.  **Visualisasi:** peta, statistik, dan dashboard analitik.
7.  **Prioritas:** perhitungan skor, pengujian, dan transparansi alasan.
8.  **Uji coba:** data dummy, pengujian hak akses, validasi alur, dan
    perbaikan.

## 17. Kriteria Penerimaan MVP

MVP dinilai siap didemokan apabila: - Warga dapat mendaftar dan akun
menunggu persetujuan admin. - Akun yang belum disetujui tidak dapat
membuat laporan. - Warga dapat membuat laporan dengan foto, kategori,
urgensi, dan lokasi. - Admin dapat memverifikasi atau menolak laporan. -
Admin dapat menugaskan laporan. - Petugas dapat memperbarui status. -
Riwayat status tercatat. - Warga dapat melihat perkembangan laporan. -
Peta menampilkan laporan sesuai hak akses. - Dashboard menampilkan
ringkasan data yang sesuai database. - Hak akses dan validasi diuji
untuk setiap role.

------------------------------------------------------------------------

**Dokumen terkait:** `ERD.md` untuk struktur database dan `DESIGN.md`
untuk sistem visual AmanWarga.
