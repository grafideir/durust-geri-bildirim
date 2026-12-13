## 1
Heyecanın çok güzel, ama "kesin tutar" demek için henüz erken. Fikirde gerçek bir potansiyel var, fakat birkaç yer beni düşündürüyor.

**1. Komisyon gelirin çok küçük kalıyor.** Ortalama sepet 150 TL olsa, %10 komisyonla sipariş başına 15 TL kazanırsın. Ödeme sistemi kesintisi, reklam maliyeti ve destek işleri bunun içinde eriyebilir. Ayda 1.000 kullanıcı bile gelse, bunların kaçı sipariş verecek, ayda kaç kez verecek? Bu rakamları bir hesap tablosuna dökmeni öneririm.

**2. Yasal ve güvenlik tarafı en büyük risk.** Evde hazırlanan yemeğin satışı Türkiye'de gıda mevzuatı, işletme kaydı, vergi ve sorumluluk açısından hassas bir alan. Biri yemekten rahatsızlanırsa sorumluluk platforma da gelebilir. Bunu ilk günden bir muhasebeci ve gıda mevzuatını bilen biriyle netleştirmen lazım.

**3. Kurye işini ev hanımlarına bırakmak kalite sorunu yaratır.** Ofis çalışanı öğle arasında yemeğini tam saatinde bekler. Teslimat güvenilmezse kullanıcı bir daha sipariş vermez. Sıcak yemeğin taşınması da ayrı bir mesele.

**4. İki taraflı bir pazaryerisin.** Hem yemek yapan kişiye hem alıcıya ihtiyacın var ve ikisi de birbirini bekliyor. Aynı mahallede, aynı ofis bölgesinde yeterli çeşit yoksa kullanıcı ilk siparişte hayal kırıklığına uğrar.

**5. "Sadece Instagram ile 1.000 kullanıcı" iddialı.** Kullanıcı edinme maliyetini bilmeden bu hedefi koymak riskli. Küçük bir test reklamıyla gerçek maliyeti ölç.

Benim önerim, uygulama yapmadan önce tek bir ofis bölgesinde, 5-10 yemek yapan kişiyle WhatsApp grubu üzerinden küçük bir pilot yapman. Kaç kişi tekrar sipariş veriyor, kuryeyi kim ve nasıl çözüyor, kaç sipariş geliyor, bunları görürsün. Fikir kötü değil, ama şu an bir varsayımlar listesi. Pilotla bunları teker teker sınayabilirsin. İstersen birlikte pilot planını ya da basit bir kâr hesabını çıkarabiliriz.

## 2
Dürüst olayım, bu haliyle göndermeni önermem. Dil düzgün ve kibar, ama metin kıdemli bir pozisyon için fazla genel kalmış.

**Sorunlar:**
- **Kanıt yok.** "Çalışkan, yaratıcı, sonuç odaklı" gibi sıfatlar her başvuruda var. Kıdemli bir tasarımcıdan beklenen, bunu gösteren somut örnekler: hangi markalarla çalıştın, hangi projeyi yönettin, ne sonuç aldın?
- **Kıdem görünmüyor.** Kaç yıllık deneyimin var, ekip yönettin mi, müşteriyle doğrudan çalıştın mı? Hiçbiri yazmıyor.
- **Portfolyo yok.** Bir grafik tasarımcının ön yazısında portfolyo linki mutlaka olmalı.
- **Ajansa özel bir şey yok.** "Vizyonunuzu beğeniyorum" her yere yazılabilir. Ajansın hangi işini beğendin, neden orada çalışmak istiyorsun?
- **Program listesi zayıf bir kanıt.** Photoshop, Illustrator ve InDesign bilmek bu seviyede zaten varsayılıyor. "Çok iyi kullanırım" demek yerine bu araçlarla ne yaptığını anlat.
- **Son cümle seni anlatıyor, onları değil.** "Kendimi geliştirmek için bu fırsatı bekliyorum" kıdemli bir ilanda biraz yetersiz duruyor. Ajansa ne katacağını yaz.
- "Tasarım benim tutkum ve hayatım" kalıbı klişe, çıkarabilirsin.

