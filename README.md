# Technical Test – Integration Analyst | PT. XYZ

## Project Overview

Repository ini berisi hasil pengerjaan technical test untuk posisi **Integration Analyst**.

Technical test ini mencakup dua ruang lingkup utama:

1. Analisis dan penjelasan diagram arsitektur sistem yang diberikan.
2. Perancangan API Specification untuk salah satu fitur pinjaman online.

Fitur yang dipilih dalam perancangan API adalah **Loan Application (Pengajuan Pinjaman Online)**, yaitu proses pengajuan pinjaman melalui aplikasi mobile yang terintegrasi dengan berbagai backend service hingga Core Banking System.

## Scope of Assessment

Pengerjaan technical test mencakup beberapa aspek berikut:

- **Architecture Analysis:** Analisis komponen dan alur komunikasi berdasarkan diagram arsitektur yang diberikan.
- **API Specification:** Perancangan RESTful API menggunakan standar OpenAPI 3.1.
- **Integration Flow:** Perancangan alur komunikasi antara Mobile Application, API Gateway, Integration Layer, dan backend services.
- **Data Contract:** Definisi request, response, parameter, schema, dan HTTP status code.
- **Error Handling:** Penanganan kesalahan dalam proses komunikasi antar-sistem.
- **Security & Reliability:** Pertimbangan keamanan, idempotency, monitoring, dan mekanisme pemulihan ketika terjadi kegagalan integrasi.
- **Integration Testing:** Penyusunan skenario pengujian System Integration Testing (SIT) dan User Acceptance Testing (UAT).

## Repository Structure

| Folder/File | Description |
|---|---|
| `docs/Technical_Test_Integration_Analyst_PT_XYZ.docx` | Dokumen utama berisi jawaban lengkap technical test dalam format Word. |
| `api-specification/openapi.yaml` | API Contract menggunakan OpenAPI 3.1 untuk tujuh endpoint utama. |
| `api-specification/README.md` | Dokumentasi penggunaan dan asumsi API Specification. |
| `diagrams/source-architecture-diagram.png` | Diagram arsitektur asli yang diberikan pada technical test. |
| `diagrams/target-architecture.png` | Diagram target architecture yang diusulkan untuk fitur Loan Application. |
| `diagrams/target-architecture.mmd` | Source Mermaid untuk target architecture diagram. |
| `diagrams/loan-application-sequence.png` | Sequence diagram yang menggambarkan alur integrasi pengajuan pinjaman. |
| `diagrams/loan-application-sequence.mmd` | Source Mermaid untuk sequence diagram. |
| `testing/sit-uat-scenarios.md` | Dokumentasi skenario pengujian SIT dan UAT. |
| `testing/sit-uat-scenarios.csv` | Skenario pengujian dalam format CSV yang dapat dibuka menggunakan Microsoft Excel. |
| `testing/loan-application.postman_collection.json` | Postman Collection berisi contoh request untuk pengujian API. |

## 1. Architecture Overview

Arsitektur yang dibahas dalam technical test menggambarkan integrasi antara Mobile Application, Service Worker, SOA (Service-Oriented Architecture), dan Core Banking System, dengan dukungan OpenAPI 3.1, Kibana, dan Jenkins.

Secara konseptual, Mobile Application berkomunikasi dengan backend melalui REST API menggunakan HTTPS. SOA/Integration Layer bertanggung jawab dalam mengatur komunikasi antar-service, termasuk routing, orchestration, dan data transformation.

Core Banking System berperan sebagai sistem utama untuk pengelolaan layanan perbankan, termasuk proses loan booking dan pencairan dana.

Kibana digunakan untuk monitoring dan analisis log, sedangkan Jenkins mendukung otomatisasi proses build, testing, dan deployment melalui CI/CD pipeline.

### Proposed Target Architecture

Untuk mendukung fitur Loan Application, rancangan target architecture mengusulkan beberapa komponen tambahan:

- API Gateway untuk authentication, authorization, request validation, dan routing.
- Loan Origination Service untuk pengelolaan proses pengajuan pinjaman.
- KYC & Credit Scoring Service untuk verifikasi identitas dan penilaian risiko.
- Document Service untuk pengelolaan dokumen pengajuan.
- Notification Service untuk menyampaikan informasi perubahan status pengajuan.
- Core Banking System untuk proses pembentukan fasilitas pinjaman dan pencairan dana.

Komponen tambahan tersebut merupakan usulan desain untuk memenuhi kebutuhan fitur, bukan klaim bahwa seluruh komponen tersebut secara eksplisit terdapat pada diagram sumber.

## 2. API Specification – Loan Application

API dirancang menggunakan pendekatan RESTful dengan format pertukaran data JSON dan standar dokumentasi OpenAPI 3.1.

**API Configuration**

