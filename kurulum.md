---
layout: default
title: Kurulum
ust: Başlangıç
ozet: PrinceX Suite'i Windows'a ve Android'e kurma, lisansı etkinleştirme ve ilk ayarlar.
permalink: /kurulum/
---

## İçindekiler {#icindekiler}

1. [Windows](#windows)
2. [Android](#android)
3. [Lisans ve cihaz kaydı](#lisans-ve-cihaz-kaydi)
4. [İlk ayarlar](#ilk-ayarlar)
5. [Telefondan ve ağdaki diğer cihazlardan erişim](#telefondan-ve-agdaki-diger-cihazlardan-erisim)
6. [Veriler, yedekleme ve taşıma](#veriler-yedekleme-ve-tasima)
7. [Güncelleme](#guncelleme)

## Windows {#windows}

**Gereksinimler**

- Windows 10 veya Windows 11, 64 bit.
- Video bilgisi, kare alma ve konuşma dökümü için [ffmpeg ve ffprobe](https://ffmpeg.org/download.html). `ffmpeg.exe` ve `ffprobe.exe` dosyalarını `PrinceXSuite.exe` ile aynı klasöre koyun ya da `PATH`'e ekleyin.
- Başka bir çalışma zamanı veya kurulum gerekmez.

**Kurulum**

1. `PrinceXSuite.exe` dosyasını istediğiniz klasöre kopyalayın (ör. `C:\PrinceXSuite`). Yazma izni olmayan `Program Files` gibi klasörleri seçmeyin.
2. Dosyayı çalıştırın. Komut penceresi açılmaz; uygulama sistem tepsisine (saatin yanına) yerleşir ve paneli açar.
3. Varsayılan tarayıcınız Chrome, Edge veya Brave gibi Chromium tabanlıysa panel adres çubuğu olmayan bir uygulama penceresinde, değilse yeni sekmede açılır.
4. İlk açılışta exe'nin yanında `PrinceXSuite` adlı veri klasörü oluşur.

**Çalışma biçimi**

- Pencereyi kapatmak uygulamayı kapatmaz; planlı yayınlar arka planda sürer. Paneli yeniden açmak için tepsi simgesine tıklayın.
- Tamamen kapatmak için tepsi simgesine sağ tıklayıp **Çıkış**'ı seçin.
- Windows ile birlikte arka planda başlatmak için kısayolun hedefine `--arka-plan` ekleyip kısayolu Başlangıç klasörüne koyun.
- Uygulama tek örnek olarak çalışır; ikinci kez açıldığında mevcut pencere öne gelir.
- Planlı yayınların çıkması için uygulamanın o saatte açık olması gerekir.

<div class="note" markdown="1">
İlk açılışta Windows Güvenlik Duvarı erişim izni sorabilir. Yalnızca güvendiğiniz (özel) ağlar için izin verin.
</div>

## Android {#android}

**Gereksinimler:** Android 8.0 veya üzeri, arm64 ya da x86_64 işlemci, en az 300 MB boş alan.

1. APK dosyasını telefona indirin veya kopyalayın ve açın.
2. Telefon "bilinmeyen kaynaklardan yükleme" izni ister; dosyayı açtığınız uygulama (Dosyalar, Chrome vb.) için izin verin.
3. Kurulum bitince **PrinceX Suite**'i açın. Panel birkaç saniye içinde hazır olur.

**Çalışma biçimi**

- Android sürümü kendi başına çalışır; bilgisayara bağlanmaz. Panelin sunucusu telefonun içinde çalışır ve bütün veriler uygulamanın özel alanında durur.
- Planlı yayınların çıkabilmesi için uygulama kalıcı bir bildirimle arka planda açık kalır. Tamamen kapatmak için bildirimdeki **Kapat**'a dokunun.
- Hesap bağlama telefonun tarayıcısında açılır ve tamamlanınca uygulamaya geri döner.
- Video bilgisi, kare alma ve ses ayırma için ffmpeg gerekmez; Android'in kendi medya araçları kullanılır.

**Android'e özgü notlar**

- Telefon uzun süre ekranı kapalı ve hareketsiz kalırsa Android arka plan işlerini erteleyebilir; planlı bir yayın birkaç dakika gecikebilir. **Ayarlar → Uygulamalar → PrinceX Suite → Pil** bölümünden "Kısıtlama yok" seçmek bunu azaltır.
- Telefon yeniden başlatıldıktan sonra uygulamayı bir kez açın; kendiliğinden başlamaz.
- Yüklenen videolar uygulamanın alanına kopyalanır; büyük videolar depolama alanını iki kat kullanır.
- Yönlendirme adresi olarak yalnızca HTTPS kabul eden platformlar (ör. TikTok) telefonda bağlanamaz; bu platformları Windows sürümünden bağlayın.
- Güncellemeler mevcut sürümün üzerine kurulur; veriler ve lisans korunur.

## Lisans ve cihaz kaydı {#lisans-ve-cihaz-kaydi}

PrinceX Suite'in açılması için iki koşul birlikte aranır: **geçerli bir lisans anahtarı** ve **kayıtlı bir cihaz**.

1. İlk açılışta lisans anahtarınızı girin ve **Etkinleştir**'e basın.
2. Cihaz henüz kayıtlı değilse "Bu cihaz kayıtlı değil" ekranı açılır. Ekranda **HWID** (cihaz kimliği) ve **kayıt kodu** görünür; ikisi de **Kopyala** ile alınabilir.
3. Kayıt kodunu satıcınıza iletin.
4. Satıcı kaydı tamamladığını bildirdiğinde **Tekrar denetle**'ye basın. Kaydın etkinleşmesi birkaç dakika sürebilir.
5. Ardından ilk yönetici hesabını oluşturursunuz.

<div class="note" markdown="1">
- Bilgisayar ve telefon ayrı cihazdır; her biri için ayrı kayıt kodu oluşur.
- Kayıt durumu açılışta ve uygulama açıkken düzenli aralıklarla denetlenir. İnternet bağlantısı yokken son başarılı doğrulama 7 gün geçerlidir; hiç doğrulanmamış bir cihaz internetsiz açılmaz.
- Lisans süresi, kullanıcı sınırı ve lisans sahibi **Ayarlar → Lisans** bölümünde görünür. Süre bitmeden önce panelde uyarı gösterilir.
</div>

## İlk ayarlar {#ilk-ayarlar}

1. **Yönetici hesabı:** kullanıcı adı ve şifre (en az 8 karakter, en az bir harf ve bir rakam).
2. **Ayarlar → Genel:** saat dilimi, varsayılan dil ve üslup, marka sesi.
3. **Ayarlar → Yapay zekâ → Sağlayıcı ekle:** sağlayıcıyı seçin, API anahtarını girin, **Modelleri getir** ile güncel modeli seçin ve **Test et** ile doğrulayın. Ardından metin ve analiz, kapak görseli ve konuşma dökümü görevleri için sağlayıcı seçin.
4. **Hesaplar:** her platform için geliştirici uygulamanızın bilgilerini girin (**Uygulama tanımla**) ve hesabı bağlayın. Ayrıntılar: [Platform bağlantıları]({{ '/platformlar/' | relative_url }}).
5. **Kullanıcılar:** ekip üyelerini ekleyin, editörlere hangi hesapları kullanacaklarını atayın.
6. İsteğe bağlı: **Ayarlar → Genel → Editör yayınlarında onay zorunlu** ile onay akışını açın.

<div class="note" markdown="1">
Video karelerinin incelenmesi için görsel girdi destekleyen bir model gerekir. Konuşma dökümü ve görsel üretimi her sağlayıcıda bulunmaz; bu görevler için destekleyen bir sağlayıcı seçin. Tamamen yerel çalışma için Ollama kullanabilirsiniz.
</div>

## Telefondan ve ağdaki diğer cihazlardan erişim {#telefondan-ve-agdaki-diger-cihazlardan-erisim}

Windows sürümü varsayılan olarak bütün ağ arayüzlerinde dinler. Aynı ağdaki telefon ve bilgisayarlar panele `http://<bilgisayarın-IP-adresi>:5000` adresinden ulaşır. Adresi tepsi menüsündeki **Ağ adresini kopyala** ile alabilirsiniz.

- Ağ içi bağlantı şifresizdir (HTTP). Panel yine kullanıcı adı ve şifre ister; ancak ortak veya güvenmediğiniz ağlarda bu şekilde kullanmayın.
- Dışarıdan erişim ve HTTPS için uygulamanın önüne bir ters vekil veya tünel koyun (Caddy, nginx, Cloudflare Tunnel, Tailscale vb.) ve **Ayarlar → Genel → Dış erişim adresi** alanına dış adresi yazın. OAuth yönlendirme adresleri bu adresten üretilir.
- **Ayarlar → Ağ ve veri** bölümünden vekil sunucu (HTTP, HTTPS, SOCKS4, SOCKS5) tanımlanabilir; platformlara ve yapay zekâ sağlayıcılarına giden istekler bu vekilden geçer.

## Veriler, yedekleme ve taşıma {#veriler-yedekleme-ve-tasima}

Windows'ta bütün veriler exe'nin yanındaki **`PrinceXSuite`** klasöründedir:

| Klasör / dosya | İçerik |
|---|---|
| `sosyalpanel.db` | Veritabanı: içerikler, yayınlar, kullanıcılar, ayarlar |
| `media/` | Yüklenen videolar |
| `covers/` | Kapaklar |
| `keys/` | Şifreleme anahtarları |
| `logs/` | Günlük dosyaları |

- **Yedek:** uygulamayı tepsiden kapatın ve `PrinceXSuite` klasörünün tamamını kopyalayın. `keys/` klasörü mutlaka birlikte yedeklenmelidir; yoksa kayıtlı API anahtarları ve erişim belirteçleri okunamaz.
- **Taşıma:** exe'yi `PrinceXSuite` klasörüyle birlikte yeni konuma kopyalayın. Yeni bilgisayar ayrı bir cihaz sayılır ve yeniden kayıt gerektirir.
- **Güvenlik:** `PrinceXSuite` klasörünü kimseyle paylaşmayın ve herkese açık bir yere koymayın.
- Veri klasörünün konumu **Ayarlar → Ağ ve veri** bölümünde görünür ve tepsi menüsünden açılabilir.

## Güncelleme {#guncelleme}

- **Windows:** uygulamayı tepsiden kapatın, eski `PrinceXSuite.exe` dosyasını yenisiyle değiştirin ve çalıştırın. Veri klasörü olduğu gibi kullanılır.
- **Android:** yeni APK'yı açıp kurun; mevcut uygulamanın üzerine yüklenir, veriler ve lisans korunur.
- Değişiklikler için [Sürüm notları]({{ '/surum-notlari/' | relative_url }}) sayfasına bakın.
