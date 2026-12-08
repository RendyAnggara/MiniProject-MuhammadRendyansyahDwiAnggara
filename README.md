# E-Commerce REST API (Go + Fiber v3 + GORM)

Backend RESTful API untuk mini project e-commerce yang dibangun menggunakan bahasa pemrograman **Go (Golang)** dengan arsitektur **Clean Architecture**. Aplikasi ini menyediakan layanan lengkap mulai dari autentikasi pengguna, manajemen profil dan alamat pengiriman, manajemen toko, katalog produk dengan _multiple file upload_, manajemen kategori khusus admin, hingga sistem transaksi checkout beserta pencatatan riwayat log produk (_product snapshot_).

---

## Tech Stack

- **Language:** Go (Golang)
- **Web Framework:** Fiber v3
- **ORM & Database:** GORM & MySQL
- **Authentication & Security:** JWT (JSON Web Token) & Bcrypt Password Hashing
- **Configuration:** Godotenv (`.env`)
- **External API Integration:** API Wilayah Indonesia (Provinsi & Kota/Kabupaten)

---

## Fitur Utama

1. **Authentication & Authorization**
    - Registrasi akun baru beserta pembuatan profil toko otomatis (_auto-create store_).
    - Login menggunakan nomor telepon dan kata sandi dengan penerbitan token JWT.
    - Middleware proteksi endpoint privat menggunakan custom header `token`.
    - Middleware otorisasi khusus admin (`is_admin`) untuk pengelolaan kategori.
2. **User & Shipping Address Management**
    - Melihat dan memperbarui data profil pengguna (termasuk integrasi data provinsi & kota).
    - CRUD lengkap untuk alamat pengiriman milik masing-masing pengguna.
3. **Store (Toko) Management**
    - Melihat informasi toko milik pengguna yang sedang login, melihat detail toko berdasarkan ID, serta daftar seluruh toko dengan _pagination_ dan filter nama.
    - Memperbarui profil toko beserta upload foto/logo toko.
4. **Category Management (Admin Only)**
    - Melihat daftar seluruh kategori dan detail kategori (publik).
    - Membuat, mengubah, dan menghapus kategori (khusus akun dengan hak akses admin).
5. **Product Management**
    - CRUD lengkap produk milik toko pengguna.
    - Mendukung _multiple file upload_ untuk foto produk (`multipart/form-data`).
    - Filter produk berdasarkan nama, kategori, toko, rentang harga (`min_harga` & `max_harga`), serta _pagination_.
6. **Transaction & Product Log System**
    - Proses checkout transaksi dengan validasi kepemilikan alamat, pengecekan stok produk, pengurangan stok otomatis, dan kalkulasi total harga.
    - Pencatatan otomatis snapshot produk ke tabel `product_logs` saat transaksi terjadi agar riwayat harga dan detail produk tetap terjaga meskipun data produk asli diubah di kemudian hari.

---

## Struktur Proyek (Clean Architecture)

```text
MiniProject-MuhammadRendyansyahDwiAnggara/
├── config/          # Konfigurasi koneksi database MySQL & GORM AutoMigrate
├── entities/        # Definisi struct model tabel, relasi, dan DTO request/response
├── handlers/        # HTTP handler untuk menerima request dan mengembalikan response JSON
├── middlewares/     # Middleware validasi token JWT dan pengecekan role Admin
├── repositories/    # Layer akses data dan query langsung ke database MySQL
├── services/        # Layer logika bisnis (business logic) dan validasi aturan aplikasi
├── uploads/         # Direktori penyimpanan lokal untuk file foto toko dan produk
├── utils/           # Helper JWT, hashing bcrypt, pagination, dan standar format response
├── .env.example     # Template variabel environment
├── .gitignore       # Daftar file/folder yang diabaikan oleh Git
├── go.mod           # Daftar dependensi modul Go
├── go.sum           # Checksum dependensi modul Go
├── main.go          # Entry point aplikasi dan registrasi seluruh route API
└── Rakamin Evermos Virtual Internship.postman_collection.json
```

---

## Cara Instalasi & Menjalankan Server

### 1. Prasyarat

- **Go** versi 1.21 atau lebih baru
- **MySQL** / MariaDB (XAMPP, LAMPP, atau MySQL Server lokal)
- **Postman** (untuk pengujian endpoint)

