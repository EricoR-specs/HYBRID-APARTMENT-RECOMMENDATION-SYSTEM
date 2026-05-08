# Hybrid Apartment Recommendation System: Data-Driven Value Optimization

## 📌 Deskripsi Proyek

Proyek ini mengembangkan **Hybrid Decision Support System** untuk mengatasi masalah *information overload* di pasar real estat Polandia (dengan lebih dari 110.000 listing aktif). Sistem ini menggabungkan algoritma *Unsupervised Learning* (Clustering) untuk segmentasi pasar dan *Value Optimization Model* untuk menentukan efisiensi harga berdasarkan kualitas properti.

Berbeda dengan filter tradisional yang hanya mengandalkan harga dan luas bangunan, sistem ini mengintegrasikan variabel spasial, skor aksesibilitas *Point of Interest* (POI), dan kelengkapan fasilitas untuk menghitung metrik **Value for Money (VFM)**.

## ❓ Problem Statement

* **Choice Paralysis:** Pembeli kesulitan memilih di antara 110.000+ opsi yang tersedia.
* **Shallow Filtering:** Filter tradisional gagal menangkap "nilai sebenarnya" karena mengabaikan aspek kualitas lingkungan dan aksesibilitas.
* **Inconsistent Data:** Bagaimana mengidentifikasi properti yang *undervalued* di tengah data pasar yang tidak konsisten?

## 🚀 Thinking Framework

Proyek ini mengikuti metodologi 3 tahap:

1. **Define Segments:** Mengelompokkan apartemen ke dalam segmen kontekstual menggunakan **K-Means Clustering** untuk mencegah perbandingan yang tidak adil (misal: membandingkan studio mewah dengan apartemen keluarga pinggiran).
2. **Quantify Quality:** Mengonversi data subjektif menjadi skor objektif:
* *Accessibility Score* (Kedekatan dengan sekolah, klinik, transportasi, dll).
* *Facility Score* (Kelengkapan fitur internal unit).


3. **Calculate Efficiency:** Menghitung skor **Value for Money (VFM)** dengan membagi skor kualitas terhadap efisiensi harga untuk menemukan "permata tersembunyi" (*hidden gems*) di setiap klaster.

## 🛠️ Tech Stack

* **Programming Language:** Python
* **Data Libraries:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (K-Means Clustering, StandardScaler)
* **Visualization:** Matplotlib, Seaborn
* **Business Intelligence:** Tableau (Dashboard untuk eksplorasi stakeholder)

## 📊 Hasil Klasterisasi

Berdasarkan analisis, pasar dibagi menjadi tiga segmen utama:

* **Cluster 1 (Entry-Level Urban):** Properti di pusat kota, ukuran kecil, sangat terjangkau, cocok untuk profesional muda.
* **Cluster 2 (Suburban Growth):** Area berkembang dengan skor aksesibilitas tinggi (ramah keluarga), harga menengah.
* **Cluster 3 (High-End Luxury Family):** Properti premium dengan luas bangunan besar dan fasilitas kelas atas.

## 📈 Future Roadmap

* **NLP Sentiment Analysis:** Mengintegrasikan pemrosesan bahasa alami untuk mengekstrak sinyal kualitas dari deskripsi properti.
* **Interactive Web UI:** Deploy aplikasi menggunakan Streamlit atau Flask.
* **Dynamic Weight Learning:** Penyesuaian profil bobot nilai berdasarkan perilaku pengguna secara implisit.

## 👥 Profil Pengembang

**Muhammad Erico Ricardo**
*Business Analyst & Data Science Practitioner*

* **LinkedIn:** [linkedin.com/in/muhammad-erico-ricardo/](https://www.google.com/search?q=https://www.linkedin.com/in/muhammad-erico-ricardo/)
* **GitHub:** [github.com/EricoR-specs](https://github.com/EricoR-specs)
* **Email:** muhamad.erico@gmail.com

---

### Cara Menggunakan

1. Clone repositori ini.
2. Pastikan semua *dependencies* terinstall: `pip install -r requirements.txt`.
3. Jalankan notebook `Apartement Project.ipynb` untuk melihat alur analisis data secara lengkap.
