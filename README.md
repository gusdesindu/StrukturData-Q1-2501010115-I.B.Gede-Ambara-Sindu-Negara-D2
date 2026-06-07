# Struktur Data dan Analisis Kompleksitas Waktu/Ruang

## 1. Karakteristik Memori dan Akses Data

### Mengapa Array Memiliki Akses O(1)?

Array menyimpan elemen-elemen pada lokasi memori yang **kontinu (berurutan)**. Karena setiap elemen memiliki ukuran yang sama, alamat suatu elemen dapat dihitung secara langsung menggunakan indeksnya.

Rumus perhitungan alamat:

```text
Alamat Elemen = Alamat Awal + (Indeks × Ukuran Elemen)
```

Karena alamat dapat dihitung secara langsung tanpa menelusuri elemen lain, proses akses data pada array memiliki kompleksitas waktu **O(1)** (konstan).

### Mengapa Singly Linked List Memiliki Akses O(n)?

Pada Singly Linked List, setiap node disimpan pada lokasi memori yang **tidak berurutan (non-kontinu)**. Setiap node hanya menyimpan:

- Data
- Pointer ke node berikutnya (`next`)

Untuk mengakses elemen tertentu, sistem harus menelusuri node satu per satu mulai dari `head` hingga mencapai node yang diinginkan.

Ilustrasi:

```text
Head
 ↓
[10|•] → [20|•] → [30|•] → [40|null]
```

Karena proses pencarian dilakukan secara berurutan, kompleksitas aksesnya adalah **O(n)**.

### Perbandingan

| Struktur Data | Penyimpanan Memori | Kompleksitas Akses |
|--------------|-------------------|-------------------|
| Array | Kontinu | O(1) |
| Singly Linked List | Non-kontinu | O(n) |

---

## 2. Analisis Efisiensi Operasi Manipulasi

### Kapan Linked List Lebih Unggul?

Linked List lebih unggul ketika aplikasi sering melakukan:

- Penyisipan data (Insertion)
- Penghapusan data (Deletion)
- Perubahan ukuran data secara dinamis

### Operasi pada Array

Misalkan terdapat array:

```text
[10, 20, 30, 40]
```

Jika ingin menyisipkan angka `15` pada posisi kedua:

```text
[10, 15, 20, 30, 40]
```

Maka elemen setelah posisi tersebut harus digeser satu per satu.

Kompleksitas:

- Insertion: O(n)
- Deletion: O(n)

### Operasi pada Linked List

Misalkan:

```text
10 → 20 → 30 → 40
```

Setelah menyisipkan `15`:

```text
10 → 15 → 20 → 30 → 40
```

Yang dilakukan hanya mengubah pointer antar node tanpa menggeser data.

Jika posisi node sudah diketahui:

- Insertion: O(1)
- Deletion: O(1)

### Kesimpulan

| Operasi | Array | Linked List |
|----------|--------|------------|
| Insert Tengah | O(n) | O(1)* |
| Delete Tengah | O(n) | O(1)* |
| Akses Indeks | O(1) | O(n) |

> *Dengan asumsi node yang akan dimodifikasi sudah ditemukan.*

---

## 3. Konsep Doubly Linked List

### Struktur Node

Setiap node pada Doubly Linked List memiliki tiga bagian:

```text
+--------+---------+--------+
| prev   | data    | next   |
+--------+---------+--------+
```

Keterangan:

- `prev` → Pointer ke node sebelumnya
- `data` → Nilai yang disimpan
- `next` → Pointer ke node berikutnya

Contoh:

```text
NULL ← [10] ⇄ [20] ⇄ [30] → NULL
```

### Dampak terhadap Memori

#### Singly Linked List

```text
data + next
```

#### Doubly Linked List

```text
data + prev + next
```

Karena terdapat satu pointer tambahan (`prev`), kebutuhan memori menjadi lebih besar dibandingkan Singly Linked List.

### Dampak terhadap Fleksibilitas

Keuntungan Doubly Linked List:

- Traversal maju dan mundur
- Penghapusan node lebih mudah
- Tidak perlu mencari node sebelumnya saat operasi tertentu

