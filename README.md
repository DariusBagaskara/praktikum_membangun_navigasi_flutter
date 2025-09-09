# Laporan Praktikum Navigasi dan Rute Flutter

---

## Nama: Darius Bagaskara Josandro Ahar
## NIM: 362458302074

---

### 1. Pengiriman Data ke Halaman Berikutnya

mengirim data ke halaman berikutnya, melakukan memodifikasi pemanggilan `Navigator` untuk menyertakan `arguments`.

**Kode:**
```dart
Navigator.pushNamed(context, '/item', arguments: item);
```

---

### 2. Membaca Data di Halaman Item

Di `ItemPage`, saya menggunakan `ModalRoute` untuk mendapatkan data `Item` yang dikirim dari halaman sebelumnya.

**Kode:**
```dart
final itemArgs = ModalRoute.of(context)!.settings.arguments as Item;
```

---

### 3. Penambahan Atribut Produk

Saya memperbarui model `Item` untuk menyertakan `photo`, `stock`, dan `rating`.

![assets/images/1.1.png](assets/images/1.1.png)

### 4. Tampilan GridView

Tampilan daftar produk diubah menjadi `GridView` untuk tata letak seperti marketplace.

**Screenshot Tampilan Utama:**
![assets/images/hasil.png](assets/images/hasil.png)

### 5. Implementasi Hero Widget

Saya menggunakan `Hero` widget untuk animasi transisi gambar yang halus dari halaman utama ke halaman detail item.

**Screenshot Animasi Hero:**
![Animasi Hero](![alt text](assets/images/image-1.png))

### 6. Memecah Widget

Untuk meningkatkan keterbacaan dan pemeliharaan kode, saya memecah widget kartu item menjadi widget `ItemCard` yang terpisah.

### 7. Footer Aplikasi

Saya menambahkan `BottomAppBar` yang berisi nama dan NIM saya sebagai footer aplikasi.

**Screenshot Halaman Detail:**
![assets/images/nama.png](assets/images/nama.png)