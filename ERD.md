# AmanWarga --- Entity Relationship Diagram (ERD)

**Versi:** 1.0-draft\
**Database:** MySQL\
**Backend:** Laravel Eloquent\
**Status:** Draft untuk validasi

------------------------------------------------------------------------

## 1. Tujuan Database

Database AmanWarga menyimpan akun dan role, wilayah, instansi, kategori
masalah, laporan, media, verifikasi, penugasan, riwayat status,
konfirmasi warga, penilaian, prioritas, dan notifikasi.

Desain ini mendukung: - Pengguna dengan satu atau lebih role. - Struktur
wilayah bertingkat. - Banyak foto untuk satu laporan. - Riwayat
verifikasi dan perubahan status. - Satu laporan dengan beberapa
penugasan. - Konfirmasi warga yang tidak membuat laporan duplikat. -
Riwayat skor prioritas. - Dashboard dan analitik.

## 2. ERD Mermaid

``` mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    USERS ||--o{ ACCOUNT_VERIFICATIONS : requests
    USERS ||--o{ ACCOUNT_VERIFICATIONS : reviews

    REGIONS o|--o{ REGIONS : parent_of
    REGIONS ||--o{ USERS : domicile
    REGIONS ||--o{ REPORTS : contains

    USERS ||--o{ USER_ORGANIZATIONS : joins
    ORGANIZATIONS ||--o{ USER_ORGANIZATIONS : has_members

    USERS ||--o{ REPORTS : creates
    CATEGORIES ||--o{ REPORTS : classifies
    REPORTS ||--o{ REPORT_MEDIA : has
    REPORTS ||--o{ REPORT_VERIFICATIONS : receives
    USERS ||--o{ REPORT_VERIFICATIONS : verifies

    REPORTS ||--o{ REPORT_ASSIGNMENTS : has
    ORGANIZATIONS o|--o{ REPORT_ASSIGNMENTS : receives
    USERS o|--o{ REPORT_ASSIGNMENTS : assigned_to
    USERS ||--o{ REPORT_ASSIGNMENTS : assigns

    REPORTS ||--o{ REPORT_STATUS_HISTORIES : tracks
    USERS ||--o{ REPORT_STATUS_HISTORIES : changes

    REPORTS ||--o{ REPORT_CONFIRMATIONS : receives
    USERS ||--o{ REPORT_CONFIRMATIONS : confirms

    REPORTS ||--o{ REPORT_FEEDBACK : receives
    USERS ||--o{ REPORT_FEEDBACK : writes

    REPORTS ||--o{ PRIORITY_ASSESSMENTS : evaluated
    USERS ||--o{ NOTIFICATIONS : receives

    ROLES {
        bigint id PK
        varchar name UK
        varchar description
        timestamps timestamps
    }

    USERS {
        bigint id PK
        bigint domicile_region_id FK
        varchar name
        varchar email UK
        varchar phone UK
        varchar password
        varchar identity_type
        varchar identity_number_encrypted
        varchar account_status
        timestamp email_verified_at
        timestamps timestamps
    }

    USER_ROLES {
        bigint id PK
        bigint user_id FK
        bigint role_id FK
        timestamps timestamps
    }

    ACCOUNT_VERIFICATIONS {
        bigint id PK
        bigint user_id FK
        bigint reviewed_by FK
        varchar status
        text notes
        timestamp reviewed_at
        timestamps timestamps
    }

    REGIONS {
        bigint id PK
        bigint parent_id FK
        varchar code
        varchar name
        varchar type
        timestamps timestamps
    }

    ORGANIZATIONS {
        bigint id PK
        varchar name
        varchar type
        text address
        varchar contact_email
        varchar contact_phone
        boolean is_active
        timestamps timestamps
    }

    USER_ORGANIZATIONS {
        bigint id PK
        bigint user_id FK
        bigint organization_id FK
        varchar position
        boolean is_active
        timestamps timestamps
    }

    CATEGORIES {
        bigint id PK
        varchar name
        varchar slug UK
        text description
        boolean is_active
        timestamps timestamps
    }

    REPORTS {
        bigint id PK
        bigint user_id FK
        bigint category_id FK
        bigint region_id FK
        bigint duplicate_of_id FK
        varchar report_number UK
        varchar title
        text description
        decimal latitude
        decimal longitude
        varchar urgency
        varchar status
        timestamp occurred_at
        timestamps timestamps
    }

    REPORT_MEDIA {
        bigint id PK
        bigint report_id FK
        bigint uploaded_by FK
        varchar file_path
        varchar media_type
        varchar original_name
        unsigned_bigint file_size
        timestamps timestamps
    }

    REPORT_VERIFICATIONS {
        bigint id PK
        bigint report_id FK
        bigint verifier_id FK
        varchar status
        text notes
        timestamp verified_at
        timestamps timestamps
    }

    REPORT_ASSIGNMENTS {
        bigint id PK
        bigint report_id FK
        bigint organization_id FK
        bigint officer_id FK
        bigint assigned_by FK
        varchar assignment_status
        text instructions
        timestamp assigned_at
        timestamp completed_at
        timestamps timestamps
    }

    REPORT_STATUS_HISTORIES {
        bigint id PK
        bigint report_id FK
        bigint updated_by FK
        varchar old_status
        varchar new_status
        text notes
        timestamps timestamps
    }

    REPORT_CONFIRMATIONS {
        bigint id PK
        bigint report_id FK
        bigint user_id FK
        boolean confirms
        timestamps timestamps
    }

    REPORT_FEEDBACK {
        bigint id PK
        bigint report_id FK
        bigint user_id FK
        unsigned_tinyint rating
        text comment
        timestamps timestamps
    }

    PRIORITY_ASSESSMENTS {
        bigint id PK
        bigint report_id FK
        bigint calculated_by FK
        decimal priority_score
        unsigned_integer confirmation_count
        varchar priority_level
        json factors
        timestamp calculated_at
        timestamps timestamps
    }

    NOTIFICATIONS {
        bigint id PK
        bigint user_id FK
        varchar title
        text message
        varchar type
        varchar read_at
        json data
        timestamps timestamps
    }
```

