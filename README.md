# TP19 — Character Manager v0.8 Sprint-8
## Event Handling, Filtering, dan Mini-Challenge

---

 Deskripsi Project

Character Manager v0.8 merupakan pengembangan aplikasi Character Manager berbasis JavaFX. Pada versi ini, aplikasi dikembangkan dengan menerapkan berbagai jenis event handling agar interaksi pengguna dapat berjalan dengan baik.

Pengembangan berfokus pada penggunaan `ActionEvent`, `MouseEvent`, `KeyEvent`, dan `ChangeListener`.

Fitur yang dikembangkan meliputi:

1. Counter jumlah karakter pada kolom nama.
2. Validasi nama secara langsung.
3. Hover dan pemilihan kartu karakter.
4. Pembatalan pemilihan kartu.
5. Shortcut keyboard menggunakan tombol ESC.
6. Filter karakter berdasarkan role.
7. Menampilkan jumlah karakter yang sesuai filter.
8. Klik ganda untuk menyalin nama karakter.
9. Menghapus karakter yang dipilih.
10. Perilaku tambahan hasil pengembangan sendiri.

## 2. Struktur Project

```text
CharacterManagerFX/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/unpri/charactermanager/
│       │       │
│       │       ├── Main.java
│       │       │
│       │       ├── model/
│       │       │   ├── Character.java
│       │       │   ├── CharacterType.java
│       │       │   └── CharacterManager.java
│       │       │
│       │       └── view/
│       │           └── CharacterController.java
│       │
│       └── resources/
│           └── com/unpri/charactermanager/
│               └── view/
│                   └── CharacterView.fxml
│
├── screenshots/
│   ├── counter-aktif.png
│   ├── kartu-hover.png
│   ├── kartu-terpilih.png
│   └── filter-aktif.png
│
├── pom.xml
└── README.md
```

### Counter Nama dan Validasi

Pada kolom nama (`nameField`) diterapkan `ChangeListener` pada `textProperty()`.

Fungsinya:
- Menampilkan jumlah karakter dalam format `n/20`.
- Memperbarui counter ketika pengguna mengetik.
- Menonaktifkan tombol Simpan ketika nama kosong.
- Menghapus pesan error ketika pengguna mulai memperbaiki input.
- Membantu pengguna mengetahui batas maksimal nama.

Method yang berkaitan:
- `resetForm()`
- `handleSave()`
- `handleNameKey()`

### Hover dan Pemilihan Kartu

Setiap kartu karakter memiliki tiga event mouse:

- `setOnMouseEntered`: memberikan efek ketika mouse berada di atas kartu.
- `setOnMouseExited`: mengembalikan tampilan kartu setelah mouse keluar.
- `setOnMouseClicked`: menangani pemilihan dan pembatalan pemilihan kartu.

Hover tidak boleh mengubah warna kartu yang sedang dipilih.

### 3.4 Filter Role

Filter digunakan untuk menampilkan karakter berdasarkan jenis role.

Pencarian karakter menggunakan method `findByType()` dari `CharacterManager`.

Controller bertugas menerima pilihan filter dan menampilkan hasilnya, sedangkan proses pencarian tetap menjadi tanggung jawab Model.

Header menampilkan jumlah karakter yang ditemukan dibandingkan jumlah keseluruhan, dengan format:

`n dari total`

### Klik Ganda pada Kartu

Ketika pengguna melakukan klik ganda pada kartu karakter:
- Nama karakter disalin ke `nameField`.
- Fokus dipindahkan ke kolom nama.
- Pemilihan kartu tetap berjalan dengan benar.

### Tombol Hapus

Tombol Hapus hanya aktif ketika terdapat kartu yang dipilih.

Ketika tombol ditekan:
1. Controller mendapatkan nama karakter yang dipilih.
2. Controller memanggil `removeCharacter(String)` dari Model.
3. Model melakukan penghapusan karakter.
4. Tampilan diperbarui sesuai data terbaru.

Controller tidak menghapus data secara langsung dari list.

### Perilaku Tambahan

**Nama perilaku:** [Isi dengan fitur tambahan buatan sendiri]

**Deskripsi:**

[Contoh: Ketika pengguna memilih kartu karakter, aplikasi menampilkan informasi role dan level karakter pada bagian status.]

**Event yang digunakan:** [Isi jenis event]

**Node yang terlibat:** [Isi nama komponen]

**Method:** [Isi nama method]

**Pembagian tanggung jawab:**
- View: Menyediakan komponen tampilan.
- Controller: Menangani event dan mengatur interaksi.
- Model: Menyediakan serta mengelola data karakter.

---

## Screenshot

Counter Nama Aktif
![alt text](<Counter Nama Aktif.png>)

Kartu dalam Kondisi Hover
![alt text](<Kartu dalam Kondisi Hover.png>)

Kartu Terpilih dan Status Detail
![alt text](<Kartu Terpilih dan Detail Status.png>)

Filter Aktif
![alt text](<Filter Role Aktif (n dari total).png>)

---

## Peta Handler Aplikasi

Tabel berikut menjelaskan hubungan antara event, node, cara registrasi, dan method yang digunakan.

| No. | Event | Node | Cara Mendaftar | Method |
|---|---|---|---|---|
| 1 | ActionEvent | saveButton | FXML / setOnAction | handleSave() |
| 2 | KeyEvent | nameField | FXML onKeyPressed | handleNameKey() |
| 3 | ChangeListener | nameField | textProperty().addListener() | Listener counter |
| 4 | MouseEvent | Kartu karakter | setOnMouseEntered | Handler hover |
| 5 | MouseEvent | Kartu karakter | setOnMouseExited | Handler hover keluar |
| 6 | MouseEvent | Kartu karakter | setOnMouseClicked | Handler pemilihan |
| 7 | ActionEvent | filterCombo | FXML / setOnAction | handleFilter() |
| 8 | MouseEvent | Kartu karakter | setOnMouseClicked | Handler klik ganda |
| 9 | ActionEvent | deleteButton | FXML / setOnAction | Handler hapus |



---

## Pembagian Tanggung Jawab

### View / FXML
Bertanggung jawab menyediakan komponen antarmuka, seperti:
- TextField.
- Button.
- ComboBox.
- Label.
- Kartu karakter.

### Controller
Bertanggung jawab menangani interaksi pengguna, seperti:
- Menerima event.
- Mengatur perubahan tampilan.
- Menangani pemilihan karakter.
- Menghubungkan interaksi dengan Model.

Controller tidak bertanggung jawab menyimpan aturan bisnis atau memanipulasi list data secara langsung.

### Model
Bertanggung jawab mengelola data dan aturan bisnis, seperti:
- Menambahkan karakter.
- Mencari karakter berdasarkan nama.
- Mencari karakter berdasarkan role menggunakan `findByType()`.
- Menghapus karakter menggunakan `removeCharacter(String)`.
- Menyediakan daftar karakter.

---
**Nama:** Veva Tarigan 
**NIM:** 253303621280 
**Program Studi:** Sistem Informasi  
**Link Google Docs:**

[https://docs.google.com/document/d/1vEU7O_ezIjTyCaH156-45kIuJxeDPzRIZs1wQY7SjM0/edit?usp=drive_link]

---

