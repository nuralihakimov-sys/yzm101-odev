# YZM101 - Ödev

* **Öğrenci Adı Soyadı:** Nurali Hakimov
* **Öğrenci Numarası:** 250411107
* **Seçilen Senaryo:** Senaryo 'A' -- ATM Para Çekme

## 1. Problem Tanımı ve Süreç
Bu sistem, kullanıcının ATM'den para çekme sürecini modeller. Kullanıcının kartını takmasıyla başlar, en fazla 3 deneme hakkı tanınarak PIN doğrulaması yapar, PIN doğruysa talep edilen tutar ile bakiye kontrolü gerçekleştirir, bakiye yeterliyse parayı ve kartı teslim ederek süreci tamamlar.

1. BAŞLA
2. GİRDİ: Kartı tak ve Hak = 3 olarak belirle
3. GİRDİ: PIN kodunu kullanıcıdan al
4. EĞER (PIN Yanlış) İSE:
5.     Hak = Hak - 1; EĞER (Hak == 0) İSE ÇIKTI: "Kart Bloke Edildi" ve BİTİR; DEĞİLSE Adım 3'e dön
6. GİRDİ: Çekilecek tutarı kullanıcıdan al
7. EĞER (Bakiye < Tutar) İSE:
8.     ÇIKTI: "Yetersiz Bakiye"
9. DEĞİLSE:
10.    Bakiye = Bakiye - Tutar; ÇIKTI: "Parayı ve Kartı Alınız"
11. BİTİR
