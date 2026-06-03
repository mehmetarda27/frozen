# Frozen Point

Kullanıma hazır tek sayfalık statik web sitesi.

## Dosyalar

- `index.html`: Tüm sayfa tasarımı ve içerik.
- `assets/frozen-point-hero.png`: Ana sayfa görseli.
- `assets/favicon.svg`: Tarayıcı sekmesi ikonu.
- `site.webmanifest`: Mobil kısayol ve tema bilgileri.

## Açma

`index.html` dosyasına çift tıklayarak açabilirsiniz.

Yerel sunucu ile test etmek için:

```powershell
python -m http.server 5179 --bind 127.0.0.1
```

Sonra tarayıcıda şu adresi açın:

```text
http://127.0.0.1:5179/index.html
```

## Yayına Alma

Klasördeki `index.html`, `assets/` ve `site.webmanifest` dosyalarını hosting panelinizdeki `public_html` veya site kök dizinine yükleyin.

## Güncellenecek Bilgiler

Canlı kullanımdan önce `index.html` içinde şu alanları işletmenize göre değiştirin:

- Telefon: `+90 555 111 22 33`
- WhatsApp bağlantısı: `https://wa.me/905551112233`
- Adres: `Sahil Caddesi No: 12, Merkez`
- Harita bağlantısı: `https://maps.google.com/?q=Frozen%20Point`
- Sosyal medya: `@frozenpoint`
- Menü fiyatları