### 2. Clone Repository

```bash
git clone https://github.com/RendyAnggara/MiniProject-MuhammadRendyansyahDwiAnggara.git
cd MiniProject-MuhammadRendyansyahDwiAnggara
```

### 3. Buat Database MySQL

Buat database baru di MySQL / phpMyAdmin dengan nama `evermos` (atau sesuai konfigurasi yang diinginkan):

```sql
CREATE DATABASE evermos;
```

_(Seluruh tabel akan dibuat secara otomatis melalui fitur GORM AutoMigrate saat server dijalankan)._

### 4. Konfigurasi File `.env`

Salin file `.env.example` menjadi `.env`:

```bash
cp .env.example .env
```

Buka file `.env` dan sesuaikan dengan pengaturan database lokal Anda:

```env
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASS=
DB_NAME=evermos
JWT_SECRET=rahasia_jwt_anda
APP_PORT=8000
```

### 5. Install Dependensi & Jalankan Aplikasi

```bash
go mod tidy
go run main.go
```

Jika berhasil, server akan berjalan di `http://localhost:8000` dengan base path `/api/v1`.

---

## Daftar Endpoint Utama

Base URL: `http://localhost:8000/api/v1`

| Modul        | Method   | Endpoint                        | Akses        | Keterangan                                   |
| :----------- | :------- | :------------------------------ | :----------- | :------------------------------------------- |
| **Auth**     | `POST`   | `/auth/register`                | Publik       | Registrasi user baru & auto-create toko      |
| **Auth**     | `POST`   | `/auth/login`                   | Publik       | Login user & mendapatkan JWT token           |
| **User**     | `GET`    | `/user`                         | User (Token) | Melihat profil user yang sedang login        |
| **User**     | `PUT`    | `/user`                         | User (Token) | Memperbarui data profil user                 |
| **Alamat**   | `GET`    | `/user/alamat`                  | User (Token) | Melihat seluruh alamat pengiriman user       |
| **Alamat**   | `GET`    | `/user/alamat/:id`              | User (Token) | Melihat detail alamat berdasarkan ID         |
| **Alamat**   | `POST`   | `/user/alamat`                  | User (Token) | Menambah alamat pengiriman baru              |
| **Alamat**   | `PUT`    | `/user/alamat/:id`              | User (Token) | Memperbarui alamat pengiriman                |
| **Alamat**   | `DELETE` | `/user/alamat/:id`              | User (Token) | Menghapus alamat pengiriman                  |
| **Category** | `GET`    | `/category`                     | Publik       | Melihat semua kategori produk                |
| **Category** | `GET`    | `/category/:id`                 | Publik       | Melihat detail kategori berdasarkan ID       |
| **Category** | `POST`   | `/category`                     | Admin Only   | Membuat kategori baru                        |
| **Category** | `PUT`    | `/category/:id`                 | Admin Only   | Memperbarui kategori                         |
| **Category** | `DELETE` | `/category/:id`                 | Admin Only   | Menghapus kategori                           |
| **Toko**     | `GET`    | `/toko`                         | Publik       | Melihat daftar toko (pagination & filter)    |
| **Toko**     | `GET`    | `/toko/my`                      | User (Token) | Melihat profil toko milik user               |
| **Toko**     | `GET`    | `/toko/:id_toko`                | Publik       | Melihat detail toko berdasarkan ID           |
| **Toko**     | `PUT`    | `/toko/:id_toko`                | User (Token) | Memperbarui profil & foto toko               |
| **Product**  | `GET`    | `/product`                      | Publik       | Melihat daftar produk (filter & pagination)  |
| **Product**  | `GET`    | `/product/:id`                  | Publik       | Melihat detail produk berdasarkan ID         |
| **Product**  | `POST`   | `/product`                      | User (Token) | Menambah produk baru (+ upload foto)         |
| **Product**  | `PUT`    | `/product/:id`                  | User (Token) | Memperbarui data & foto produk               |
| **Product**  | `DELETE` | `/product/:id`                  | User (Token) | Menghapus produk                             |
| **Trx**      | `GET`    | `/trx`                          | User (Token) | Melihat riwayat transaksi user               |
| **Trx**      | `GET`    | `/trx/:id`                      | User (Token) | Melihat detail invoice transaksi             |
| **Trx**      | `POST`   | `/trx`                          | User (Token) | Membuat transaksi checkout baru              |
| **Wilayah**  | `GET`    | `/provcity/listprovincies`      | Publik       | Mengambil daftar provinsi Indonesia          |
| **Wilayah**  | `GET`    | `/provcity/listcities/:prov_id` | Publik       | Mengambil daftar kota/kabupaten per provinsi |

