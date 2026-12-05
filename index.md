---
layout: default
hero: true
title: PrinceX Suite
description: Instagram, Facebook, X, TikTok ve YouTube'a aynı anda video gönderin. Metinleri yapay zekâ önerir, yayını en çok izlendiğiniz saate planlarsınız. Windows ve Android uygulaması.
---

<section id="ozellikler" markdown="1">
<div class="inner story" markdown="1">
<span class="eyebrow">Neden yaptık</span>

## Aynı videoyu beş kez yüklemekten sıkıldık

Bir restoranın sosyal medyasını yürüttüğünüzü düşünün. Akşam yedide ızgaranın videosu çıkacak. Instagram'a Reels olarak yüklüyorsunuz, açıklamayı yazıyorsunuz. Sonra TikTok, sonra YouTube Shorts. Facebook Sayfasını da unutmamak lazım. Her birinde karakter sınırı farklı, hashtag sayısı farklı, kapak ayrı seçiliyor. Yarım saat gidiyor ve ertesi gün aynısı.

PrinceX Suite'i bu yarım saati geri almak için yaptık. Videoyu bir kez yüklüyorsunuz. Yapay zekâ videoyu izliyor (kareleri ve konuşmayı birlikte inceliyor) ve her platform için ayrı bir metin hazırlıyor. Beğenmediğiniz yeri değiştiriyorsunuz. Sonra hangi hesaplara gideceğini seçip ya hemen gönderiyorsunuz ya da saati programa bırakıyorsunuz.

Program bir bulut hizmeti değil. Windows'ta tek bir dosya olarak, Android'de normal bir uygulama olarak çalışıyor. Videolarınız, hesap bağlantılarınız ve bütün kayıtlar sizin cihazınızda duruyor.

Ekipçe çalışanları da düşündük. Bir editör gönderiyi hazırlayıp onaya yollayabiliyor, yönetici bakıp onaylıyor ya da bir notla geri çeviriyor. Hangi editörün hangi müşterinin hesabını göreceğine de siz karar veriyorsunuz.
</div>
</section>

<section class="band" markdown="1">
<div class="inner" markdown="1">
<div class="center-head" markdown="1">
<span class="eyebrow">Örnek içerik</span>

## Ekranlarda gördüğünüz gönderiler

Ekran görüntülerini hazırlarken bir kebapçı hesabı için bu gönderileri tasarladık. Hepsi örnek, gerçek bir paylaşım değil.
</div>

<div class="posts">
{% for i in (1..12) %}<img src="{{ '/assets/img/posts/gonderi-' | append: i | append: '.jpg' | relative_url }}" alt="Örnek gönderi {{ i }}" loading="lazy">{% endfor %}
</div>
</div>
</section>

<section id="menuler" markdown="1">
<div class="inner" markdown="1">
<div class="center-head" markdown="1">
<span class="eyebrow">Menüler</span>

## Programın içinde neler var?

Soldaki menüde on iki bölüm var. Telefonda aynı bölümlere alttaki çubuktan ulaşılıyor. Sırayla anlatalım.
</div>

<div class="menu" id="menu-ozet" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>01</b></span>

## Özet

Açınca ilk gördüğünüz ekran. Son 30 günde kaç görüntülenme, beğeni, yorum ve paylaşım aldığınızı, bir önceki 30 güne göre ne kadar değiştiğini gösteriyor.

Bir şey ters gittiyse burada fark ediyorsunuz: onay bekleyen gönderi varsa, bir yayın hata verdiyse ya da kuyruk duraklatıldıysa en üstte yazıyor. Altında sıradaki yayınlar ve önümüzdeki günlerde hangi platformda hangi saatin daha iyi olacağı var.
</div>
{% include ekran.html baslik="Özet" d="ozet" m="ozet" %}
</div>

<div class="menu" id="menu-yeni-icerik" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>02</b></span>

## Yeni içerik

Videoyu bilgisayardan, telefondan ya da Google Drive'dan seçiyorsunuz. Elinizde on beş video varsa toplu yüklemeyle bir seferde 20 taneye kadar ekleyebilirsiniz.

Videoda görünmeyen bir bilgi varsa (kampanyanın bitiş tarihi, yeni şubenin adresi gibi) not alanına yazıyorsunuz, yapay zekâ bunu metne katıyor. Dil, üslup ve kaç hashtag istediğinizi de buradan seçiyorsunuz.