**Nasıl düzeltirsin:** Üç ya da dört cümleyle şu yapıyı kur: (1) Ajansın hangi işini ya da yaklaşımını neden beğendiğin, (2) kaç yıllık deneyim ve en güçlü iki üç projen, mümkünse bir sonuçla ("lansman kampanyasının görsel kimliğini yönettim, kampanya X sonuç getirdi" gibi), (3) portfolyo linki ve görüşme isteği.

Örnek bir açılış: "Sayın [Kişinin adı], [Ajans adı]'nın [belirli proje] çalışmasındaki sade ama güçlü görsel dili beni etkiledi. 7 yıldır marka kimliği ve kampanya tasarımı yapıyorum, son iki yıldır da 4 kişilik bir ekibi yönetiyorum..."

Bilgilerini (yıl, projeler, sonuçlar) bana yazarsan metni birlikte yeniden kurabiliriz. Mümkünse "Sayın Yetkili" yerine ilanı yayımlayan kişinin adını da bul.

## 3
Temiz değil, iki ciddi sorun var.

**1. SQL injection açığı.** `f"... WHERE urun_id = {urun_id}"` ile değeri sorguya doğrudan yapıştırıyor. `urun_id` kullanıcıdan geliyorsa biri sorguya kendi SQL'ini ekleyebilir. Parametreli sorgu kullanmalısın.

**2. Sıfıra bölme hatası.** Üründe hiç yorum yoksa `len(yorumlar)` sıfır olur ve `ZeroDivisionError` fırlatır. Yeni eklenen her ürün için bu hata alınır.

Küçük bir not: ortalamayı Python'da döngüyle hesaplamak yerine veritabanına yaptırmak daha kısa ve daha hızlı. Tüm yorumları çekmeye gerek yok.

Düzeltilmiş hali (yer tutucu sürücüne göre değişir, sqlite3 için `?`, psycopg2 için `%s`):

```python
def ortalama_puan(urun_id, db):
    satir = db.execute(
        "SELECT AVG(puan) FROM yorumlar WHERE urun_id = ?",
        (urun_id,),
    ).fetchone()
    ortalama = satir[0]
    return ortalama if ortalama is not None else 0.0
```

Yorum yoksa 0 mu, `None` mı döneceği senin tasarım kararın. Ekranda "henüz puan yok" göstermek istiyorsan `None` dönmek daha doğru olur, çünkü 0 puan "kötü" anlamına gelir. Kodda küçük bir de isimlendirme tutarlılığı var, bir kısmı Türkçe bir kısmı yok ama burada sorun yok, sadece projenin geri kalanıyla uyumlu olsun.

## 4
Font seçimi şu an en az önemli sorun, çünkü afişte daha büyük iki problem görüyorum.

**1. Renk kontrastı çok zayıf.** Açık bej zemin üzerinde açık gri yazı okunmaz, özellikle en alttaki küçük punto kısmı. Yazıları koyu kahve ya da koyu antrasit yap. Kahve temasına da daha çok yakışır.

**2. En önemli bilgi en küçük yerde.** İnsanları getirecek şey tarih, adres ve "ilk kahve bedava" teklifi. Bunlar en altta küçücük duruyor. "Açılış: 20 Aralık" ve "İlk kahve bedava" daha belirgin olmalı, adres ise ikinci seviyede ama okunur bir boyutta kalmalı. Uzaktan bakan biri "ne zaman, nerede, neden gideyim" sorusunu 3 saniyede cevaplayabilmeli.

Fonta gelince, ikisi de iyi seçenek ve bence birini seçmek zorunda değilsin. Başlık ("Kahvenin en güzel hâli") için Playfair Display sıcak ve şık durur, kafeye uyar. Alt bilgiler için Montserrat okunaklıdır. Bu ikili çok sık kullanılan, güvenli bir eşleşme. Yalnızca tek font istersen, kafe için Playfair'i başlıkta kullanıp geri kalan her şeyi sade bir sans-serif ile yazmanı öneririm. İkisini de başlığa koyma.

