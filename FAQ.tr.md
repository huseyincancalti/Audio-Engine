# SSS

**Hangi tarayıcılarda çalışıyor?**
Chrome, Edge ve Brave 116 ve üzeri; Firefox ve LibreWolf 140 ve üzeri.

**Firefox `.xpi` dosyasını neden kurmuyor?**
Releases sayfasındaki dosya Mozilla tarafından imzalanmadığı için normal Firefox sürümü onu reddeder. `about:debugging` sayfasında "Load Temporary Add-on" ile yükleyebilirsin (Firefox kapanınca kaldırılır) ya da LibreWolf'ta `about:config` içinden `xpinstall.signatures.required` değerini `false` yapabilirsin.

**Firefox'ta Netflix ya da Spotify sesi neden yükselmiyor?**
Firefox eklentilerin sekme sesini yakalamasına izin vermiyor; bu yüzden DRM korumalı medya, sesi kesilmesin diye atlanır. Yükseltme olmadan normal çalar. Chrome, Edge ve Brave'de bu sınır yok.

**Bazı sayfalarda neden hiçbir şey değişmiyor?**
`chrome://` ve eklenti sayfaları ile iframe içindeki reklamlar işlenemez. Firefox'ta CORS başlığı olmayan başka kaynaklı medya da yükseltme olmadan çalar.

**Kurallarım nerede tutuluyor, bir yere veri gönderiliyor mu?**
Kurallar ve ayarlar tarayıcının eklenti depolamasında durur. Sunucu ya da hesap yok; açılır pencere ve ayar sayfaları yazı tiplerini Google Fonts'tan yükler.

**Neden tüm sitelere erişim istiyor?**
Ziyaret ettiğin sitedeki sesi işleyebilmek ve kayıtlı kurallarını orada uygulayabilmek için.

**Nasıl güncellerim?**
Yeni dosyayı [Releases](https://github.com/huseyincancalti/Audio-Engine/releases) sayfasından indir. Chrome'da aynı klasörün üzerine aç ve `chrome://extensions` sayfasında yenile düğmesine bas.

**Ücretsiz mi?**
Evet. MIT lisanslı; ödeme ya da hesap yok.