## 3. Data Dictionary

### 3.1 `users`

Menyimpan akun seluruh pengguna.

  ---------------------------------------------------------------------------
  Kolom                       Tipe                    Keterangan
  --------------------------- ----------------------- -----------------------
  id                          BIGINT PK               ID pengguna

  domicile_region_id          BIGINT FK nullable      Wilayah domisili

  name                        VARCHAR(150)            Nama pengguna

  email                       VARCHAR(150) UNIQUE     Email
                              nullable                

  phone                       VARCHAR(30) UNIQUE      Nomor telepon
                              nullable                

  password                    VARCHAR(255)            Password hash

  identity_type               VARCHAR(30) nullable    Jenis identitas

  identity_number_encrypted   TEXT nullable           Identitas terenkripsi

  account_status              VARCHAR(30)             pending, approved,
                                                      rejected, suspended

  email_verified_at           TIMESTAMP nullable      Waktu verifikasi email
  ---------------------------------------------------------------------------

Email atau telepon minimal salah satunya wajib tersedia. Aturan validasi
identitas perlu disesuaikan dengan kebijakan registrasi final.

### 3.2 `roles`

  Kolom         Tipe                 Keterangan
  ------------- -------------------- ------------
  id            BIGINT PK            ID role
  name          VARCHAR(50) UNIQUE   Nama role
  description   VARCHAR(255)         Deskripsi

Role awal: `citizen`, `admin`, `verifier`, `officer`,
`institution_admin`.

### 3.3 `user_roles`

Pivot many-to-many antara pengguna dan role.

  Kolom     Tipe        Keterangan
  --------- ----------- ------------
  id        BIGINT PK   ID
  user_id   BIGINT FK   Pengguna
  role_id   BIGINT FK   Role

Tambahkan unique constraint pada `(user_id, role_id)`.

### 3.4 `account_verifications`

