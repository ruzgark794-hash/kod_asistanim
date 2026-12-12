# Kod-Asistan v0.1

## Proje Yazarı

Ad Soyad: ______________________________

## Projenin Amacı

Kod-Asistan v0.1; kullanıcılara günlük çalışmalarında hesaplama, sıralama, veri düzenleme, sayı kontrolü ve benzeri işlemlerde yardımcı olacak dijital bir asistan geliştirmeyi amaçlamaktadır.

Bu proje, başlangıç aşamasında basit işlemleri otomatik hâle getirerek kullanıcıların zamandan tasarruf etmesini ve hatalı işlem yapmasını azaltmayı hedefler.

## Projenin Hedefleri

### v1.0 Hedefleri

- Kullanıcıdan sayı veya metin girdisi alma
- Temel dört işlem ve yüzde hesaplamaları yapma
- Metinleri alfabetik veya sayısal şekilde sıralama
- Geçersiz girişlerde kullanıcıyı bilgilendirme
- Basit ve anlaşılır bir menü arayüzü hazırlama
- Hesaplama sonuçlarını ekranda gösterme
- Kodlar için temel testler oluşturma

### v2.0 Hedefleri

- Kullanıcı hesapları ve oturum geçmişi ekleme
- Daha fazla hesaplama türü sunma
- Dosya yükleme ve dosyadan veri işleme
- Hesaplama sonuçlarını dışarı aktarma
- Mobil cihazlarla uyumlu arayüz geliştirme
- Çoklu dil desteği ekleme
- Çevrimdışı çalışma desteği sağlama

### Gelecek Sürüm Hedefleri

- Yapay zekâ destekli öneriler sunma
- Bulut tabanlı depolama desteği ekleme
- Erişilebilirlik seçeneklerini geliştirme
- Kullanıcı gizlilik ve güvenlik ayarlarını artırma
- Büyük veri setlerinde performans iyileştirmeleri yapma
- Açık kaynak proje standartlarını geliştirme

## Projenin Kapsamı

Kod-Asistan v0.1 adlı proje ilk sürümünde şu işlemleri yapacaktır:

- İki veya daha fazla sayı arasında toplama, çıkarma, çarpma ve bölme işlemleri
- Yüzde hesaplama
- Sayı veya kelime listesini sıralama
- Girişlerin boş, metinsel veya sayısal olma durumlarını kontrol etme
- Girilen kritere göre "eşik altında", "eşikte" veya "eşik üstünde" sonucunu gösterme
- Sonuçları yalnızca ekranda gösterme

Bu sürümde otomatik veri toplama, kişisel veri saklama, ödeme işlemleri veya harici hizmetlere bağlantı bulunmayacaktır.

### Kritik Eşik Mantığı

Aşağıdaki sözde kod, bir sayının kritik eşiğe göre değerlendirilmesini gösterir:

```text
BAŞLA

1. Kullanıcıdan bir sayı al.
2. Sayı boşsa kullanıcıya "Lütfen bir değer giriniz." mesajını göster.
3. Girilen değer sayıya dönüştürülemiyorsa kullanıcıya
   "Geçerli bir sayı giriniz." mesajını göster.
4. Kritik eşik değerini belirle.
5. Girilen değer kritik eşikten küçükse
   "Eşik altında" sonucunu göster.
6. Girilen değer kritik eşiğe eşitse
   "Eşikte" sonucunu göster.
7. Girilen değer kritik eşikten büyükse
   "Eşik üstünde" sonucunu göster.
8. Sonucu ekrana yazdır.
9. İşlemi sonlandır.

BİTİR
