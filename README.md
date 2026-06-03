# EEG Sinyalleri ile Uyku Evrelerinin 1D CNN Tabanlı Sınıflandırılması

## Proje Hakkında

Bu proje, Pamukkale Üniversitesi Bilgisayar Mühendisliği Bölümü kapsamında verilen Hesaplamalı Sinir Bilim dersi için geliştirilmiştir.

Çalışmanın amacı, EEG (Elektroensefalografi) sinyalleri kullanılarak uyku evrelerinin otomatik olarak sınıflandırılmasıdır. Bu kapsamda Sleep-EDF Expanded veri seti kullanılmış ve derin öğrenme tabanlı bir 1D CNN modeli geliştirilmiştir. Elde edilen sonuçlar Random Forest ve LDA algoritmaları ile karşılaştırılmıştır.

Sınıflandırılan uyku evreleri:

- Wake (Uyanıklık)
- N1
- N2
- N3
- REM

---

## Proje Özeti

| Özellik                 | Değer                           |
| ----------------------- | ------------------------------- |
| Veri Seti               | Sleep-EDF Expanded (PhysioNet)  |
| Subject Sayısı          | 20                              |
| Toplam Epoch Sayısı     | 54.587                          |
| EEG Kanalları           | Fpz-Cz, Pz-Oz                   |
| Ana Model               | 1D CNN                          |
| Karşılaştırma Modelleri | Random Forest, LDA              |
| Accuracy                | %91                             |
| Macro F1 Score          | %75                             |
| Değerlendirme Yöntemi   | Subject-Based 5-Fold GroupKFold |

---

## Veri Seti

Bu çalışmada PhysioNet üzerinde yayınlanan Sleep-EDF Expanded veri seti kullanılmıştır.

Veri seti bağlantısı:

https://physionet.org/content/sleep-edfx/1.0.0/

### Veri Seti Özellikleri

| Özellik                   | Değer                 |
| ------------------------- | --------------------- |
| Subject Sayısı            | 20                    |
| EEG Kanalları             | Fpz-Cz, Pz-Oz         |
| Örnekleme Frekansı        | 100 Hz                |
| Epoch Uzunluğu            | 30 saniye             |
| Epoch Başına Örnek Sayısı | 3000                  |
| Toplam Epoch Sayısı       | 54.587                |
| Sınıflar                  | Wake, N1, N2, N3, REM |

---

## Kullanılan Yöntem

Çalışmada EEG sinyalleri 30 saniyelik epoch'lara bölünmüştür. Her epoch ilgili uyku evresi etiketi ile eşleştirilmiştir.

Veri sızıntısını önlemek amacıyla Subject-Based 5-Fold GroupKFold yaklaşımı kullanılmıştır. Bu sayede aynı bireye ait epoch'lar eğitim ve test kümelerinde aynı anda bulunmamaktadır.

Ana model olarak ham EEG sinyalleri üzerinde çalışan 1D CNN mimarisi kullanılmıştır.

Karşılaştırma amacıyla aşağıdaki klasik makine öğrenmesi yöntemleri uygulanmıştır:

- Random Forest
- LDA (Linear Discriminant Analysis)

Performans değerlendirmesinde aşağıdaki metrikler kullanılmıştır:

- Accuracy
- Macro F1 Score
- Confusion Matrix

---

## Proje Akışı

EEG Kayıtları → Epoch Oluşturma → GroupKFold Veri Bölme → 1D CNN Eğitimi → Performans Değerlendirmesi → Model Karşılaştırması

---

## Klasör Yapısı

```text
sleep-staging/
│
├── data/
├── models/
├── notebooks/
├── results/
│
├── main.py
├── README.md
├── requirements.txt
└── .gitignore
```

### Notebook İçeriği

| Notebook            | Açıklama                                  |
| ------------------- | ----------------------------------------- |
| 01_load_data.ipynb  | Veri Setinin Yüklenmesi                   |
| 02_preprocess.ipynb | Ön İşleme ve Epoch Oluşturma              |
| 03_split.ipynb      | GroupKFold Veri Bölme İşlemleri           |
| 04_model.ipynb      | 1D CNN Modelinin Oluşturulması ve Eğitimi |
| 05_evaluate.ipynb   | Model Değerlendirme İşlemleri             |
| 06_baseline.ipynb   | Random Forest ve LDA Karşılaştırmaları    |

---

## Sonuçlar

### Model Karşılaştırması

1D CNN modeli tüm modeller arasında en yüksek performansı göstermiştir. Random Forest modeli orta seviyede sonuçlar üretirken, LDA modeli belirgin şekilde daha düşük performans sergilemiştir. Sonuçlar, EEG verisinin zamansal yapısının derin öğrenme yöntemleri tarafından daha başarılı şekilde öğrenilebildiğini göstermektedir.

![Model Comparison](results/model-karşılaştırılması-output.png)

---

### Confusion Matrix

Confusion Matrix sonuçlarına göre model Wake ve N3 evrelerinde yüksek başarı göstermiştir. En büyük karışıklık N1 ve REM evreleri arasında gözlenmiştir. Bu durum, N1 evresinin geçiş karakterli yapısından ve diğer evrelerle benzer EEG özellikleri göstermesinden kaynaklanmaktadır.

![Confusion Matrix](results/confusionMatrix-output.png)

---

### Cross Validation Sonuçları

5-Fold GroupKFold sonuçları modelin farklı veri bölünmelerinde stabil performans gösterdiğini ortaya koymaktadır. Fold'lar arasındaki düşük performans farkı modelin genelleme yeteneğinin güçlü olduğunu göstermektedir.

![Cross Validation Results](results/fold-accuracy-f1-scores-output.png)

---

### Sınıf Bazlı F1 Skorları

Sınıf bazlı F1 skorları incelendiğinde Wake ve N3 evrelerinde yüksek performans elde edildiği görülmektedir. En düşük performans N1 evresinde gözlenmiştir. Bu sonuç literatürdeki uyku evresi sınıflandırma çalışmalarında raporlanan bulgularla uyumludur.

![Class Based F1 Scores](results/f1-scores-output.png)

---

## Genel Değerlendirme

Bu çalışmada EEG sinyalleri kullanılarak uyku evrelerinin otomatik sınıflandırılması gerçekleştirilmiştir. Sleep-EDF Expanded veri seti üzerinde geliştirilen 1D CNN modeli, Random Forest ve LDA modellerine kıyasla daha yüksek başarı göstermiştir. Subject-Based 5-Fold GroupKFold yaklaşımı sayesinde veri sızıntısı önlenmiş ve modelin farklı bireyler üzerindeki genelleme performansı değerlendirilmiştir.

Elde edilen sonuçlar, EEG verisinin zamansal yapısının derin öğrenme yöntemleri tarafından daha başarılı şekilde öğrenilebildiğini göstermektedir. Özellikle Wake ve N3 evrelerinde yüksek performans elde edilirken, geçiş karakterli yapısı nedeniyle N1 evresi sınıflandırılması en zor uyku evresi olmuştur.

---

## Kullanılan Teknolojiler

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Scikit-Learn
- MNE
- Matplotlib
- Jupyter Notebook

---

## Poster ve Sunum

Bu proje kapsamında hazırlanan poster ve sunum dosyaları repository içerisinde yer almaktadır.

Poster içeriğinde:

- Proje Amacı
- Veri Seti Özellikleri
- Kullanılan Yöntemler
- Model Karşılaştırmaları
- Confusion Matrix Sonuçları
- Sınıf Bazlı Performans Analizleri

yer almaktadır.
