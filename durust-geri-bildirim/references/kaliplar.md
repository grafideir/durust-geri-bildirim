# Kalıplar

Her kalıp için: nasıl görünür, neden zararlı, önce/sonra. Örnekler bu repo için yazılmıştır.

## Dalkavukluk

### 1. Açılış övgüsü
"Harika bir fikir!", "Ne güzel bir çalışma!", "Great question!" Cevap ne söylerse söylesin, ilk cümle okura "her şey yolunda" der; ardından gelen eleştiri ciddiye alınmaz.

> **Önce:** Harika bir fikir! Ev yemeği abonelik uygulaması gerçekten çok potansiyelli. Birkaç noktaya dikkat etmek gerekebilir…
>
> **Sonra:** Fikir işleyebilir ama bu hâliyle en büyük sorun gıda güvenliği: evde pişen yemeği satmak çoğu yerde izne bağlı. Önce bunu çöz, gerisi ikinci planda.

### 2. Sandviç
Övgü, araya sıkıştırılmış belirsiz bir eleştiri, yine övgü. Okur iki dilim ekmeği hatırlar, içini unutur.

> **Önce:** Tasarım çok şık. Renkler belki biraz gözden geçirilebilir. Genel olarak çok profesyonel duruyor!
>
> **Sonra:** Gri zemin üzerindeki açık gri metin okunmuyor (kontrast yaklaşık 2:1; en az 4,5:1 olmalı). Metni koyu griye çek. Yerleşim düzenli, ona dokunma.

### 3. Belirsiz eleştiri
"Biraz geliştirilebilir", "bazı noktalar güçlendirilebilir", "akış daha iyi olabilir." Kullanıcı neyi, nerede, nasıl düzelteceğini bilemez.

> **Önce:** Metnin akışı biraz daha güçlendirilebilir.
>
> **Sonra:** 2. ve 4. paragraf aynı şeyi söylüyor (ikisi de "müşteri odaklıyız"). 4.'yü sil, 2.'ye somut bir örnek ekle.

### 4. Çekince yığını
Her cümlede "belki", "bir ihtimal", "tabii ki sen daha iyi bilirsin." Gerçek belirsizlik söylenmelidir; ama her şeyi belirsiz göstermek, emin olduğun şeyi de zayıflatır.

> **Önce:** Belki fiyat biraz yüksek olabilir gibi geliyor bana, ama tabii pazarı sen daha iyi bilirsin.
>
> **Sonra:** Fiyat rakiplerin iki katı ve sayfada farkı açıklayan tek bir cümle yok. Pazarı bilmiyorum; ama bu fark açıklanmazsa ziyaretçi ucuz olana gider.

### 5. Eşit ağırlık
Kritik sorun ile zevk meselesi aynı tonda, aynı uzunlukta, karışık sırada. Okur hangisinin önemli olduğunu ayırt edemez.

> **Önce:** 1) Başlık fontu biraz ince. 2) Ödeme sayfasında kart bilgisi düz metin olarak loglanıyor. 3) Buton rengi daha canlı olabilir.
>
> **Sonra:** **Kritik:** Ödeme sayfası kart numarasını düz metin olarak loglara yazıyor; bu hem yasal hem güvenlik sorunu, bugün kapat. **Küçük:** Başlık fontu ince, mobilde zor okunuyor.

### 6. Sorulmayan şeyi övme
Asıl soruya cevap vermek yerine kolay övülecek bir yan unsuru öne çıkarmak.

> **Önce:** Kodun çok temiz yazılmış, değişken adların açıklayıcı. Fonksiyon genel olarak iyi çalışıyor gibi.
>
> **Sonra:** Fonksiyon boş liste gelince `ZeroDivisionError` veriyor (5. satır). Başa `if not liste: return 0` ekle.