Düzenleme ekranında başlığı, açıklamayı ya da tek bir platformun metnini ayrı ayrı yeniden yazdırabilirsiniz. Kapak için videodan bir kare seçmek, kendi görselinizi yüklemek veya yapay zekâya kapak çizdirmek mümkün. Sık kullandığınız hashtag gruplarını ve kapanış cümlelerini şablon olarak kaydedip tek tıkla ekliyorsunuz.
</div>
{% include ekran.html baslik="Yeni içerik" d="yeni" m="duzenle" %}
</div>

<div class="menu" id="menu-icerikler" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>03</b></span>

## İçerikler

Hazırladığınız her şey burada. Taslakları, onay bekleyenleri, planlananları ve yayınlananları ayrı ayrı süzebilir, "Kampanya" ya da müşteri adı gibi kendi etiketlerinizle gruplayabilirsiniz.

Yayınla düğmesine bastığınızda hangi hesaba hangi biçimde gideceğini seçiyorsunuz: Instagram'a Reels mi hikâye mi, YouTube'a normal video mu Shorts mu. Aynı gönderiyi haftada bir tekrar etsin istiyorsanız onu da buradan ayarlıyorsunuz. Instagram için ilk yorumu, ortak paylaşım yapılacak hesabı ve ses adını da yazabilirsiniz.
</div>
{% include ekran.html baslik="Yayınla" d="yayinla" m="icerikler" %}
</div>

<div class="menu" id="menu-takvim" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>04</b></span>

## Takvim

Ayın tamamını görüyorsunuz. Hangi gün hangi platforma ne çıkacak, saatleriyle birlikte. Bir güne tıklayınca o günün yayınları açılıyor, saatini değiştirmek ya da iptal etmek oradan iki tık.
</div>
{% include ekran.html baslik="Takvim" d="takvim" m="takvim" %}
</div>

<div class="menu" id="menu-yayin-kuyrugu" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>05</b></span>

## Yayın kuyruğu

Sırada bekleyen, onay bekleyen, hata veren ve yayınlanmış bütün gönderiler tek listede.

Onay akışını açtıysanız editörlerin gönderileri önce buraya düşüyor. Yönetici tek tek ya da hepsini birden onaylayabiliyor; beğenmediğini "metni kısaltalım" gibi bir notla geri gönderiyor.

Bir yayın hata verirse program onu birkaç kez daha deniyor. Yine olmazsa yayın günlüğünü açıp platformun ne dediğini okuyabilirsiniz. Tatile çıkarken ya da bir kriz anında bütün yayınları tek düğmeyle durdurmak da mümkün.
</div>
{% include ekran.html baslik="Yayın kuyruğu" d="kuyruk" m="kuyruk" %}
</div>

<div class="menu" id="menu-analitik" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>06</b></span>

## Analitik

Son 7, 30 ya da 90 günü seçip platform platform bakabilirsiniz. Hangi platformda daha çok izlendiğiniz, hangi günün hangi saatinde etkileşimin arttığı bir ısı haritasında görünüyor.

En sevdiğimiz kısım hashtag performansı. Sık kullandığınız her hashtagin geçtiği gönderilerin ortalamasını genel ortalamanızla karşılaştırıyor. Hangisinin gerçekten işe yaradığını kendi rakamlarınızla görüyorsunuz.

Program paylaşım saati önerilerini de buradan öğreniyor. Veriniz azken platformların genel eğilimine dayanıyor, gönderi sayısı arttıkça kendi sonuçlarınız ağır basıyor.
</div>
{% include ekran.html baslik="Analitik" d="analitik" m="analitik" %}
</div>

<div class="menu" id="menu-asistan" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>07</b></span>

## Asistan

Hesaplarınızın verilerini bilen bir sohbet penceresi. "Bu hafta ne paylaşayım?" diye sorduğunuzda genel tavsiye vermek yerine sizin en çok izlenen gönderilerinize bakarak öneri getiriyor. Paylaşım saati sormak, bir açıklamayı yeniden yazdırmak ya da kampanya fikri istemek için de kullanılıyor.
</div>
{% include ekran.html baslik="Asistan" d="asistan" m="asistan" %}
</div>

<div class="menu" id="menu-instagram" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>08</b></span>

## Instagram

Instagram'ı en çok kullanılan platform olduğu için ayrı bir bölüme aldık. Uygulamada yapıp API'nin izin verdiği ne varsa buraya taşımaya çalıştık.