Mencatat setiap proses pemeriksaan akun.

  Kolom         Tipe                 Keterangan
  ------------- -------------------- -----------------------------
  id            BIGINT PK            ID verifikasi
  user_id       BIGINT FK            Pemilik akun
  reviewed_by   BIGINT FK nullable   Admin pemeriksa
  status        VARCHAR(30)          pending, approved, rejected
  notes         TEXT nullable        Catatan
  reviewed_at   TIMESTAMP nullable   Waktu pemeriksaan

### 3.5 `regions`

Menyimpan wilayah secara hierarkis.

  Kolom       Tipe                   Keterangan
  ----------- ---------------------- --------------------------------------
  id          BIGINT PK              ID wilayah
  parent_id   BIGINT FK nullable     Wilayah induk
  code        VARCHAR(30) nullable   Kode wilayah
  name        VARCHAR(150)           Nama wilayah
  type        VARCHAR(30)            province, regency, district, village

Contoh hierarki: Jawa Barat → Kabupaten/Kota → Kecamatan →
Desa/Kelurahan.

### 3.6 `organizations`

Menyimpan instansi atau organisasi yang dapat menerima penugasan.

  Kolom           Tipe                    Keterangan
  --------------- ----------------------- ----------------
  id              BIGINT PK               ID instansi
  name            VARCHAR(150)            Nama instansi
  type            VARCHAR(50)             Jenis instansi
  address         TEXT nullable           Alamat
  contact_email   VARCHAR(150) nullable   Email
  contact_phone   VARCHAR(30) nullable    Telepon
  is_active       BOOLEAN                 Status aktif

### 3.7 `user_organizations`

Menghubungkan pengguna dengan instansi.

  Kolom             Tipe                    Keterangan
  ----------------- ----------------------- --------------------
  id                BIGINT PK               ID
  user_id           BIGINT FK               Pengguna
  organization_id   BIGINT FK               Instansi
  position          VARCHAR(100) nullable   Jabatan
  is_active         BOOLEAN                 Status keanggotaan

Tambahkan unique constraint sesuai kebijakan keanggotaan, misalnya
`(user_id, organization_id)`.

### 3.8 `categories`

  Kolom         Tipe                  Keterangan
  ------------- --------------------- ---------------
  id            BIGINT PK             ID kategori
  name          VARCHAR(100)          Nama
  slug          VARCHAR(120) UNIQUE   Identitas URL
  description   TEXT nullable         Deskripsi
  is_active     BOOLEAN               Status aktif

Kategori contoh: infrastruktur, bencana, fasilitas umum, kebersihan,
keamanan, sosial/lainnya.

### 3.9 `reports`

Tabel inti untuk menyimpan laporan warga.

  Kolom             Tipe                 Keterangan
  ----------------- -------------------- -----------------------------
  id                BIGINT PK            ID laporan
  user_id           BIGINT FK            Pelapor
  category_id       BIGINT FK            Kategori
  region_id         BIGINT FK            Wilayah
  duplicate_of_id   BIGINT FK nullable   Laporan utama jika duplikat
  report_number     VARCHAR(40) UNIQUE   Nomor laporan
  title             VARCHAR(180)         Judul
  description       TEXT                 Deskripsi
  latitude          DECIMAL(10,7)        Latitude
  longitude         DECIMAL(10,7)        Longitude
  urgency           VARCHAR(20)          low, medium, high, critical
  status            VARCHAR(30)          Status laporan
  occurred_at       TIMESTAMP nullable   Waktu kejadian

`duplicate_of_id` bersifat opsional. Penggabungan duplikat harus melalui
keputusan admin agar laporan asli tidak hilang.

### 3.10 `report_media`

Menyimpan banyak foto atau bukti untuk satu laporan.

  Kolom           Tipe           Keterangan
  --------------- -------------- -----------------------------
  id              BIGINT PK      ID media
  report_id       BIGINT FK      Laporan
  uploaded_by     BIGINT FK      Pengunggah
  file_path       VARCHAR(255)   Lokasi file
  media_type      VARCHAR(50)    image/jpeg, image/png, dll.
  original_name   VARCHAR(255)   Nama asli
  file_size       BIGINT         Ukuran file

### 3.11 `report_verifications`

