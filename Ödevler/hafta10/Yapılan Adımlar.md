# Boyut İndirgeme yöntemleri ve K-NN
1. yöntem: PCA
2. yöntem: LDA

## Yapılan Adımlar

1. Önceki haftalardaki veri temizleme adımları uygulandı.
2. K-NN için kalan metin sütunlar sayıya çevrildi ve diag sütunları silindi.
3. Veri %60 eğitim, %20 doğrulama, %20 test olarak ayrıldı ve StandardScaler uygulandı.
4. PCA: Varyansın %90'ı korunarak 139 özellik 89 bileşene indirildi.
5. LDA: Sınıf etiketi kullanılarak 139 özellik 2 bileşene indirildi.
6. En iyi k değeri bulundu ve değerlendirme metrikleri hesaplandı.
7. En iyi k ile test setinde Accuracy, Precision, Recall ve F1 hesaplandı.

## Sonuçlar

PCA;
Boyut: 139 → 89
En iyi k: 13
Accuracy: 0.5397
Precision: 0.4947
Recall: 0.5397
F1 Score: 0.4920

LDA;
Boyut: 139 → 2
En iyi k: 81
Accuracy: 0.5709
Precision: 0.5421
Recall: 0.5709
F1 Score: 0.5167
