# Dengesiz Veri Seti Yöntemleri

1. yöntem: Random Over-Sampling (Over-sampling)

2. yöntem: SMOTE (Over-sampling)

3. yöntem: Random Under-Sampling (Under-sampling)

Hibrit yöntem: SMOTE + Tomek Links

Varsayılan: Hiçbir yöntem uygulanmamış veri (karşılaştırma için)

## Yapılan Adımlar

1. Önceki haftalardaki veri temizleme adımları aynen uygulandı.
2. Sınıf dağılımına bakıldı: NO %53.7, >30 %35.1, <30 %11.2. Veri dengesiz.
3. Veri %80 eğitim, %20 test olarak ayrıldı ve StandardScaler uygulandı.
4. Yöntemler sadece eğitim verisine uygulandı. Test verisi değiştirilmedi.
5. Her yöntem için Logistic Regression modeli eğitildi.
6. Accuracy'nin yanında Macro F1 ve <30 sınıfının recall değeri de hesaplandı.
7. Sonuçlar tablo ve grafiklerle karşılaştırıldı.

## Yöntem Sonrası Eğitim Verisi

| Yöntem | NO | >30 | <30 |
|---|---|---|---|
| Varsayılan | 43057 | 28138 | 9000 |
| Random Over-Sampling | 43057 | 43057 | 43057 |
| SMOTE | 43057 | 43057 | 43057 |
| Random Under-Sampling | 9000 | 9000 | 9000 |
| SMOTE + Tomek (Hibrit) | 38973 | 39157 | 42415 |

## Sonuçlar (Logistic Regression)

| Yöntem | Accuracy | Macro F1 | <30 Recall |
|---|---|---|---|
| Varsayılan | 0.5734 | 0.3624 | 0.0111 |
| Random Over-Sampling | 0.4984 | 0.4328 | 0.3569 |
| SMOTE | 0.4956 | 0.4301 | 0.3591 |
| Random Under-Sampling | 0.4946 | 0.4298 | 0.3542 |
| SMOTE + Tomek (Hibrit) | 0.4773 | 0.4206 | 0.4249 |

## Yorum

* Varsayılan durumda accuracy yüksek ama model <30 sınıfını neredeyse hiç bulamadı.
* Tüm yöntemler F1 ve <30 recall değerlerini artırdı.
* En iyi F1 sonucunu Random Over-Sampling verdi.
* <30 sınıfını en iyi bulan yöntem hibrit SMOTE + Tomek oldu.