Menyimpan riwayat verifikasi laporan.

  Kolom         Tipe                 Keterangan
  ------------- -------------------- ------------------------------------
  id            BIGINT PK            ID
  report_id     BIGINT FK            Laporan
  verifier_id   BIGINT FK            Pemeriksa
  status        VARCHAR(30)          verified, rejected, needs_revision
  notes         TEXT nullable        Catatan
  verified_at   TIMESTAMP nullable   Waktu pemeriksaan

### 3.12 `report_assignments`

Mendukung penugasan kepada instansi dan/atau petugas. Satu laporan dapat
memiliki beberapa baris penugasan.

  -----------------------------------------------------------------------
  Kolom                   Tipe                    Keterangan
  ----------------------- ----------------------- -----------------------
  id                      BIGINT PK               ID penugasan

  report_id               BIGINT FK               Laporan

  organization_id         BIGINT FK nullable      Instansi tujuan

  officer_id              BIGINT FK nullable      Petugas tujuan

  assigned_by             BIGINT FK               Admin pemberi tugas

  assignment_status       VARCHAR(30)             assigned, accepted,
                                                  in_progress, completed,
                                                  cancelled

  instructions            TEXT nullable           Instruksi

  assigned_at             TIMESTAMP               Waktu penugasan

  completed_at            TIMESTAMP nullable      Waktu selesai
  -----------------------------------------------------------------------

Aturan apakah satu laporan boleh ditangani beberapa instansi secara
paralel masih perlu diputuskan.

### 3.13 `report_status_histories`

  Kolom        Tipe                   Keterangan
  ------------ ---------------------- -------------------
  id           BIGINT PK              ID
  report_id    BIGINT FK              Laporan
  updated_by   BIGINT FK              Pengubah
  old_status   VARCHAR(30) nullable   Status sebelumnya
  new_status   VARCHAR(30)            Status baru
  notes        TEXT nullable          Catatan

Setiap perubahan status wajib menghasilkan satu record riwayat.

### 3.14 `report_confirmations`

Mencatat warga yang mengonfirmasi masalah pada laporan yang sudah ada.

  Kolom       Tipe        Keterangan
  ----------- ----------- ------------------------
  id          BIGINT PK   ID
  report_id   BIGINT FK   Laporan
  user_id     BIGINT FK   Warga
  confirms    BOOLEAN     Konfirmasi aktif/tidak

Tambahkan unique constraint `(report_id, user_id)` agar satu pengguna
hanya memiliki satu konfirmasi per laporan.

### 3.15 `report_feedback`

  Kolom       Tipe               Keterangan
  ----------- ------------------ ------------------
  id          BIGINT PK          ID
  report_id   BIGINT FK          Laporan
  user_id     BIGINT FK          Pemberi feedback
  rating      TINYINT UNSIGNED   Nilai 1--5
  comment     TEXT nullable      Komentar

Tambahkan unique constraint `(report_id, user_id)`. Feedback hanya dapat
dibuat setelah laporan selesai dan harus melalui validasi server.

### 3.16 `priority_assessments`

Menyimpan snapshot hasil kalkulasi prioritas.

  Kolom                Tipe                 Keterangan
  -------------------- -------------------- ---------------------------------
  id                   BIGINT PK            ID
  report_id            BIGINT FK            Laporan
  calculated_by        BIGINT FK nullable   Penghitung/admin
  priority_score       DECIMAL(8,2)         Skor
  confirmation_count   INT UNSIGNED         Jumlah konfirmasi saat dihitung
  priority_level       VARCHAR(20)          low, medium, high, critical
  factors              JSON                 Rincian faktor kalkulasi
  calculated_at        TIMESTAMP            Waktu kalkulasi

Satu laporan dapat memiliki banyak snapshot skor. Ini membantu audit
perubahan prioritas dari waktu ke waktu.

### 3.17 `notifications`

  Kolom     Tipe                 Keterangan
  --------- -------------------- -------------------
  id        BIGINT PK            ID
  user_id   BIGINT FK            Penerima
  title     VARCHAR(150)         Judul
  message   TEXT                 Isi
  type      VARCHAR(50)          Jenis notifikasi
  read_at   TIMESTAMP nullable   Waktu dibaca
  data      JSON nullable        Metadata tambahan

