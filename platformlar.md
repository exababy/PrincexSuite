---
layout: default
title: Platform bağlantıları
ust: Rehber
ozet: Instagram, Facebook, X, TikTok, YouTube ve Google Drive'ı PrinceX Suite'e bağlama; gereken izinler ve sık karşılaşılan sorunlar.
permalink: /platformlar/
---

## Nasıl çalışır?

PrinceX Suite her platformun resmî API'sini kullanır. Her platform için o platformun geliştirici panelinde **kendi uygulamanızı** oluşturur, uygulamanın istemci kimliğini ve gizli anahtarını **Hesaplar → Uygulama tanımla** penceresine girersiniz. Gizli anahtar cihazınızda şifreli saklanır ve başka bir yere gönderilmez.

Aynı pencere, platformun geliştirici paneline eklemeniz gereken **yönlendirme adresini (Redirect URI)** gösterir ve kopyalar:

```
http://localhost:5000/api/oauth/meta/callback      Instagram + Facebook
http://localhost:5000/api/oauth/x/callback         X
http://localhost:5000/api/oauth/tiktok/callback    TikTok
http://localhost:5000/api/oauth/google/callback    YouTube + Google Drive
```

<div class="note" markdown="1">
**Dış erişim adresi** tanımladıysanız (Ayarlar → Genel), yönlendirme adresleri `localhost` yerine o adresle başlar. Pencerede gösterilen adresi aynen kullanın.
</div>

## Instagram ve Facebook (Meta)

Instagram ve Facebook aynı Meta uygulamasını kullanır. Tek bağlantıyla bütün Facebook Sayfalarınız ve bunlara bağlı Instagram hesapları birlikte eklenir.

**Ön koşullar**

- Instagram hesabı **işletme** veya **içerik üretici** hesabı olmalı ve bir **Facebook Sayfasına** bağlı olmalıdır.
- Facebook'ta yalnızca Sayfalara paylaşım yapılabilir; kişisel profillere API ile paylaşım yapılamaz.

**Adımlar**

