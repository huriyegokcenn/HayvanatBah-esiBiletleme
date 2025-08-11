# HayvanatBah-esiBiletleme
📌 Proje Tanımı
Bu proje, hayvanat bahçesi için biletleme ve kullanıcı yönetim sistemini içeren bir yazılım geliştirme çalışmasıdır. Kullanıcılar sistem üzerinden bilet satın alabilir, QR kod ile giriş yapabilir, geçmiş biletlerini görüntüleyebilir ve sistemden bildirim alabilir. Projede Scrum yazılım geliştirme metodolojisi kullanılmıştır.

🛠 Kullanılan Teknolojiler ve Araçlar
Java (Java Swing ile masaüstü arayüz)

PostgreSQL (veritabanı)

JUnit 5 (birim testleri)

Tasarım Kalıpları

Factory Method (Creational)

Observer Pattern (Behavioral)

📅 Proje Aşamaları
1️⃣ Tasarım Aşaması (2. Rapor)
Yöntem: Scrum seçildi.

ER Diyagramı: Kullanıcı, bilet, giriş gibi tablolar tanımlandı.

Avantajlar: Küçük ekip uyumu, adım adım geliştirme, erken hata tespiti.

2️⃣ Kodlama ve Test (3. Rapor)
Özellik: Bilet Yönetim Sistemi

Kullanıcı kayıt ve bilet satın alma

QR kod üretimi ve doğrulama

Giriş kayıtlarının tutulması

Tasarım Kalıbı: Factory Method

Farklı bilet türleri için nesne üretimi (OgrenciBileti, YetiskinBileti, VipBileti)

Testler: Kullanıcı ve bilet kaydı, QR kod doğrulama, nesne üretim testi

3️⃣ Kodlama ve Test (5. Rapor)
Özellik: Kullanıcı Yönetim Sistemi

Kullanıcı giriş/kayıt

Satın alınan biletlerin görüntülenmesi

Geçmiş bilet alımlarının listelenmesi

Bilet alımında bildirim gönderimi

Tasarım Kalıbı: Observer Pattern

Kullanıcıların otomatik bildirim alması

Gevşek bağlı ve genişletilebilir bildirim sistemi

Testler: Veritabanından bilet listeleme, bildirim gönderme testi
