Sistem Pendukung Keputusan Kesiapan Ujian Mahasiswa

Deskripsi
Proyek ini bertujuan menentukan tingkat kesiapan ujian mahasiswa menggunakan dua metode Fuzzy Inference System, yaitu Fuzzy Sugeno dan Fuzzy Mamdani. 
Kedua metode digunakan untuk mengolah dataset dan membandingkan hasil prediksi.

Library
-Python
-Google Colab
-Pandas
-NumPy
-Matplotlib

Sistem fuzzy Sugeno dan Mamdani diimplementasikan secara mandiri menggunakan bahasa pemrograman Python tanpa menggunakan library khusus seperti Scikit-Fuzzy. Seluruh tahapan, meliputi fuzzifikasi, pembentukan aturan fuzzy (fuzzy rules), inferensi, dan defuzzifikasi, dibuat menggunakan fungsi dan perhitungan matematis secara langsung. Library Pandas dan NumPy digunakan untuk pengolahan data dan operasi numerik, sedangkan Matplotlib digunakan untuk visualisasi hasil

Dataset
Dataset: StudentPerformanceFactors.csv
variabel yang digunakan :
-Hours_Studied
-Attendance
-Previous_Scores
-Exam_Score

Struktur Repository
|--main.ipynb
|--StudentPerformanceFactors.csv
|--perbandingan_sugeno_mamdani.csv
|--README.md

Cara menjalakan programnya
1.Buka Google Colab
2.Buka file main.ipynb
3.Siapkan dan unggah dataset CSV
4.Jalankan seluruh cell melalui Runtime → Run all
5.Lihat hasil prediksi dan perbandingan kedua metode

Reproduksibilitas
Program menggunakan random_state = 42 untuk menjaga konsistensi pembagian dataset secara acak

Disusun Oleh :
Delvin Dheo
Najib Mohammad
Umar Hamzah Aidutamam

Kelompok 7 — Telkom University — 2026
