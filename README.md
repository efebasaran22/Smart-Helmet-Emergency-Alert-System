# 🛡️ Akıllı Kask ve Acil Durum Uyarı Sistemi (IoT)

> **🚧 Proje Geliştirme ve Tasarım Aşamasındadır**
> Bu depo, projenin teknik mimarisini, donanım bileşenlerini ve geliştirme aşamalarını içermektedir.

Bu çalışma, motosiklet kullanıcılarının güvenliğini artırmak amacıyla, olası bir kaza anında sürücünün konumunu ve durumunu otomatik olarak acil durum kişilerine bildiren bir IoT sistemidir.

### 🛠️ Teknik Mimari ve Donanım
Sistemin kalbinde düşük güç tüketimi ve yerleşik Wi-Fi/Bluetooth özellikleriyle **ESP32** mikrodenetleyicisi yer almaktadır.

* **ESP32:** Ana işlem birimi ve veri kontrolü.
* **MPU6050 (İvmeölçer ve Jiroskop):** Darbe, ani yavaşlama ve kaskın açısını algılayarak kaza tespiti yapar.
* **SIM800L GSM Modülü:** Hücresel ağ üzerinden acil durum numaralarına SMS gönderimi ve arama yapılmasını sağlar.
* **C++ (Arduino):** Gömülü sistem yazılım dili.

### 🚀 Hedeflenen Özellikler
1. **Darbe Tespiti:** MPU6050'den gelen G-kuvveti verilerinin analizi ile kaza anının belirlenmesi.
2. **Otomatik SMS/Arama:** Kazanın ardından sürücüden onay alınamazsa, önceden belirlenen numaralara konum verisiyle birlikte uyarı gönderilmesi.
3. **Güç Yönetimi:** Kask kullanımda değilken uyku moduna geçerek pil tasarrufu sağlanması.

### 📈 Mevcut Durum
Şu an projenin donanım seçimleri tamamlanmış olup, sensör kalibrasyonu ve GSM modülü entegrasyonu üzerine Ar-Ge çalışmaları devam etmektedir.
