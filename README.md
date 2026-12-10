# Günlük Program

Fotoğrafını, logonu ve rengini seç, yazıları doldur, program afişini PNG olarak indir.

![Örnek afiş](ornek.png)

## Nasıl açılır?

- **İndirmeden:** [egehankara.github.io/gunluk-program](https://egehankara.github.io/gunluk-program/) adresini aç, hemen kullan. İnternet gerekir.
- **İndirerek:** [son sürümden](https://github.com/egehankara/gunluk-program/releases/latest) `gunluk-program-v1.2.0.html` gibi adlandırılmış HTML dosyasını indir ve tarayıcıda aç. Kurulum gerekmez, internetsiz çalışır.

İki yolun kayıtları ayrıdır: birinde yazdıkların diğerinde görünmez.

## Kullanım

1. Aracı yukarıdaki iki yoldan biriyle aç.
2. **Kişi fotoğrafı:** arka planı silinmiş (şeffaf) bir PNG veya WebP seç.
3. **Logo** ve **ana renk** seç.
   **Logo ayarları** bölümünden boyutu ve yeri değiştirebilir, altına yazı ekleyebilir,
   beyaz kenar veya daire zemin açıp kapatabilirsin.
   Logo istemiyorsan **Logoyu göster** işaretini kaldır. Logo için şeffaf PNG en iyi sonucu verir.
   **Fotoğraf ayarları** bölümünden fotoğrafı gizleyebilir, büyütüp küçültebilir, taşıyabilir,
   aynalayabilir, beyaz kenar ve zemin gölgesi ekleyip kaldırabilirsin.
4. Başlığı ve etkinlik satırlarını yaz. Tarih noktayla (09.12.2026), saat iki noktayla (13:00) yazılır.
   Başlığın yanındaki ↺ düğmesi başlığı yeniden **GÜNLÜK PROGRAM** yapar.
5. **PNG indir** düğmesine bas. Çıktı 2000×1780 piksel `gunluk-program.png` dosyasıdır.

Her açılışta başlık **GÜNLÜK PROGRAM**, tek satır da **OFİS / TOPLANTI**, bugünün tarihi ve şu anki saat olarak gelir.

Fotoğraf seçmezsen siluet, logo seçmezsen "LOGO" yazısı görünür.

## Arka plan nasıl silinir?

Araç arka planı kendisi silmez. Telefonunun galerisindeki kesip çıkarma özelliğini,
bir görsel düzenleyiciyi veya [rembg](https://github.com/danielgatis/rembg) aracını
kullanabilirsin.

- Arka plan silme: [Pixlr](https://pixlr.com/ai/remove-bg), [Pixelcut](https://www.pixelcut.ai/background-remover/png)
- Yalnızca biçim çevirme (arka planı silmez): [CloudConvert](https://cloudconvert.com/jpg-to-png), [Convertio](https://convertio.co/jpg-png/)

Bu siteler bu projeye ait değildir, resmini onlara yüklemiş olursun. Ücretsiz kullanım sınırları olabilir.

## Gizlilik

Resimler ve yazılar hiçbir yere gönderilmez. Resimler ve ayarlar bir dahaki açılışta
gelsinler diye yalnızca tarayıcının yerel deposunda tutulur. Depoda yer kalmazsa kaydedilmeyebilir.

## Lisans

Kod [MIT](LICENSE) lisanslıdır. `index.html` içine gömülü Open Sans yazı tipi
SIL Open Font License 1.1 ile lisanslıdır, metni [OFL-OpenSans.txt](OFL-OpenSans.txt)
dosyasındadır. Yüklediğin fotoğraf ve logoyu kullanma hakkı sende olmalıdır.