---

## Panduan Pengujian dengan Postman

1. Buka aplikasi **Postman**, lalu **Import** file Postman Collection yang tersedia di dalam repository ini.
2. Buka tab **Variables** pada folder collection dan pastikan variabel `local` memiliki nilai `http://localhost:8000/api/v1`.
3. Jalankan endpoint **`Register`**, kemudian ubah nilai kolom `is_admin` menjadi `1` pada tabel `users` di database MySQL agar akun tersebut dapat menguji endpoint **`Category`**.
4. Jalankan endpoint **`Login`** untuk mendapatkan `token` autentikasi secara otomatis sebelum mengakses endpoint privat lainnya.

---

### 1. Implementasi Grouping Routing (`main.go`)

Pada proyek ini, seluruh konfigurasi routing dikelola secara terpusat pada entry point `main.go` (yang berperan setara dengan pemetaan route pada `httproute.go`) menggunakan **Fiber v3**. Seluruh endpoint dikelompokkan di bawah base path `/api/v1` dan dibagi ke dalam beberapa sub-group berdasarkan domain bisnisnya:

- **Public Routes (`/auth`, `/provcity`, `GET /category`, `GET /product`):** Dapat diakses tanpa token autentikasi untuk keperluan registrasi, login, pengambilan data wilayah Indonesia (Emsifa API), serta melihat daftar kategori dan katalog produk.
- **Protected User Routes (`/user`, `/user/alamat`, `/toko`, `POST/PUT/DELETE /product`, `/trx`):** Dilindungi menggunakan `middlewares.JWTMiddleware` sehingga hanya pengguna yang memiliki token JWT valid yang dapat mengakses dan mengelola data miliknya sendiri.
- **Admin-Only Routes (`POST/PUT/DELETE /category`):** Dilindungi menggunakan kombinasi berlapis `middlewares.JWTMiddleware` dan `middlewares.AdminMiddleware` untuk memastikan hanya akun dengan peran admin (`is_admin = true`) yang dapat membuat, mengubah, maupun menghapus kategori produk.

