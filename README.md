# BIL 431 Makine Öğrenmesi

Adıyaman Üniversitesi Bilgisayar Mühendisliği, BIL 431 Makine Öğrenmesi dersi için yaptığımız çalışmalar. Haftalık ödevlerin çoğunu ve final projesini Diabetes 130-US Hospitals veri seti üzerinde yaptık.

**Ekip:** Büşra Yılmaz, Muhammet Yıldız, Mahsun Oral  
**Danışman:** Dr. Öğr. Üyesi Zeynel Abidin Samak

## Final Proje

**Diyabet hastalarında 30 günlük tekrar yatış tahmini.** Hasta bazlı ve sızıntısız bir düzende 7 model ve 4 dengesizlik yöntemini karşılaştırdık. Hasta geçmişi, önceki kayıtla arası ve ayrıntılı tanı kodları gibi yeni özellikler ekledik. Final modelimiz dengelemesiz CatBoost ve 0.14 karar eşiği. Test kümesinde ROC-AUC değerini 0.636'dan 0.696'ya, F1 değerini 0.022'den 0.308'e çıkardık.

Ayrıntılar, sonuçlar ve çalıştırma adımları [Final Proje](Final%20Proje/) klasöründeki README'de.

## Ödevler

| Hafta | Konu |
|---|---|
| [3](Ödevler/hafta3) | Literatür taraması |
| [4](Ödevler/hafta4) | Lojistik regresyonu sıfırdan yazma (heart-statlog veri seti) |
| [5](Ödevler/hafta5) | Veri temizleme, eksik değerler ve korelasyon haritası |
| [6](Ödevler/hafta6) | A1Cresult sütunundaki boş değerleri lineer regresyonla doldurma |
| [10](Ödevler/hafta10) | PCA ve LDA ile boyut indirgeme, K-NN |
| [11](Ödevler/hafta11) | Autoencoder ve K-Means |
| [12](Ödevler/hafta12) | Dengesiz veri yöntemleri: over-sampling, SMOTE, under-sampling, SMOTE + Tomek |

Her haftanın klasöründe kodlar, grafikler ve yapılan adımların kısa açıklaması var.
