---
layout: default
title: Kurulum
ust: Başlangıç
ozet: Windows'ta ve Android'de ilk açılıştan ilk gönderiye kadar yapmanız gerekenler.
permalink: /kurulum/
---

## Bu sayfada {#icindekiler}

1. [Windows](#windows)
2. [Android](#android)
3. [Lisans ve cihaz kaydı](#lisans-ve-cihaz-kaydi)
4. [İlk ayarlar](#ilk-ayarlar)
5. [Telefondan ve ağdaki diğer cihazlardan erişim](#telefondan-ve-agdaki-diger-cihazlardan-erisim)
6. [Veriler, yedekleme ve taşıma](#veriler-yedekleme-ve-tasima)
7. [Güncelleme](#guncelleme)

## Windows {#windows}

Windows 10 ya da 11'in 64 bit sürümü yeterli. .NET veya başka bir şey kurmanız gerekmiyor, her şey exe'nin içinde.

Tek ek ihtiyaç ffmpeg. Program videonun süresini okumak, kapak için kare almak ve konuşmayı yazıya dökmek için onu kullanıyor. [ffmpeg.org](https://ffmpeg.org/download.html) adresinden indirdiğiniz paketteki `ffmpeg.exe` ve `ffprobe.exe` dosyalarını `PrinceXSuite.exe` ile aynı klasöre koymanız yeterli.

1. `PrinceXSuite.exe` dosyasını kendinize bir klasöre kopyalayın, örneğin `C:\PrinceXSuite`. `Program Files` gibi yazma izni istenen bir yer seçmeyin.
2. Çift tıklayın. Siyah bir komut penceresi açılmaz; saatin yanına simge yerleşir ve panel açılır.
3. Varsayılan tarayıcınız Chrome, Edge ya da Brave ise panel adres çubuğu olmayan ayrı bir pencerede açılır. Başka bir tarayıcı kullanıyorsanız yeni sekmede açılır.

İlk çalıştırmada exe'nin yanında `PrinceXSuite` adlı bir klasör belirir. Bütün verileriniz orada duracak, ona dokunmayın.

Pencereyi kapattığınızda program kapanmaz, tepside çalışmaya devam eder. Planladığınız yayınlar böylece kaçmaz. Tekrar açmak için tepsideki simgeye tıklamanız yeterli. Tamamen kapatmak istediğinizde simgeye sağ tıklayıp Çıkış'ı seçin.

Bilgisayar açıldığında program da kendiliğinden başlasın istiyorsanız bir kısayol oluşturun, hedefin sonuna `--arka-plan` ekleyin ve kısayolu Başlangıç klasörüne koyun. Bu şekilde başladığında pencere açmadan sadece tepsiye yerleşir.

<div class="note" markdown="1">
İlk açılışta Windows Güvenlik Duvarı izin isteyebilir. Ev veya ofis ağınız için izin verin, kafe gibi ortak ağlar için vermeyin.
</div>

## Android {#android}

Android 8.0 ya da üstü bir telefon ve en az 300 MB boş yer gerekiyor.

1. APK dosyasını telefona indirin ve açın.
2. Telefon "bilinmeyen kaynaklardan yükleme" izni isteyecek. Dosyayı hangi uygulamayla açtıysanız (Dosyalar, Chrome) ona izin verin.
3. Yükleme bitince PrinceX Suite'i açın. Panelin hazırlanması birkaç saniye sürüyor.

Android sürümü telefonda tek başına çalışıyor, bilgisayara bağlanmanız gerekmiyor. Planlanan yayınlar çıkabilsin diye bildirim çubuğunda küçük bir bildirim duruyor. Programı tamamen kapatmak isterseniz o bildirimdeki Kapat'a dokunun.

Bilmenizde fayda olan birkaç şey:

- Telefon uzun süre kilitli ve hareketsiz kalırsa Android arka plandaki işleri biraz geciktirebiliyor. Planlı bir yayın birkaç dakika geç çıkabilir. Bunu azaltmak için Ayarlar > Uygulamalar > PrinceX Suite > Pil yolundan "Kısıtlama yok" seçin.
- Telefonu yeniden başlattıktan sonra uygulamayı bir kez açmanız gerekiyor, kendiliğinden başlamıyor.
- Hesap bağlarken telefonun tarayıcısı açılıyor, iş bitince uygulamaya geri dönüyorsunuz. TikTok gibi yalnızca HTTPS adres kabul eden platformları telefondan bağlayamıyorsunuz; onları Windows sürümünden bağlayın.
- Yüklediğiniz videolar uygulamanın kendi alanına kopyalanıyor. Büyük videolar telefonda iki kat yer kaplayabilir.

## Lisans ve cihaz kaydı {#lisans-ve-cihaz-kaydi}

Program ilk açıldığında lisans anahtarınızı soruyor. Anahtarı yapıştırıp Etkinleştir'e basıyorsunuz.

Cihaz henüz kayıtlı değilse "Bu cihaz kayıtlı değil" ekranı çıkıyor. Orada iki şey yazıyor: cihaz kimliği (HWID) ve kayıt kodu. Kayıt kodunu kopyalayıp bize gönderin. Kaydı yaptığımızı haber verdiğimizde Tekrar denetle'ye basın. Kaydın etkinleşmesi bazen birkaç dakika sürüyor, hemen olmazsa biraz bekleyip tekrar deneyin.

Sonra ilk yönetici hesabını oluşturuyorsunuz ve panel açılıyor.

<div class="note" markdown="1">
Bilgisayar ve telefon iki ayrı cihaz. İkisini de kullanacaksanız ikisinin de kayıt kodunu göndermeniz gerekiyor.

Program kaydı açılışta ve açık kaldığı sürece birkaç saatte bir kontrol ediyor. İnternetiniz kesilirse son başarılı kontrolden sonra 7 gün daha çalışıyor. Hiç kontrol edilmemiş yeni bir cihaz ise internetsiz açılmıyor.

Lisansınızın ne zaman biteceğini ve kaç kullanıcı ekleyebileceğinizi Ayarlar > Lisans'ta görebilirsiniz. Süre bitmeye yaklaşınca panelin üstünde uyarı çıkıyor.
</div>

## İlk ayarlar {#ilk-ayarlar}

Panel açıldıktan sonra şu sırayla gitmenizi öneriyoruz.

1. Yönetici hesabınızı oluşturun. Şifre en az 8 karakter olmalı ve içinde en az bir harf ile bir rakam bulunmalı.
2. Ayarlar > Genel'de saat diliminizi ve varsayılan dili kontrol edin. Marka sesi alanına markanızın nasıl konuştuğunu birkaç cümleyle yazın. Yapay zekâ metinleri buna göre kuruyor.
3. Ayarlar > Yapay zekâ'dan bir sağlayıcı ekleyin. API anahtarınızı girin, Modelleri getir'e basıp listeden güncel bir model seçin, Test et ile çalıştığını görün. Sonra metin, kapak görseli ve konuşma dökümü için hangi sağlayıcının kullanılacağını seçin.
4. Hesaplar'dan platformlarınızı bağlayın. Her platformun kendi adımları var, [Platform bağlantıları]({{ '/platformlar/' | relative_url }}) sayfasında tek tek anlattık.
5. Ekibiniz varsa Kullanıcılar'dan onları ekleyin ve hangi hesapları kullanacaklarını seçin.

Editörlerin gönderilerinin yayından önce sizden geçmesini istiyorsanız Ayarlar > Genel'deki "Editör yayınlarında onay zorunlu" seçeneğini açın.

<div class="note" markdown="1">
Videoların incelenebilmesi için seçtiğiniz modelin görsel okuyabilmesi gerekiyor. Konuşma dökümü ve görsel üretimi de her sağlayıcıda yok, bu iki iş için destekleyen bir sağlayıcı seçin. Hiçbir verinin dışarı çıkmasını istemiyorsanız Ollama ile kendi bilgisayarınızda çalışan bir model kullanabilirsiniz.
</div>

## Telefondan ve ağdaki diğer cihazlardan erişim {#telefondan-ve-agdaki-diger-cihazlardan-erisim}

Windows sürümü aynı ağdaki diğer cihazlara da açık. Ofisteki başka bir bilgisayardan ya da telefonunuzun tarayıcısından `http://<bilgisayarın IP adresi>:5000` yazarak panele girebilirsiniz. Adresi tepsi simgesine sağ tıklayıp "Ağ adresini kopyala" ile alabilirsiniz.

Bu bağlantı şifrelenmiyor (HTTPS değil). Panel yine kullanıcı adı ve şifre soruyor ama ortak ağlarda bu şekilde kullanmamanızı öneririz.

Paneli dışarıdan, yani ofis dışından da kullanmak istiyorsanız önüne HTTPS sağlayan bir ters vekil veya tünel koymanız gerekiyor. Caddy, nginx, Cloudflare Tunnel ve Tailscale bu iş için kullanılabilir. Dış adresi Ayarlar > Genel > Dış erişim adresi alanına yazın, platformların yönlendirme adresleri bu adresten üretilecek.

Şirket ağınız internete bir vekil sunucu üzerinden çıkıyorsa Ayarlar > Ağ ve veri'den HTTP, HTTPS, SOCKS4 ya da SOCKS5 vekil tanımlayabilirsiniz.

## Veriler, yedekleme ve taşıma {#veriler-yedekleme-ve-tasima}

Windows'ta her şey exe'nin yanındaki `PrinceXSuite` klasöründe:

| Ne | Nerede |
|---|---|
| İçerikler, yayınlar, kullanıcılar, ayarlar | `sosyalpanel.db` |
| Yüklediğiniz videolar | `media` klasörü |
| Kapaklar | `covers` klasörü |
| Şifreleme anahtarları | `keys` klasörü |
| Günlükler | `logs` klasörü |

Yedek almak için programı tepsiden kapatın ve klasörün tamamını kopyalayın. `keys` klasörünü atlamayın. O olmadan yedekteki API anahtarlarını ve hesap bağlantılarını okuyamazsınız, hepsini yeniden girmeniz gerekir.

Başka bir bilgisayara geçerken exe'yi ve `PrinceXSuite` klasörünü birlikte taşıyın. Yeni bilgisayar yeni bir cihaz sayıldığı için kayıt kodunu bize tekrar göndermeniz gerekecek.

Bu klasörün içinde hesaplarınıza erişim bilgileri var. Kimseyle paylaşmayın, herkese açık bir yere yüklemeyin.

## Güncelleme {#guncelleme}

Windows'ta programı tepsiden kapatın, eski `PrinceXSuite.exe` dosyasının üzerine yenisini kopyalayın ve çalıştırın. Veri klasörünüze dokunulmaz.

Android'de yeni APK'yı açıp yüklemeniz yeterli. Mevcut uygulamanın üzerine kurulur, verileriniz ve lisansınız yerinde kalır.

Her sürümde neyin değiştiğini [Sürüm notları]({{ '/surum-notlari/' | relative_url }}) sayfasında yazıyoruz.
