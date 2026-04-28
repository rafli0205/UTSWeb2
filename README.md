# Identitas

**Nama** : Rafli Dhiya Fadhaly\
**NIM** : 312410251\
**Kelas** : I241B\
**Dosen** : Agung Nugroho, S.Kom., M.Kom.\
**Mata Kuliah** : Pemrograman Web 2

# Eksperimen Cross-Site Scripting (XSS) pada Form Komentar Sederhana dengan PHP

Repository ini berisi kode sumber eksperimen sederhana untuk memahami bagaimana serangan Cross-Site Scripting (XSS) dapat terjadi pada fitur form komentar di aplikasi web berbasis PHP, serta bagaimana cara mencegahnya menggunakan teknik output encoding.

Eksperimen ini dibuat sebagai bagian dari tugas UTS mata kuliah Pemrograman Web. Fokus utama eksperimen adalah:
- Membangun form komentar sederhana.
- Menunjukkan bagaimana input berbahaya dapat dieksekusi sebagai JavaScript (XSS) pada versi yang rentan.
- Menerapkan pencegahan XSS menggunakan fungsi `htmlspecialchars()` di PHP.
- Membandingkan perilaku aplikasi sebelum dan sesudah perbaikan.

## Prasyarat

Sebelum menjalankan kode di repository ini, pastikan:

- Sudah menginstall web server dengan PHP, misalnya:
  - XAMPP, Laragon, atau
  - PHP CLI (agar bisa menggunakan `php -S`).
- Memiliki browser (Chrome, Firefox, Edge, dll).

## Cara Menjalankan dengan XAMPP

1. Clone atau download repository ini:
   - Via Git:
     ```bash
     git clone https://github.com/USERNAME/uts-pemweb-xss-comment-php.git
     ```
   - Atau download ZIP lalu extract.

2. Pindahkan folder hasil clone/extract ke dalam folder `htdocs` XAMPP.

3. Jalankan Apache melalui XAMPP Control Panel.

4. Buka browser dan akses:
   - Versi rentan:
     ```
     http://localhost/uts/komentar_vulnerable.php
     ```
   - Versi aman:
     ```
     http://localhost/uts/komentar_secure.php
     ```

## Cara Menjalankan dengan `php -S` (opsional)

Jika kamu punya PHP CLI terinstall:

1. Buka terminal / command prompt di folder repository:
   ```bash
   cd uts-pemweb-xss-comment-php
   php -S localhost:8000
   ```

2. Buka browser dan akses:
   - Versi rentan: `http://localhost:8000/komentar_vulnerable.php`
   - Versi aman: `http://localhost:8000/komentar_secure.php`

---

## File: komentar_vulnerable.php (Versi Rentan XSS)

File ini berisi implementasi form komentar yang **sengaja dibuat rentan** terhadap serangan XSS. Komentar pengguna disimpan di session dan ditampilkan kembali tanpa proses sanitasi atau encoding.

```php
<?php
session_start();

// Inisialisasi array komentar di session agar data tidak hilang setiap reload
if (!isset($_SESSION['komentar_list'])) {
    $_SESSION['komentar_list'] = [];
}

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $nama = $_POST['nama'] ?? '';
    $komentar = $_POST['komentar'] ?? '';

    // Simpan komentar baru ke session (tanpa validasi atau filter khusus)
    $_SESSION['komentar_list'][] = [
        'nama' => $nama,
        'komentar' => $komentar
    ];
}

$komentar_list = $_SESSION['komentar_list'];
?>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Form Komentar (Rentan XSS)</title>
</head>
<body>
    <h1>Form Komentar (Versi Rentan)</h1>
    <p>Halaman ini sengaja dibuat tanpa pencegahan XSS untuk keperluan eksperimen.</p>

    <form method="post">
        <label>Nama:</label><br>
        <input type="text" name="nama" required><br><br>

        <label>Komentar:</label><br>
        <textarea name="komentar" rows="4" cols="40" required></textarea><br><br>

        <button type="submit">Kirim</button>
    </form>

    <h2>Daftar Komentar</h2>
    <?php if (empty($komentar_list)): ?>
        <p>Belum ada komentar.</p>
    <?php else: ?>
        <?php foreach ($komentar_list as $k): ?>
            <p>
                <strong><?php echo $k['nama']; ?>:</strong>
                <?php // VULNERABLE: menampilkan komentar tanpa sanitasi ?>
                <?php echo $k['komentar']; ?>
            </p>
        <?php endforeach; ?>
    <?php endif; ?>
</body>
</html>
```

### Cara Menguji Serangan XSS pada `komentar_vulnerable.php`

