# Prediksi Klub Tujuan Transfer Pemain pada Graf Pengetahuan Sepak Bola Menggunakan Heterogeneous GraphSAGE/GAT

## Deskripsi Proyek
Proyek ini membahas prediksi klub tujuan transfer pemain sepak bola menggunakan pendekatan graf pengetahuan (*Knowledge Graph*) dengan metode Heterogeneous GraphSAGE/GAT.

Proyek menggunakan data sepak bola dari Transfermarkt untuk mengeksplorasi hubungan antarentitas dan membangun representasi graf pengetahuan.

## Tujuan
- Melakukan eksplorasi dan analisis data transfer pemain sepak bola.
- Memahami hubungan antarentitas dalam ekosistem sepak bola melalui graf pengetahuan.
- Mengembangkan pendekatan prediksi klub tujuan transfer pemain menggunakan Heterogeneous GraphSAGE/GAT.

## Dataset
Dataset yang digunakan adalah **Transfermarkt Player Scores** dari Kaggle, bersumber dari situs Transfermarkt dan dikurasi melalui repositori `dcaribou/transfermarkt-datasets`. Proyek ini menggunakan dataset yang telah tersedia tanpa melakukan scraping sendiri.
- **Dataset:** https://www.kaggle.com/datasets/davidcariboo/player-scores
- **Dokumentasi:** https://github.com/dcaribou/transfermarkt-datasets
- **Format:** 12 tabel CSV terkompresi (`.csv.gz`) yang dapat dihubungkan.
- **Akuisisi:** Data dibaca langsung dari tautan publik menggunakan DuckDB di Google Colab tanpa menyimpan file secara lokal.
- **Tabel yang digunakan:** `players`, `clubs`, `competitions`, `countries`, `transfers`, `appearances`, dan `player_valuations` (7 dari 12 tabel).

## Metode
Heterogeneous GraphSAGE dan Graph Attention Network (GAT).

## Identitas Kelompok
- Mata Kuliah: Graf Sains Data
- Kelompok 1 (2024B)
  1. Jeika Antama Syalom Tarigan (24031554011)
  2. Alifiyanti Putri Nur Azizah (24031554032)
  3. Grace Pinkkan Ladyna (24031554137)
  4. Astrid Septya Regita Pramesty (24031554171)