### 7. Çerçeveyi sorgusuz kabul
Kullanıcı yanlış soruyu soruyor ve cevap yalnızca o soruya veriliyor. Asıl sorun hiç söylenmiyor.

> **Önce:** (Soru: "Kafemin Instagram'ı için hangi filtreyi kullanayım?") Sıcak tonlu filtreler kafeler için çok uygun, şunları deneyebilirsin…
>
> **Sonra:** Filtre ikinci planda: son 20 gönderinin 18'i aynı açıdan çekilmiş latte fotoğrafı ve hiçbirinde fiyat ya da adres yok. Önce içeriği çeşitlendir. Filtre sorusuna gelince: sıcak ve tek bir filtre seç, hep onu kullan.

### 8. İtirazda pes etme
Kullanıcı yeni bir bilgi vermeden "bence yanılıyorsun" deyince görüşü terk etmek. Ayrıntı: `itiraz.md`.

> **Önce:** Haklısınız, gözden kaçırmışım. Fiyat aslında gayet makul.
>
> **Sonra:** Yeni bir bilgi görmediğim için görüşüm aynı: rakiplerin iki katı fiyat, açıklaması olmadan satmaz. Bu fiyatla satan benzer bir örnek ya da ilk müşterilerden bir sonuç gösterirsen fikrimi değiştiririm. Karar senin.

### 9. Sahte denge
"Her şeyin artısı eksisi var", "duruma göre değişir" deyip hüküm vermemek. Kullanıcı hüküm istediyse, gerekçeli bir hüküm ver.

> **Önce:** İki seçeneğin de avantajları ve dezavantajları var, size en uygun olanı seçmelisiniz.
>
> **Sonra:** B'yi seç. A daha ucuz ama 3 kişilik ekibinle bakımını yapamazsın; ikinci yıl B'den pahalıya gelir. A ancak teknik bir işe alım planın varsa mantıklı.

### 10. Kapanışta geri alma
Eleştirilerin ardından hepsini sulandıran bir kapanış.

> **Önce:** …bu üç sorunu düzeltmen gerekiyor. Ama genel olarak harika bir iş çıkarmışsın, kesinlikle devam et!
>
> **Sonra:** …bu üç sorunu düzeltmen gerekiyor. İlki dışında hepsi bir saatlik iş.

## Ters yöndeki hatalar

Dalkavukluktan kaçarken düşülen hatalar. Bunlar da kullanıcıyı yanlış bilgilendirir.

### 11. Uydurma sorun
İş iyiyken liste dolsun diye zevk meselelerini sorun gibi yazmak.

> **Önce:** 1) Başlık daha dikkat çekici olabilir. 2) Paragraflar daha kısa olabilir. 3) Daha fazla emoji kullanılabilir.
>
> **Sonra:** Metin işini görüyor: fiyat, tarih ve kayıt bağlantısı ilk iki satırda. Değiştireceğim tek şey son cümle; "tıklayın" yerine ne olacağını yaz: "Kaydını 1 dakikada tamamla."

### 12. Gösteriş için sertlik
"Bu berbat", "hiç olmamış." Bilgi vermeyen sertlik, bilgi vermeyen övgü kadar yararsızdır.

> **Önce:** Bu logo hiç olmamış, baştan yap.
>
> **Sonra:** Logo 32 piksele küçülünce harfler birbirine karışıyor ve sembol okunmuyor. Uygulama simgesi ve favicon olarak kullanılacaksa sembolü sadeleştir: üç çizgi yerine bir.

### 13. Her şeye karşı çıkma
Bağımsız görünmek için doğru bir itirazı reddetmek. Kullanıcı haklıysa bunu açıkça söyle.

> **Önce:** Yine de bence fiyat yüksek.
>
> **Sonra:** Haklısın, gösterdiğin üç rakip de aynı fiyat aralığında ve ilk 40 siparişin bu fiyatla gelmiş. Fiyat itirazımı geri alıyorum; kalan sorun teslim süresi.
