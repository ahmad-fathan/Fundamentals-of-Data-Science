# Fundamentals of Data Science

Notebook Jupyter untuk mata kuliah **Fundamentals of Data Science**, Program Studi Sarjana Informatika, Universitas Islam Indonesia.

## Isi

| Folder | Notebook | Topik |
| --- | --- | --- |
| Introduction to Data Science | `bab-a-python-dan-lingkungan-kerja-data-science.ipynb` | Python, Jupyter/Colab, sumber dataset |
| Introduction to Data Science | `bab-b-library-python-untuk-data-science.ipynb` | NumPy, pandas, Matplotlib |
| Probability and Statistics | `bab-c-probabilitas-dan-statistika-dengan-python.ipynb` | Statistik deskriptif, probabilitas, distribusi |
| Probability and Statistics | `latihan-akhir.ipynb` | Penyelesaian Latihan 1–4 |
| Introduction to Machine Learning | `bab-d-regresi-linier-dengan-python.ipynb` | Regresi linier, metrik evaluasi, gradient descent |
| Introduction to Machine Learning | `latihan-akhir.ipynb` | Penyelesaian Latihan 1–5 (`diabetes`) |
| Naive Bayes | `naive-bayes-dataset-penguin.ipynb` | Naïve Bayes data tabular |
| Naive Bayes | `naive-bayes-dataset-sms-spam.ipynb` | Naïve Bayes data teks (SMS spam) |
| Naive Bayes | `naive-bayes-dataset-diabetes.ipynb` | Naïve Bayes prediksi diabetes |
| Support Vector Machine | `svm-dataset-penguin.ipynb` | SVM data tabular: margin, support vector, parameter `C`, scaling |
| Support Vector Machine | `svm-dataset-sms-spam.ipynb` | SVM linear data teks (SMS spam), bobot kata |
| Support Vector Machine | `svm-dataset-diabetes.ipynb` | SVM prediksi diabetes, `class_weight` untuk data tidak seimbang |
| Clustering | `k-means-clustering.ipynb` | K-Means: segmentasi pelanggan mall, elbow method |
| Clustering | `hierarchical-clustering.ipynb` | Hierarchical clustering: dendrogram, agglomerative |
| Clustering | `dbscan-clustering.ipynb` | DBSCAN: clustering berbasis kepadatan, noise/outlier |

Folder `Naive Bayes` dan `Support Vector Machine` masing-masing menyimpan salinan `diabetes_prediction_dataset.csv.gz` untuk notebook diabetes.

Semua notebook sudah dijalankan lengkap dengan output tersimpan.

## Menjalankan

**Colab:** unggah `.ipynb` ke <https://colab.research.google.com>, lalu *Runtime > Restart session and run all*.

**Lokal:**

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Butuh Python 3.9+.
