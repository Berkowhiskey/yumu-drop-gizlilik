# Yumu Drop — Gizlilik Politikası

[English](privacy-policy.md) · [Kullanım koşulları](kullanim-kosullari.md) · [Verilerini silme](#silme)

Son güncelleme: 25 Aralık 2026

Yumu Drop, **YEETS! Games** markasıyla geliştirilir. Gizlilik ve veri silme
başvuruları için [yeetsgames45@gmail.com](mailto:yeetsgames45@gmail.com)
adresine ulaşabilirsin.

**Veri sorumlusu: BERK İÇLİ (YEETS! Games markasıyla).**

## Kısaca

- Yumu Drop'u hesap açmadan oynayabilirsin. Oyun 13 yaş ve üstü içindir.
- Oyunda Google'ın AdMob hizmetiyle **reklam** gösterilir. Google reklam
  için cihazının reklam kimliğini, IP adresini ve uygulamayı nasıl
  kullandığına dair bilgileri işler ([Reklamlar](#reklamlar)).
- **Çevrimiçi sıralama** isteğe bağlıdır. **KATIL** dediğinde ya da ilk
  açılışta sıralama kutusunu işaretlediğinde oyun senin için anonim bir hesap
  açar ve skorun yurt dışındaki bir sunucuda saklanır
  ([Çevrimiçi sıralama](#siralama)).
- **Coin cüzdanı** isteğe bağlıdır. **CÜZDANI AÇ** dediğinde ayrı bir anonim
  hesap açılır; Coin'lerin ve Coin'le aldıkların aynı sunucuda saklanır.
  Cüzdanı Google hesabına bağlamak da isteğe bağlıdır.
- **Gerçek parayla satın alma** isteğe bağlıdır ve Google Play üzerinden
  yapılır; kart bilgilerin bize gelmez. Reklam kaldırmanın kaydı cihazında,
  Coin paketlerinin sipariş kaydı sunucumuzda durur
  ([Coin paketleri](#coin-paketleri)).
- Verilerini satmayız. Oyunda kendi analitik aracımız yoktur.

## Cihazında kalan bilgiler

Ayarların, görev ve kariyer ilerlemen, seçtiğin görünüm, tema ve sahip olduğun profil avatarları ile cihazdaki
**en iyi 10 turun** ayrıntıları (puan, cihaz tarihi, görünüm, aşama ve en iyi
seri) yerel olarak saklanır. Çevrimiçi sıralama bu listeyi göndermez;
katıldığında yalnızca en iyi Arcade skorun gider ([aşağıda](#siralama)).
Katılırsan yenileme anahtarın, takma ad seçimin, gönderilmeyi bekleyen en
iyi skor ve o turun bileti de cihazında saklanır. İlk açılıştaki sıralama
cevabın, sıralamaya hiç katılıp katılmadığın ve rekor hatırlatmalarının
sayısı ile son günü de cihazında tutulur; bunlar sunucuya gönderilmez.
Cüzdan açtıysan cüzdan hesabının oturum
anahtarı ve henüz gönderilmemiş turların kaydı da cihazında tutulur.
Reklam izleyerek açtığın ürünlerin ilerlemesi, reklam tercihin, sunucumuzdan
son okunan reklam ayarları ve o gün tur sonunda kaç reklam gösterildiği de
cihazındadır. Uygulamayı kaldırmak veya verilerini temizlemek yerel
kayıtları kaldırır. Sunucudaki hesaplar için [silme adımlarını izle](#silme).

Google'a bağlama hatırlatmalarını sunan sürümlerde, bunların tekrarını
sınırlamak için cüzdan kimliğine göre ilk görülen UTC günü, ilk oturum
etiketi (giriş anahtarı değildir), gösterim sayısı, kullanılmış hatırlatma
türleri ve BİR DAHA SORMA tercihi cihazında tutulur. Bu hatırlatma
bilgileri sunucuya gönderilmez.

## Google Play ile reklam kaldırma (özelliği sunan sürümlerde)

Tek seferlik reklam kaldırma satın alımı Google Play üzerinden yapılır.
Ödeme ve satın alma hesabını Google işler; kart bilgilerin oyuna gelmez.
Oyun hakkını doğrulamak, geri yüklemek ve çevrimdışı korumak için imzalı
satın alma kaydını (ürün, paket, satın alma token'ı, kayıtta varsa sipariş
numarası/zamanı ve Google imzası) cihazında saklar. Oyun açıldığında ve geri
döndüğünde sahipliği Google Play'e sorar. Bu kayıt Supabase'e gönderilmez;
Coin cüzdanınla veya sıralama hesabınla birleştirilmez. Satın alma için
oyunda Google-cüzdan bağlantısı gerekmez; aynı Play hesabından geri yüklenir.
Başarılı Play sorgusu hakkın kalktığını gösterirse yerel kayıt silinir.
Uygulamayı kaldırmak/verilerini temizlemek de yerel kaydı kaldırır; Play'deki
satın alma kaydını veya iade sürecini silmez. Ağ yoksa son doğrulanmış hak
korunur. Reklam kaldırma yalnız tur sonu geçiş reklamlarını kapsar; istersen
seçeceğin ödüllü reklamlar devam eder.

<a id="reklamlar"></a>

## Reklamlar

Oyunda Google'ın AdMob hizmetiyle reklam gösterilir: birkaç turda bir tur
sonunda, istersen **BİR CAN DAHA?** ile devam etmek için ve bazı görünümleri
açmak için kendi seçtiğin **REKLAM İZLE** ile.

- AdMob reklam göstermek, reklamları ölçmek ve dolandırıcılığı önlemek için
  şunları toplar ve Google ile paylaşır: cihazının reklam kimliği ve
  uygulama grubu kimliği (app set ID); IP adresi (yaklaşık konumu tahmin
  etmek için kullanılabilir); uygulamadaki etkileşimler (açılış, dokunma,
  video izleme); çökme ve performans bilgileri. Oyun konum izni istemez.
- Google bu verileri kendi politikalarına göre işler:
  [Google Gizlilik Politikası](https://policies.google.com/privacy) ve
  [Google'ın, hizmetlerini kullanan uygulamalardaki bilgileri nasıl kullandığı](https://policies.google.com/technologies/partner-sites?hl=tr).
  Bu verileri biz görmeyiz; Google'dan yalnızca toplu reklam raporları
  alırız.
- Avrupa Ekonomik Alanı, Birleşik Krallık ve İsviçre'de oyun ilk reklamdan
  önce Google'ın rıza formuyla iznini sorar. Tercihini Ayarlar'daki
  **REKLAM TERCİHLERİ** ile değiştirebilirsin.
- Reklam kimliğini Android ayarlarından sıfırlayabilir veya silebilirsin.
- Reklamlar en fazla "Genç (T)" içerik derecesindedir. Oyun çocuklara
  yönelik bir uygulama olarak işaretlenmez.
- Oyun, reklamların açık olup olmadığını ve tur sonundaki reklamların
  sıklığını açılışta ve oyun açıkken en fazla yarım saatte bir sunucumuzdan
  (Supabase, İsveç) okur. Bu okumada senden hiçbir bilgi gönderilmez. Her
  bağlantıda olduğu gibi sunucu IP adresini görür ve API istek günlüklerinde
  1 gün tutar.

Google'ın formunun çıkmadığı ülkelerde (Türkiye dahil) oyun ilk açılışta
**İZİNLER** sayfasında kişiselleştirilmiş reklam için açık rızanı sorar.
**KİŞİSELLEŞTİRİLMİŞ REKLAM** kutusu boş gelir; reklamlar yalnızca kutuyu
işaretleyip **DEVAM** dediğinde kişiselleştirilir. Kutuyu boş bıraktığında
veya geri döndüğünde reklamlar kişiselleştirilmez. İzin vermesen de
oynayabilirsin. Tercihini Ayarlar → **REKLAM TERCİHLERİ**'nden, eşit
**İZİN VER** ve **İZİN VERME** seçenekleriyle değiştirebilir veya geri
alabilirsin. Oyunun 0.5.2'den önceki sürümlerinde ilk soru da ayrı bir
**REKLAM İZNİ** sayfasında bu iki eşit seçenekle sorulur.
Kişiselleştirilmemiş reklamda da Google IP adresini, cihaz kimliklerini
ve tanılama bilgilerini işler; bu seçenek veri aktarımını tamamen durdurmaz.

<a id="siralama"></a>

## Çevrimiçi sıralamaya katıldığında

Sıralamaya **REKORLAR** ekranının dünya simgeli sekmesindeki **KATIL** ile
katılırsın. Oyunun 0.5.2 sürümünden itibaren iki yol daha vardır: ilk
açılıştaki **İZİNLER** sayfasında **DÜNYA SIRALAMASI** kutusunu işaretleyip
**DEVAM** demek ve yeni bir rekordan sonra çıkan hatırlatmada **KATIL**
demek. Kutu boş gelir; boş bırakmak veya geri dönmek katılmamak demektir.
Katıldığında oyun HTTPS üzerinden Supabase'e bağlanır. Hesap rastgele oluşturulan benzersiz bir kimlikle tanınır. Hesabı
oluşturmak veya sıralamada yer almak için gerçek ad, e-posta, telefon veya
konum istenmez. Takma ad oyun içindeki hazır kelime listelerinden seçilir.

- Hesap ve oturum bilgileri giriş, oturum yenileme ve hizmet güvenliği için
  kullanılır. Supabase bağlantı sırasında IP adresini ve istemcinin teknik
  bilgisini işleyebilir. Oyun IP adresinden konum çıkarmaz.
- Oyun, katılımdan sonra tamamlanan uygun Arcade turlarının skorunu, rastgele
  tur kimliğini, sezonu, isabet sayısını ve süresini gönderir. İsabet sayısı ve
  süre yalnızca aralık kontrolünde kullanılır; bunlar sıralama veritabanına
  yazılmaz. 0.5.2 sürümünden itibaren katıldığın anda cihazdaki en iyi
  Arcade skorun da isabet sayısı ve süre olmadan gönderilir.
- 0.5.2 sürümünden itibaren oyun her uygun Arcade turunun başında sunucudan
  bir tur bileti alır ve skoru bu biletle gönderir. Sunucu biletin rastgele
  kimliğini, turun başlangıç zamanını ve gününü ve biletin kullanılıp
  kullanılmadığını hesabınla ilişkili olarak saklar; skoru turun süresine
  göre sınırlar. Bu, sahte skorları önlemek içindir. Biletler 7 gün sonra
  silinir.
- Sunucu hesap başına en iyi Arcade skorunu, skorun ulaşıldığı ve son
  gönderildiği zamanları, tur kimliğini, sezonu, Yumu numarasını ve takma
  adın liste seçimlerini ve kullandığın profil avatarının numarasını saklar.
  Sahiplik listen ve yalnızca önizlediğin avatarlar gönderilmez. Skor
  gönderimi ve sıralama erişimi oturumla ilişkilendirilir.
- Sıralamaya katılan diğer oyunculara takma ad, Yumu numarası, seçili avatarın, puan, sıra ve
  skorun UTC günü sunulabilir. Hesap kimliği, oturum anahtarları ve IP adresi
  sıralama listesine verilmez. Liste, ilk 10 oyuncuyu ve oyuncunun kendi
  sıralama grubundaki en çok 10 oyuncuyu gösterebilir.

**PAYLAŞIMI DURDUR** yeni skor ve profil (ad/avatar) gönderimini kapatır. Mevcut hesabı ve
sıralama satırını silmek için **VERİLERİMİ SİL** seçeneğini kullan.

**Rekor hatırlatması (0.5.2'den):** İlk açılışta katılmadıysan, yeni bir
Arcade rekoru yaptığında oyun günde en çok bir kez sıralamaya katılmak
isteyip istemediğini sorar. Bu soru için sunucuya hiçbir şey gönderilmez;
kaç kez sorulduğu ve son günü yalnızca cihazında tutulur. Üçüncü
hatırlatmadan itibaren **BİR DAHA SORMA** kutusuyla soruyu kapatabilirsin.
Bir kez katıldıysan, sonra ayrılsan da hatırlatma gelmez.

## Coin cüzdanı

Coin oyun içi bir puandır: oynayarak kazanılır, görünüm, tema ve profil avatarı almak için
harcanır. 0.7.0 sürümünden itibaren isteyene
[Coin paketleri](#coin-paketleri) gerçek parayla da sunulabilir; önceki
sürümlerde Coin satın alınamaz. Coin nakde çevrilemez ve başka oyuncuya
aktarılamaz.

Coin ile profil avatarı sunan sürümlerde satın alınan avatarın ürün kimliği
ve Coin hareketi aynı cüzdanda tutulur. Yerel dosyada cüzdanı bekleyen avatar
seçimi kalabilir; bu seçim tek başına sahiplik vermez. Reklamla ve önceden
kazanılmış yerel avatarlar ayrı korunur.

Cüzdan isteğe bağlıdır ve yalnızca **CÜZDANI AÇ** dediğinde açılır. Bunun
için sıralamadan ayrı, anonim bir hesap oluşturulur; ad, e-posta veya telefon
istenmez.

- Cüzdan açıkken oyun her uygun turun inişlerini (sırası, zamanı, kusursuz
  iniş, halka ve kurtarma bilgisi), günlük hedef sayaçlarını ve Coin
  harcamalarını sunucuya gönderir. Sunucu bakiyeni, Coin hareketlerini,
  Coin'le aldığın ürünleri, günlük hedeflerini ve cüzdanı son kullandığın
  günü saklar.
- Bu bilgileri Coin'i doğru hesaplamak, güvenle saklamak ve kötüye kullanımı
  önlemek (örneğin günlük kazanç sınırı) için işleriz. Diğer oyunculara
  gösterilmez ve reklam için kullanılmaz.
- Google'a bağlama hediyesi sunuluyorsa, sunucu hediyenin cüzdan başına tek seferlik
  verilmesini sağlamak için cüzdanını, tekil işlem kaydını, tutarı ve zamanı
  ayrı bir Coin hareketi olarak saklar. Bu hareket de cüzdan kayıtlarının
  saklama ve silme kurallarına tabidir.
- Sıralamada olduğu gibi Supabase, oturum sırasında IP adresini ve
  istemcinin teknik bilgisini işleyebilir.
- İnternet yokken oynadığın turlar cihazında bekler ve bağlantı gelince
  gönderilir.
- Sıralamaya katılmak cüzdan açmak sayılmaz; cüzdanı silmek sıralama
  hesabını silmez.

<a id="coin-paketleri"></a>

## Coin paketi satın aldığında (0.7.0 sürümünden itibaren sunulabilir)

Coin paketleri yalnızca Google Play üzerinden satılır. Ödemeyi Google işler;
kart bilgilerin bize gelmez. Paket almak için cüzdanın Google hesabına bağlı
olmalıdır; böylece telefonunu değiştirirsen Coin'lerini geri getirebilirsin.

- **Google Play'e giden:** Ödeme ekranı açılırken oyun, cüzdan hesap
  numaranın özetini (SHA-256) Google Play'e verir; numaranın kendisi, adın
  veya e-postan gönderilmez. Özet, ödemenin doğru cüzdana ait olduğunu
  doğrulamak içindir. Google onu olağan dışı satın almaları fark etmek için
  de kullanabilir.
- **Sunucumuza giden:** Ödemeden sonra oyun, Play'in verdiği satın alma
  anahtarını (token) cüzdan oturumunla birlikte Supabase'deki doğrulama
  hizmetimize gönderir. Hizmet siparişi Google'a sorar ve Coin'i ancak Google
  onaylarsa verir. Anahtarın kendisi saklanmaz.
- **Saklanan sipariş kaydı:** satın alma anahtarının özeti, sipariş numarası,
  ürün, Coin miktarı, durum (bekliyor, ödendi, iptal, iade), test siparişi
  olup olmadığı, tarihler ve cüzdan hesap numaran. Alım ve iade, Coin
  hareketlerine de yazılır.
- **İade takibi:** Sunucumuz günde birkaç kez Google'dan oyunun iade edilen
  siparişlerini ve yarım kalan Coin siparişlerinin durumunu sorar. İade
  listesi reklam kaldırmayı da kapsar; Coin'e ait olmayan iadeler
  kaydedilmez. Google'ın cevabında bulunabilecek fatura bölgesi ve tutar gibi
  bilgileri kullanmayız ve saklamayız.
- **Coin borcu:** İade edilen paketin Coin'leri geri alınır. Bir kısmını
  harcadıysan eksik kalan miktar cüzdanında tutulur ve sonra oynayarak
  kazandığın Coin'den düşülür. Bu, para borcu değildir.

Bu bilgileri Coin'ini teslim etmek, iadeleri işlemek, sahte ödemeleri önlemek
ve satın alma kaydını tutmak için işleriz. Diğer oyunculara gösterilmez ve
reklam için kullanılmaz.

## Cüzdanını Google hesabına bağladığında

Cüzdanını Google hesabına bağlamak isteğe bağlıdır; oyunu bağlamadan da
oynayabilirsin. Bağlarsan telefonunu değiştirdiğinde veya oyunu yeniden
kurduğunda cüzdanını geri getirebilirsin. Bağlamazsan cüzdan yalnızca bu
cihazdaki hesaba bağlıdır.

- Google'a tarayıcında, Google'ın kendi sayfasında giriş yaparsın. Oyun
  Google parolanı görmez ve bu girişte Google'a oyundaki verilerini
  göndermez.
- Giriş sırasında Google, hizmet sağlayıcımız Supabase'e Google hesap
  numaranı, e-posta adresini, adını ve profil fotoğrafının bağlantısını
  iletir. Bu bilgiler cüzdanınla aynı sunucuda, Supabase'in kimlik
  sisteminde saklanır. Cihazında yalnızca oturum anahtarı ve hesap numarası
  tutulur.
- Bu bilgileri cüzdanını başka bir cihazda yeniden bulmak ve hesabını
  yönetmek için işleriz. Oyunda gösterilmez, sıralamaya eklenmez ve diğer
  oyunculara verilmez; sana e-posta göndermek veya reklam için kullanılmaz.
  Sıralama hesabın ayrıdır; bağlamak onu değiştirmez.
- Her cihazdaki oturum için Supabase, sıralamada olduğu gibi IP adresini ve
  istemcinin teknik bilgisini işleyebilir.

Google hesabında zaten başka bir cüzdan varsa oyun iki cüzdanın bakiyesini
gösterir ve hangisini kullanacağını sana sorar. Bakiyeler birleştirilmez.
Seçmediğin cüzdan hemen silinmez, dondurulur: kullanılamaz, başka bir
hesaba geçmez ve 30 gün sonra, varsa satın alınmış Coin'leriyle birlikte
silinir. Bu cihazdaki cüzdanı seçersen Google
hesap bilgilerin ve e-posta adresin öteki cüzdandan silinir. Vazgeçersen
cüzdanlarda hiçbir şey değişmez.

Google'dan çıktığında yalnızca o cihazdaki oturum kapanır. Cüzdan Google
hesabına bağlı kalır; böylece onu daha sonra geri getirebilirsin. Google
hesabından bu bağlantıya verdiğin izni de kaldırabilirsin; bu, sunucudaki
bilgileri silmez. Silmek için [aşağıdaki adımları](#silme) izle.

## İşleme amaçları ve yurt dışı aktarım

Veriler; seçtiğin hizmetleri (sıralama, Coin cüzdanı, Google bağlama)
sunmak, satın almaları ve iadeleri işlemek, oturumu yönetmek, hizmeti kötüye kullanıma karşı korumak, reklam
göstermek ve veri taleplerini yanıtlamak için işlenir. Destek başvurusunda
ilettiğin bilgiler e-postayla alınır ve başvurunu değerlendirmek ve
sonucunu bildirmek için kullanılır.

Hizmet sağlayıcılarımız:

- **Supabase Inc.:** sıralama, Coin cüzdanı, Coin paketlerinin
  doğrulanması, Google bağlantısı ve reklam ayarları.
  Veritabanı İsveç'in Stockholm bölgesindedir. Coin paketinin doğrulama
  hizmeti sana yakın başka bir Supabase bölgesinde çalışabilir; sipariş kaydı
  yine İsveç'te saklanır.
- **Google Play:** gerçek parayla satın almalar. Google ödeme verilerini
  kendi politikasına göre işler.
- **Google (AdMob):** reklamlar. Google verileri ABD dahil başka ülkelerde de
  işleyebilir.

Türkiye'den bu hizmetlere giden veriler yurt dışında işlenir. Sıralama ve
cüzdan verileri yalnızca **KATIL** dediğinde (ya da sıralama kutusunu
işaretleyip **DEVAM** dediğinde) veya **CÜZDANI AÇ** dediğinde, reklam
verileri ise reklam hizmeti kullanılırken gönderilebilir. Coin paketinin
verileri yalnızca paket satın aldığında gönderilir. Reklam ayarları
okunurken sunucuya yalnızca bağlantının kendisi (IP adresi) ulaşır.

Türkiye'deki işleme şartları bakımından:

- Seçtiğin sıralama, cüzdan ve Google bağlama hizmetini kurmak ve sunmak,
  satın aldığın Coin'i teslim etmek ve iadesini işlemek için gerekli bilgiler,
  sözleşmenin kurulması veya ifası kapsamında
  işlenir (KVKK m. 5/2-c).
- Hizmet güvenliği, kötüye kullanımın önlenmesi, günlükler ve
  kişiselleştirilmemiş reklamların gösterilmesi, ölçülmesi ve güvenliği
  için, temel hak ve özgürlüklerine zarar vermemek kaydıyla meşru menfaat
  şartı esas alınır (m. 5/2-f). Kişiselleştirilmemiş reklama ilişkin
  işlemler açık rızaya dayanmaz; Google'ın kendi politikaları da geçerlidir.
- Satın alma kaydının cüzdan silindikten sonra da saklanması, hukuki
  yükümlülüklerin yerine getirilmesi (m. 5/2-ç) ile bir hakkın tesisi,
  kullanılması veya korunması (m. 5/2-e) şartlarına dayanır.
- Kişiselleştirilmiş reklam, açık rızana dayanır (m. 5/1). Google'ın
  formunun çıkmadığı yerde rıza ilk açılışta **İZİNLER**'deki kutuyla ya
  da Ayarlar → **REKLAM TERCİHLERİ**'nde verilir ve oradan geri alınabilir;
  formun çıktığı yerde o formdaki tercihler geçerlidir.

Sıralama ve cüzdan ekranları, İsveç'te saklama bilgisini **KATIL**,
sıralama kutusu ve **CÜZDANI AÇ** öncesinde gösterir; bunlarla aktarıma
onay verirsin. Google'ın formunun çıkmadığı yerde **İZİNLER** ve
**REKLAM TERCİHLERİ** de kişiselleştirme verilerinin ABD dahil yurt dışında
işlenmesini açıklar.

<a id="saklama"></a>

## Saklama süreleri

| Kayıt | Saklama ve silme |
| --- | --- |
| Sıralama hesabı, skor ve takma ad | Hesap silinene veya sezon kapanana kadar. Sezon kapandıktan sonra bu kayıtlar en geç 30 gün içinde silinir. |
| Sıralamanın tur biletleri (0.5.2'den) | Turun başlangıcından 7 gün sonra silinir; hesap silinince hemen. |
| Coin cüzdanı: bakiye, Coin hareketleri, Coin'le alınan ürünler, tur ve günlük hedef kayıtları | Cüzdanı silene kadar. 12 ay boyunca hiç kullanılmayan cüzdan, hesabıyla birlikte silinir. İçinde iade edilmemiş, gerçek parayla alınmış Coin paketi olan cüzdan kullanılmadığı için silinmez. |
| Coin paketi siparişleri (0.7.0'dan) | Cüzdan silinene kadar. Cüzdan silinince Coin verilmiş siparişlerden kısa bir satın alma kaydı kalır: satın alma anahtarının özeti, sipariş numarası, ürün, Coin miktarı, durum, test bilgisi ve tarihler. Bu kayıtta cüzdan ve Google hesabı bilgin yoktur; sipariş numarası Google Play'deki siparişle eşleştirilebilir. Satın almadan 10 yıl sonra silinir. |
| Google çakışmasında dondurulan cüzdan | 30 gün; sonra hesabıyla birlikte silinir. |
| Oturum, yenileme anahtarları ve oturuma bağlı IP / istemci bilgileri (iki hesap için de) | Hesaba bağlıdır ve hesap silinene kadar kalabilir. Hesabın silinmesi ilişkili oturum kayıtlarını da kapsar. |
| API istek günlükleri (IP adresi dahil) | 1 gün. |
| Auth denetim kayıtları (IP adresi dahil) | Projenin veritabanına yazılmaz. Yalnızca sağlayıcının günlük sisteminde tutulur; 1 saat. |
| Google bağlantısı (Google hesap numarası, e-posta adresi, ad, profil fotoğrafı bağlantısı) | Cüzdan hesabı silinene veya Google hesabı başka bir cüzdana devredilene kadar. Devirde bu bilgiler önceki cüzdan hesabından silinir. |
| Reklam verileri | Google'ın kendi saklama kurallarına göre ([Google Gizlilik Politikası](https://policies.google.com/privacy)). |
| Veritabanı yedekleri | Sağlayıcının otomatik yedeği yoktur. Haftada bir, geliştiricinin kendi bilgisayarında, şifrelenmiş bir diskte yedek alınır; yedekler 4 hafta saklanır, sonra silinir. Silinen kayıtlar bu yüzden yedeklerden en geç 4 hafta içinde çıkar. Yedekler yalnızca veri kaybından sonra hizmeti geri getirmek için kullanılır ve kimseyle paylaşılmaz. |
| Silme ve destek başvuruları (e-posta) | Başvuru sonuçlandıktan sonra e-posta silinir. Başvurunun tarihi, Yumu numarası ve sonucu kayıt amacıyla saklanır. |

Coin hareketleri mali kayıt olarak saklanmaz ve cüzdanla birlikte silinir;
yalnızca Coin paketlerinin yukarıdaki kısa kaydı kalır. Plan veya sağlayıcı değişirse yukarıdaki süreler değişebilir; bu
durumda politika, değişiklik uygulanmadan önce güncellenir.

<a id="silme"></a>

## Verilerini silme

**Sıralama hesabı, oyunda:** **REKORLAR** ekranının dünya simgeli sekmesinde **VERİLERİMİ
SİL** seçeneğine dokun ve ikinci dokunuşla onayla. İşlem başarılı olursa anonim hesabın ve ilişkili
aktif skor, takma ad, tur bileti ve oturum kayıtların silinir.

**Coin cüzdanı, oyunda:** Ayarlar'da **CÜZDANIMI SİL** seçeneğine dokun ve
**EMİN MİSİN? SİL** ile onayla. Cüzdanın, Coin'lerin, Coin'le aldıkların,
tur kayıtların ve cüzdan hesabın (varsa Google bağlantısıyla birlikte) hemen
ve kalıcı olarak silinir. Bu işlem geri alınamaz; sıralama hesabın ve
rekorların kalır. Satın aldığın Coin'ler de gider; cüzdanı silmek para iadesi
başlatmaz. Coin paketi aldıysan yalnızca
[saklama tablosundaki](#saklama) kısa satın alma kaydı kalır.

Yerel rekorlarını ve ayarlarını kaldırmak için uygulama verilerini
temizleyebilir veya oyunu kaldırabilirsin.

**Oyun dışında:** [Yumu Drop veri silme başvurusu gönder](mailto:yeetsgames45@gmail.com?subject=Yumu%20Drop%20veri%20silme).
Başvurunun sonucu sana e-postayla bildirilir. E-postayla oturum anahtarı
veya parola gönderme.

- **Sıralama hesabı:** başvuruda Yumu numaranı yaz. Yumu numarası, takma ad
  ve skor diğer oyuncuların da görebildiği bilgilerdir ve tek başına hesap
  sahipliğini kanıtlamaz. Bu nedenle başvuru şu kurala göre değerlendirilir:
  - Hesap, başvuru tarihinden önceki **7 gün** içinde sunucuya hiç
    bağlanmamışsa artık hiçbir cihazda kullanılmadığı kabul edilir. Hesap ve
    ilişkili skor, takma ad ve oturum kayıtları başvurudan itibaren en geç
    30 gün içinde silinir.
  - Hesap son 7 gün içinde bağlanmışsa hâlâ bir cihazda kullanılıyordur. Bu
    durumda silme, o cihazdaki oyunda **VERİLERİMİ SİL** ile yapılmalıdır;
    hesap başvuru üzerine silinmez. Cihazına artık erişemiyorsan bize yaz;
    durumunu birlikte değerlendirip başka bir doğrulama yolu arayalım.
  - Skor göndermemiş hesapların Yumu numarası yoktur; bu hesaplar sezon
    sonu temizliğinde silinir.
- **Google'a bağlı Coin cüzdanı:** başvuruyu cüzdana bağlı Google hesabının
  e-posta adresinden gönder. Bu adres sahipliğin kanıtıdır; cüzdan ve hesabı
  en geç 30 gün içinde silinir. Kısa satın alma kaydı yukarıdaki gibi kalır.
- **Google'a bağlı olmayan Coin cüzdanı:** sahipliği oyun dışından
  kanıtlanamaz. Cüzdanı oyundan silebilirsin; cihazına erişemiyorsan cüzdan
  12 ay kullanılmadığında kendiliğinden silinir.
- **Reklam verileri:** reklam kimliğini Android ayarlarından sıfırlayabilir
  veya silebilirsin. Google'ın tuttuğu veriler için
  [Google'ın gizlilik araçlarını](https://myaccount.google.com/data-and-privacy) kullanabilirsin.

## Çocuklar ve ebeveynler

Yumu Drop 13 yaş ve üstündeki oyuncular içindir ve çocuklara yönelik bir
uygulama olarak işaretlenmez. Oyunda sohbet veya serbest metin alanı
yoktur; takma adlar hazır listelerden seçilir. Sıralama ve cüzdan isteğe
bağlıdır, anonim hesap kullanır ve gerçek ad, e-posta, telefon veya konum
istemez. Ebeveynler veya yasal temsilciler gizlilik sorularını ve silme
başvurularını yukarıdaki iletişim adresine iletebilir.

Oyun yaşını veya doğum tarihini sormaz. Google'ın formunun çıkmadığı
ülkelerde kişiselleştirme yalnızca senin açık seçiminle açılır
(**İZİNLER**'deki kutu ya da Ayarlar'daki **İZİN VER**); izin yoksa
kişiselleştirilmemiş reklamlar gösterilir. Formun çıktığı ülkelerde
Google'ın formundaki tercihler geçerlidir.

## Hakların ve başvuru yolların

Geçerli olduğu ölçüde verilerin işlenip işlenmediğini öğrenmek, işleme ve
aktarım hakkında bilgi istemek, düzeltme veya silme talep etmek ve işlemeye
itiraz etmek için iletişim adresine başvurabilirsin. KVKK kapsamındaki
haklar ve başvuru yolları [Kişisel Verileri Koruma Kurumu](https://www.kvkk.gov.tr/)
sitesinde açıklanır. Geçerli olduğunda yetkili veri koruma otoritesine
şikâyette bulunabilirsin.

## Değişiklikler

Bu politika değiştiğinde sayfanın başındaki "Son güncelleme" tarihi
yenilenir. Sunucuya gönderilen veriler değişirse değişiklik, oyunun yeni
sürümü yayınlanmadan önce bu metne işlenir.