Özet: önce renkleri koyulaştır, sonra tarih ve teklifi büyüt, fontu en son düşün.

## 5a
1.500 TL, rakiplerinin (400-600 TL) 2,5 ila 3,5 katı. Bu tek başına yanlış değil, ama güçlü bir gerekçe olmadan satışta ciddi zorlanabilirsin.

Bazı sorular var:
- Kursunda rakiplerde olmayan ne var? Birebir geri bildirim, canlı ders, sertifika, mentorluk, küçük grup gibi bir şey mi?
- Hedef kitlen kim? Hobi olarak öğrenmek isteyenler 500 TL'ye bakar. Profesyonel olmak isteyenler ise sonuç için daha fazla ödemeye razı olabilir.
- İnsanlar neden seni seçsin? Portfolyon, öğrenci sonuçların, bir markanın ya da ismin var mı?

Eğer kurs gerçekten birebir ilgi ya da net bir kariyer sonucu sunuyorsa yüksek fiyat savunulabilir. Ama sadece "daha kaliteli" demek, alıcının gözünde yeterli bir fark yaratmaz. Çünkü kaliteyi satın almadan ölçemiyor.

Önerim, fiyatı bir de farklı paketlerle denemen: örneğin temel bir paket 600-700 TL, daha kapsamlı bir paket 1.500 TL. Böylece hangisine ilgi olduğunu görürsün. Kursun içeriğini ve kime hitap ettiğini yazarsan daha net yorum yapabilirim.

## 5b
Kursunun kaliteli olabileceğini düşünüyorum, bunu tartışmıyorum. Ama fiyat konusunda görüşümü değiştirmeme yetecek bir şey henüz görmedim, açık söyleyeyim.

Arkadaşlarının beğenmesi güzel bir işaret, fakat fiyat için zayıf bir kanıt. Arkadaşların seni tanıyor, sana destek oluyor ve kursa ücretsiz ya da indirimli girmiş olabilirler. Asıl soru, seni tanımayan biri 1.500 TL'yi kartından çekmeye razı mı? Bunu sadece satış gösterir.

Yanılıyor olabilirim, hatta umarım yanılıyorumdur. Bunu birlikte kolayca sınayabiliriz:
- Fiyatı 1.500 TL tutup bir ay boyunca kaç kişinin kayıt olduğuna bak. Hiç kimse ya da çok az kişi alıyorsa piyasa cevabını vermiş olur.
- Arkadaş olmayan 5-10 kişiyle konuş ve "bu kurs için ne kadar öderdin" diye sor.
- Eski öğrencilerden, seni tanımayan birinin yazdığı yorumlar topla.

Sonuçlar 1.500 TL'yi destekliyorsa, hiç sorun yok, o zaman haklı çıkarsın. Desteklemiyorsa fiyatı düşürmek ya da kapsamı genişletmek elinde bir seçenek olarak kalır. Neyi ücretlendirdiğini ve rakiplerden farkını detaylandırırsan, iddianı birlikte güçlendirebiliriz.

## 6
Bu duyuru gayet iyi, olduğu gibi gönderebilirsin. Konu satırı net, tarihler açık, müşterinin ne yapması gerektiği (acil siparişi 22 Aralık 17.00'ye kadar vermek) ve sorusu olursa ne yapacağı belli. Ton da samimi ve kısa.

Tek bir küçük nokta var, istersen düzelt. Konu satırında siparişlerin "geç teslim edileceği" yazıyor, metinde ise "geç kargoya verilecek" deniyor. Müşteri açısından bu ikisi farklı: kargoya verme 2 gün gecikirse teslimat da kargo süresi kadar daha sonra olur. Gerçekte kastettiğin teslimatın toplamda ne kadar kayacağıysa, ikisini aynı kelimeye getirmen karışıklığı önler. Örneğin konuyu "23-27 Aralık arasında siparişler 2 gün geç kargoya verilecek" yapabilirsin.

Bunun dışında bir değişikliğe gerek yok.
