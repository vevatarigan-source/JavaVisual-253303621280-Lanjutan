# Character Manager FX v0.7 — Kelompok 8

Migrasi Character Manager dari Swing (v0.6) ke JavaFX + FXML (v0.7).
Mata Kuliah Java Visual (SIH-6406) · UNPRI Prodi Sistem Informasi.

## Anggota dan Peran
| Nama | NIM | Peran | Username GitHub | Branch |
|------|-----|-------|-----------------|--------|
| Veva Tarigan | 253303621280 | Model Manager      | vevatarigan-source | feature/model |
| Abil Febrian Panggabean | 253303621266 | View Manager       | abilgaming01811-oss | feature/view |
| Natanael Lata Saro Agassi Zebua | 253303621260 | Controller Manager | natanaelzebua | feature/controller |

## Teknologi
Java 17 · JavaFX 21 · Maven · Scene Builder · VS Code

## Cara Menjalankan
    git clone https://github.com/natanaelzebua/character-manager-fx-kelompok-8.git
    cd character-manager-fx-kelompok-8
    mvn javafx:run

## Struktur Project
```text
character-manager-fx-kelompok-8/
├── Screenshot/
│   ├── 01-kosong.png
│   ├── 02-data.png
│   ├── 03-error.png
│   └── 04-scene-builder.png
├── src/
│   ├── main/
│   │   ├── java/com/unpri/charactermanager/
│   │   │   ├── model/
│   │   │   │   ├── Character.java
│   │   │   │   ├── CharacterManager.java
│   │   │   │   └── CharacterType.java
│   │   │   ├── view/
│   │   │   │   └── CharacterController.java
│   │   │   └── CharacterManagerApp.java
│   │   └── resources/com/unpri/charactermanager/view/
│   │       └── CharacterView.fxml
│   └── test/
│       └── java/com/unpri/charactermanager/
│           └── ModelCheck.java
├── target/
├── .gitignore
├── CONTRACT.md
├── pom.xml
└── README.md
```

## Alur MVC (tombol Simpan)
View (klik Simpan) -> Controller.handleSave() -> Model.addCharacter()
-> Controller.refreshList() -> View (kartu dan bar status diperbarui)

## Screenshot
![Aplikasi kosong](Screenshot/01-kosong.png)
![Aplikasi berisi data](Screenshot/02-data.png)
![Pesan error validasi](Screenshot/03-error.png)
![Scene Builder](Screenshot/04-scene-builder.png)

## Bukti Model Bersih
Perintah: grep -rn "javafx\|javax.swing" src/main/java/com/unpri/charactermanager/model
Hasil: (kosong)

## Tabel Uji
| No | Input | Hasil diharapkan | Hasil nyata | Lapisan yang menangkap |
|----|-------|------------------|-------------|------------------------|
| 1  | Nama kosong (`"   "`) | Pesan `"Nama wajib diisi"` | Sesuai harapan | Controller |
| 2  | Level 0 | Pesan level tidak valid (`"Level harus 1-99"`) | Sesuai harapan | Model |
| 3  | Level 100 (di atas batas maksimal) | Pesan level tidak valid (`"Level harus 1-99"`) | Sesuai harapan | Model |
| 4  | Level bukan angka (`"abc"`) | Pesan `"Level harus berupa angka"` | Sesuai harapan | Controller |
| 5  | Nama kurang dari 3 karakter (`"Al"`) | Pesan `"Nama harus 3-20 karakter"` | Sesuai harapan | Controller |
| 6  | Nama mengandung angka/simbol (`"Arjuna123"`) | Pesan `"Nama hanya huruf dan spasi"` | Sesuai harapan | Controller |
| 7  | Nama duplikat beda huruf kapital (`"arjuna"`) | Pesan `"Nama sudah dipakai"` | Sesuai harapan | Controller & Model |
| 8  | Role `MAGE` dengan Level 65 (> 60) | Pesan `"Level MAGE maksimal 60"` | Sesuai harapan | Model |
| 9  | Input valid (`"Gatotkaca"`, `WARRIOR`, Level `10`) | Karakter tersimpan, kartu tampil (`HP:200 \| ATK:60`), pesan `"Tersimpan: Gatotkaca"` | Sesuai harapan | Controller & Model |
| 10 | Centang filter `"Tampilkan hanya MAGE"` & klik tombol **Reset** | Daftar kartu hanya menampilkan `MAGE` dan form kembali kosong tanpa pesan error | Sesuai harapan | Controller |

## Kolaborasi Git
- Merge strategy: Merge commit
- Pull Request yang sudah merged:
  - PR #1 feat(model): https://github.com/natanaelzebua/character-manager-fx-kelompok-8/pull/2
  - PR #2 feat(view): https://github.com/natanaelzebua/character-manager-fx-kelompok-8/pull/3
  - PR #3 feat(controller): https://github.com/natanaelzebua/character-manager-fx-kelompok-8/pull/4

## Pembagian Kerja (jika kelompok 2 orang, tulis perangkapan peran)
Kelompok 8 beranggotakan 3 orang sehingga tidak ada perangkapan peran. Setiap anggota mengerjakan bagiannya secara terpisah sesuai arsitektur MVC:
- **Veva Tarigan (Model Manager — `feature/model`):** Menyalin dan menjaga keutuhan logika inti pada `Character.java`, `CharacterType.java`, dan `CharacterManager.java` dari versi v0.6 tanpa ketergantungan GUI.
- **Abil Febrian Panggabean (View Manager — `feature/view`):** Merancang antarmuka `CharacterView.fxml` menggunakan Scene Builder sesuai `CONTRACT.md` serta mendokumentasikan screenshot aplikasi.
- **Natanael Lata Saro Agassi Zebua (Controller Manager — `feature/controller`):** Mengonfigurasi `pom.xml`, membuat kelas utama `CharacterManagerApp.java`, serta mengimplementasikan validasi input dan penghubung event pada `CharacterController.java`.

## Analisis Individu (Google Docs, Bagian E di AP22)
- Veva Tarigan: https://docs.google.com/document/d/13nFcGrRQUrnZZjJRaP97O-upmGwECqh5/edit?usp=drivesdk&ouid=110964891486795678196&rtpof=true&sd=true
- Abil Febrian Panggabean: https://docs.google.com/document/d/1JdWUNX3-Ro1jO7LlnJvMiJJ1_WYJhwrd/edit?usp=drivesdk&ouid=106891133427968908010&rtpof=true&sd=true
- Natanael Lata Saro Agassi Zebua: https://docs.google.com/document/d/1x27iC1e1NhenS_b1O3FV8P4g6V31qK0L/edit?usp=drive_link&ouid=114985403171917953493&rtpof=true&sd=true