---
layout: default
title: Platform bağlantıları
ust: Rehber
ozet: Her platformu nasıl bağlayacağınızı, hangi izinlerin gerektiğini ve en sık takılınan yerleri burada topladık.
permalink: /platformlar/
---

## Önce kısa bir açıklama

PrinceX Suite platformlara kendi sunucumuz üzerinden bağlanmıyor. Her platform için o platformun geliştirici sitesinde kendi uygulamanızı açıyorsunuz, uygulamanın kimliğini ve gizli anahtarını programa giriyorsunuz. Bağlantı doğrudan sizinle platform arasında kuruluyor. Gizli anahtar bilgisayarınızda şifreli duruyor.

Biraz uğraştırıyor, farkındayız. Ama bunun karşılığında hesaplarınızın anahtarları hiçbir zaman başka birinin sunucusundan geçmiyor ve bir platformun kotası dolduğunda bu sadece sizi etkiliyor.

Hesaplar sayfasında bir platformun yanındaki Uygulama tanımla düğmesine bastığınızda açılan pencere, geliştirici sitesine yazmanız gereken yönlendirme adresini (Redirect URI) gösteriyor. Varsayılan adresler şunlar:

```
http://localhost:5000/api/oauth/meta/callback      Instagram ve Facebook
http://localhost:5000/api/oauth/x/callback         X
http://localhost:5000/api/oauth/tiktok/callback    TikTok
http://localhost:5000/api/oauth/google/callback    YouTube ve Google Drive
```

Ayarlar'da bir dış erişim adresi tanımladıysanız bu adresler `localhost` yerine o adresle başlar. Kafanız karışmasın diye pencerede yazanı aynen kopyalayın.

## Instagram ve Facebook

İkisi aynı Meta uygulamasını kullanıyor. Bir kez bağlandığınızda bütün Facebook Sayfalarınız ve onlara bağlı Instagram hesapları birlikte geliyor.

Başlamadan önce Instagram hesabınızın işletme ya da içerik üretici hesabı olduğundan ve bir Facebook Sayfasına bağlı olduğundan emin olun. Kişisel Instagram hesapları API'ye kapalı. Facebook tarafında da sadece Sayfalara paylaşım yapılabiliyor, kişisel profilinize yapılamıyor.

