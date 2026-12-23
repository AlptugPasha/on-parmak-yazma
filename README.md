# On parmak yazma

Klavyeye bakmadan, on parmakla ve hızlı yazmayı seviye seviye öğreten ücretsiz uygulama. Türkçe Q, İngilizce, Almanca ve Fransızca klavyelerle çalışır. Tek dosya, kurulum yok.

*A free touch typing trainer in English (QWERTY), German (QWERTZ), French (AZERTY) and Turkish (Q). One HTML file, no install. [English below](#english).*

**[Uygulamayı hemen aç](https://alptugpasha.github.io/on-parmak-yazma/)** (indirmeden, tarayıcıda)

![Uygulamada bir cümle yazılırken klavye sıradaki tuşu ve doğru parmağı gösteriyor](tanitim.gif)

## Neler var

- **4 dil.** Türkçe Q, English QWERTY, Deutsch QWERTZ ve Français AZERTY. Klavye, kelimeler ve menüler birlikte değişir, her dilin seviyeleri ayrı ilerler.
- **26 seviye** (Fransızcada 28). F ve J ile başlar, bütün harfler, büyük harf, noktalama ve rakamlarla devam eder, dakikada 90 kelimeye kadar çıkar. Seviye geçmek için %95 doğruluk gerekir.
- **Doğru parmak.** Ekrandaki eller sıradaki tuşu ve ona basması gereken parmağı gösterir.
- **Zor mod.** Geçtiğin seviyeleri 5 tur üst üste hatasız bitir. Tek yanlış tuş seriyi sıfırlar.
- **Online sıralama.** Arkadaşların, ülken ve dünya arasında kaçıncı olduğunu gör. Üyelik yok, takma ad yeter.
- **Arkadaş ekleme.** Davet bağlantını ya da 6 haneli kodunu gönder, aynı listede yarışın.
- **Günün yarışı.** O gün, aynı dilde yazan herkese aynı metin çıkar. Sonucunu kopyalayıp arkadaşına meydan oku.
- **Kendi rekorunla yarış.** Beyaz çizgi rekorunun hızıyla ilerler.
- **Yıldız, rütbe ve günlük hedef.** Çaylak'tan Efsane'ye.
- **Zayıf tuş çalışması.** En çok yanıldığın tuşlardan sana özel alıştırma çıkarır.
- **4 klavye teması.** Daktilo, Mekanik, Şeker, Retro.
- **Switch sesleri.** Laptop kullananlar için Red, Brown, Blue, Green ve Daktilo sesi.

![Dört tema: Daktilo, Mekanik, Şeker ve Retro](temalar.png)

## Nasıl kullanılır

**İndirmeden:** [alptugpasha.github.io/on-parmak-yazma](https://alptugpasha.github.io/on-parmak-yazma/) adresini aç, kâğıda bir kez tıkla ve yazmaya başla.

**İndirerek:** Yukarıdaki yeşil **Code** düğmesinden **Download ZIP** seç, ZIP dosyasını çıkar ve `index.html` dosyasına çift tıkla. İnternet olmadan da çalışır.

Bilgisayar ve gerçek bir klavye gerekir. Dili sağ üstten seçersin. `Esc` turu baştan başlatır, `Enter` sonraki tura geçer.

## Bilmen gerekenler

- İlerlemen sadece kendi tarayıcında saklanır. Tarayıcı verilerini silersen ilerlemen de silinir. Site ile indirdiğin dosyanın ilerlemesi ayrıdır.
- Sıralamaya katılmak isteğe bağlı. Katılırsan takma adın, ülken, dilin, hızın ve yıldızların herkese görünür. **Sıralamadan çık** dersen silinir.
- Site ile indirdiğin dosya sıralamada iki ayrı oyuncu sayılır.
- Hızı oyuncunun kendi bilgisayarı ölçer. Kurallar abartılı skorları reddeder ama hileyi tamamen engelleyemez.
- Yazı tipleri (Jost ve Courier Prime) Google Fonts'tan yüklenir. İnternet yoksa bilgisayarındaki yazı tipleri kullanılır.
- Uygulama hangi parmakla bastığını göremez, sadece doğrusunu gösterir.

## Katkı

Hata bulduysan ya da fikrin varsa **Issues** bölümüne yaz. Bütün kod `index.html` içinde, derleme adımı yok: dosyayı değiştir, tarayıcıda yenile. Bir dilin klavyesi, kelimeleri ve menüleri `LANGS` tablosunda durur; Türkçe F klavye, yeni bir dil ya da yeni cümleler iyi bir başlangıç olur.

Kendi kopyanı yayınlayacaksan sıralama için kendi Firebase projeni aç: Anonymous girişini aç, `firestore.rules` içeriğini Firestore kurallarına yapıştır, `index.html` içindeki `NET` satırına kendi proje bilgilerini yaz. `NET` boşsa sıralama gizlenir.

## English

A touch typing trainer for US QWERTY, German QWERTZ, French AZERTY and Turkish Q. The on-screen hands show which finger presses the next key.

- Keyboard, words and menus change together, and the first visit follows your browser's language
- 26 levels (28 in French), from F and J up to 90 words per minute, with 95% accuracy needed to pass
- Hard mode: five perfect rounds in a row
- Online leaderboards for friends, your country and the world: no sign-up, just a nickname. Your nickname, country, language, speed and stars are public, and leaving the board deletes them
- A daily race with the same text for everyone typing in your language, plus stars, ranks and day streaks
- Four keyboard themes and synthesized switch sounds (red, brown, blue, green, typewriter)

[Open it in your browser](https://alptugpasha.github.io/on-parmak-yazma/), or download the ZIP and open `index.html`. Pick your language at the top right. Progress stays in your browser unless you join the leaderboard. To run your own copy with a leaderboard, create a Firebase project with anonymous sign-in, paste `firestore.rules` into Firestore and put your project's details in the `NET` line of `index.html`.

## Lisans

[MIT](LICENSE). Kullanabilir, değiştirebilir ve paylaşabilirsin.