Profil özetinde takipçi sayısı, son 28 günün erişimi ve etkileşimi, takipçilerin hangi şehirden ve hangi yaş grubundan olduğu var. Her gönderinin altında kaç kişiye ulaştığı ve Reels'in ortalama kaç saniye izlendiği görünüyor.

Yorumlara buradan cevap verebilir, reklam yorumlarını gizleyebilir, birine özelden yazabilirsiniz. Mesaj kutusu da burada; rezervasyon soran müşteriye panelden dönüyorsunuz. Bir hashtagde en çok neyin paylaşıldığına ya da rakip bir işletme hesabının ortalama kaç beğeni aldığına da bakabilirsiniz. Fotoğraf ve kaydırmalı gönderi (10 fotoğrafa kadar) paylaşmak için ayrı bir düğme var.
</div>
{% include ekran.html baslik="Instagram" d="instagram" m="ig-yorumlar" %}
</div>

<div class="menu" id="menu-hesaplar" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>09</b></span>

## Hesaplar

Platformları burada bağlıyorsunuz. Her platform için kendi geliştirici uygulamanızı tanımlıyorsunuz; bağlantı sizin uygulamanız üzerinden kuruluyor, arada başka bir sunucu yok. Meta tarafında tek girişle bütün Facebook Sayfalarınız ve onlara bağlı Instagram hesapları birlikte geliyor.

Bağlanırken hangi izinlerin isteneceğini önceden görüyorsunuz. Facebook bir izni vermezse bağlantıdan sonra hangisinin eksik kaldığı adıyla yazıyor. Çok sayıda müşteri hesabınız varsa hepsini seçip tek seferde bir editöre atayabilirsiniz.
</div>
{% include ekran.html baslik="Hesaplar" d="hesaplar" m="hesaplar" %}
</div>

<div class="menu" id="menu-ayarlar" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>10</b></span>

## Ayarlar

Saat dilimi, varsayılan dil ve marka sesiniz gibi genel ayarlar burada. Marka sesine "samimi, kısa cümleler, emoji az" gibi bir tarif yazarsanız yapay zekâ metinleri ona göre kuruyor.

Yapay zekâ sekmesinde sağlayıcıları ekliyorsunuz. OpenAI, Anthropic, Gemini ve birkaç tane daha hazır geliyor; Ollama ile hiç internete çıkmadan kendi bilgisayarınızda da çalıştırabilirsiniz. Metin, kapak görseli ve konuşma dökümü için ayrı sağlayıcı seçmek mümkün, böylece her işi en uygun fiyatlı modele verebilirsiniz.

Şablonlar, vekil sunucu ve lisans bilgileri de bu menüde.
</div>
{% include ekran.html baslik="Ayarlar" d="ayarlar" m="ayarlar" %}
</div>

<div class="menu" id="menu-kullanicilar" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>11</b></span>

## Kullanıcılar

İki rol var. Yönetici her şeyi görür ve değiştirir. Editör içerik hazırlar, yayın planlar, ayarlara dokunamaz.

Ajanslar için önemli bir ayrıntı: bir editöre sadece kendi müşterilerinin hesaplarını verebilirsiniz. O zaman diğer müşterilerin gönderilerini, takvimini ve istatistiklerini hiç görmez.
</div>
{% include ekran.html baslik="Kullanıcılar" d="kullanicilar" m="kullanicilar" %}
</div>

<div class="menu" id="menu-islem-gecmisi" markdown="1">
<div class="menu-text" markdown="1">
<span class="no">MENÜ <b>12</b></span>

## İşlem geçmişi

Kim ne zaman giriş yaptı, hangi gönderiyi kim onayladı, ayarları kim değiştirdi. Her kayıtta saat, kişi ve IP adresi var, arayarak bulabiliyorsunuz. Bir şey ters gittiğinde "bunu kim yaptı" sorusunun cevabı burada.
</div>
{% include ekran.html baslik="İşlem geçmişi" d="aktivite" m="aktivite" %}
</div>
</div>
</section>

<section class="band" id="platformlar" markdown="1">
<div class="inner" markdown="1">
<div class="center-head" markdown="1">
<span class="eyebrow">Platformlar</span>

## Hangi platforma ne gönderilebiliyor?

Her platformun kendi resmî API'sini kullanıyoruz. Neyin mümkün olduğunu da o API belirliyor.
</div>

<div class="table-wrap" markdown="1">

