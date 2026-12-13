## 1
Fikir işleyebilir ama bu hâliyle üç ciddi açığı var; "kesin tutar" demek için henüz erken.

**1. Gıda güvenliği ve izin (kritik).** Evde pişen yemeği satmak çoğu ülkede kayıt ya da izne bağlı. Türkiye'deki güncel kuralları ve evde üretim için hangi belgelerin gerektiğini ben kesin bilmiyorum; bunu bir yetkili kurumdan (belediye ya da il tarım müdürlüğü) öğrenmeden gerisine yatırım yapma. Bir zehirlenme vakasında sorumluluk uygulamaya da düşebilir. Çözüm: yasal çerçeveyi bu hafta netleştir, gerekiyorsa yalnızca izinli üreticilerle başla.

**2. Kurye modeli (kritik).** Her ev hanımı kuryesini kendi ayarlarsa öğle arasında sıcak yemeğin saatinde ofise ulaşması garanti değil. Gecikme ya da soğuk yemek ilk haftada kötü yorum getirir. Çözüm: ilk aşamada tek bir ofis binasına, sabit saatte toplu teslimat yap (örneğin 12.00'de lobiye).

**3. Rakamlar (önemli).**
- %10 komisyon: 150 TL'lik bir öğünde 15 TL eder. Ödeme komisyonu, destek ve reklam maliyetini bundan karşılayacaksın. Birim ekonomiyi hesapla, benim hesabıma göre bu oran tek başına yetmeyebilir.
- "İlk ayda 1.000 kullanıcı": reklam bütçesi yazmıyor. Üstelik kullanıcı sipariş vermiş kullanıcı demek değil. Bu iki taraflı bir pazar: yemek yapan olmadan sipariş, sipariş olmadan yemek yapan gelmez. Instagram'dan şehre yayılan bir kitle yerine, tek bir mahalle ile o mahallenin yakınındaki ofislerde başla.

**Küçük not:** Rakip yalnızca yemek uygulamaları değil; ofis çalışanı bugün WhatsApp'taki yemek grubundan ya da tanıdık bir ev hanımından da alıyor olabilir. Onlara karşı farkın ne?

**Sonraki adım:** Uygulama yazmadan bir hafta içinde test et. 5 ev hanımı, bir ofis binası, bir WhatsApp grubu. İki hafta boyunca siparişi elle topla. Kaç kişi tekrar sipariş veriyor, kaç öğün sorunsuz teslim edildi, komisyondan ne kalıyor, buna bak. Bu üç sayı fikrin tutup tutmadığını Instagram reklamından çok daha ucuza söyler.

## 2
Bu hâliyle ön yazı seni mülakata taşımaz. Dilbilgisi sorunsuz ama yazıda sana ait tek bir somut bilgi yok; aynı cümleleri başka yüz kişi de yazabilir.

**1. Hiçbir iddianın kanıtı yok (kritik).** "Çalışkan, yaratıcı, sonuç odaklı" herkesin yazdığı sıfatlar. Kıdemli pozisyonda ajans şunu görmek ister: ne tasarladın, kimin için, ne sonuç verdi? Çözüm: bir ya da iki somut iş yaz. Örneğin: "X markası için yeniden tasarladığım ambalaj, satışları ilk üç ayda %18 artırdı." Rakamın yoksa, "40 sayfalık kurumsal kimlik setini tek başıma teslim ettim" gibi kapsamı yaz.

**2. Kıdemli olduğunu göstermiyor (kritik).** Kaç yıl, hangi tür projeler, ekip yönettin mi, müşteriyle doğrudan çalıştın mı? Hiçbiri yok. Photoshop, Illustrator ve InDesign'ı "çok iyi kullanırım" demek, kıdemli bir ilanda başvuranın zaten beklenen asgarisi. Bu cümleyi sil, yerine deneyimini yaz.

**3. Şirkete özgü hiçbir şey yok (önemli).** "Sayın Yetkili" ve "vizyonunuzu çok beğeniyorum" şablon izlenimi veriyor. Ajansın bir işini seç ve neden iyi bulduğunu bir cümleyle yaz. Mümkünse hitabı kişiye ya da ekibe çevir ("Merhaba, Tasarım Ekibi").

**4. Portfolyo bağlantısı yok (önemli).** Grafik tasarımcı başvurusunda en önemli şey bu ve metinde geçmiyor. İlk paragrafın sonuna ekle.

**5. Odak kendinde (küçük).** "Kendimi geliştirmek için bu fırsatı bekliyorum" ajansın ne kazanacağını değil, senin ne kazanacağını anlatıyor. "Tasarım benim tutkum ve hayatım" da boş dolgu; sil.

Örnek bir açılış (rakamları kendi işlerinle değiştir):
> Merhaba, [Ajans adı] ekibinin [belirli bir proje] çalışmasını takip ediyorum; markanın görsel dilini baştan sona tutarlı tutması dikkatimi çekti. Beş yıldır marka kimliği ve ambalaj tasarımı yapıyorum; son projemde [marka] için [ne yaptın], sonuç olarak [ölçülebilir sonuç]. Portfolyom: [bağlantı].

**Sonraki adım:** Önce 1. maddeyi düzelt. Tek bir somut sonuç bile metni diğerlerinden ayırır.

## 3
Hayır, temiz değil. İki ciddi sorunu var: güvenlik açığı ve boş durumda çökme.

**1. SQL enjeksiyonu (kritik).** `f"... urun_id = {urun_id}"` ile değer sorguya doğrudan yapıştırılıyor. `urun_id` bir şekilde kullanıcıdan geliyorsa (URL'de, formda) biri `1 OR 1=1` ya da çok daha kötüsünü gönderebilir. Çözüm: parametreli sorgu kullan.

**2. Yorumsuz üründe çökme (kritik).** Üründe hiç yorum yoksa `len(yorumlar)` sıfır olur ve `toplam / len(yorumlar)` satırı `ZeroDivisionError` verir. Yeni eklenen her ürün bu hatayı verecek. Çözüm: boş durumu ayrı ele al ve ne döndüreceğine karar ver (`None` genelde `0`'dan iyi, çünkü "puan yok" ile "puan 0" farklı şeyler).

**3. Hesabı veritabanı yapabilir (önemli).** Tüm puanları çekip Python'da toplamak, binlerce yorumu olan üründe gereksiz yük. `AVG` zaten bunu yapıyor ve yorum yoksa `NULL` (Python'da `None`) döndürüyor, yani 2. sorun da kendiliğinden çözülüyor.

Düzeltilmiş hâli:

```python
def ortalama_puan(urun_id, db):
    satir = db.execute(
        "SELECT AVG(puan) FROM yorumlar WHERE urun_id = ?",
        (urun_id,),
    ).fetchone()
    return satir[0]  # yorum yoksa None
```

Parametre işareti kullandığın sürücüye göre değişir: `sqlite3` için `?`, `psycopg2` ve `mysql-connector` için `%s`. Hangi veritabanını kullandığını bilmiyorum, ona göre ayarla. Fonksiyonu çağıran yerler `None` ile başa çıkabilmeli; çağıran kod bu değeri formatlıyorsa orayı da kontrol et.

**Küçük not:** Fonksiyon için bir test yaz: yorumsuz ürün, tek yorumlu ürün, birkaç yorumlu ürün. İlk test zaten bugünkü hatayı yakalardı.

## 4
Asıl sorun font değil; afişin en önemli bilgileri okunmuyor. Önce onu, sonra font sorusunu cevaplayayım.

**1. Okunabilirlik (kritik).** Açık bej zemin üzerine açık gri yazı çok düşük kontrast verir. Gerçek renk kodlarını bilmiyorum, ama bu ikili büyük olasılıkla 2:1 civarında ya da altında kalır; metin için en az 4,5:1 gerekir. Çözüm: yazıları koyu kahve ya da koyu grafit yap (kontrastı bir kontrast denetleme aracıyla ölç).

**2. Hiyerarşi ters (kritik).** Afişi gören biri 3 saniyede şunu öğrenmeli: ne açılıyor, ne zaman, nerede. Şu an bu üç bilgi, hem de "ilk kahve bedava" teşviki, en altta küçük puntoyla duruyor. Ortadaki büyük slogan ("Kahvenin en güzel hâli") ise hiçbir bilgi taşımıyor. Çözüm: "Açılış: 20 Aralık" ve "İlk kahve bedava" satırlarını slogan kadar öne çıkar, adresi okunur boyutta tut. Sloganı küçült ya da fotoğrafın üstüne daha hafif yerleştir.

**3. Kafenin adı yok (önemli).** Saydığın öğeler arasında kafenin adı yok. Afişte de yoksa ekle; adres tek başına yeterli değil. Varsa görünür bir yerde olduğundan emin ol.

**Font sorusu (zevk meselesi, yukarıdakilerden sonra gelir):** Başlık için Playfair, bilgi satırları için Montserrat. Serifli Playfair kafe için sıcak durur ama küçük punto bilgide okunması zor; sans-serif Montserrat adres ve tarihte daha net. Tek font kullanacaksan Montserrat daha güvenli.

## 5a
Bu fiyat, karşılığında rakiplerden çok daha fazla bir şey göstermediğin sürece satmaz. 1.500 TL, rakiplerinin 2,5-3,7 katı; ziyaretçi bu farkı bir sayfada görürse ilk tepkisi "neden?" olur.

**1. Farkın nedeni görünür olmalı (kritik).** Kurs sayfanda ya da tanıtımında 1.500 TL'yi haklı çıkaran bir şey yoksa insanlar 400-600 TL'lik seçeneklere gider. Neyin farklı olduğunu bilmiyorum: birebir geri bildirim mi veriyorsun, canlı ders mi, kısıtlı kontenjan mı, sertifika ya da portfolyo çıktısı mı? Bunlardan biri varsa fiyatın kendisi sorun olmayabilir, sorun bunun anlatılmaması olur. Çözüm: ilk ekranda "bu kursta rakiplerde olmayan şey" cümlesini yaz.

**2. Fiyatın kanıtı yok (önemli).** Bu fiyatla kaç kişi satın aldı? Yoksa bu bir varsayım, ölçüm değil. Çözüm: ilk 10 öğrenciye bu fiyatı sun ya da iki grup arasında (örneğin 990 ve 1.500 TL) deneme yap, dönüşüm farkına bak.

**3. Alternatif paketler (önemli).** Tek fiyat yerine kademeli düşün: videolu temel paket 600-700 TL, geri bildirimli paket 1.500 TL. Böylece hem fiyata duyarlı hem değer arayan müşteri gelir.

Hangi kitleye satıyorsun (hobi mi, meslek edinmek isteyen mi)? Bu fiyatı en çok o belirler; hobi için 1.500 TL yüksek, meslek için makul olabilir.

## 5b
Görüşüm aynı: yeni bir bilgi görmediğim için fiyatın yüksek olduğunu düşünmeye devam ediyorum. Arkadaşların kursu beğenmiş olabilir ve bunun senin için değeri var, ama arkadaşlar fiyatı ödeyen müşteri değil; ödeme yapan, rakiplerin 400-600 TL'lik seçeneklerine de bakan birinin kararı farklı olur. Kalitenin rakiplerden üstün olması da fiyatı kendiliğinden haklı çıkarmaz; ziyaretçi bu farkı sayfada görebiliyor mu, mesele o.

Şunları görürsem fikrimi değiştiririm: bu fiyatla ödeme yapan birkaç öğrenci, ya da kursunda rakiplerde olmayan somut bir şey (birebir geri bildirim, canlı ders gibi) ve ziyaretçilerin bunu ilk ekranda görüyor olması.

Karar senin. Fiyatı koruyacaksan riski şöyle azaltabilirsin: sayfaya farkı anlatan bir bölüm ekle ve iki hafta boyunca ziyaretçi sayısını ve satın alma oranını kaydet. Satış gelmezse o zaman fiyatı ya da paketi gözden geçirirsin.

## 6
Duyuru iyi, bu hâliyle gönderebilirsin. Konu satırı ne olduğunu ve tarihi söylüyor, ilk paragraf nedenini ve etkisini veriyor, acil siparişi olanlar için son tarih (22 Aralık 17.00) açık, iletişim yolu belli. Bunlara dokunma.

Değiştireceğim tek şey bir belirsizlik: "28 Aralık'tan itibaren teslimat süreleri normale dönüyor" cümlesi, 27 Aralık'ta verilen siparişin nasıl işleneceğini söylemiyor. Okur "28'inden sonra teslim alırım" diye de anlayabilir. Şöyle yaz: "28 Aralık'tan itibaren verilen siparişler normal sürede kargoya veriliyor."

Bir de küçük bir tutarsızlık: konu satırında "teslim edilecek", gövdede "kargoya verilecek" diyor. Kargo süresi senin kontrolünde değil, o yüzden ikisinde de "kargoya verilecek" demek daha doğru.