| Parameter | Specification |
|---|---|
| Architecture | RESTful API |
| API Standard | OpenAPI 3.1 |
| API Version | v1 |
| Communication Protocol | HTTPS |
| Data Format | JSON |
| Authentication | Bearer Token (JWT) |
| Character Encoding | UTF-8 |

**Base URL**

`https://api.xyz-fintech.example/v1`

### API Endpoint Overview

| No. | HTTP Method | Endpoint | Description |
|---|---|---|---|
| 1 | GET | `/loan-products` | Mendapatkan daftar produk pinjaman. |
| 2 | GET | `/loan-products/{productCode}/simulation` | Melakukan simulasi pinjaman berdasarkan nominal dan tenor. |
| 3 | POST | `/loan-applications` | Membuat draft pengajuan pinjaman. |
| 4 | POST | `/loan-applications/{applicationId}/documents/upload-url` | Meminta URL untuk mengunggah dokumen pengajuan. |
| 5 | POST | `/loan-applications/{applicationId}/submit` | Mengirim pengajuan untuk diproses lebih lanjut. |
| 6 | GET | `/loan-applications/{applicationId}` | Mendapatkan detail dan status pengajuan. |
| 7 | POST | `/loan-applications/{applicationId}/accept-offer` | Menyetujui penawaran pinjaman. |

Detail endpoint, request parameters, request body, response schema, authentication, dan HTTP response dapat dilihat pada file:

`api-specification/openapi.yaml`

### OpenAPI Validation

API Contract dapat ditinjau menggunakan Swagger Editor.