**Potongan Kode Grouping Routing (`main.go`):**
```go
	app := fiber.New()
	api := app.Group("/api/v1")
	app.Use("/uploads", static.New("./uploads"))

	// Routes Auth (Public)
	auth := api.Group("/auth")
	auth.Post("/register", authHandler.Register)
	auth.Post("/login", authHandler.Login)

	// Routes User & Alamat (Protected by JWT)
	user := api.Group("/user", middlewares.JWTMiddleware)
	user.Get("/", userHandler.GetMyProfile)
	user.Put("/", userHandler.UpdateProfile)

	alamat := user.Group("/alamat")
	alamat.Get("/", addressHandler.GetMyAddresses)
	alamat.Get("/:id", addressHandler.GetByID)
	alamat.Post("/", addressHandler.Create)
	alamat.Put("/:id", addressHandler.Update)
	alamat.Delete("/:id", addressHandler.Delete)

	// Routes ProvCity (Public - Integrasi Emsifa API)
	provcity := api.Group("/provcity")
	provcity.Get("/listprovincies", provCityHandler.GetListProvinces)
	provcity.Get("/listcities/:prov_id", provCityHandler.GetListCities)
	provcity.Get("/detailprovince/:prov_id", provCityHandler.GetDetailProvince)
	provcity.Get("/detailcity/:city_id", provCityHandler.GetDetailCity)

	// Routes Toko (Protected by JWT)
	toko := api.Group("/toko", middlewares.JWTMiddleware)
	toko.Get("/my", storeHandler.GetMyStore)
	toko.Put("/:id_toko", storeHandler.UpdateStore)
	toko.Get("/:id_toko", storeHandler.GetByID)
	toko.Get("/", storeHandler.GetAll)

	// Routes Category (Public Read, Admin-Only Write)
	category := api.Group("/category")
	category.Get("/", categoryHandler.GetAll)
	category.Get("/:id", middlewares.JWTMiddleware, categoryHandler.GetByID)
	category.Post("/", middlewares.JWTMiddleware, middlewares.AdminMiddleware, categoryHandler.Create)
	category.Put("/:id", middlewares.JWTMiddleware, middlewares.AdminMiddleware, categoryHandler.Update)
	category.Delete("/:id", middlewares.JWTMiddleware, middlewares.AdminMiddleware, categoryHandler.Delete)

	// Routes Product (Public Read, Protected Write)
	product := api.Group("/product")
	product.Get("/", productHandler.GetAll)
	product.Get("/:id", productHandler.GetByID)
	product.Post("/", middlewares.JWTMiddleware, productHandler.Create)
	product.Put("/:id", middlewares.JWTMiddleware, productHandler.Update)
	product.Delete("/:id", middlewares.JWTMiddleware, productHandler.Delete)

	// Routes Transaction (Protected by JWT)
	trx := api.Group("/trx", middlewares.JWTMiddleware)
	trx.Get("/", trxHandler.GetAll)
	trx.Get("/:id", trxHandler.GetByID)
	trx.Post("/", trxHandler.Create)


---

### 2. Validasi Duplikasi Data & Registrasi Akun (`services/auth_service.go`)

Pada lapisan layanan autentikasi (`services/auth_service.go`), proses registrasi pengguna baru menerapkan validasi berlapis sebelum data disimpan ke basis data MySQL:
1. **Validasi Kelengkapan Input:** Memastikan kolom wajib (`nama`, `kata_sandi`, dan `no_telp`) tidak kosong.
2. **Pengecekan Duplikasi Database (`FindByPhone` & `FindByEmail`):** Sistem memeriksa apakah nomor telepon atau alamat email yang didaftarkan sudah ada di tabel `users`. Apabila ditemukan duplikasi, fungsi mengembalikan *error* spesifik yang akan diterjemahkan oleh lapisan *handler* menjadi respons HTTP **`400 Bad Request`**.
3. **Hashing Password & Auto-Create Store:** Kata sandi dienkripsi menggunakan algoritma **Bcrypt** (`utils.HashPassword`), kemudian sistem secara otomatis membuat entitas toko baru (`toko-<nama-user>`) dalam satu transaksi database melalui `CreateWithStore`.
4. **Autentikasi Login & Penerbitan JWT:** Pada fungsi `Login`, sistem memverifikasi kecocokan nomor telepon dan *hash* kata sandi, menghasilkan token autentikasi menggunakan `utils.GenerateToken`, serta melampirkan detail wilayah provinsi dan kota dari layanan `provCityService`.

**Potongan Kode Validasi Duplikasi & Auto-Create Store (`services/auth_service.go`):**
```go
func (s *authService) Register(req entities.RegisterRequest) error {
	if req.Name == "" || req.Password == "" || req.Phone == "" {
		return errors.New("nama, kata_sandi, dan no_telp wajib diisi")
	}

	// Pengecekan duplikasi nomor telepon dan email di database
	if _, err := s.userRepo.FindByPhone(req.Phone); err == nil {
		return fmt.Errorf("no_telp %s sudah terdaftar", req.Phone)
	}
	if req.Email != "" {
		if _, err := s.userRepo.FindByEmail(req.Email); err == nil {
			return fmt.Errorf("email %s sudah terdaftar", req.Email)
		}
	}

	hashedPass, err := utils.HashPassword(req.Password)
	if err != nil {
		return err
	}

	user := &entities.User{
		Name:        req.Name,
		Password:    hashedPass,
		Phone:       req.Phone,
		DateOfBirth: req.DateOfBirth,
		Gender:      req.Gender,
		About:       req.About,
		Job:         req.Job,
		Email:       req.Email,
		ProvinceID:  req.ProvinceID,
		CityID:      req.CityID,
		IsAdmin:     false,
	}

	// Pembuatan toko otomatis saat user berhasil registrasi
	storeName := "toko-" + strings.ToLower(strings.ReplaceAll(req.Name, " ", "-"))
	store := &entities.Store{
		StoreName: storeName,
	}

	return s.userRepo.CreateWithStore(user, store)
}
```

---

### 3. Penanganan Error Status 400 pada Proses Registrasi (`handlers/auth_handler.go`)

Pada lapisan *presentation/handler* (`handlers/auth_handler.go`), fungsi `Register` bertugas menerima *request body* HTTP dalam format JSON dan menangani respons error secara terstandar melalui helper `utils.ErrorResponse`:
- **Validasi Payload JSON (`400 Bad Request`):** Apabila format JSON yang dikirimkan klien tidak sesuai (`c.Bind().Body(&req)` gagal), sistem langsung mengembalikan status HTTP **`400 Bad Request`** (`fiber.StatusBadRequest`).
- **Validasi Logika Bisnis & Duplikasi (`400 Bad Request`):** Apabila pemanggilan `h.authService.Register(req)` mengembalikan *error*—seperti kolom wajib yang tidak diisi maupun duplikasi `no_telp` atau `email` di database—*handler* menangkap pesan error tersebut dan mengembalikannya dengan status HTTP **`400 Bad Request`** beserta detail pesan pada array `errors`.
- **Respons Sukses (`200 OK`):** Jika seluruh validasi terpenuhi dan akun beserta toko berhasil dibuat, endpoint mengembalikan status HTTP **`200 OK`** dengan pesan `"Register Succeed"`.

**Potongan Kode Penanganan Error 400 (`handlers/auth_handler.go`):**
```go
func (h *AuthHandler) Register(c fiber.Ctx) error {
	var req entities.RegisterRequest
	if err := c.Bind().Body(&req); err != nil {
		return utils.ErrorResponse(c, fiber.StatusBadRequest, "Failed to POST data", []string{err.Error()})
	}

	if err := h.authService.Register(req); err != nil {
		return utils.ErrorResponse(c, fiber.StatusBadRequest, "Failed to POST data", []string{err.Error()})
	}

	return utils.SuccessResponse(c, fiber.StatusOK, "Succeed to POST data", "Register Succeed")
}
```

---

### 4. Fungsi Utilitas JSON Web Token (`utils/jwt.go`)

Untuk mengamankan endpoint privat serta membedakan hak akses antara pengguna biasa dan administrator, proyek ini mengimplementasikan utilitas JSON Web Token (JWT) pada direktori `utils/jwt.go` menggunakan pustaka `github.com/golang-jwt/jwt/v5`:
- **Struktur `JWTClaims`:** Menyimpan payload identitas pengguna berupa `UserID` (`id`), `Email` (`email`), status peran `IsAdmin` (`is_admin`), serta klaim standar `jwt.RegisteredClaims`.
- **Pembuatan Token (`GenerateToken`):** Dipanggil saat proses login berhasil untuk menghasilkan string token JWT bertanda tangan **HS256** menggunakan kunci rahasia `JWT_SECRET` dengan masa berlaku selama **24 jam** (`time.Now().Add(24 * time.Hour)`).
- **Verifikasi & Parsing Token (`ParseToken`):** Digunakan oleh lapisan *middleware* untuk memvalidasi tanda tangan digital, masa berlaku token, serta mengekstrak data klaim pengguna ke dalam konteks HTTP request.

**Potongan Kode Utilitas JWT (`utils/jwt.go`):**
```go
type JWTClaims struct {
	UserID  uint   `json:"id"`
	Email   string `json:"email"`
	IsAdmin bool   `json:"is_admin"`
	jwt.RegisteredClaims
}