| Platform | Gönderi | Hikâye | Not |
|---|---|---|---|
| Instagram | Reels, fotoğraf, kaydırmalı gönderi | Video ve fotoğraf | İşletme veya içerik üretici hesabı ve bağlı bir Facebook Sayfası gerekiyor |
| Facebook | Sayfada Reels ve video | Var | Kişisel profile API ile paylaşım yapılamıyor, yalnızca Sayfalar |
| X | Video | Yok | X API kullandıkça ücretlendiriliyor |
| TikTok | Video | Yok | TikTok uygulamanızı onaylayana kadar paylaşımlar gizli çıkıyor |
| YouTube | Video ve Shorts | Yok | Shorts için video dikey veya kare, en fazla 3 dakika olmalı |

</div>

Hikâyeler en fazla 60 saniye olabiliyor. Bağlantı adımları ve gereken izinler [Platform bağlantıları]({{ '/platformlar/' | relative_url }}) sayfasında.
</div>
</section>

<section id="guvenlik" markdown="1">
<div class="inner" markdown="1">
<div class="two" markdown="1">
<div markdown="1">
### Verileriniz nerede duruyor?

Windows'ta programın yanında `PrinceXSuite` adında bir klasör oluşuyor. Veritabanı, videolar, kapaklar ve günlükler orada. Android'de aynı şeyler uygulamanın kendi alanında tutuluyor. API anahtarlarınız ve hesap bağlantılarınız şifreli saklanıyor.

Yedek almak için programı kapatıp o klasörü kopyalamanız yeterli. Başka bir bilgisayara geçerken de aynı klasörü taşıyorsunuz.
</div>
<div markdown="1">
### Program nereye bağlanıyor?

Yalnızca sizin bağladığınız yerlere: sosyal medya platformları, seçtiğiniz yapay zekâ sağlayıcısı, Google Drive (bağladıysanız) ve lisans doğrulaması. Arada bizim sunucumuz yok, verileriniz bize gelmiyor.

Yapay zekâ işlemlerinin de dışarı çıkmasını istemiyorsanız Ollama ile yerel bir model kullanabilirsiniz.
</div>
</div>
</div>
</section>

<section class="band" id="lisans" markdown="1">
<div class="inner story" markdown="1">
<span class="eyebrow">Lisans</span>

## Lisans nasıl işliyor?

Programı ilk açtığınızda size verdiğimiz lisans anahtarını giriyorsunuz. Ardından ekranda cihazınıza ait bir kayıt kodu çıkıyor. O kodu bize gönderiyorsunuz, biz cihazı kaydediyoruz, siz "Tekrar denetle"ye basıp devam ediyorsunuz. Genelde birkaç dakika sürüyor.

Bilgisayar ve telefon ayrı cihaz sayılıyor, ikisini de kullanacaksanız iki kayıt kodu gönderiyorsunuz. Lisans süresi ve kaç kullanıcı ekleyebileceğiniz Ayarlar'ın Lisans sekmesinde yazıyor. İnternet bir süre kesilirse program son başarılı doğrulamayla 7 gün daha açılıyor.

{% include iletisim.html sinif="btn btn-primary" %}
</div>
</section>

<section id="surumler" markdown="1">
<div class="inner" markdown="1">
<div class="two" markdown="1">
<div markdown="1">
### Windows

Tek bir `PrinceXSuite.exe` dosyası, kurulum yok. Çalıştırınca saatin yanına bir simge yerleşiyor ve panel açılıyor. Pencereyi kapatsanız da arka planda çalışmaya devam ediyor, planlanan yayınlar kaçmıyor. Aynı ağdaki telefon veya diğer bilgisayarlar da panele tarayıcıdan girebiliyor.

Windows 10 ya da 11 (64 bit) gerekiyor. Video işlemleri için ffmpeg'i programın yanına koymanız lazım.
</div>
<div markdown="1">
### Android

Telefonda tek başına çalışan bir uygulama, bilgisayara bağlanmıyor. Planlanan yayınlar çıkabilsin diye bildirim çubuğunda küçük bir bildirimle arka planda açık kalıyor.

Android 8.0 ve üstü gerekiyor. Telefon uzun süre kilitli kalırsa Android arka plan işlerini birkaç dakika geciktirebiliyor, pil ayarından kısıtlamayı kaldırmanızı öneriyoruz.
</div>
</div>

<p class="small" style="text-align:center;margin-top:32px">Kurulum adımları için <a href="{{ '/kurulum/' | relative_url }}">Kurulum</a> sayfasına, takıldığınız bir şey varsa <a href="{{ '/sss/' | relative_url }}">sık sorulanlara</a> bakabilirsiniz.</p>
</div>
</section>
