# Diyabet Hastalarında 30 Günlük Tekrar Yatış Tahmini

BIL 431 Makine Öğrenmesi dersinin final projesi.

**Ekip:** Büşra Yılmaz, Muhammet Yıldız, Mahsun Oral  
**Danışman:** Dr. Öğr. Üyesi Zeynel Abidin Samak

## Problem

Bir diyabet hastası taburcu olduktan sonra 30 gün içinde tekrar hastaneye yatacak mı? Bunu taburcu olmadan önce tahmin edebilirsek, riskli hastalar için yakın takip planlanabilir.

[Diabetes 130-US Hospitals](https://doi.org/10.24432/C5230J) veri setini kullandık. Veride 101.766 yatış kaydı ve 71.518 farklı hasta var. Kayıtların sadece %11.2'si 30 gün içinde tekrar yatıyor, yani veri dengesiz.

## Ne yaptık

- Veriyi **hasta bazlı** böldük. Aynı hastanın kayıtları hem eğitimde hem testte olamıyor.
- Veriden bir şey öğrenen bütün ön işleme adımları her turda **sadece eğitim kısmından** öğreniyor, böylece sızıntı olmuyor.
- Temel model olarak ham veriyle Lojistik Regresyon kurduk. Sonra 7 modeli ve 4 dengesizlik yöntemini aynı 5 katlı çapraz doğrulamada karşılaştırdık.
- **Özgün katkılarımız:**
  - Hastanın önceki kayıtlarından **hasta geçmişi** özellikleri ürettik.
  - İki yatış arasındaki süreyi yaklaşık gösteren **önceki kayıtla arası** özelliğini ekledik.
  - Tanı kodlarını 3 haneli **ayrıntılı halleriyle** de kullandık.
- Dengesizliği yeniden örnekleme yerine **karar eşiği seçerek** çözdük. Eşik 0.14 çıktı.
- Boyut indirgeme (PCA, SVD, LDA) ve kümeleme (K-Means, GMM, BIRCH, Hiyerarşik, DBSCAN) yöntemlerini de denedik. Hiçbiri sonucu iyileştirmediği için final modelde kullanmadık.
- Final model: **dengeleme yapılmamış CatBoost + 0.14 eşik.**

## Sonuçlar (test kümesi)

| Model | ROC-AUC | PR-AUC | F1 | Yakalanan tekrar yatışlar |
|---|---|---|---|---|
| Temel model (Lojistik Regresyon) | 0.636 | 0.194 | 0.022 | 2334 hastanın 26'sı |
| **Final model (CatBoost)** | **0.696** | **0.258** | **0.308** | **2334 hastanın 1045'i** |

Çapraz doğrulamada final modelin ROC-AUC değeri 0.700, testte 0.696 çıktı. İkisinin bu kadar yakın olması, seçimleri yaparken test verisini kullanmadığımızı gösteriyor.

Ablasyonda üç katkımızı birden çıkarınca PR-AUC 0.258'den 0.239'a düştü. Hata analizinde modelin en çok ilk kez gelen hastalarda zorlandığını gördük: kaçırdığı hastaların %76'sı veri setindeki ilk kaydında.

## Klasör yapısı

```
Final Proje/
├── Kodlar/          1'den 9'a kadar notebook'lar
├── Rapor/           Final_Rapor.pdf ve Final_Rapor.docx
├── Sekiller/        notebook'ların ürettiği grafikler
├── Sonuclar/        sonuç tabloları (csv)
├── Splits/          hasta bazlı bölme (train/val/test indeksleri)
├── Veri/            ham veri seti (diabetic_data.csv, IDS_mapping.csv)
└── requirements.txt
```

## Nasıl çalıştırılır

1. Python 3.11 kullandık. Kütüphaneleri kurun:
   ```
   pip install -r requirements.txt
   ```
2. Veri seti `Veri/` klasöründe hazır, ayrıca indirmenize gerek yok. Veri [UCI Machine Learning Repository](https://doi.org/10.24432/C5230J)'den alındı ve CC BY 4.0 lisansıyla paylaşılıyor.
3. Notebook'ları `Kodlar/` klasöründen sırayla çalıştırın:

| Sıra | Notebook | Ne yapıyor |
|---|---|---|
| 1 | `1-veri_bolme` | Hasta bazlı train/val/test bölmesi |
| 2 | `2-veri_analizi` | Veriyi tanıma, eksik değerler, hedefle ilişkiler |
| 3 | `3-veri_onisleme` | Ön işleme ve özgün özellikler. `Veri/islenmis/` klasörünü oluşturur |
| 4 | `4-temel_model` | Ham veriyle temel model |
| 5 | `5-modeller` | 7 modelin karşılaştırılması |
| 6 | `6-dengesizlik` | Dengesizlik yöntemleri ve eşik seçimi |
| 7 | `7-boyut_indirgeme_kumeleme` | Boyut indirgeme ve kümeleme denemeleri |
| 8 | `8-ablasyon` | Katkıların tek tek çıkarılması |
| 9 | `9-test` | Final test, güven aralıkları ve hata analizi |

`Splits/` klasöründeki bölme hazır geldiği için 1. notebook'u çalıştırmasanız da olur. 3. notebook'u ise mutlaka çalıştırın, çünkü sonraki notebook'lar onun oluşturduğu veriyi okuyor.

**Not:** CatBoost olan notebook'lar uzun sürüyor. Bizim bilgisayarımızda 6, 7 ve 8. notebook'ların her biri 1 ile 3 saat arası sürdü. Bütün denemelerde rastgelelik tohumu 42.