Perbandingan:

| Fitur | Singly Linked List | Doubly Linked List |
|---------|-------------------|-------------------|
| Traversal Maju | Ya | Ya |
| Traversal Mundur | Tidak | Ya |
| Penggunaan Memori | Lebih Hemat | Lebih Besar |

### Kesimpulan

Doubly Linked List memberikan fleksibilitas navigasi yang lebih tinggi dengan konsekuensi penggunaan memori tambahan.

---

## 4. Mekanisme Circular Linked List

### Perbedaan dengan Linked List Biasa

#### Linked List Biasa

Node terakhir menunjuk ke `NULL`.

```text
10 → 20 → 30 → NULL
```

#### Circular Linked List

Node terakhir menunjuk kembali ke node pertama (`head`).

```text
10 → 20 → 30
↑         ↓
└─────────┘
```

Secara konseptual:

```text
tail.next = head
```

Karena tidak ada pointer `NULL`, traversal dapat berlangsung terus menerus.

### Use Case

#### Round Robin Scheduling

Pada sistem operasi, algoritma Round Robin memberikan jatah CPU secara bergantian kepada setiap proses.

Ilustrasi:

```text
P1 → P2 → P3 → P4
↑             ↓
└─────────────┘
```

Setelah proses terakhir selesai, giliran kembali ke proses pertama tanpa perlu reset traversal.

### Contoh Penerapan Lain

- Playlist musik berulang
- Rotasi pemain dalam game
- Token Ring Network
- Sistem antrian melingkar

---

## 5. Array Dinamis di Python

### Python List sebagai Dynamic Array

Python `list` diimplementasikan menggunakan **Dynamic Array**, yaitu array yang dapat bertambah kapasitasnya secara otomatis.

### Kondisi Awal

```text
Capacity = 4
Size     = 4
```

Isi:

```text
[10, 20, 30, 40]
```

Ketika dilakukan:

```python
my_list.append(50)
```

dan kapasitas sudah penuh, Python akan melakukan proses berikut.

### 1. Mengalokasikan Memori Baru

Python membuat blok memori baru dengan kapasitas yang lebih besar.

Contoh:

```text
4 slot → 8 slot
```

### 2. Menyalin Data Lama

Seluruh elemen pada array lama disalin ke array baru.

```text
[10, 20, 30, 40]
```

Kompleksitas:

```text
O(n)
```

### 3. Membebaskan Memori Lama

Setelah proses penyalinan selesai, memori lama dilepaskan.

### 4. Menambahkan Elemen Baru

Hasil akhir:

```text
[10, 20, 30, 40, 50]
```

### Analisis Kompleksitas

| Operasi | Kompleksitas |
|----------|-------------|
| Append Normal | O(1) |
| Append Saat Resize | O(n) |
| Append Amortized | O(1) |

### Mengapa Tetap O(1)?

Resize tidak terjadi setiap kali `append()` dipanggil. Biaya penyalinan tersebar ke banyak operasi append berikutnya.

Konsep ini disebut:

```text
Amortized Analysis
```

Karena itu, secara rata-rata operasi `append()` tetap memiliki kompleksitas **O(1)**.

---

# Kesimpulan

- **Array** memiliki akses data yang sangat cepat (**O(1)**) karena menggunakan memori yang kontinu.
- **Singly Linked List** memiliki akses lebih lambat (**O(n)**) karena harus melakukan traversal node satu per satu.
- **Linked List** lebih unggul untuk operasi insertion dan deletion karena tidak memerlukan pergeseran data.
- **Doubly Linked List** menambahkan pointer `prev` sehingga traversal dapat dilakukan dua arah, namun membutuhkan memori lebih besar.
- **Circular Linked List** membentuk struktur melingkar yang cocok untuk sistem berbasis rotasi seperti Round Robin Scheduling.
- **Python List** menggunakan Dynamic Array yang melakukan realokasi memori ketika kapasitas penuh, namun tetap memberikan performa append rata-rata **O(1)** melalui konsep amortized analysis.
