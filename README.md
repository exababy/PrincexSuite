# PrinceX Suite — tanıtım sitesi

Bu depo, PrinceX Suite'in GitHub Pages ile yayınlanan tanıtım sitesini içerir: **https://exababy.github.io/PrincexSuite/**

PrinceX Suite; Instagram, Facebook, X, TikTok ve YouTube için yapay zekâ destekli içerik ve yayın yönetimi panelidir. Windows ve Android sürümleri vardır.

## İçerik

| Dosya | Sayfa |
|---|---|
| `index.md` | Ana sayfa: özellikler, 12 menü, platformlar, yapay zekâ, güvenlik, lisans, sürümler |
| `kurulum.md` | Windows ve Android kurulumu, lisans ve cihaz kaydı, ilk ayarlar, yedekleme |
| `platformlar.md` | Platform bağlantıları, izinler, sık karşılaşılan sorunlar |
| `sss.md` | Sık sorulan sorular |
| `surum-notlari.md` | Sürüm notları |

Görünüm `_layouts/default.html` ve `assets/css/site.css` dosyalarındadır. Ekran görüntüleri `assets/img/menu`, örnek gönderiler `assets/img/posts`, tanıtım videosu `assets/video` klasöründedir.

## Düzenleme

- Metinler Markdown dosyalarındadır; GitHub üzerinde doğrudan düzenlenebilir. Değişiklikler birkaç dakika içinde siteye yansır.
- Lisans talebi bağlantısı için `_config.yml` dosyasındaki `iletisim_url` alanını doldurun (ör. `mailto:` adresi veya bir form bağlantısı). Boş bırakılırsa düğme gösterilmez.
- Yeni sürümde `_config.yml` içindeki `surum` alanını ve `surum-notlari.md` dosyasını güncelleyin.

## Yerelde önizleme

```bash
bundle exec jekyll serve
```

GitHub Pages ile aynı ortam için `github-pages` gem'i kullanılabilir.

Ekran görüntülerinde ve örnek gönderilerde örnek veriler kullanılmıştır. Örnek gönderilerdeki fotoğraflar Unsplash lisansıyla kullanılmıştır.