1. Buka [Swagger Editor](https://editor.swagger.io/).
2. Buka file `api-specification/openapi.yaml`.
3. Masukkan isi file YAML ke editor.
4. Periksa struktur endpoint, request/response schema, security scheme, dan HTTP response.

OpenAPI Specification digunakan sebagai acuan bersama antara Backend Developer, Mobile Developer, QA Engineer, dan tim integrasi untuk mengurangi perbedaan implementasi API.

## 3. Integration Flow

Proses integrasi fitur Loan Application melibatkan beberapa komponen sistem dengan alur sebagai berikut:

1. Pengguna mengisi formulir pengajuan pinjaman melalui Mobile Application.
2. Mobile Application mengirimkan request ke API Gateway menggunakan HTTPS.
3. API Gateway melakukan validasi authentication dan authorization.
4. Request diteruskan ke SOA/Integration Layer untuk routing dan orchestration.
5. Loan Origination Service menerima dan mengelola data pengajuan.
6. Sistem melakukan pemeriksaan KYC dan Credit Scoring sesuai kebutuhan bisnis.
7. Hasil evaluasi digunakan untuk menentukan status pengajuan.
8. Apabila pengajuan disetujui, pengguna dapat menerima penawaran pinjaman.
9. Setelah penawaran disetujui pengguna, sistem meneruskan proses loan booking dan pencairan dana ke Core Banking System.
10. Hasil proses dikirim kembali ke backend untuk memperbarui status pengajuan dan menginformasikan pengguna.

Proses yang membutuhkan waktu lebih panjang, khususnya evaluasi dan pencairan dana, dirancang menggunakan asynchronous processing.

Status `DISBURSED` hanya ditetapkan setelah keberhasilan pencairan dikonfirmasi oleh Core Banking System.

Detail alur komunikasi antar-komponen dapat dilihat pada:

- `diagrams/target-architecture.png`
- `diagrams/loan-application-sequence.png`

## 4. Error Handling

API menggunakan HTTP Status Code untuk menyampaikan hasil pemrosesan request secara konsisten.

Beberapa HTTP Status Code yang digunakan dalam rancangan meliputi:

| HTTP Status | Description |
|---|---|
| 200 OK | Request berhasil diproses. |
| 201 Created | Data pengajuan berhasil dibuat. |
| 202 Accepted | Request diterima dan sedang diproses secara asynchronous. |
| 400 Bad Request | Format request tidak valid. |
| 401 Unauthorized | Authentication tidak valid atau token telah expired. |
| 403 Forbidden | Pengguna tidak memiliki hak akses. |
| 404 Not Found | Data pengajuan tidak ditemukan. |
| 409 Conflict | Terjadi konflik status atau duplikasi request. |
| 422 Unprocessable Entity | Request tidak memenuhi business validation. |
| 429 Too Many Requests | Request melebihi batas rate limit. |
| 500 Internal Server Error | Terjadi kesalahan internal pada backend. |
| 502/503 | Terjadi gangguan komunikasi atau ketersediaan downstream service. |

Selain HTTP Status Code, response error dirancang memiliki error code, message, informasi field yang bermasalah jika relevan, dan trace ID untuk membantu proses troubleshooting.

## 5. Security & Reliability Considerations

Beberapa aspek keamanan dan keandalan yang diperhatikan dalam rancangan integrasi:

- **Authentication & Authorization:** Menggunakan OAuth 2.0/JWT dan pemeriksaan hak akses pengguna.
- **Data Encryption:** Menggunakan HTTPS/TLS untuk komunikasi dan encryption at rest untuk penyimpanan data sensitif.
- **Input Validation:** Memastikan request sesuai dengan schema dan business rule.
- **Idempotency:** Mencegah terjadinya pengajuan atau transaksi pencairan ganda akibat pengiriman ulang request.
- **Audit Trail:** Mencatat aktivitas dan histori perubahan status pengajuan.
- **Monitoring & Logging:** Menggunakan centralized logging untuk membantu monitoring dan troubleshooting.
- **Retry Mechanism:** Menerapkan retry dengan batas tertentu untuk menangani kegagalan sementara.
- **Circuit Breaker:** Membatasi request menuju downstream service yang sedang mengalami gangguan.
- **Data Privacy:** Melindungi informasi pribadi dan memastikan persetujuan pengguna tercatat sesuai kebutuhan.

## 6. Integration Testing – SIT & UAT

Pengujian integrasi dilakukan untuk memastikan komunikasi antar-sistem berjalan sesuai API Contract dan business requirement.

Skenario pengujian mencakup:

- Validasi pembuatan dan pengiriman pengajuan pinjaman.
- Validasi request dan response API.
- Pengujian authentication dan authorization.
- Pengujian duplicate request dan idempotency.
- Pengujian validasi dokumen.
- Pengujian integrasi KYC dan Credit Scoring.
- Pengujian perubahan status pengajuan.
- Pengujian gangguan komunikasi dengan Core Banking System.
- Pengujian keberhasilan dan kegagalan proses pencairan dana.

Dokumentasi lengkap skenario pengujian tersedia pada:

- `testing/sit-uat-scenarios.md`
- `testing/sit-uat-scenarios.csv`

### Postman Collection

Contoh request API disediakan melalui Postman Collection:

`testing/loan-application.postman_collection.json`

Untuk menggunakannya:

1. Import file Postman Collection ke aplikasi Postman.
2. Atur collection variables sesuai environment pengujian.
3. Isi `baseUrl`, `accessToken`, `productCode`, dan `applicationId` sesuai data yang tersedia.
4. Jalankan request berdasarkan urutan proses pengajuan.

Postman Collection tersebut merupakan template contoh request untuk kebutuhan pengujian. Ketersediaan dan keberhasilan pemanggilan API tetap bergantung pada adanya backend service dan environment pengujian yang sesuai.

## 7. Assumptions & Limitations

Beberapa asumsi dan batasan yang digunakan dalam penyusunan rancangan:

1. Base URL, contoh application ID, nominal pinjaman, dan response merupakan data ilustrasi untuk kebutuhan technical test, bukan endpoint atau data aktual milik PT. XYZ.
2. Business rule seperti minimum dan maksimum pinjaman, tenor, suku bunga, biaya administrasi, dan persyaratan dokumen perlu dikonfirmasi kepada pemilik produk.
3. Proses KYC, Credit Scoring, dan keputusan persetujuan pinjaman mengikuti business rule serta kebijakan risiko yang berlaku.
4. Integrasi Core Banking untuk loan booking dan pencairan dana memerlukan konfirmasi kontrak API serta mekanisme transaksi dari sistem terkait.
5. Status pengajuan dan transisi status harus dikendalikan oleh backend berdasarkan business rule, bukan diubah langsung oleh Mobile Application.
6. Seluruh komponen tambahan pada target architecture merupakan rekomendasi desain dan memerlukan validasi lebih lanjut terhadap arsitektur aktual perusahaan.

### Architecture Diagram Interpretation

Label **Service Worker** pada diagram sumber belum cukup untuk memastikan apakah yang dimaksud adalah browser Service Worker pada aplikasi web/PWA atau backend worker untuk asynchronous jobs.

Oleh karena itu, kedua kemungkinan dijelaskan dalam dokumen technical test dan perlu dikonfirmasi kepada pembuat diagram atau system architect sebelum implementasi.

---

## Conclusion

Rancangan ini bertujuan memberikan gambaran mengenai bagaimana fitur Loan Application dapat diintegrasikan melalui RESTful API dan pendekatan SOA.

Fokus utama perancangan adalah memastikan setiap komponen memiliki tanggung jawab yang jelas, API Contract terdokumentasi dengan baik, data antar-sistem konsisten, serta proses komunikasi memiliki mekanisme keamanan, error handling, dan monitoring yang memadai.

Dokumentasi ini diharapkan dapat menjadi acuan awal bagi tim Business Analyst, Integration Analyst, Backend Developer, Mobile Developer, dan QA dalam memahami kebutuhan serta proses integrasi fitur Loan Application.