func GenerateToken(userID uint, email string, isAdmin bool) (string, error) {
	claims := JWTClaims{
		UserID:  userID,
		Email:   email,
		IsAdmin: isAdmin,
		RegisteredClaims: jwt.RegisteredClaims{
			ExpiresAt: jwt.NewNumericDate(time.Now().Add(24 * time.Hour)),
			IssuedAt:  jwt.NewNumericDate(time.Now()),
		},
	}

	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString([]byte(os.Getenv("JWT_SECRET")))
}

func ParseToken(tokenString string) (*JWTClaims, error) {
	token, err := jwt.ParseWithClaims(tokenString, &JWTClaims{}, func(token *jwt.Token) (any, error) {
		return []byte(os.Getenv("JWT_SECRET")), nil
	})
	if err != nil {
		return nil, err
	}

	if claims, ok := token.Claims.(*JWTClaims); ok && token.Valid {
		return claims, nil
	}
	return nil, jwt.ErrSignatureInvalid
}
```

---

## Dokumentasi Teknis & Implementasi Kode

Berikut adalah dokumentasi arsitektur dan implementasi kode pada bagian-bagian inti layanan **Backend RESTful API E-Commerce**:

### 1. Implementasi Grouping Routing (`main.go`)

Seluruh konfigurasi routing dikelola secara terpusat pada `main.go` (berperan setara dengan pemetaan *route* pada `httproute.go`) menggunakan **Fiber v3**. Seluruh *endpoint* dikelompokkan di bawah *base path* `/api/v1` dan dipisahkan berdasarkan domain bisnis serta tingkat otorisasinya:

- **Public Routes (`/auth`, `/provcity`, `GET /category`, `GET /product`):** Dapat diakses tanpa token autentikasi untuk keperluan registrasi, login, pengambilan data wilayah Indonesia (Emsifa API), serta melihat daftar kategori dan katalog produk.
- **Protected User Routes (`/user`, `/user/alamat`, `/toko`, `POST/PUT/DELETE /product`, `/trx`):** Dilindungi menggunakan `middlewares.JWTMiddleware` sehingga hanya pengguna yang memiliki token JWT valid yang dapat mengelola data miliknya sendiri.
- **Admin-Only Routes (`POST/PUT/DELETE /category`):** Dilindungi kombinasi berlapis `middlewares.JWTMiddleware` dan `middlewares.AdminMiddleware` agar hanya akun administrator (`is_admin = true`) yang dapat membuat, mengubah, maupun menghapus kategori produk.

```go
	app := fiber.New()
	api := app.Group("/api/v1")
	app.Use("/uploads", static.New("./uploads"))

	// Routes Auth (Public)
	auth := api.Group("/auth")
	auth.Post("/register", authHandler.Register)
	auth.Post("/login", authHandler.Login)

	// Routes User & Alamat (Protected by JWT)
	user := api.Group("/user", middlewares.JWTMiddleware)
	user.Get("/", userHandler.GetMyProfile)
	user.Put("/", userHandler.UpdateProfile)

	alamat := user.Group("/alamat")
	alamat.Get("/", addressHandler.GetMyAddresses)
	alamat.Get("/:id", addressHandler.GetByID)
	alamat.Post("/", addressHandler.Create)
	alamat.Put("/:id", addressHandler.Update)
	alamat.Delete("/:id", addressHandler.Delete)

	// Routes ProvCity (Public - Integrasi Emsifa API)
	provcity := api.Group("/provcity")
	provcity.Get("/listprovincies", provCityHandler.GetListProvinces)
	provcity.Get("/listcities/:prov_id", provCityHandler.GetListCities)
	provcity.Get("/detailprovince/:prov_id", provCityHandler.GetDetailProvince)
	provcity.Get("/detailcity/:city_id", provCityHandler.GetDetailCity)

	// Routes Toko (Protected by JWT)
	toko := api.Group("/toko", middlewares.JWTMiddleware)
	toko.Get("/my", storeHandler.GetMyStore)
	toko.Put("/:id_toko", storeHandler.UpdateStore)
	toko.Get("/:id_toko", storeHandler.GetByID)
	toko.Get("/", storeHandler.GetAll)

	// Routes Category (Public Read, Admin-Only Write)
	category := api.Group("/category")
	category.Get("/", categoryHandler.GetAll)
	category.Get("/:id", middlewares.JWTMiddleware, categoryHandler.GetByID)
	category.Post("/", middlewares.JWTMiddleware, middlewares.AdminMiddleware, categoryHandler.Create)
	category.Put("/:id", middlewares.JWTMiddleware, middlewares.AdminMiddleware, categoryHandler.Update)
	category.Delete("/:id", middlewares.JWTMiddleware, middlewares.AdminMiddleware, categoryHandler.Delete)

	// Routes Product (Public Read, Protected Write)
	product := api.Group("/product")
	product.Get("/", productHandler.GetAll)
	product.Get("/:id", productHandler.GetByID)
	product.Post("/", middlewares.JWTMiddleware, productHandler.Create)
	product.Put("/:id", middlewares.JWTMiddleware, productHandler.Update)
	product.Delete("/:id", middlewares.JWTMiddleware, productHandler.Delete)

	// Routes Transaction (Protected by JWT)
	trx := api.Group("/trx", middlewares.JWTMiddleware)
	trx.Get("/", trxHandler.GetAll)
	trx.Get("/:id", trxHandler.GetByID)
	trx.Post("/", trxHandler.Create)
