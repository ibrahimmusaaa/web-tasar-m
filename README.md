# Uludağ Kahve Durağı

## 10. hafta ödevi:
 
**Canlı adres:** https://ibrahimmusa.com.tr/
 
## Stil rehberi
 
**Zorluk:** Yaşlı kullanıcı ve renk körlüğü uyumu (yüksek kontrast, büyük yazı, belirgin odak ve kenarlık).
 
| Değişken | Renk | Kullanım |
|---|---|---|
| `--ana` | #102A2E | Ana metin ve koyu zeminler |
| `--ikincil` | #2F4F53 | İkincil metin ve kenarlıklar |
| `--sutlu` | #DCE7E5 | Kart ve kutu yüzeyleri |
| `--krema` | #F7FAF9 | Sayfa zemini ve açık yazı |
| `--vurgu` | #9A3B00 | Buton, etiket ve fiyat |
 
| Değişken | Yazı tipi | Kullanım |
|---|---|---|
| `--baslik-font` | Lora | Başlıklar |
| `--govde-font` | Poppins | Gövde metni |
 
## Erişilebilirlik raporu
 
**Lighthouse erişilebilirlik puanı:** 73 / 100
 
Düzelttiğimiz 3 şey:
 
1. **Alternatif metin:** Hakkımızda bölümündeki fotoğrafta `alt` yoktu, açıklayıcı bir metin ekledim.
2. **Renk kontrastı:** Vurgu rengini #C65102'den #9A3B00'e değiştirip koyulaştırdık; buton ve fiyat yazıları daha rahat okunuyor.
3. **Klavye odağı:** Koyu zeminde koyu odak çerçevesi görünmüyordu. Bu alanlarda çerçeveyi kırık beyaz yaptım.

   
 <img width="638" height="521" alt="image" src="https://github.com/user-attachments/assets/918163bb-21d2-4238-8f93-26df662c358f" />

 ## 11. Hafta ödevi:
 
 
### Figma tasarımı

 #figma bağlantım:
 
**https://mauve-near-59615112.figma.site** 
 
Ana sayfa tasarımında üst bant, kahraman, kartlar, içerik + yan sütun ve alt bilgi bulunur. Renkler ve yazı tipleri 10. haftanın stil rehberinden alındı.
 
### Tasarımı koda uydurma

 **görseller**
 <img width="1905" height="958" alt="image" src="https://github.com/user-attachments/assets/dcc7a44b-85d3-4e13-ad0f-921f4316b03f" />

<img width="2294" height="4096" alt="screenshot" src="https://github.com/user-attachments/assets/b0a9d8da-7a15-48dd-a62d-a9e915dd204b" />

## 12. Hafta
 
### İstem karşılaştırması
 
Yeni bölüm: **iletişim formu**. İki istemin sonucu da Claude ile üretildi (`kotu-istem-sonucu.html`, `iyi-istem-ilk-sonuc.html`).
 
**Kötü istem**
 
```
iletişim formu yap
```
 
**İyi istem**
 
```
Sen deneyimli bir ön yüz geliştiricisisin. "Uludağ Kahve Durağı" kafe sitesine yeni bir iletişim formu bölümü ekleyeceğim. Sadece HTML, CSS ve JavaScript yaz, kütüphane kullanma.
 
Bağlam: Site tek sayfa, hedef kitle öğrenciler ve akademisyenler; yaşlı kullanıcılar ve renk körlüğü de gözetiliyor.
CSS değişkenleri hazır: --ana #102A2E, --ikincil #2F4F53, --sutlu #DCE7E5, --krema #F7FAF9, --vurgu #9A3B00. Yazı tipleri: başlıklar Lora, metin Poppins. Başka renk veya yazı tipi kullanma. Sayfada .wrap (max 1040px) ve h2.title sınıfları var.
 
Form alanları: ad soyad, e-posta, konu (açılır liste: Soru, Öneri, Şikâyet, Toplu sipariş), mesaj (en az 10 karakter).
Kurallar:
- Her alanın görünür <label>'ı olsun, yer tutucu etiket yerine geçmesin.
- Doğrulama JavaScript ile yapılsın, hata mesajları Türkçe olsun.
- Sunucu yok: gönderme uludagkahveduragi@gmail.com adresine mailto ile yapılsın.
- Spam için gizli bir tuzak alan ekle; alanlara maxlength koy.
- Giriş alanları en az 48px yüksekliğinde, yazılar en az 16px olsun; masaüstünde iki sütun, telefonda tek sütun.
- Klavye ve ekran okuyucu ile kullanılabilsin.
Çıktı: bölümün HTML'i, CSS'i ve JS'i ayrı kod blokları olarak, kısa açıklamayla.
```
 
Denetim listesine göre puanlama (0 = yok, 1 = kısmen, 2 = tam):
 
| Ölçüt | Kötü istem | İyi istem |
|---|---|---|
| Her alanın görünür etiketi var | 0 | 2 |
| Doğrulama (e-posta, zorunlu alan) | 0 | 1 |
| Hata mesajı hangi alanın hatalı olduğunu söylüyor | 0 | 0 |
| Site renkleri ve yazı tipleri kullanılmış | 0 | 1 |
| Telefonda düzgün görünüyor | 1 | 2 |
| Gönderme çalışıyor ve geri bildirim doğru | 0 | 1 |
| Spam ve uzunluk koruması var | 0 | 2 |
| Site diline uyum (Türkçe, mevcut sınıflar) | 1 | 2 |
| **Toplam** | **2 / 16** | **11 / 16** |
 
**Sonuç:** Kötü istem yer tutucuyla etiket yerine geçen, doğrulaması ve gönderimi olmayan bir form üretti. İyi istem çalışan, site stiline uyan bir form üretti ama onda da düzeltilmesi gereken hatalar çıktı.
 
### Denetim raporu
 
İyi istemin kodu denetlendi, düzeltilip siteye eklendi (`#yaz` bölümü).
 
| # | Bulunan hata | Düzeltme |
|---|---|---|
| 1 | Konu listesi ve mesaj kutusu sitenin yazı tipini almıyor (`font-family` yalnızca `button, input` için verilmişti) | `select` ve `textarea` için `font:inherit` eklendi |
| 2 | E-posta kontrolü yalnızca `@` işaretine bakıyordu, `ali@` gibi eksik adres kabul ediliyordu | Düzenli ifade (regex) ile `ad@alanadi.uzanti` biçimi zorunlu yapıldı |
| 3 | Hata mesajı genel ("Lütfen tüm alanları doğru doldurun"), hangi alanın hatalı olduğu belli değildi; odak da taşınmıyordu | Hatalı alanı söyleyen mesaj, `aria-invalid`, kalın kenarlık ve ilk hatalı alana odak eklendi |
| 4 | Mail uygulaması açılınca "Mesajınız gönderildi" yazıyordu; kullanıcı göndermeyi iptal edebilir | Mesaj "E-posta uygulamanız açıldı, göndermeyi unutmayın" olarak değiştirildi, form artık sıfırlanmıyor |

 

