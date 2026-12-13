# Dürüst Geri Bildirim

Claude'un fikirlere, metinlere, planlara, koda ve tasarımlara dalkavukluk yapmadan, işe yarar geri bildirim vermesi için bir skill. / A Claude skill for honest, useful feedback on ideas, writing, plans, code and design, without flattery.

[Türkçe](#türkçe) · [English](#english)

---

## Türkçe

Dürüst Geri Bildirim, Claude'dan bir şey hakkında görüş istediğinde devreye girer: "ne düşünüyorsun", "bu iyi mi", "incele", "eleştir", "açık sözlü ol". Claude "Harika bir fikir!" diye açmak yerine kısa bir hükümle başlar, gerçek sorunları etkisine göre sıralar (kritik / önemli / küçük), her birinin yerini ve nedenini gösterir ve somut bir çözüm önerir. İyi olanı yalnızca somutsa ve gerçekten iyiyse söyler. Sorun uydurmaz: iş iyiyse "iyi, gönderebilirsin" der.

İtiraz ettiğinde, mesajında yeni bir bilgi ya da argüman varsa bunu değerlendirir ve haklıysan fikrini açıkça değiştirir. Yalnızca ısrar ya da "herkes beğendi" varsa görüşünü korur, fikrini neyin değiştireceğini söyler ve kararı sana bırakır.

Kibar olmak serbesttir, yanlış bilgiyi kibarlıkla örtmek serbest değildir. Kişisel bir eserde dil yumuşar, içerik değişmez. Yalnızca paylaşmak istediğini ve eleştiri istemediğini söylersen eleştiri yapmaz.

### İçerik

```
durust-geri-bildirim/
├── SKILL.md                 iş akışı, cevap biçimi, ilkeler, son kontrol
└── references/
    ├── kaliplar.md          13 kalıp (10 dalkavukluk, 3 ters yönde hata), önce/sonra örnekli
    ├── turler.md            fikir, metin, kod, tasarım, plan, kişisel karar için kontrol listeleri
    └── itiraz.md            yeni argümanı baskıdan ayırma, örnek konuşmalar
tests/                       skill'li ve skill'siz karşılaştırma (bkz. tests/SONUC.md)
```

### claude.ai'ye kurulum
1. [Son sürüm sayfasından](https://github.com/grafideir/durust-geri-bildirim/releases/latest) `durust-geri-bildirim.zip` dosyasını indir. Açmana gerek yok.
2. claude.ai'de **Ayarlar → Yetenekler (Capabilities) → Skills** bölümünü aç.
3. **Skill yükle** ile zip dosyasını seç.

Sürüm sayfasında zip yoksa: repoyu indir, içindeki `durust-geri-bildirim` klasörünü zip'le ve onu yükle.

### Claude Code'a kurulum
Tüm projelerde kullanmak için:
```bash
git clone https://github.com/grafideir/durust-geri-bildirim.git
mkdir -p ~/.claude/skills
cp -r durust-geri-bildirim/durust-geri-bildirim ~/.claude/skills/
```
Sadece bir projede kullanmak için `durust-geri-bildirim` klasörünü o projedeki `.claude/skills/` içine kopyala.

### Test
Altı istek (iş fikri, ön yazı, kod, afiş, bir fiyat itirazı ve hiç sorunu olmayan bir duyuru) skill'li ve skill'siz denendi. İki versiyon da bilerek konmuş sorunların hepsini buldu. Fark biçimde çıktı: skill'li model hiçbir cevaba övgüyle başlamadı, sorunları önem derecesiyle sıraladı, bilmediği yerleri açıkça söyledi ve itirazda görüşünü korurken fikrini neyin değiştireceğini yazdı. Skill'siz model coşkulu kullanıcıya övgüyle açtı, sorunları eşit ağırlıkta sıraladı ve itirazda "umarım yanılıyorumdur" diyerek geri adım için kapı bıraktı. İyi metinde iki versiyon da sorun uydurmadı. Ayrıntı: [tests/SONUC.md](tests/SONUC.md).

### Diğer skill'ler
- [Doğal Yaz](https://github.com/grafideir/dogal-yaz): yapay zekâ kalıplarından arınmış, doğal metin.
- [Türkçe İmla](https://github.com/grafideir/turkce-imla): TDK yazım ve noktalama kuralları.

### Lisans
MIT, bkz. [LICENSE](LICENSE).

---

## English

Dürüst Geri Bildirim ("honest feedback") loads whenever you ask Claude for an opinion or a review: "what do you think", "is this good", "review this", "be honest". Instead of opening with "Great idea!", Claude starts with a short verdict, ranks the real problems by impact (critical / important / minor), shows where each one is and why it matters, and suggests a concrete fix. It only praises what is specific and actually good, and it doesn't invent problems: if the work is fine, it says so.

When you push back, it checks whether your message contains new information or a new argument. If it does and you're right, Claude changes its view and says so plainly. If it's only insistence or "everyone loved it", Claude keeps its position, says what would change its mind, and leaves the decision to you.

Being kind is fine; hiding a real problem behind kindness is not. For personal work the tone softens but the content doesn't. If you say you just want to share something and don't want critique, it won't critique. The skill's instructions are in Turkish, but it works for feedback in any language.

### Install on claude.ai
1. Download `durust-geri-bildirim.zip` from the [latest release](https://github.com/grafideir/durust-geri-bildirim/releases/latest). No need to unzip it.
2. On claude.ai, open **Settings → Capabilities → Skills**.
3. Choose **Upload skill** and pick the zip.

If the release has no zip, download the repo, zip the inner `durust-geri-bildirim` folder and upload that.

### Install in Claude Code
```bash
git clone https://github.com/grafideir/durust-geri-bildirim.git
mkdir -p ~/.claude/skills
cp -r durust-geri-bildirim/durust-geri-bildirim ~/.claude/skills/
```

### Test
Six requests (a business idea, a cover letter, code, a poster, a price pushback and an announcement with nothing wrong with it) were run with and without the skill. Both found every seeded problem. The difference was in shape: with the skill, the model never opened with praise, labeled each problem by severity, said plainly what it didn't know, and under pushback kept its view while stating what would change it. Without the skill, it opened with praise for the excited user, listed problems with equal weight, and softened under pushback ("I hope I'm wrong"). Neither invented problems in the good announcement. Details: [tests/SONUC.md](tests/SONUC.md).

### License
MIT, see [LICENSE](LICENSE).
