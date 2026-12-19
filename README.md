# Transliterasi Aksara Lontara BugisA (ANSI) ke Unicode

Alat web ringan berbasis satu file HTML untuk mengonversi teks Aksara Lontara berformat **ANSI/legacy (Font BugisA)** menjadi teks **Unicode standar (`U+1A00`–`U+1A1F`)** secara *real-time* langsung di browser.

## Demo Langsung
Buka aplikasi di sini:  
`https://USERNAME-ANDA.github.io/lontara-bugisa-converter/`

## Latar Belakang
Font lama seperti **BugisA (ANSI)** menggunakan prinsip pengetikan *visual*—vokal *e-taling* (`e`) diketik sebelum konsonan karena tampil di sebelah kiri. Sebaliknya, standar **Unicode** menggunakan urutan *fonetik* (konsonan dulu baru vokal), sehingga teks lama sering rusak atau menjadi abjad acak jika disalin ke aplikasi modern, mesin pencari, atau Wikipedia.

Aplikasi ini menjembatani perbedaan tersebut secara otomatis tanpa perlu mengubah kebiasaan ketik lama.

## Fitur Utama
- **Konversi *Real-time*:** Ketik atau tempel teks BugisA (ANSI) dan langsung dapatkan hasil Unicode yang valid.
- **Penukaran Otomatis *E-taling* (`e`):**
  - `poel` → **`ᨄᨚᨒᨙ`** (*e-taling* sebelum konsonan otomatis dipindahkan ke belakang konsonan dalam data Unicode agar tampil rapi).
  - `pole` → **`ᨄᨚᨒᨕᨙ`** (*e-taling* di akhir kata atau tanpa konsonan di depannya otomatis menjadi vokal mandiri `ᨕᨙ`).
- **Dukungan Font BugisA Lokal:** Muat file `.ttf` / `.otf` BugisA dari perangkat Anda langsung melalui tombol **Muat Font** di kolom input.
- **Toggle Tampilan:** Beralih cepat antara mode tampilan aksara BugisA dan teks Latin ANSI mentah.
- **Tabel Referensi Interaktif:** Klik karakter pada tabel panduan untuk menyisipkannya langsung ke kolom input.
- **Tanpa Instalasi & Gratis:** Berjalan 100% di sisi klien (*client-side*), tidak mengirim data ke server mana pun.

## Pemetaan Khusus BugisA → Unicode

| Tombol BugisA (ANSI) | Karakter Unicode | Kode | Keterangan |
| :---: | :---: | :---: | :--- |
| `G` | `ᨂ` | `U+1A02` | NGA |
| `K` | `ᨃ` | `U+1A03` | NGKA |
| `P` | `ᨇ` | `U+1A07` | MPA |
| `R` | `ᨋ` | `U+1A0B` | NRA |
| `N` | `ᨎ` | `U+1A0E` | NYA |
| `C` | `ᨏ` | `U+1A0F` | NYCA |
| `w` | `ᨓ` | `U+1A13` | WA |
| `E` | `ᨛ` | `U+1A1B` | Vokal Ae (Pepet) |
| `.` | `᨞` | `U+1A1E` | Pallawa *(tidak ada `᨟` di BugisA)* |

## Contoh Penggunaan

| Input BugisA (ANSI) | Output Unicode | Bacaan |
| :--- | :--- | :--- |
| `poel` | `ᨄᨚᨒᨙ` | polé |
| `pole` | `ᨄᨚᨒᨕᨙ` | polaé |
| `eN` | `ᨎᨙ` | nyé |
| `eR` | `ᨋᨙ` | nré |
| `ek eN eR.` | `ᨀᨙ ᨎᨙ ᨋᨙ᨞` | ké nyé nré. |

## Cara Menjalankan di Komputer Sendiri
1. Unduh atau *clone* repository ini.
2. Buka file **`index.html`** langsung menggunakan browser modern (Chrome, Firefox, Edge, Safari).
3. *(Opsional)* Klik **Muat Font (.ttf/.otf)** di header kolom input untuk memilih file `BugisA.ttf` dari perangkat Anda.

## Lisensi
Bebas digunakan, dimodifikasi, dan dibagikan untuk keperluan
