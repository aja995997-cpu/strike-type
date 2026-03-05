# TypeStrike

**TypeStrike** adalah game mengetik cepat dengan nuansa futuristik dan elemen “boss fight” yang menantang. Pemain menembak kata-kata yang muncul di layar dengan mengetik huruf yang benar, mengumpulkan poin, dan mengaktifkan skill khusus. Game ini dibuat menggunakan **Vue 3**, **TailwindCSS**, dan menggunakan **Google Fonts** via CDN untuk tampilan retro-futuristic.

---

## 🔹 Fitur Utama

* Mode **Campaign**: Level 1–5 dengan kesulitan meningkat.
* Mode **Endless**: Gelombang kata tanpa batas, semakin cepat dan sulit.
* Mekanisme **boss fight** dengan kata-kata khusus.
* Animasi visual menakjubkan: partikel, shockwave, efek glitch, dan confetti.
* Skill **Neural Surge** untuk membersihkan layar dari semua kata.
* Sistem skor dan peringkat level.
* Efek audio prosedural untuk aksi menembak, ledakan, dan boss.

---

## 🔹 Teknologi

* **Vue 3** – reaktifitas UI dan manajemen state.
* **TailwindCSS** – styling dan animasi.
* **Canvas API** – animasi bintang, peluru, partikel, dan confetti.
* **Web Audio API** – efek suara procedural dan file audio opsional.
* **Google Fonts (Orbitron)** – font futuristik via CDN.

> ⚠️ Game membutuhkan **koneksi internet** agar **Vue, TailwindCSS, dan Google Fonts** bisa dimuat dari CDN. Tanpa internet, game tidak akan menampilkan font dan styling dengan benar.

---

## 🔹 Cara Menjalankan

1. **Clone repository** atau download file HTML.
2. Buka `index.html` di browser modern.
3. Pastikan tersambung internet untuk memuat semua CDN.

---

## 🔹 Kontrol

* Ketik kata yang muncul di **bubble** untuk menembaknya.
* **Enter** – aktifkan skill “Neural Surge” jika siap.
* **Pause** – klik tombol di kanan atas untuk menjeda permainan.

---

## 🔹 Struktur File

* `index.html` – seluruh game (HTML, JS, CSS).
* `explode.wav`, `boss-hit.wav`, `boss-explode.wav` – file audio opsional.
* Semua dependensi utama dimuat via CDN.

---

## 🔹 Catatan Developer

* Semua kata dan level disimpan di array JavaScript, mudah untuk dimodifikasi.
* Animasi dan partikel di-render di `<canvas>` untuk performa maksimal.
* Audio dapat diganti dengan file lokal atau tetap menggunakan suara procedural.
* Menggunakan state Vue untuk bubble, boss, skor, dan UI interaktif.

---

## 🔹 Lisensi

Open-source. Bebas untuk dipelajari, dimodifikasi, dan dibagikan dengan kredit.
