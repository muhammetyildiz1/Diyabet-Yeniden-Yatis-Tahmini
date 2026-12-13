# Dengesiz Veri Seti Yöntemleri

Over-sampling: Random Over-Sampling, SMOTE, ADASYN

Under-sampling: Random Under-Sampling, Tomek Links

Hibrit: SMOTE + Tomek Links, SMOTE + ENN

Algoritma seviyesi: class_weight='balanced'

## Yapılan Adımlar

1. Önceki haftalardaki veri temizleme ve dönüştürme adımları aynen uygulandı (139 özellik).
2. Hedef değişkenin dağılımı incelendi: NO %53.7, >30 %35.1, <30 %11.2. Dengesizlik oranı 4.78 : 1.
3. Veri %80 eğitim, %20 test olarak stratify ile ayrıldı ve StandardScaler uygulandı.
4. 7 yeniden örnekleme yöntemi sadece eğitim setine uygulandı. Test seti orijinal dağılımında bırakıldı.
5. Her yöntemle Logistic Regression ve Random Forest eğitildi. Ayrıca veriyi değiştirmeden class_weight='balanced' denendi.
6. Dengesiz veride accuracy yanıltıcı olduğu için Balanced Accuracy, Macro F1, <30 Recall ve ROC-AUC de hesaplandı.
7. Sonuçlar tablo, grafik ve karışıklık matrisleri ile karşılaştırıldı.

## Yeniden Örnekleme Sonrası Eğitim Seti

| Yöntem | NO | >30 | <30 | Toplam |
|---|---|---|---|---|
| Orijinal | 43057 | 28138 | 9000 | 80195 |
| Random Over-Sampling | 43057 | 43057 | 43057 | 129171 |
| SMOTE | 43057 | 43057 | 43057 | 129171 |
| ADASYN | 43057 | 47536 | 42948 | 133541 |
| Random Under-Sampling | 9000 | 9000 | 9000 | 27000 |
| Tomek Links | 34526 | 19993 | 9000 | 63519 |
| SMOTE + Tomek (Hibrit) | 38973 | 39157 | 42415 | 120545 |
| SMOTE + ENN (Hibrit) | 8661 | 13550 | 34622 | 56833 |

## Sonuçlar

Logistic Regression;

| Yöntem | Accuracy | Balanced Acc | Macro F1 | <30 Recall | ROC-AUC |
|---|---|---|---|---|---|
| Orijinal | 0.5734 | 0.3908 | 0.3624 | 0.0111 | 0.6610 |
| Random Over-Sampling | 0.4984 | 0.4500 | **0.4328** | 0.3569 | 0.6550 |
| SMOTE | 0.4956 | 0.4478 | 0.4301 | 0.3591 | 0.6540 |
| ADASYN | 0.4901 | 0.4485 | 0.4323 | 0.3280 | 0.6537 |
| Random Under-Sampling | 0.4946 | 0.4469 | 0.4298 | 0.3542 | 0.6528 |
| Tomek Links | 0.5700 | 0.3891 | 0.3622 | 0.0200 | 0.6602 |
| SMOTE + Tomek (Hibrit) | 0.4773 | 0.4492 | 0.4206 | 0.4249 | 0.6538 |
| SMOTE + ENN (Hibrit) | 0.2084 | 0.3800 | 0.1803 | 0.9440 | 0.6431 |
| Class Weight (balanced) | 0.4976 | 0.4488 | 0.4318 | 0.3551 | 0.6553 |

Random Forest;

| Yöntem | Accuracy | Balanced Acc | Macro F1 | <30 Recall | ROC-AUC |
|---|---|---|---|---|---|
| Orijinal | 0.5790 | 0.3947 | 0.3645 | 0.0000 | 0.6710 |
| Random Over-Sampling | 0.5047 | 0.4563 | **0.4379** | 0.3689 | 0.6662 |
| SMOTE | 0.5528 | 0.4334 | 0.4347 | 0.1649 | 0.6575 |
| ADASYN | 0.5582 | 0.4303 | 0.4309 | 0.1107 | 0.6570 |
| Random Under-Sampling | 0.4777 | 0.4570 | 0.4246 | 0.4520 | 0.6591 |
| Tomek Links | 0.5781 | 0.3907 | 0.3577 | 0.0022 | 0.6712 |
| SMOTE + Tomek (Hibrit) | 0.5406 | 0.4375 | 0.4340 | 0.2311 | 0.6584 |
| SMOTE + ENN (Hibrit) | 0.2638 | 0.4050 | 0.2360 | 0.8973 | 0.6477 |
| Class Weight (balanced) | 0.4949 | 0.4557 | 0.4334 | 0.3929 | 0.6655 |

## Yorum

* Yöntem uygulanmadığında accuracy en yüksek çıktı ama model <30 sınıfını neredeyse hiç tahmin etmedi (doğruluk paradoksu).
* ROS, SMOTE, ADASYN, RUS ve class_weight Macro F1'i 0.36'dan yaklaşık 0.43'e, <30 recall'u 0.01'den yaklaşık 0.35'e çıkardı.
* Tomek Links tek başına sadece sınırdaki çiftleri sildiği için dengesizliği gidermedi.
* SMOTE + Tomek, LR'de dengeli yöntemler arasında en yüksek <30 recall değerini (0.425) verdi.
* SMOTE + ENN sınıflar çok iç içe olduğu için çoğunluk sınıflarını aşırı temizledi. <30 recall 0.94 oldu ama Macro F1 0.18'e düştü.
* RF'de SMOTE ve ADASYN, one-hot sütunlarda ara değerler ürettiği için <30 recall'u ROS ve RUS kadar artıramadı.
* ROC-AUC tüm yöntemlerde 0.64 - 0.67 arasında kaldı. Yöntemler ayırt etme gücünü değil karar sınırını değiştirdi.
* Macro F1'e göre en iyi yöntem her iki modelde de Random Over-Sampling oldu.
