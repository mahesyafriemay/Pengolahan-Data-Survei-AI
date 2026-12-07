# Pengolahan Data Survei Pemanfaatan Generative AI

Notebook dan data pendukung artikel empiris tentang pola pemanfaatan Generative AI pada mahasiswa Teknik Industri ITB Kampus Cirebon angkatan 2023 (naskah untuk Jurnal FASILKOM).

Survei sensus, 39 dari 46 mahasiswa (3–10 November 2026). Analisis bersifat eksploratif dan asosiatif, bukan sebab-akibat.

## Isi repositori

| File | Keterangan |
|---|---|
| `Analisis_Data_Survei_AI.ipynb` | Notebook lengkap: seleksi, anonimisasi, encoding, EDA, ARM, reliabilitas, korelasi, ekspor |
| `Data_Survei_AI_Anonim.xlsx` | Jawaban Google Forms. Kolom *Timestamp* diganti nomor urut respons. Tidak ada nama, NIM, atau surel |
| `requirements.txt` | Versi pustaka yang dipakai |

## Cara menjalankan

**Google Colab (paling mudah)**
1. Buka notebook di Colab: https://colab.research.google.com/github/mahesyafriemay/Pengolahan-Data-Survei-AI/blob/main/Analisis_Data_Survei_AI.ipynb
2. Menu **Runtime → Run all**.
3. Saat tombol *Choose Files* muncul, pilih `Data_Survei_AI_Anonim.xlsx`.
4. `hasil_analisis.zip` terunduh otomatis (tabel, gambar, dan `hasil_analisis_genai.xlsx`).

**Jupyter lokal**
```bash
pip install -r requirements.txt
jupyter notebook Analisis_Data_Survei_AI.ipynb
```
Letakkan hanya satu file `.xlsx` di folder yang sama dengan notebook (atau isi `NAMA_FILE` di sel Persiapan).

## Reprodusibilitas

- Seed acak tetap (`SEED = 2026`) dan 5.000 resampel bootstrap, sehingga CI selalu sama.
- Versi pustaka tercatat di `requirements.txt` dan di `hasil/requirements.txt` saat notebook dijalankan.
- Keluaran: tabel 2–5 naskah, pratinjau gambar 3–6, serta lampiran (Jaccard, frequent itemset, aturan lengkap, korelasi Spearman, perbandingan responden awal vs akhir).

## Privasi

Formulir tidak meminta nama, NIM, atau alamat surel. Kolom waktu pengisian diganti nomor urut agar responden tidak dapat dikenali dari jam pengisian.

## Sitasi

Jika memakai data atau kode ini, mohon sitasi artikelnya (tautan akan ditambahkan setelah terbit).
