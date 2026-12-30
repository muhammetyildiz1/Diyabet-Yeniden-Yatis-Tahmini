##### Yapılan Adımlar

1. Önceki ödevdeki kodlar değiştirilmeden kullanıldı.
2. Autoencoder sklearn'deki MLPRegressor ile yapıldı.
3. Eğitimden sonra sadece encoder kısmı kullanılarak veriler latent boyuta indirildi.
4. Latent boyut için 8, 16, 32 ve 64 denendi, doğrulama setinde en iyi sonucu 64 verdi.
5. Latent veriler üzerinde Logistic Regression eğitildi ve test setinde denendi.
6. K-Means için önce dirsek yöntemi ile K = 1-10 arası WCSS grafiği çizildi. Sınıf sayısı 3 olduğu için K = 3 seçildi.
7. K-Means etiket kullanmadığı için her küme, içinde en çok hangi sınıf varsa o sınıf olarak kabul edildi.
8. 4 yöntemin sonuçları tablo ve grafik ile karşılaştırıldı.



##### Sonuçlar

PCA + K-NN;

* Boyut: 139 → 89
* Accuracy: 0.5383
* F1 Score: 0.4992

LDA + K-NN;

* Boyut: 139 → 2
* Accuracy: 0.5710
* F1 Score: 0.5183

Autoencoder + Logistic Regression;

* Boyut: 139 → 64
* Accuracy: 0.5615
* F1 Score: 0.4820

Autoencoder + K-Means;

* Boyut: 139 → 64
* Accuracy: 0.5369
* F1 Score: 0.3751

