# Deteksi Intrusi Jaringan Kampus UHO dan Penentuan Isolasi Perangkat Menggunakan LightGBM, Linear Discriminant Analysis, dan Breadth-First Search

Proyek Final (UAS) Mata Kuliah **Kecerdasan Buatan (EEA63032)** — Program Studi Teknik Informatika, Fakultas Teknik, Universitas Halu Oleo (UHO).

- **Nama:** Irdina Zaafarani
- **NIM:** E1E125077
- **Dosen Pengampu:** Rizal Adi Saputra, S.T., M.Kom.

## Deskripsi Sistem
Sistem ini menggabungkan pemodelan *Machine Learning* (**LightGBM** vs. **Linear Discriminant Analysis**) untuk mengklasifikasikan lalu lintas paket jaringan (Normal vs. Attack) dan algoritma pencarian AI klasik **Breadth-First Search (BFS)** pada graf topologi jaringan kampus UHO untuk menelusuri radius penyebaran intrusi serta menentukan titik isolasi perangkat secara otomatis.

## Sumber & Lisensi Dataset
- **Nama Dataset:** UNSW-NB15 (`UNSW_NB15_training-set.csv`, `UNSW_NB15_testing-set.csv`, `NUSW-NB15_features.csv`)
- **Sumber Resmi:** https://research.unsw.edu.au/projects/unsw-nb15-dataset
- **Penyusun:** Nour Moustafa dan Jill Slay (UNSW Canberra)
- **Lisensi:** Gratis untuk keperluan riset akademik
- **Sitasi Wajib:** Moustafa, N., & Slay, J. (2015). *UNSW-NB15: a comprehensive data set for network intrusion detection systems (UNSW-NB15 network data set)*. 2015 Military Communications and Information Systems Conference (MilCIS), 1–6.

## Struktur Repositori
- `README.md`: Dokumentasi proyek dan tautan sumber dataset
- `deteksi_intrusi_uho.ipynb`: Notebook eksperimen pra-pemrosesan data, 5-Fold Cross-Validation, perbandingan LightGBM vs. LDA, dan simulasi BFS
- `app.py`: Aplikasi antarmuka web interaktif berbasis Streamlit untuk simulasi deteksi dan isolasi perangkat
- `requirements.txt`: Daftar pustaka Python yang digunakan
