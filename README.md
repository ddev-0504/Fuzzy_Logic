# Nama Anggota :
#### 1. Devika Widya Vania (103102400044)
#### 2. Zalsabila Rezky Amelia Arep (103102400043)
#### 3. Sofia (103102400030)

---

## **DESKRIPSI PROYEK**

Sistem ini mengimplementasikan Fuzzy Logic Mamdani untuk menilai risiko kredit dan penerimaan beasiswa. Program membaca data dari file Excel, melakukan proses fuzzy logic (fuzzifikasi, inferensi, defuzzifikasi), dan menghasilkan skor risiko dimana skor lebih kecil berarti risiko lebih rendah (lebih baik), dan nilai kelayakan dimana nilai lebih besar berarti peluang lebih baik.

---

## **CARA MENJALANKAN PROGRAM RESIKO KREDIT:**
1. Pastikan Python sudah terinstall (versi 3.6 atau lebih baru)
2. Install library pandas jika belum ada:
   `pip install pandas openpyxl`
3. Simpan file data dengan nama: `resiko kredit.xlsx`
4. Jalankan program dengan perintah:
   `python Studi Kasus Satu (Kredit).py`

## **CARA MENJALANKAN PROGRAM PENERIMA BEASISWA:**
1. Pastikan Python sudah terinstall (versi 3.6 atau lebih baru)
2. Install library pandas jika belum ada:
   `pip install pandas openpyxl`
3. Simpan file data dengan nama: `penerima beasiswa.xlsx`
4. Jalankan program dengan perintah:
   `python Studi Kasus Dua (Beasiswa).py`
   
---

## **STRUKTUR PROGRAM:**

### **FUNGSI UTAMA STUDI KASUS SATU (RESIKO KREDIT):**
```python
1. read_excel_file()           # Membaca data dari file Excel
2. fuzzify_gaji()              # Fuzzifikasi variabel Gaji
3. fuzzify_persentase()        # Fuzzifikasi variabel Persentase
4. fuzzy_inference()           # Inferensi fuzzy (9 aturan)
5. aggregate_rules()           # Agregasi hasil inferensi
6. defuzzify_centroid()        # Defuzzifikasi metode Centroid
7. calculate_risk_score()      # Hitung skor risiko per data
8. process_all_data()          # Proses semua data
9. save_to_excel()             # Simpan hasil ke Excel
10. main()                     # Fungsi utama pengendali
```

### **FUNGSI UTAMA STUDI KASUS DUA (PENERIMA BEASISWA):**
```python
1. read_excel_file()          # Membaca data mahasiswa dari file Excel/CSV
2. fuzzify_ipk()              # Fuzzifikasi variabel IPK (Cukup & Bagus)
3. fuzzify_toefl()            # Fuzzifikasi variabel TOEFL (Menengah & Tinggi)
4. fuzzify_penghasilan()      # Fuzzifikasi variabel Penghasilan (Kecil, Sedang, Besar)
5. fuzzy_inference()          # Inferensi fuzzy (Menerapkan aturan beasiswa)
6. aggregate_rules()          # Agregasi hasil inferensi (Metode MAX)
7. defuzzify_centroid()       # Defuzzifikasi metode Centroid (Nilai tegas)
8. calculate_eligibility()    # Hitung skor kelayakan per data mahasiswa
9. process_all_data()         # Proses semua data dari dataset
10. save_to_excel()           # Simpan hasil perankingan ke Excel
11. main()                    # Fungsi utama pengendali alur program
```

### **ALUR PROGRAM:**
```
Baca Excel → Fuzzifikasi → Inferensi → Agregasi → Defuzzifikasi → Simpan Hasil
```

---

## **STRUKTUR FILE:**

```
FUZZY-LOGIC/
├── Studi Kasus Satu (Kredit).ipynb      
│   └── Masukkan data : resiko_kredit.xlsx
│   └── output
│        └── Kredit (peringkat).xlsx
│        └── Kredit (hasil_lengkap).xlsx
├── Studi Kasus Dua (Beasiswa).ipynb
│   └── Masukkan data : penerima_beasiswa.xlsx
│   └── output
│        └── hasil_selesksi_beasiswa.xlsx
├── LAPORAN
└── README.md                       
```

---

## **📈 OUTPUT YANG DIHASILKAN:**

### **FILE EXCEL:**
1. **`Kredit (peringkat).xlsx`** - 10 pengaju dengan skor risiko terendah
2. **`Kredit (hasil_lengkap).xlsx`** - Semua data dengan skor lengkap
3. **`hasil_selesksi_beasiswa.xlsx`** - Semua data dengan nilai kelayakan

### **TAMPILAN CONSOLE STUDI KASUS SATU (KREDIT):**
- 10 pengaju terbaik dengan detail
- Statistik lengkap (rata-rata, min, max, distribusi)
- Contoh perhitungan detail untuk beberapa kasus

### **TAMPILAN CONSOLE STUDI KASUS DUA (BEASISWA):**
- 10 Calon Penerima Terbaik
- Statistik lengkap (rata-rata nilai kelayakan, min, max, distribusi kategori kelayakan mahasiswa)
- Contoh perhitungan detail langkah demi langkah (step-by-step)

---
