# Review Paper dan GitHub: Deteksi Multi-Label Ujaran Kebencian dan Bahasa Kasar pada Twitter Bahasa Indonesia

**Nama:** Muhammad Syahnan  
**NPM:** 1052600072  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Tingginya penggunaan media sosial seperti Twitter (sekarang X) di Indonesia memicu penyebaran ujaran kebencian (*hate speech*) dan bahasa kasar (*abusive language*) yang dapat memicu konflik sosial di masyarakat. Moderasi manual sangat sulit dilakukan karena volume cuitan yang besar serta banyaknya penggunaan bahasa gaul (*slang*) dan singkatan tidak baku. Oleh karena itu, diperlukan sistem deteksi otomatis yang tidak hanya mengenali apakah sebuah cuitan mengandung ujaran kebencian, tetapi juga mengidentifikasi target, kategori (agama, ras, fisik, gender), serta tingkat kekuatannya.

**Jenis data:** teks

## 2. Referensi

## 2. Referensi

| | |
|---|---|
| **Judul paper** | Multi-label Hate Speech and Abusive Language Detection in Indonesian Twitter |
| **Penulis & tahun** | Muhammad Okky Ibrohim & Indra Budi (2019) |
| **Jurnal / konferensi** | Proceedings of the Third Workshop on Abusive Language Online (ALW3), hlm. 46–57 |
| **DOI / link paper** | [10.18653/v1/W19-3506](https://scholar.ui.ac.id/en/publications/multi-label-hate-speech-and-abusive-language-detection-in-indones/) |
| **Repositori GitHub** | [okkyibrohim/id-multi-label-hate-speech-and-abusive-language-detection](https://github.com) |

## 3. Metode

Paper ini menggunakan pendekatan **Machine Learning klasik** untuk klasifikasi teks *multi-label*. Algoritma yang dibandingkan meliputi **Support Vector Machine (SVM)**, **Naive Bayes (NB)**, dan **Random Forest Decision Tree (RFDT)** yang dipadukan dengan teknik transformasi *multi-label* seperti *Binary Relevance* (BR), *Label Power-set* (LP), dan *Classifier Chains* (CC). Untuk ekstraksi fitur teks, peneliti menggunakan pembobotan kata (*term weighting*) seperti **TF-IDF** dan *n-gram* kata maupun karakter.

## 4. Alur Proses

1. **Data:** Menggunakan dataset `re_dataset.csv` dari repositori acuan yang berisi 13.169 cuitan Twitter berbahasa Indonesia dengan 12 label target biner (`HS`, `Abusive`, `HS_Individual`, `HS_Group`, `HS_Religion`, `HS_Race`, `HS_Physical`, `HS_Gender`, `HS_Other`, `HS_Weak`, `HS_Moderate`, dan `HS_Strong`).
2. **Pra-pemrosesan:** Melakukan *case folding* (mengubah ke huruf kecil), menghapus karakter tidak relevan dan *placeholder* (`USER`, `RT`, `URL`), serta melakukan normalisasi kata tidak baku/singkatan menggunakan kamus `new_kamusalay.csv`.
3. **Pemodelan:** Teks bersih diubah menjadi vektor numerik menggunakan TF-IDF, lalu dilatih menggunakan algoritma klasifikasi *multi-label* (Random Forest).
4. **Evaluasi:** Model dievaluasi menggunakan metrik akurasi kecocokan persis (*exact match accuracy*). Dalam paper aslinya, kombinasi metode *Classifier Chains* (CC) dengan Random Forest (RFDT) memberikan performa terbaik sebesar **77,36%**.

## 5. Kelebihan

- Menyediakan dataset ujaran kebencian bahasa Indonesia yang terbuka, teranotasi dengan 12 label secara rinci, serta dilengkapi kamus normalisasi kata alay (`new_kamusalay.csv`) dan daftar kata kasar (`abusive.csv`).
- Mampu mendeteksi aspek *multi-label* secara bersamaan (tidak sekadar biner positif/negatif, melainkan hingga ke sasaran dan tingkat keparahannya).
- Struktur dataset berbentuk CSV sehingga ringan dan cepat diolah tanpa memerlukan komputasi GPU yang berat.

## 6. Keterbatasan

- Repositori GitHub resmi hanya menyediakan file dataset dan kamus (tidak menyertakan file kode program/notebook bawaan dari penulis), sehingga pengguna harus menyusun skrip pelatihan model sendiri berdasarkan penjelasan di paper.
- Distribusi data antarlabel tidak seimbang (*imbalanced*), misalnya kategori `HS_Physical` dan `HS_Gender` jauh lebih sedikit dibandingkan kategori umum.
- ID asli cuitan tidak disertakan demi mematuhi kebijakan privasi Twitter, sehingga konteks percakapan sebelumnya tidak dapat ditelusuri.

## 7. Insight

Kualitas pembersihan dan normalisasi teks sangat menentukan performa model pemrosesan bahasa alami (*NLP*), terutama untuk teks media sosial berbahasa Indonesia yang penuh singkatan dan bahasa gaul. Untuk *mini project* selanjutnya, penggunaan kamus normalisasi seperti `new_kamusalay.csv` terbukti sangat membantu sebelum melakukan ekstraksi fitur.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** Notebook uji coba klasifikasi *multi-label* (`uji_coba_hatespeech.ipynb`) yang dibuat di Google Colab menggunakan dataset `re_dataset.csv` dan `new_kamusalay.csv` dari repositori GitHub acuan dengan metode TF-IDF dan *Multi-Output Random Forest*.

**Tautan Google Colab:** [Buka Notebook Uji Coba di Google Colab](https://colab.research.google.com/drive/1-jVqYdBhBAkHB5SgezVev8GpXQ1qYPCT#scrollTo=lH0P5TmNvLS-)

<img src="Output-M11-Muhammad Syahnan.jpg.png" alt="Hasil Uji Coba Google Colab" width="100%">

## 9. Sumber

1. Ibrohim, M. O., & Budi, I. (2019). Multi-label Hate Speech and Abusive Language Detection in Indonesian Twitter. *Proceedings of the Third Workshop on Abusive Language Online*, 46–57. Tersedia di: [Scholar UI](https://ui.ac.id)
2. Repositori Dataset Multi-Label Hate Speech Bahasa Indonesia: [GitHub okkyibrohim](https://github.com)
