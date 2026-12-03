# SIT / UAT Test Scenarios – Loan Application

## Tujuan

SIT (System Integration Testing) memverifikasi komunikasi antar-service, kontrak data, mapping, dan penanganan kegagalan. UAT (User Acceptance Testing) memverifikasi kesesuaian proses dengan kebutuhan bisnis dan acceptance criteria.

| ID | Jenis | Skenario | Expected Result | Prioritas |
|---|---|---|---|---|
| TC-001 | SIT | GET daftar produk pinjaman dengan token valid | HTTP 200 dan daftar produk sesuai katalog environment | High |
| TC-002 | SIT | Simulasi pinjaman dengan nominal dan tenor valid | HTTP 200; nilai simulasi mengikuti rule produk yang dikonfigurasi | High |
| TC-003 | SIT | Simulasi menggunakan nominal di bawah/di atas limit | HTTP 422 dengan business error code yang sesuai | High |
| TC-004 | SIT | Create application dengan payload lengkap dan consent valid | HTTP 201; applicationId terbentuk dan status DRAFT | High |
| TC-005 | SIT | Create application tanpa access token | HTTP 401; request tidak diteruskan ke service bisnis | High |
| TC-006 | SIT | Create application dengan Idempotency-Key yang sama | Tidak terbentuk draft ganda; hasil request konsisten sesuai kebijakan idempotency | High |
| TC-007 | SIT | Meminta upload URL dengan content type/ukuran file yang diizinkan | HTTP 201; URL sementara dan documentId terbentuk | Medium |
| TC-008 | SIT | Meminta upload URL dengan tipe file/ukuran tidak diizinkan | HTTP 422; upload URL tidak diterbitkan | High |
| TC-009 | SIT | Submit aplikasi dengan seluruh field dan dokumen wajib lengkap | HTTP 202; status SUBMITTED dan workflow evaluasi dimulai | High |
| TC-010 | SIT | Submit aplikasi yang belum lengkap | HTTP 422; daftar field/dokumen yang perlu diperbaiki tersedia | High |
| TC-011 | SIT | Customer mencoba mengakses applicationId milik customer lain | Akses ditolak sesuai kebijakan object-level authorization; data tidak bocor | Critical |
| TC-012 | SIT | KYC service timeout | Status tidak dinyatakan approved; transaksi dapat ditelusuri dan diproses ulang sesuai retry policy | High |
| TC-013 | SIT | Credit scoring menghasilkan keputusan reject | Status menjadi REJECTED sesuai business rule dan audit trail tercatat | High |
| TC-014 | SIT | Accept offer yang sudah expired | HTTP 409; tidak ada instruksi loan booking/pencairan | High |
| TC-015 | SIT | Accept offer dengan Idempotency-Key yang sama dikirim ulang | Tidak terjadi acceptance atau instruksi pencairan ganda | Critical |
| TC-016 | SIT | Core Banking timeout saat loan booking/disbursement | Status tetap processing/pending; tidak menjadi DISBURSED tanpa konfirmasi sukses | Critical |
| TC-017 | SIT | Core Banking mengonfirmasi pencairan berhasil | Status berubah menjadi DISBURSED setelah hasil sukses diverifikasi dan dicatat | Critical |
| TC-018 | UAT | Nasabah melihat produk dan simulasi pinjaman | Informasi produk, nominal, tenor, cicilan, dan biaya ditampilkan sesuai ketentuan bisnis | High |
| TC-019 | UAT | Nasabah membuat draft dan mengunggah dokumen | Pengguna mendapatkan konfirmasi dan dapat melanjutkan proses | High |
| TC-020 | UAT | Nasabah mengirim pengajuan | Aplikasi menampilkan nomor pengajuan dan status yang benar | High |
| TC-021 | UAT | Nasabah memeriksa status pengajuan | Status dan deskripsi yang tampil sesuai status terakhir backend | High |
| TC-022 | UAT | Nasabah menerima penawaran yang masih berlaku | Detail penawaran tampil dan persetujuan tercatat | High |

## Evidence yang perlu disimpan

- Request dan response yang sudah disanitasi (tanpa token atau data pribadi yang tidak diperlukan).
- Timestamp, environment, build/version aplikasi, dan correlation ID.
- Screenshot hasil UAT jika diperlukan.
- Log downstream yang relevan dan sudah dimasking.
- Defect ID, langkah reproduksi, actual result, expected result, serta status retest.

## Catatan

Skenario ini adalah baseline untuk technical test. Test data, nominal, tenor, dokumen wajib, credit decision, SLA, dan aturan status perlu disesuaikan dengan requirement dan kebijakan PT. XYZ.
