# PanganLink - Data Handler Service

Layanan backend gateway dan manajemen data untuk platform **PanganLink**, dibangun dengan **Go (Gin + GORM)**.

---

## Fitur Utama

- **Autentikasi & Keamanan**: JWT auth (`internal/middleware/jwt_auth.go`), CORS, dan security middleware.
- **Manajemen Data Multi-Peran**: Handler terpisah untuk `public`, `auth`, `petani`, `pembeli`, `admin`, `notification`, `upload`, dan `payment` (`internal/handler/`).
- **Integrasi Layanan Eksternal**:
  - **Midtrans** (`midtrans-go`) untuk pembayaran.
  - **Azure Blob Storage** & **Cloudinary** (`pkg/storage/`) untuk unggah gambar.
  - **AI Service** (`internal/service/ai_service.go`) untuk meneruskan permintaan prediksi harga ke `be-panganlink-ai-service`.
- **Database Schema & Seed**: Tersedia di `database/01_schema.sql` dan `database/02_seed.sql`.

---

## Teknologi

- **Go** (`go.mod` menargetkan Go 1.25.0; README awal mencatat Go 1.22+)
- **Gin** (`gin-gonic/gin`), **GORM** (`gorm.io/driver/mysql`), **JWT v5** (`golang-jwt/jwt/v5`)
- **Midtrans Go SDK**, **Azure Storage Blob SDK**, **Cloudinary Go SDK**
- **Docker** & **Docker Compose** (`Dockerfile`, `docker-compose.yml`)
- **golangci-lint** (`.golangci.yml`)

---

## Dokumentasi

- [API Documentation](./API_DOCUMENTATION.md)

---

## Setup & Menjalankan

1. Salin file environment:
   ```bash
   cp .env.example .env
   ```
2. Isi konfigurasi database, `JWT_SECRET`, `AI_SERVICE_URL`, storage, dan Midtrans di `.env`.
   *(Pastikan menggunakan kredensial milik sendiri dan tidak memakai kredensial contoh).*
3. Siapkan database menggunakan `database/01_schema.sql` dan `database/02_seed.sql`.
4. Jalankan server:
   ```bash
   make run
   ```
   Default port: `8080`.

### Perintah Makefile
| Perintah | Keterangan |
| --- | --- |
| `make run` | Menjalankan server development (`go run cmd/server/main.go`) |
| `make build` | Build binary ke `bin/server` |
| `make test` | Menjalankan unit test (`go test ./...`) |
| `make lint` | Menjalankan `golangci-lint` |
| `make docker-build` | Build image Docker |
