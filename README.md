# ugc

Ürün fotoğraflarından storyboard ve video promptu hazırlar.

Kurmadan kullanmak için: https://ramazonsoft.com/ugc

## Kullanım

`index.html` dosyasını tarayıcıda açın. Kurulum ve API anahtarı gerekmez.

1. Ürünün fotoğraflarını ekleyin, adını yazın.
2. Yalnızca video mu, ürün görselleri de mi istediğinizi seçin.
3. Çıkan promptu fotoğraflarla birlikte Gemini veya ChatGPT'ye verin.
4. Çıkan storyboard'u ve video promptunu Google Flow'a verin, model olarak Omni'yi seçin.

Arayüz Türkçe ve İngilizce. Model üzerinde giysi, farklı hikâyeler ve anlatım "Ayrıntılar" içinde ve video adımında.

Fotoğraflar tarayıcıdan çıkmaz. Promptlar hazır şablonlardan yazılır, araç yapay zekâ kullanmaz. Flow'da video üretmek kredi harcar.

Sahneler `index.html` içindeki `STORIES`, ışık planları `PLANS`, ürün grupları `GROUPS` nesnesinde.

`skills/urun-videosu` aynı kuralların Claude skill hâlidir.

## Lisans

MIT. Ramazon Soft adı, logosu ve Gözcü karakteri lisansa dahil değildir. Poppins yazı tipi SIL OFL ile dağıtılır.
