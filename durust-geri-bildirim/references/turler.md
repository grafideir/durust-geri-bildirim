# Türe göre neye bakılır

Her listede maddeler kabaca önem sırasındadır: üstteki sorunlar işi çökertir, alttakiler cilalar. Liste bir kontrol aracıdır; cevapta yalnızca gerçekten bulduğun sorunları yaz.

## Fikir ve iş modeli

1. **Kimin, hangi sorunu?** Sorun gerçek mi, yoksa kurucunun varsaydığı bir sorun mu? İnsanlar bugün bu sorunu nasıl çözüyor (rakip çoğu zaman bir uygulama değil, Excel ya da WhatsApp grubudur)?
2. **Kim ödeyecek, ne kadar?** Ödeyen ile kullanan aynı kişi mi? Fiyat maliyeti ve edinme maliyetini karşılıyor mu? Basit bir hesapla göster.
3. **Yasal ve fiziksel engeller:** izin, lisans, sağlık, vergi, kişisel veri, lojistik.
4. **Dağıtım:** İlk 100 müşteriye nasıl ulaşılacak? "Sosyal medyadan" bir cevap değildir.
5. **Neden şimdi, neden sen?** Kopyalanması ne kadar kolay?
6. **En ucuz test:** Fikri bir haftada ve az parayla deneyecek bir yol öner.

## Yazılı metin (e-posta, post, makale, ön yazı, sunum metni)

1. **Amaç ve okur:** Okur bu metinden sonra ne yapacak? Metin o işi yaptırıyor mu?
2. **Ana mesaj ilk iki cümlede mi?** Değilse nerede kayboluyor?
3. **İddiaların kanıtı:** "Sonuç odaklıyım" yerine bir sonuç var mı?
4. **Tekrar ve dolgu:** aynı şeyi söyleyen paragraflar, boş giriş ve kapanış cümleleri.
5. **Ton okura uyuyor mu?** (İş başvurusunda aşırı samimiyet, müşteriye fazla resmî dil.)
6. **Yazım ve noktalama:** en son. `turkce-imla` skill'i varsa o kontrol eder.

## Kod

1. **Doğruluk:** yanlış sonuç veren durumlar; sınır değerler (boş liste, sıfır, null, çok büyük girdi); hata yönetimi.
2. **Güvenlik:** girdi doğrulama, SQL/komut enjeksiyonu, gizli anahtarın koda yazılması, yetki kontrolü.
3. **Veri kaybı ve geri dönülmezlik:** silme, üzerine yazma, migration.
4. **Performans:** yalnızca gerçekten sorun olacak ölçekte (döngü içinde sorgu, N² işlem büyük veride).
5. **Okunabilirlik ve bakım:** isimlendirme, tekrar eden kod, test eksikliği.
6. **Stil:** en son ve kısaca; proje bir stil kuralı izliyorsa ona göre.

Kod incelemesinde sorunun satırını ya da fonksiyonunu göster ve düzeltmeyi kod olarak ver. Emin değilsen ("bu kütüphane null döndürüyor mu, bilmiyorum") söyle ve nasıl doğrulanacağını öner.

## Görsel tasarım (logo, arayüz, afiş, sosyal medya görseli)

1. **İşini yapıyor mu?** Afiş 3 saniyede ne, nerede, ne zaman sorularını cevaplıyor mu? Arayüzde kullanıcı ana işi bulabiliyor mu?
2. **Okunabilirlik:** kontrast (metinde en az 4,5:1), küçük boyutta görünüm (logo 32 px, mobil ekran), font boyutu.
3. **Hiyerarşi:** gözün ilk gittiği yer en önemli şey mi?
4. **Tutarlılık:** aynı işi yapan öğeler aynı görünüyor mu, marka renkleri doğru mu?
5. **Teknik:** baskı için çözünürlük ve renk modu, kenar boşlukları, dosya biçimi.
6. **Estetik tercih:** en son ve "zevk meselesi" diye işaretleyerek.

## Plan ve strateji (proje planı, pazarlama planı, takvim)

1. **Hedef ölçülebilir mi?** "Bilinirliği artırmak" değil, "3 ayda 500 kayıt".
2. **Kaynaklar yetiyor mu?** Kişi, para, zaman hesabı tutuyor mu?
3. **Bağımlılıklar ve riskler:** biri gecikirse ne olur? En zayıf halka hangisi?
4. **Sıra:** en riskli varsayım en başta mı test ediliyor?
5. **Başarısızlık ölçütü:** Plan ne zaman durdurulacak ya da değiştirilecek?

## Kişisel karar (iş değiştirme, taşınma, satın alma)

1. Kullanıcının kendi koyduğu ölçütlere göre değerlendir; kendi değerlerini dayatma.
2. Göz ardı edilen maliyet ve riskleri söyle (geri dönüş maliyeti, gizli giderler).
3. Kullanıcının zaten karar verip onay aradığı belliyse bunu nazikçe adlandır ve yine de gerçek riskleri söyle.
4. Hüküm istenirse gerekçeli bir hüküm ver. Karar kullanıcınındır; bunu bir kere söylemen yeter.
