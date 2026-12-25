# Analisis Algoritma Quickselect pada Crop Recommendation Dataset

Proyek ini merupakan tugas besar mata kuliah **Analisis Kompleksitas Algoritma (AKA)**. Proyek menerapkan dan membandingkan dua pendekatan algoritma **Quickselect**, yaitu versi iteratif dan rekursif, untuk menemukan median atau persentil dari atribut numerik pada Crop Recommendation Dataset tanpa mengurutkan seluruh data.

## Tujuan

1. Mengimplementasikan Quickselect secara iteratif dan rekursif.
2. Menentukan nilai median atau persentil ke-`p` dari atribut pertanian yang dipilih.
3. Membandingkan waktu eksekusi kedua implementasi pada beberapa ukuran input.
4. Mengamati hasil pengujian pada input acak dan input terurut yang dirancang untuk mendekati kasus terburuk.
5. Menghubungkan hasil eksperimen dengan analisis kompleksitas waktu algoritma.

## Dataset

Dataset yang digunakan adalah **Crop Recommendation Dataset** dari Kaggle:

<https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset>

File dataset yang digunakan dalam proyek ini bernama `Crop_recommendation.csv`. Dataset berisi 2.200 baris dan kolom `N`, `P`, `K`, `temperature`, `humidity`, `ph`, `rainfall`, serta `label`.

Program menyediakan pilihan atribut `N`, `P`, `K`, `temperature`, `humidity`, dan `rainfall`. Kolom `ph` dan `label` tidak digunakan sebagai atribut pencarian pada implementasi saat ini.

**Catatan:** notebook membaca dataset menggunakan nama file relatif `Crop_recommendation.csv`. Letakkan file CSV di direktori yang sama dengan `Tubes_AKA.ipynb`, atau sesuaikan nilai variabel `FILE` pada notebook apabila lokasi dataset diubah. Sebelum mengunggah dataset ke repository publik, periksa ketentuan lisensi dan redistribusi dari sumber dataset serta cantumkan atribusi yang sesuai.

## Algoritma

Kedua versi menggunakan **Lomuto Partition** dengan elemen terakhir pada rentang yang sedang diproses sebagai pivot.

- **Quickselect Iteratif** mempersempit rentang pencarian menggunakan perulangan.
- **Quickselect Rekursif** mempersempit rentang pencarian melalui pemanggilan fungsi secara rekursif.

Kompleksitas waktu teoretis Quickselect adalah:

| Kondisi | Kompleksitas waktu |
|---|---:|
| Rata-rata / ekspektasi pada susunan input acak | `O(n)` |
| Kasus terburuk | `O(n²)` |

Implementasi iteratif tidak menggunakan stack pemanggilan rekursif tambahan (`O(1)` ruang tambahan untuk kendali algoritma). Implementasi rekursif menggunakan ruang stack yang bergantung pada kedalaman rekursi: dapat mencapai `O(n)` pada kasus terburuk. Kedua fungsi melakukan partition secara in-place pada list yang diberikan.

## Perhitungan Persentil

Notebook menggunakan metode **Nearest Rank** dengan indeks berbasis nol:

```text
indeks = ceil((p / 100) * n) - 1
```

Indeks kemudian dibatasi agar tetap berada pada rentang `0` sampai `n - 1`. Nilai `p = 0` diarahkan ke elemen minimum dan `p = 100` ke elemen maksimum.

Untuk `p = 50` dan jumlah data genap, rumus tersebut memilih **median bawah (lower median)**, bukan rata-rata dari dua nilai tengah. Hal ini perlu diperhatikan saat menginterpretasikan hasil median.

## Metode Pengujian

Notebook menyediakan tiga pilihan menu:

1. Menjalankan Quickselect iteratif.
2. Menjalankan Quickselect rekursif.
3. Membandingkan kedua implementasi melalui tabel dan grafik running time.

Pada mode perbandingan:

- Ukuran input diuji dari `1` hingga ukuran maksimum yang dimasukkan pengguna, dengan beberapa titik ukuran input.
- Kasus rata-rata menggunakan sampel data dalam urutan acak.
- Mode kasus terburuk mengurutkan sampel secara menaik dan mengubah persentil menjadi `0` (indeks minimum). Kombinasi ini dirancang untuk menghasilkan partition yang sangat tidak seimbang ketika pivot adalah elemen terakhir.
- Setiap pengukuran dilakukan sebanyak 30 pengulangan.
- Waktu diukur menggunakan `time.perf_counter_ns()` dan ditampilkan dalam mikrodetik (`µs`). Waktu penyalinan list dikeluarkan dari pengukuran.

Hasil pengukuran dapat dipengaruhi perangkat keras, beban sistem, versi Python, dan karakteristik nilai pada sampel. Karena itu, hasil running time merupakan hasil empiris pada lingkungan pengujian, bukan bukti tunggal kompleksitas asimtotik.

## Struktur Repository

Susunan file yang disarankan:

```text
quickselect-crop-statistics/
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
├── Tubes_AKA.ipynb
├── Crop_recommendation.csv
└── grafik.png                 # dibuat saat mode perbandingan dijalankan
```

Pastikan file CSV berada di direktori yang sama dengan notebook, kecuali Anda telah mengubah path pada variabel `FILE`.

## Persyaratan

- Python 3.9 atau lebih baru.
- Jupyter Notebook untuk membuka dan menjalankan file `.ipynb`.
- Dependensi Python yang tercantum dalam `requirements.txt`.

## Cara Menjalankan

1. Clone repository:

   ```bash
   git clone <URL_REPOSITORY_ANDA>
   cd quickselect-crop-statistics
   ```

2. Buat dan aktifkan virtual environment (opsional, tetapi disarankan):

   **Windows:**

   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

   **Linux / macOS:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Pasang dependensi:

   ```bash
   pip install -r requirements.txt
   ```

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Buka `Tubes_AKA.ipynb`, lalu jalankan sel notebook. Ikuti instruksi input pada terminal atau output interaktif notebook.

Saat memilih menu perbandingan, program menampilkan tabel running time dan membuat grafik bernama `grafik.png` pada direktori kerja saat ini.

## Dependensi

Program menggunakan pustaka standar Python (`csv`, `math`, `random`, `sys`, dan `time`) serta `matplotlib` untuk membuat grafik. Pustaka standar tidak perlu dipasang secara terpisah.

## Lisensi dan Atribusi

Lisensi repository (misalnya MIT) mengatur penggunaan kode proyek sejauh hak atas kode tersebut dimiliki oleh pembuatnya. Lisensi itu **tidak otomatis berlaku untuk Crop Recommendation Dataset**. Penggunaan atau distribusi ulang dataset tetap mengikuti ketentuan lisensi dan atribusi dari pemilik/sumber dataset.
