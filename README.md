# Portfolio
My Portfolios


Tek dosyalık site: `index.html`. Kurulum gerekmez.

## Düzenleme
`index.html` içinde `const CONFIG = {` bloğunu bul. Ad, unvan, hikâye, işler,
yetenekler, deneyim ve iletişim bağlantılarının hepsi orada.

- Fotoğraf: `images/` klasörüne koy, `portrait: "images/ben.jpg"` yaz.
- İş görseli: projeye `image: "images/robot.jpg"` ekle.
- 3D model: `.glb` dosyasını `models/` klasörüne koy, projeye `model: "models/robot.glb"` ekle.
  (Tek dosyalık .glb kullan; dokular dosyanın içine gömülü olsun.)
- CV PDF: `cv: "cv.pdf"`.

## Yayınlama (GitHub Pages)
1. GitHub'da yeni bir depo aç, bu klasördeki dosyaları yükle.
2. Settings > Pages > Branch: main / root seç.
3. Kendi alan adın için aynı sayfada Custom domain alanını doldur.

Not: Modeller ve görseller için siteyi bir sunucudan aç (GitHub Pages, Netlify ya da
`python3 -m http.server`). Dosyaya çift tıklayınca tarayıcı .glb dosyalarını yüklemeyebilir.
