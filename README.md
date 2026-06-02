# Penyelesaian Knapsack Problem dengan Algoritma Genetika

Program ini menyelesaikan permasalahan Knapsack untuk optimasi gudang toko dengan tujuan mencari kombinasi barang yang memberikan keuntungan maksimal tanpa melebihi kapasitas ukuran gudang.

## Deskripsi Program

Program ditulis sepenuhnya dalam Python dan mengimplementasikan Algoritma Genetika untuk memilih set barang terbaik dari dataset yang tersedia. Setiap solusi direpresentasikan sebagai kromosom biner yang menunjukkan apakah setiap barang dipilih atau tidak, kemudian dioptimalkan melalui proses seleksi, crossover, dan mutasi.

## Teknologi & Library

- Python
- `random`
- `matplotlib.pyplot`
- `numpy`

## Spesifikasi Metode Algoritma

- Metode Seleksi: Roulette Wheel Selection (RWS)
- Metode Crossover: One Point Crossover
- Metode Mutasi: Inversion Mutation

Semua komponen algoritma (inisiasi populasi, evaluasi fitness, seleksi, crossover, mutasi, dan main loop) diimplementasikan di dalam satu file: `main.py`.

## Dataset Barang (Shift D)

- Barang1: Keuntungan 10, Ukuran 5
- Barang2: Keuntungan 40, Ukuran 4
- Barang3: Keuntungan 30, Ukuran 6
- Barang4: Keuntungan 50, Ukuran 3
- Barang5: Keuntungan 35, Ukuran 7
- Kapasitas Maksimal Gudang: [TULISKAN NILAI KAPASITAS DI SINI]

## Alur Program

1. Inisiasi populasi awal berupa sekumpulan kromosom biner.
2. Evaluasi fitness setiap kromosom berdasarkan keuntungan total dan batas kapasitas.
3. Seleksi orang tua menggunakan Roulette Wheel Selection (RWS).
4. Melakukan One Point Crossover untuk membentuk keturunan baru.
5. Melakukan Inversion Mutation untuk menambah variasi solusi.
6. Mengulangi main loop hingga mencapai jumlah generasi yang ditentukan.
7. Visualisasi hasil berupa grafik perkembangan fitness selama iterasi.
8. Menampilkan solusi akhir: keuntungan maksimal, total ukuran terpakai, dan daftar barang terpilih.

## Cara Menjalankan Program

1. Pasang dependensi yang diperlukan:

```bash
pip install matplotlib numpy
```

2. Jalankan file Python:

```bash
python main.py
```

## Output Program

Program akan menghasilkan:

- Grafik perkembangan fitness dari generasi ke generasi.
- Nilai keuntungan maksimal yang ditemukan.
- Total ukuran gudang yang digunakan oleh solusi terbaik.
- Daftar barang terpilih dalam solusi akhir.