1. [Meta for Developers](https://developers.facebook.com/) üzerinde bir uygulama oluşturun.
2. Uygulamaya Instagram ve Sayfa yönetimi kullanım durumunu ekleyin; Facebook ile giriş ayarlarına PrinceX Suite'in gösterdiği yönlendirme adresini ekleyin.
3. Aşağıdaki izinleri uygulamaya ekleyin.
4. **Uygulama ayarları → Temel** bölümündeki Uygulama Kimliği ve Uygulama Gizli Anahtarı'nı PrinceX Suite'te **Hesaplar → Instagram → Uygulama tanımla** penceresine girin.
5. **Hesap ekle**'ye basın. Facebook penceresinde **Ayarları düzenle**'yi seçip Sayfalarınızı ve Instagram hesaplarınızı işaretleyin.

**İzinler**

| İzin | Kullanım | Panelde |
|---|---|---|
| `pages_show_list`, `pages_read_engagement`, `pages_manage_posts`, `read_insights` | Sayfaları listeleme, Sayfaya yayın, Sayfa istatistikleri | Her zaman istenir |
| `instagram_basic`, `instagram_content_publish`, `instagram_manage_insights` | Instagram hesabı, yayın, istatistikler | Her zaman istenir |
| `business_management` | İşletme Portföyü altındaki Sayfalar | "Sayfalarım bir İşletme Portföyü altında" anahtarı |
| `instagram_manage_comments` | Yorumları okuma, yanıtlama, gizleme, silme | "Instagram yorum yönetimi" anahtarı |
| `instagram_manage_messages`, `pages_manage_metadata` | Mesaj kutusu | "Instagram mesajları" anahtarı |

İsteğe bağlı izinler **Hesaplar → Uygulama bilgileri** penceresindeki anahtarlarla açılır. Pencere, bağlanırken istenecek izinlerin tam listesini gösterir. Bir izni açtıktan sonra hesabı yeniden bağlayın.

**Mesajlar için ek ayar:** Instagram uygulamasında **Ayarlar → Mesajlar ve hikâye yanıtları → Mesaj kontrolleri → Bağlı araçlar → Mesajlara erişime izin ver** seçeneği açık olmalıdır.

<div class="note warn" markdown="1">
Meta uygulaması **Geliştirme** modundayken yalnızca uygulamada rolü olan kişiler (yönetici, geliştirici, test kullanıcısı) bağlanabilir. Başka kişilerin hesaplarını bağlamak için Meta'nın uygulama incelemesi ve işletme doğrulaması gerekir. Her müşteri kendi Meta uygulamasını oluşturursa bu gerekmez.
</div>

## X

1. [X Developer Portal](https://developer.x.com/) üzerinde bir proje ve uygulama oluşturun.
2. **User authentication settings** bölümünde OAuth 2.0'ı açın, uygulama türü olarak "Web App" seçin ve yönlendirme adresini ekleyin.
3. Client ID ve Client Secret'ı **Hesaplar → X → Uygulama tanımla** penceresine girin ve hesabı bağlayın.

**İzinler:** `tweet.read`, `tweet.write`, `users.read`, `media.write`, `offline.access`.

<div class="note warn" markdown="1">
X API kullanım başına ücretlendirilir. Geliştirici hesabınızdaki kredi biterse paylaşım ve istatistik durur; panelde "X hatası (402): credits depleted" görünür. Kredi X geliştirici konsolunun **Billing** bölümünden yüklenir. Masrafı sınırlamak için PrinceX Suite X istatistiklerini yalnızca son 30 günün gönderileri için, gönderi başına en fazla 12 saatte bir okur.
</div>

## TikTok

1. [TikTok for Developers](https://developers.tiktok.com/) üzerinde bir uygulama oluşturun; **Login Kit** ve **Content Posting API** ürünlerini ekleyin.
2. Yönlendirme adresini ekleyin. TikTok yalnızca HTTPS adres kabul eder; bunun için bir **Dış erişim adresi** tanımlamanız gerekir.
3. Client Key ve Client Secret'ı **Hesaplar → TikTok → Uygulama tanımla** penceresine girin ve hesabı bağlayın.

**İzinler:** `user.info.basic`, `video.publish`, `video.list`.

<div class="note" markdown="1">
Uygulamanız TikTok denetiminden geçene kadar paylaşımlar yalnızca **gizli** olarak yayınlanır. Varsayılan gizlilik ayarı **Ayarlar → Genel** bölümünden seçilir.
</div>

## YouTube

1. [Google Cloud Console](https://console.cloud.google.com/) üzerinde bir proje oluşturun.
2. **YouTube Data API v3** ve **YouTube Analytics API**'yi etkinleştirin.
3. OAuth izin ekranını yapılandırın ve bir "Web uygulaması" OAuth istemcisi oluşturun; yönlendirme adresini ekleyin.
4. İstemci kimliği ve gizli anahtarı **Hesaplar → YouTube → Uygulama tanımla** penceresine girin ve kanalı bağlayın.

**İzinler:** `youtube.upload`, `youtube.readonly`, `yt-analytics.readonly`.

- **Shorts:** dikey veya kare, en fazla 3 dakikalık videolar Shorts olarak işaretlenebilir; açıklamaya `#Shorts` eklenir.
- Doğrulanmamış Google projeleriyle yüklenen videolar YouTube tarafından gizliye alınabilir. Günlük API kotası vardır.

## Google Drive

YouTube ile aynı Google projesi ve aynı yönlendirme adresi kullanılır.

1. Google Cloud projesinde **Google Drive API**'yi etkinleştirin.
2. İzin ekranına `drive.readonly` ve `drive.file` kapsamlarını ekleyin.
3. **Hesaplar → Google Drive → Bağla**.

Bağlandıktan sonra **Yeni içerik** sayfasındaki **Google Drive** sekmesinden videoyu seçersiniz; video yeniden yüklenmeden doğrudan Drive'dan alınır. **Yüklenen videoları Drive'a yedekle** seçeneği açıksa bilgisayardan yüklediğiniz videoların bir kopyası Drive'a gönderilir.

## Sık karşılaşılan sorunlar

<details markdown="1">
<summary>Meta: "Bu Facebook hesabında yönetilen bir Sayfa bulunamadı"</summary>

İki yaygın neden vardır:

1. Facebook penceresinde Sayfa seçilmemiştir. Yeniden bağlanırken **Devam** yerine **Ayarları düzenle**'yi seçip Sayfalarınızı ve Instagram hesaplarınızı işaretleyin.
2. Sayfa bir İşletme Portföyü (Meta Business Suite) altındadır. Meta uygulamanıza `business_management` iznini ekleyin, **Uygulama bilgileri** penceresinde "Sayfalarım bir İşletme Portföyü altında" anahtarını açın ve yeniden bağlanın.
</details>

<details markdown="1">
<summary>Meta: "Uygulama aktif değil"</summary>

Meta uygulamanız Geliştirme modundayken uygulamada rolü olmayan bir Facebook hesabıyla giriş yapılmıştır. Tarayıcıda Meta uygulamasını oluşturduğunuz Facebook hesabıyla oturum açın veya kullanılan hesabı **Uygulama rolleri → Roller** bölümünden geliştirici ya da test kullanıcısı olarak ekleyin. Aynı hata her hesapta görünüyorsa uygulama panosunda Meta'nın bir uyarısı (kısıtlama, veri kullanımı denetimi vb.) olup olmadığına bakın.
</details>

<details markdown="1">
<summary>Instagram: "Requires instagram_manage_messages permission" veya yorum izni hatası</summary>

İzin erişim belirtecinde yoktur. Sırasıyla:

1. İzni Meta uygulamanıza ekleyin.
2. **Hesaplar → Uygulama bilgileri** penceresinde ilgili anahtarı açıp **Kaydet**'e basın; "Bağlanırken istenecek izinler" listesinde izni görün.
3. Hesabı yeniden bağlayın ve Facebook penceresinde iznin işaretli olduğundan emin olun.

Bağlantıdan sonra verilmeyen izinler Hesaplar sayfasında adıyla listelenir. Daha önce reddedilmiş izinler yeniden bağlanırken tekrar sorulur.
</details>

<details markdown="1">
<summary>X: "Payment Required: credits depleted"</summary>

X geliştirici hesabınızdaki API kredisi tükenmiştir. X geliştirici konsolunun Billing bölümünden kredi yükleyin. Kredi yüklenene kadar X'te paylaşım yapılamaz ve istatistik alınamaz.
</details>

<details markdown="1">
<summary>TikTok paylaşımları gizli görünüyor</summary>

TikTok, uygulama denetimi tamamlanmamış uygulamalardan gelen paylaşımları yalnızca gizli olarak kabul eder. TikTok for Developers üzerinden uygulamanızı denetime gönderin.
</details>

<details markdown="1">
<summary>Yayın başarısız oldu; ayrıntıyı nerede görürüm?</summary>

**Yayın kuyruğu → Başarısız** sekmesinde ilgili satırın menüsünden **Yayın günlüğü**'nü açın. Her adım ve platformun döndürdüğü hata iletisi burada görünür. Geçici hatalar otomatik olarak yeniden denenir.
</details>

## Instagram'da API ile yapılamayanlar

Instagram'ın resmî API'si bazı işlemlere izin vermez; bu nedenle hiçbir üçüncü taraf panel bunları sunamaz:

- Müzik kitaplığından ses ekleme, hikâye çıkartmaları (anket, bağlantı, soru), filtre ve efektler.
- Yayınlanmış gönderinin açıklamasını düzenleme veya gönderiyi silme.
- Canlı yayın, Notlar, öne çıkanlar.
- Takip etme, beğenme, akışı ve keşfeti görüntüleme, başkasının gönderisine yorum yazma.
- Size son 24 saat içinde yazmamış kişilere mesaj gönderme.
