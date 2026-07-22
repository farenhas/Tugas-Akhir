# Tugas Akhir Modifikasi Genetic Algorithm Dua Tahap untuk Seleksi Fitur dan Pembobotan Ensemble pada Klasifikasi Citra Medis Berbasis MobileNet

**Mahasiswa**: Faren Haseena Arif  
**NRP**: 5025221031  
**Program Studi**: Teknik Informatika  
**Institusi**: Institut Teknologi Sepuluh Nopember (ITS) Surabaya  
**Pembimbing**: Prof. Dr.Eng. Nanik Suciati, S.Kom., M.Kom.
**Co-Pembimbing**: Aldinata Rizky Revanda, S.Kom., M.Kom.  

---

## Deskripsi

Penelitian ini mengusulkan pipeline klasifikasi citra medis berbasis MobileNet yang dioptimasi dengan Genetic Algorithm (GA) dua tahap. Tahap pertama melakukan seleksi fitur dari 512 fitur MobileNet menggunakan 11 varian modifikasi GA (Dar Standar, 7 varian Naskar, 3 varian OBL). Tahap kedua mengoptimasi bobot ensemble classifier (DT, KNN, RF, GB) menggunakan Grid Search dan GA Weight Optimization. Pipeline divalidasi pada tiga dataset medis dari dua domain berbeda.

---

## Dataset

| Dataset | Domain | Kelas | Total Citra |
|---------|--------|-------|-------------|
| BUSI | Ultrasonografi Payudara | Benign, Malignant, Normal | 780 |
| BUS-UCLM | Ultrasonografi Payudara | Benign, Malignant, Normal | 683 |

---

## Hasil Utama

| Dataset | Winner | F1 Makro |
|---------|--------|----------|
| BUSI Raw | Naskar_ab | 0,8833 |
| BUSI Fused | OBL_init | 0,9778 |
| BUS-UCLM Fused | Dar Standar | 0,9267 |
| BUS-UCLM Raw | Naskar_bc | 0,7542 |

---

## Struktur Repository

```
Program/
├── BUSI/
│   ├── Raw/        # GA + pembobotan pada BUSI Raw
│   └── Fused/      # GA + pembobotan pada BUSI Fused
├── BUS-UCLM/       # GA + pembobotan pada BUS-UCLM
└── Analisis/    # Analisis generation jumping dan misklasifikasi
```

## Dependensi

```
tensorflow >= 2.12
scikit-learn >= 1.2
numpy
pandas
matplotlib
seaborn
```

---

## Referensi Utama

- Dar, A. et al. (2024). Deep learning and genetic algorithm-based ensemble model for feature selection. *Expert Systems with Applications*.
- Naskar, S. et al. (2025). Feature selection using guided population-based genetic algorithm with modified crossover and parent selection.
- Tizhoosh, H. R. (2005). Opposition-based learning. *CIMCA*.
- Rahnamayan, S. et al. (2008). Opposition-based differential evolution. *IEEE TEVC*.