## 4. Relasi Utama

  -------------------------------------------------------------------------
  Relasi                    Kardinalitas            Penjelasan
  ------------------------- ----------------------- -----------------------
  users --- roles           M:N                     Pengguna dapat memiliki
                                                    beberapa role

  users --- reports         1:N                     Satu warga membuat
                                                    banyak laporan

  categories --- reports    1:N                     Satu kategori digunakan
                                                    banyak laporan

  regions --- regions       1:N                     Wilayah memiliki
                                                    wilayah turunan

  reports --- report_media  1:N                     Satu laporan memiliki
                                                    banyak media

  reports ---               1:N                     Riwayat pemeriksaan
  report_verifications                              laporan

  reports ---               1:N                     Satu laporan dapat
  report_assignments                                memiliki beberapa
                                                    penugasan

  reports ---               1:N                     Satu laporan memiliki
  report_status_histories                           banyak riwayat status

  reports ---               1:N                     Banyak warga
  report_confirmations                              mengonfirmasi laporan

  reports ---               1:N                     Feedback warga atas
  report_feedback                                   laporan

  reports ---               1:N                     Riwayat perhitungan
  priority_assessments                              prioritas
  -------------------------------------------------------------------------

## 5. Aturan Integritas dan Indeks

### Unique Constraints

-   `users.email` jika diisi.
-   `users.phone` jika diisi.
-   `roles.name`.
-   `user_roles(user_id, role_id)`.
-   `categories.slug`.
-   `reports.report_number`.
-   `report_confirmations(report_id, user_id)`.
-   `report_feedback(report_id, user_id)`.

Untuk kolom email/telepon nullable, pastikan perilaku unique index
sesuai MySQL dan aturan aplikasi.

### Index yang disarankan

-   `reports(status, created_at)`.
-   `reports(category_id, status)`.
-   `reports(region_id, created_at)`.
-   `reports(latitude, longitude)` untuk kebutuhan query lokasi
    sederhana.
-   `report_assignments(officer_id, assignment_status)`.
-   `report_assignments(organization_id, assignment_status)`.
-   `report_status_histories(report_id, created_at)`.
-   `report_confirmations(report_id)`.

### Foreign Key dan Penghapusan

-   Gunakan `RESTRICT` atau soft delete untuk data penting seperti
    pengguna, laporan, kategori, dan instansi.
-   Media dapat dihapus melalui proses terkontrol ketika laporan memang
    dihapus sesuai kebijakan retensi.
-   Jangan menghapus riwayat status atau verifikasi saat laporan
    diarsipkan.
-   Gunakan transaksi database untuk perubahan status dan pencatatan
    riwayat.

## 6. Catatan Implementasi Laravel

Model yang disarankan: `User`, `Role`, `AccountVerification`, `Region`,
`Organization`, `UserOrganization`, `Category`, `Report`, `ReportMedia`,
`ReportVerification`, `ReportAssignment`, `ReportStatusHistory`,
`ReportConfirmation`, `ReportFeedback`, `PriorityAssessment`,
`Notification`.

Gunakan: - Migration untuk struktur tabel. - Eloquent relationship untuk
relasi. - Form Request untuk validasi. - Policy/Gate untuk otorisasi. -
Database transaction untuk operasi multi-tabel. - Queue untuk pekerjaan
notifikasi atau pemrosesan gambar jika diperlukan. - Soft deletes secara
selektif, bukan untuk semua tabel.

## 7. Keputusan yang Belum Final

1.  Jenis identitas registrasi publik.
2.  Apakah laporan dapat ditangani beberapa instansi secara bersamaan.
3.  Kebijakan laporan duplikat: konfirmasi, peringatan, atau
    penggabungan oleh admin.
4.  Formula dan bobot perhitungan prioritas.
5.  Apakah wilayah laporan dipilih dari daftar wilayah atau diturunkan
    otomatis dari koordinat.

------------------------------------------------------------------------

**Dokumen terkait:** `PRD.md` untuk kebutuhan produk dan `DESIGN.md`
untuk sistem visual.