```

---

### 2. Validasi Duplikasi Database & Registrasi Akun (`services/auth_service.go`)

Pada lapisan layanan autentikasi (`services/auth_service.go`), proses registrasi pengguna baru menerapkan validasi berlapis sebelum data disimpan ke basis data MySQL:
1. **Validasi Kelengkapan Input:** Memastikan kolom wajib (`nama`, `kata_sandi`, dan `no_telp`) terisi.
2. **Pengecekan Duplikasi Database (`FindByPhone` & `FindByEmail`):** Sistem memeriksa apakah `no_telp` atau `email` sudah terdaftar di tabel `users`. Apabila ditemukan duplikasi, layanan mengembalikan pesan *error* spesifik yang akan diterjemahkan menjadi respons HTTP **`400 Bad Request`**.
3. **Enkripsi Kata Sandi & Pembuatan Toko Otomatis:** Kata sandi di-*hash* menggunakan **Bcrypt** (`utils.HashPassword`), kemudian sistem otomatis membuat entitas toko baru (`toko-<nama-user>`) secara transaksional melalui `CreateWithStore`.

```go
func (s *authService) Register(req entities.RegisterRequest) error {
	if req.Name == "" || req.Password == "" || req.Phone == "" {
		return errors.New("nama, kata_sandi, dan no_telp wajib diisi")
	}

	// Pengecekan duplikasi nomor telepon dan email di database
	if _, err := s.userRepo.FindByPhone(req.Phone); err == nil {
		return fmt.Errorf("no_telp %s sudah terdaftar", req.Phone)
	}
	if req.Email != "" {
		if _, err := s.userRepo.FindByEmail(req.Email); err == nil {
			return fmt.Errorf("email %s sudah terdaftar", req.Email)
		}
	}

	hashedPass, err := utils.HashPassword(req.Password)
	if err != nil {
		return err
	}

	user := &entities.User{
		Name:        req.Name,
		Password:    hashedPass,
		Phone:       req.Phone,
		DateOfBirth: req.DateOfBirth,
		Gender:      req.Gender,
		About:       req.About,
		Job:         req.Job,
		Email:       req.Email,
		ProvinceID:  req.ProvinceID,
		CityID:      req.CityID,
		IsAdmin:     false,
	}

	// Pembuatan toko otomatis saat user berhasil registrasi
	storeName := "toko-" + strings.ToLower(strings.ReplaceAll(req.Name, " ", "-"))
	store := &entities.Store{
		StoreName: storeName,
	}

	return s.userRepo.CreateWithStore(user, store)
}
```

---

### 3. Penanganan Error Status 400 pada Proses Registrasi (`handlers/auth_handler.go`)

Pada lapisan *handler* (`handlers/auth_handler.go`), fungsi `Register` menangani validasi *request* dan mengembalikan respons error yang konsisten melalui utilitas `utils.ErrorResponse`:
- Apabila *parsing* JSON gagal (`c.Bind().Body(&req)`), sistem mengembalikan status HTTP **`400 Bad Request`** (`fiber.StatusBadRequest`).
- Apabila `h.authService.Register(req)` mengembalikan *error* (baik karena input wajib kosong maupun duplikasi `no_telp` / `email`), *handler* menangkap *error* tersebut dan mengembalikan status HTTP **`400 Bad Request`** beserta detail pesan kegagalannya.

```go
func (h *AuthHandler) Register(c fiber.Ctx) error {
	var req entities.RegisterRequest
	if err := c.Bind().Body(&req); err != nil {
		return utils.ErrorResponse(c, fiber.StatusBadRequest, "Failed to POST data", []string{err.Error()})
	}

	if err := h.authService.Register(req); err != nil {
		return utils.ErrorResponse(c, fiber.StatusBadRequest, "Failed to POST data", []string{err.Error()})
	}

	return utils.SuccessResponse(c, fiber.StatusOK, "Succeed to POST data", "Register Succeed")
}
```

---

### 4. Fungsi Utilitas JSON Web Token (`utils/jwt.go`)

Untuk mengamankan *endpoint* privat dan membedakan peran pengguna biasa dengan administrator, utilitas JWT diimplementasikan pada file `utils/jwt.go` (setara dengan `/utils/jwt.go`) menggunakan pustaka `github.com/golang-jwt/jwt/v5`:
- **`GenerateToken`:** Menghasilkan token JWT bertanda tangan **HS256** menggunakan `JWT_SECRET` dengan muatan klaim `UserID`, `Email`, `IsAdmin`, dan masa berlaku **24 jam**.
- **`ParseToken`:** Memvalidasi tanda tangan digital serta masa berlaku token yang dikirimkan klien melalui header `Authorization: Bearer <token>`, lalu mengekstrak klaim identitas pengguna untuk digunakan oleh *middleware*.

```go
type JWTClaims struct {
	UserID  uint   `json:"id"`
	Email   string `json:"email"`
	IsAdmin bool   `json:"is_admin"`
	jwt.RegisteredClaims
}

