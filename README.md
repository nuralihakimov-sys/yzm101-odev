# YZM101 - Ödev: Algoritma ve Dokümantasyon

* **Öğrenci Adı Soyadı:** Nurali Hakimov
* **Öğrenci Numarası:** 250411107
* **Seçilen Senaryo:** Senaryo 'A' -- ATM Para Çekme

## 1. Problem Tanımı ve Süreç
Bu sistem, kullanıcının ATM'den para çekme sürecini modeller. Kullanıcının kartını takmasıyla başlar, en fazla 3 deneme hakkı tanınarak PIN doğrulaması yapar, PIN doğruysa talep edilen tutar ile bakiye kontrolü gerçekleştirir, bakiye yeterliyse parayı ve kartı teslim ederek süreci tamamlar.

## 2. Sözde Kod (Pseudocode)
```text
1. BAŞLA
2. GİRDİ: Kartı tak ve Hak = 3 olarak belirle
3. GİRDİ: PIN kodunu kullanıcıdan al
4. EĞER (PIN Yanlış) İSE: Hak = Hak - 1; EĞER (Hak == 0) İSE ÇIKTI: "Kart Bloke" ve BİTİR; DEĞİLSE 3. adıma dön
5. GİRDİ: Çekilecek tutarı al
6. EĞER (Bakiye < Tutar) İSE:
7.     ÇIKTI: "Yetersiz Bakiye"
8. DEĞİLSE:
9.     Bakiye = Bakiye - Tutar; ÇIKTI: "Parayı ve Kartı Alınız"
10. BİTİR
```

**3. Akış Şeması (Flowchart)**

![Akış Şeması](atm_flowchart.png)

**4. Kullanılan Araçlar ve Karşılaşılan Zorluklar**
* **Akış Şeması Aracı:** draw.io
* **Kısa Değerlendirme:** PIN doğrulama aşamasında 3 deneme hakkının döngüsel mantığını ve yanlış giriş durumunda kartın bloke edilmesi kontrolünü akış şemasında dallandırırken karar mekanizmasını doğru bağlamakta zorlandım ancak adımları kontrol ederek tamamladım.

**5.** https://github.com/nuralihakimov-sys/yzm101-odev