1. Akses `komentar_vulnerable.php` di browser.
2. Isi form dengan data berikut:
   - **Nama**: `Attacker` (atau bebas)
   - **Komentar**:
     ```html
     <script>alert('XSS berhasil');</script>
     ```
3. Klik tombol **Kirim**.

Jika halaman ini benar-benar rentan XSS, maka setelah dikirim akan muncul pop-up alert dengan teks `XSS berhasil`. Ini menunjukkan bahwa kode JavaScript yang dimasukkan di kolom komentar telah dieksekusi oleh browser.

4. Ambil screenshot tampilan ketika pop-up muncul, lalu simpan sebagai:
   - `<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8dc72784-373e-462f-a6e8-73975adda1d6" />
`

---

## File: komentar_secure.php (Versi Aman dari XSS)

File ini merupakan perbaikan dari versi rentan. Perbedaannya adalah pada saat menampilkan kembali nama dan komentar, data pengguna diproses menggunakan fungsi `htmlspecialchars()` sehingga karakter berbahaya di-encode menjadi entity HTML.

```php
<?php
session_start();

if (!isset($_SESSION['komentar_list_secure'])) {
    $_SESSION['komentar_list_secure'] = [];
}

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $nama = $_POST['nama'] ?? '';
    $komentar = $_POST['komentar'] ?? '';

    $_SESSION['komentar_list_secure'][] = [
        'nama' => $nama,
        'komentar' => $komentar
    ];
}

$komentar_list = $_SESSION['komentar_list_secure'];
?>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Form Komentar (Aman dari XSS)</title>
</head>
<body>
    <h1>Form Komentar (Versi Aman)</h1>
    <p>Halaman ini sudah menerapkan output encoding untuk mencegah eksekusi skrip berbahaya.</p>

    <form method="post">
        <label>Nama:</label><br>
        <input type="text" name="nama" required><br><br>

        <label>Komentar:</label><br>
        <textarea name="komentar" rows="4" cols="40" required></textarea><br><br>

        <button type="submit">Kirim</button>
    </form>

    <h2>Daftar Komentar</h2>
    <?php if (empty($komentar_list)): ?>
        <p>Belum ada komentar.</p>
    <?php else: ?>
        <?php foreach ($komentar_list as $k): ?>
            <p>
                <strong>
                    <?php echo htmlspecialchars($k['nama'], ENT_QUOTES, 'UTF-8'); ?>:
                </strong>
                <?php echo htmlspecialchars($k['komentar'], ENT_QUOTES, 'UTF-8'); ?>
            </p>
        <?php endforeach; ?>
    <?php endif; ?>
</body>
</html>
```

### Cara Menguji Pencegahan XSS pada `komentar_secure.php`

1. Akses `komentar_secure.php` di browser.
2. Gunakan input yang sama seperti pada pengujian versi rentan:
   - **Nama**: `Attacker`
   - **Komentar**:
     ```html
     <script>alert('XSS berhasil');</script>
     ```
3. Klik tombol **Kirim**.

Pada versi ini, tidak akan muncul pop-up alert. Sebagai gantinya, teks `<script>alert('XSS berhasil');</script>` akan tampil apa adanya sebagai teks biasa di daftar komentar. Hal ini terjadi karena karakter `<` dan `>` sudah di-encode menjadi entity HTML, sehingga browser tidak lagi menganggapnya sebagai tag `<script>`.

4. Ambil screenshot tampilan daftar komentar (tanpa pop-up), lalu simpan sebagai:
   - `<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d919742f-6538-42be-8a7b-03a179e849a7" />
`

---

## Hasil dan Analisis Singkat

- Pada `komentar_vulnerable.php`, input pengguna ditampilkan langsung tanpa proses encoding sehingga payload `<script>...</script>` dieksekusi sebagai JavaScript. Kondisi ini menunjukkan adanya kerentanan XSS.
- Pada `komentar_secure.php`, fungsi `htmlspecialchars()` digunakan untuk mengubah karakter berbahaya menjadi entity HTML. Akibatnya, payload XSS hanya tampil sebagai teks biasa dan tidak dieksekusi.
- Perbandingan kedua versi ini menunjukkan bahwa teknik output encoding sederhana di level tampilan sudah dapat secara signifikan mengurangi risiko serangan Cross-Site Scripting (XSS).

---

## Catatan

Kode di repository ini dibuat khusus untuk tujuan edukasi dan eksperimen keamanan web. Jangan meng-deploy versi rentan (`komentar_vulnerable.php`) ke lingkungan produksi.

Untuk pembahasan teori XSS dan best practice pencegahan yang lebih lengkap, silakan merujuk ke:
- OWASP – Cross Site Scripting (XSS)  
- OWASP Cheat Sheet Series – Cross Site Scripting Prevention  
- Dokumentasi PHP `htmlspecialchars()`
