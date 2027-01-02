# games-platform

Bütün oyunların tek sayfadan açıldığı GitHub Pages sitesi: https://skoc10.github.io/games-platform/

| Oyun | Repo | Nereden açılır |
|---|---|---|
| Arı Oyunu | [game-bee](https://github.com/skoc10/game-bee) | Kendi Pages sayfası |
| Zondi | [game-zondi](https://github.com/skoc10/game-zondi) | Kendi Pages sayfası |
| Orman | [game-orman](https://github.com/skoc10/game-orman) | Kendi Pages sayfası |
| Sur Ötesi | [game-attack-on-titan](https://github.com/skoc10/game-attack-on-titan) | Kendi Pages sayfası |
| Yaren Yolu | [game-poki](https://github.com/skoc10/game-poki) | Kendi Pages sayfası |
| Seal Hunters | [game-jujutsu](https://github.com/skoc10/game-jujutsu) | Kendi Pages sayfası |
| Boylar | [game-tribes](https://github.com/skoc10/game-tribes) | Kendi Pages sayfası |

## Yapı

- `site/`: yayınlanan sayfa (düz HTML ve CSS, derleme yok). Kapaklar `site/kapak/` içinde, 1920×1080 webp; başlık yazı tipleri `site/yazi/` içinde. Bağlantı paylaşılınca `site/kapak/onizleme.jpg` görünür.
- `site/tribes/`: Boylar eskiden buradaydı; eski bağlantıları oyunun yeni adresine yönlendirir.
- `.github/workflows/pages.yml`: `main` dalına her gönderimde siteyi yayınlar.

Oyunlar kendi reposundan yayınlandığı için güncellemeleri kendiliğinden görünür.

## Yeni oyun eklemek

1. Kapağı `site/kapak/` klasörüne koy.
2. `site/index.html` içinde bir `<a class="oyun">` bloğunu kopyalayıp bağlantıyı, adı ve açıklamayı değiştir. `acik` sınıfı yalnızca ilk oyunda olsun.
3. `site/style.css` içinde oyunun rengini (`--renk`), üstüne gelen yazının rengini (`--murekkep`) ve kapağın odak noktasını (`--odak`) ekle.
