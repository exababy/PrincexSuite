# PrinceX Suite tanıtım sitesi

Bu depo, PrinceX Suite'in GitHub Pages ile yayınlanan tanıtım sitesini içerir: **https://exababy.github.io/PrincexSuite/**

PrinceX Suite, aynı videoyu Instagram, Facebook, X, TikTok ve YouTube'a tek seferde göndermek için yaptığımız bir program. Windows ve Android sürümü var.

Depoda yalnızca site vardır (Jekyll + Markdown); programın kaynak kodu ve kurulum dosyaları burada değildir.

## İçerik

| Dosya | Sayfa |
|---|---|
| `index.md` | Ana sayfa: neden yaptık, örnek gönderiler, 12 menü, platformlar, veri ve güvenlik, lisans, Windows ve Android sürümleri |
| `kurulum.md` | Windows ve Android kurulumu, lisans ve cihaz kaydı, ilk ayarlar, ağdaki cihazlardan erişim, yedekleme, güncelleme |
| `platformlar.md` | Platform bağlantıları (Instagram ve Facebook, X, TikTok, YouTube, Google Drive), sık takılınan yerler |
| `sss.md` | Sık sorulan sorular |
| `surum-notlari.md` | Sürüm notları |
| `404.md` | Bulunamayan sayfa |

## Yapı

```
_config.yml            site başlığı, açıklama, üst menü (nav), sürüm ve iletişim bağlantısı
_layouts/default.html  tek sayfa şablonu (üst menü, hero, alt bilgi)
_includes/             ekran.html (masaüstü + telefon ekran görüntüsü çifti),
                       iletisim.html (lisans talebi düğmesi), marka.html (logo)
assets/css/site.css    görünüm
assets/img/menu/       ekran görüntüleri (<ad>-masaustu.jpg, <ad>-mobil.jpg)
assets/img/posts/      örnek gönderiler (gonderi-1.jpg … gonderi-12.jpg)
assets/video/          tanıtım videosu ve kapak görseli
Gemfile                github-pages gem'i
```

Sayfaların başındaki `ust` ve `ozet` alanları sayfa başlığının üstündeki etiketi ve alt başlığı verir; ana sayfa `hero: true` ile videolu açılış bölümünü kullanır. Sayfalara ekran görüntüsü şu şekilde eklenir (`m` verilmezse yalnızca masaüstü görüntüsü çıkar):

```liquid
{% include ekran.html baslik="Takvim" d="takvim" m="takvim" %}
```

## Düzenleme

- Metinler Markdown dosyalarındadır; GitHub üzerinde doğrudan düzenlenebilir. Değişiklikler birkaç dakika içinde siteye yansır.
- Lisans talebi bağlantısı için `_config.yml` dosyasındaki `iletisim_url` alanını doldurun (ör. `mailto:` adresi veya bir form bağlantısı); düğme metni `iletisim_metin` alanındadır. `iletisim_url` boş bırakılırsa düğme gösterilmez.
- Üst menü `_config.yml` içindeki `nav` listesinden gelir.
- Yeni sürümde `_config.yml` içindeki `surum` alanını ve `surum-notlari.md` dosyasını güncelleyin.

## Yerelde önizleme

Gereken: Ruby ve Bundler. `Gemfile`, GitHub Pages ile aynı ortamı kuran `github-pages` gem'ini kullanır.

```bash
bundle install
bundle exec jekyll serve
```

Site Jekyll'in varsayılan adresinde (`http://localhost:4000`) açılır.

## Notlar

Ekran görüntülerinde ve örnek gönderilerde örnek veriler kullanılmıştır. Örnek gönderilerdeki fotoğraflar Unsplash lisansıyla kullanılmıştır.
