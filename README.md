# Afiş Şablonu

Fotoğrafını, logonu ve rengini seç, yazıları doldur, program afişini PNG olarak indir.

![Örnek afiş](ornek.png)

## Kullanım

1. `index.html` dosyasını indir ve tarayıcıda aç. Kurulum gerekmez, internetsiz çalışır.
2. **Kişi fotoğrafı:** arka planı silinmiş (şeffaf) bir PNG veya WebP seç.
3. **Logo** ve **ana renk** seç.
4. Başlığı ve etkinlik satırlarını yaz.
5. **PNG indir** düğmesine bas. Çıktı 2000×1780 piksel `afis.png` dosyasıdır.

Fotoğraf seçmezsen siluet, logo seçmezsen "LOGO" yazısı görünür.

## Arka plan nasıl silinir?

Araç arka planı kendisi silmez. Telefonunun galerisindeki kesip çıkarma özelliğini,
bir görsel düzenleyiciyi veya [rembg](https://github.com/danielgatis/rembg) aracını
kullanabilirsin.

## Gizlilik

Resimler ve yazılar hiçbir yere gönderilmez. Bir dahaki açılışta gelsinler diye
yalnızca tarayıcının yerel deposunda tutulur. Depoda yer kalmazsa kaydedilmeyebilir.

## Lisans

Kod [MIT](LICENSE) lisanslıdır. `index.html` içine gömülü Open Sans yazı tipi
SIL Open Font License 1.1 ile lisanslıdır, metni [OFL-OpenSans.txt](OFL-OpenSans.txt)
dosyasındadır. Yüklediğin fotoğraf ve logoyu kullanma hakkı sende olmalıdır.