func GenerateToken(userID uint, email string, isAdmin bool) (string, error) {
	claims := JWTClaims{
		UserID:  userID,
		Email:   email,
		IsAdmin: isAdmin,
		RegisteredClaims: jwt.RegisteredClaims{
			ExpiresAt: jwt.NewNumericDate(time.Now().Add(24 * time.Hour)),
			IssuedAt:  jwt.NewNumericDate(time.Now()),
		},
	}

	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString([]byte(os.Getenv("JWT_SECRET")))
}

func ParseToken(tokenString string) (*JWTClaims, error) {
	token, err := jwt.ParseWithClaims(tokenString, &JWTClaims{}, func(token *jwt.Token) (any, error) {
		return []byte(os.Getenv("JWT_SECRET")), nil
	})
	if err != nil {
		return nil, err
	}

	if claims, ok := token.Claims.(*JWTClaims); ok && token.Valid {
		return claims, nil
	}
	return nil, jwt.ErrSignatureInvalid
}
```

---

### 5. Integrasi Modul Wilayah `provcity` dengan Emsifa API (`services/provcity_service.go`)

Modul wilayah (`provcity`) bertugas menyediakan data daftar serta detail provinsi dan kota/kabupaten di Indonesia dengan mengonsumsi API publik eksternal dari **Emsifa** (`https://www.emsifa.com/api-wilayah-indonesia/api`) menggunakan pustaka standar `net/http` dan `encoding/json`:
- **`GetListProvinces` & `GetListCities`:** Mengambil daftar seluruh provinsi (`/provinces.json`) dan daftar kota/kabupaten berdasarkan ID provinsi (`/regencies/{prov_id}.json`).
- **`GetDetailProvince` & `GetDetailCity`:** Mengambil detail satu provinsi (`/province/{prov_id}.json`) dan satu kota/kabupaten (`/regency/{city_id}.json`), yang juga digunakan oleh layanan `AuthService` dan `UserService` untuk melengkapi objek profil pengguna saat login maupun melihat profil.

```go
type provCityService struct {
	baseURL string
}

func NewProvCityService() ProvCityService {
	return &provCityService{
		baseURL: "[https://www.emsifa.com/api-wilayah-indonesia/api](https://www.emsifa.com/api-wilayah-indonesia/api)",
	}
}

func (s *provCityService) GetListProvinces() ([]entities.ProvinceResponse, error) {
	resp, err := http.Get(fmt.Sprintf("%s/provinces.json", s.baseURL))
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()

	var result []entities.ProvinceResponse
	if err := json.NewDecoder(resp.Body).Decode(&result); err != nil {
		return nil, err
	}
	return result, nil
}

func (s *provCityService) GetListCities(provID string) ([]entities.CityResponse, error) {
	resp, err := http.Get(fmt.Sprintf("%s/regencies/%s.json", s.baseURL, provID))
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()

	var result []entities.CityResponse
	if err := json.NewDecoder(resp.Body).Decode(&result); err != nil {
		return nil, err
	}
	return result, nil
}
```

## Author

**Muhammad Rendyansyah Dwi Anggara**