1. [developers.facebook.com](https://developers.facebook.com/) adresinde yeni bir uygulama açın.
2. Uygulamaya Instagram ve Sayfa yönetimi kullanım durumunu ekleyin. Facebook ile giriş ayarlarına yönlendirme adresini yazın.
3. Aşağıdaki tablodaki izinleri ekleyin.
4. Uygulama ayarlarında Temel bölümündeki uygulama kimliğini ve gizli anahtarı PrinceX Suite'te Hesaplar > Instagram > Uygulama tanımla penceresine girin.
5. Hesap ekle'ye basın. Facebook penceresi açılınca doğrudan Devam'a basmayın, Ayarları düzenle'yi seçip Sayfalarınızı ve Instagram hesaplarınızı tek tek işaretleyin.

| İzin | Ne için | Nasıl açılıyor |
|---|---|---|
| `pages_show_list`, `pages_read_engagement`, `pages_manage_posts`, `read_insights` | Sayfaları görmek, Sayfaya paylaşmak, istatistikler | Her zaman istenir |
| `instagram_basic`, `instagram_content_publish`, `instagram_manage_insights` | Instagram hesabı, paylaşım, istatistikler | Her zaman istenir |
| `business_management` | Business Suite altındaki Sayfalar | "Sayfalarım bir İşletme Portföyü altında" |
| `instagram_manage_comments` | Yorumlara cevap vermek, gizlemek, silmek | "Instagram yorum yönetimi" |
| `instagram_manage_messages`, `pages_manage_metadata` | Mesaj kutusu | "Instagram mesajları" |

Son üç satırdaki izinler isteğe bağlı. Hesaplar > Uygulama bilgileri penceresindeki anahtarlarla açılıyor. Aynı pencerede bağlanırken hangi izinlerin isteneceği liste hâlinde yazıyor, oradan kontrol edebilirsiniz. Bir izni açtıktan sonra hesabı yeniden bağlamanız gerekiyor.

Mesajları kullanacaksanız Instagram uygulamasında da bir ayarı açmanız lazım: Ayarlar > Mesajlar ve hikâye yanıtları > Mesaj kontrolleri > Bağlı araçlar > Mesajlara erişime izin ver.

<div class="note warn" markdown="1">
Meta uygulaması geliştirme modundayken ona sadece uygulamada rolü olan kişiler bağlanabiliyor: yönetici, geliştirici ya da test kullanıcısı. Başkalarının hesaplarını bağlamak için Meta'nın uygulama incelemesinden geçmek gerekiyor. Her müşteri kendi Meta uygulamasını açarsa bu adıma gerek kalmıyor.
</div>

## X

1. [developer.x.com](https://developer.x.com/) adresinde bir proje ve uygulama oluşturun.
2. User authentication settings bölümünde OAuth 2.0'ı açın, uygulama türü olarak Web App'i seçin, yönlendirme adresini ekleyin.
3. Client ID ve Client Secret'ı PrinceX Suite'te Hesaplar > X > Uygulama tanımla penceresine girip hesabı bağlayın.

İstenen izinler `tweet.read`, `tweet.write`, `users.read`, `media.write` ve `offline.access`.

<div class="note warn" markdown="1">
X API'yi kullandıkça ödüyorsunuz. Geliştirici hesabınızdaki kredi biterse paylaşım da istatistik de duruyor ve panelde "X hatası (402): credits depleted" yazıyor. Krediyi X geliştirici konsolunda Billing bölümünden yüklüyorsunuz. Masrafı düşük tutmak için program X istatistiklerini sadece son 30 günün gönderileri için ve her gönderi için günde en fazla iki kez okuyor.
</div>

## TikTok

1. [developers.tiktok.com](https://developers.tiktok.com/) adresinde bir uygulama açın, Login Kit ve Content Posting API ürünlerini ekleyin.
2. Yönlendirme adresini girin. TikTok sadece HTTPS adres kabul ediyor, bu yüzden önce bir dış erişim adresi ayarlamanız gerekiyor ([Kurulum]({{ '/kurulum/#telefondan-ve-agdaki-diger-cihazlardan-erisim' | relative_url }}) sayfasında anlattık).
3. Client Key ve Client Secret'ı Hesaplar > TikTok > Uygulama tanımla penceresine girip hesabı bağlayın.

İstenen izinler `user.info.basic`, `video.publish` ve `video.list`.

TikTok uygulamanızı incelemeden geçirene kadar oradan gelen paylaşımları gizli olarak yayınlıyor. İnceleme tamamlanınca herkese açık paylaşım yapabiliyorsunuz.

## YouTube

1. [console.cloud.google.com](https://console.cloud.google.com/) adresinde bir proje açın.
2. YouTube Data API v3 ve YouTube Analytics API'yi etkinleştirin.
3. OAuth izin ekranını doldurun, "Web uygulaması" türünde bir OAuth istemcisi oluşturup yönlendirme adresini ekleyin.
4. İstemci kimliğini ve gizli anahtarı Hesaplar > YouTube > Uygulama tanımla penceresine girip kanalı bağlayın.

İstenen izinler `youtube.upload`, `youtube.readonly` ve `yt-analytics.readonly`.

Dikey ya da kare olan ve 3 dakikayı geçmeyen videoları Shorts olarak gönderebiliyorsunuz, program açıklamaya `#Shorts` ekliyor. Google'ın doğrulamadığı projelerden yüklenen videoları YouTube bazen gizliye alabiliyor. API'nin günlük bir kotası da var.

## Google Drive

YouTube için açtığınız Google projesini ve aynı yönlendirme adresini kullanıyor.

1. Projede Google Drive API'yi etkinleştirin.
2. İzin ekranına `drive.readonly` ve `drive.file` kapsamlarını ekleyin.
3. PrinceX Suite'te Hesaplar > Google Drive > Bağla.

Bağladıktan sonra Yeni içerik sayfasındaki Google Drive sekmesinden videoyu seçiyorsunuz. Video bilgisayarınıza indirilip tekrar yüklenmiyor, program onu doğrudan Drive'dan alıyor. İsterseniz bilgisayardan yüklediğiniz videoların bir kopyasını Drive'a yedekletebilirsiniz.

## Sık takılınan yerler

<details markdown="1">
<summary>"Bu Facebook hesabında yönetilen bir Sayfa bulunamadı"</summary>

Çoğunlukla iki sebepten biri. Ya Facebook penceresinde Sayfa seçilmedi (yeniden bağlanırken Devam yerine Ayarları düzenle'yi seçip Sayfalarınızı işaretleyin) ya da Sayfa bir İşletme Portföyü altında. İkincisi için Meta uygulamanıza `business_management` iznini ekleyin, Uygulama bilgileri penceresinde "Sayfalarım bir İşletme Portföyü altında" anahtarını açın ve tekrar bağlanın.
</details>

<details markdown="1">
<summary>Facebook'ta "Uygulama aktif değil" yazıyor</summary>

Meta uygulamanız geliştirme modunda ve giriş yapan Facebook hesabının uygulamada rolü yok. Telefonda sık oluyor, çünkü telefonun tarayıcısında başka bir Facebook hesabı açık kalmış olabiliyor. Tarayıcıda uygulamayı açtığınız hesapla giriş yapın ya da kullandığınız hesabı Uygulama rolleri > Roller bölümünden geliştirici veya test kullanıcısı olarak ekleyin.

Her hesapta aynı hatayı görüyorsanız uygulama panosunun üstüne bakın. Meta bazen uygulamayı bir kontrol bekletmek için kısıtlıyor ve orada yazıyor.
</details>

<details markdown="1">
<summary>"Requires instagram_manage_messages permission" ya da yorum izni hatası</summary>

İzin Meta uygulamanızda ekli olsa bile hesabınızın bağlantısına girmemiş. Şunları sırayla deneyin:

1. Uygulama bilgileri penceresinde ilgili anahtarı açıp Kaydet'e basın. "Bağlanırken istenecek izinler" listesinde izni görmelisiniz.
2. Hesabı yeniden bağlayın. Facebook penceresinde iznin işaretli olduğuna bakın.

Bağlantıdan sonra Facebook'un vermediği bir izin olursa Hesaplar sayfasında adıyla yazıyor. Daha önce bir kez reddettiğiniz izinler de yeniden bağlanırken tekrar soruluyor.
</details>

<details markdown="1">
<summary>X'te "Payment Required: credits depleted"</summary>

X geliştirici hesabınızın kredisi bitmiş. Billing bölümünden kredi yükleyince paylaşım ve istatistik kaldığı yerden devam ediyor.
</details>

<details markdown="1">
<summary>TikTok'a giden videolar gizli görünüyor</summary>

TikTok, incelemeden geçmemiş uygulamalardan gelen paylaşımları sadece gizli olarak kabul ediyor. TikTok geliştirici sitesinden uygulamanızı incelemeye gönderin.
</details>

<details markdown="1">
<summary>Bir yayın başarısız oldu, sebebini nereden görürüm?</summary>

Yayın kuyruğunda Başarısız sekmesine geçin, ilgili satırın menüsünden Yayın günlüğü'nü açın. Programın attığı her adım ve platformun döndürdüğü hata mesajı orada yazıyor. Geçici hataları program zaten birkaç kez yeniden deniyor.
</details>

## Instagram'da yapamadıklarımız

Bunları biz de isterdik ama Instagram'ın API'si izin vermiyor. Resmî API'yi kullanan başka paneller de bu yüzden yapamıyor:

- Müzik kütüphanesinden şarkı eklemek, hikâyeye anket, bağlantı veya soru çıkartması koymak, filtre kullanmak.
- Yayınlanmış bir gönderinin açıklamasını değiştirmek ya da gönderiyi silmek.
- Canlı yayın açmak, not ve öne çıkan paylaşmak.
- Birini takip etmek, beğenmek, akışa veya keşfete bakmak, başkasının gönderisine yorum yazmak.

Mesajlarda da bir sınır var: Instagram yalnızca size son 24 saat içinde yazmış kişilere cevap vermenize izin veriyor.
