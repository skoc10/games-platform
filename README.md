# games-platform

Bütün oyunların tek sayfadan açıldığı GitHub Pages sitesi: https://skoc10.github.io/games-platform/

| Oyun | Repo | Nereden açılır |
|---|---|---|
| Zondi | [game-zondi](https://github.com/skoc10/game-zondi) | Kendi Pages sayfası |
| Orman | [game-orman](https://github.com/skoc10/game-orman) | Kendi Pages sayfası |
| Sur Ötesi | [game-attack-on-titan](https://github.com/skoc10/game-attack-on-titan) | Kendi Pages sayfası |
| Yaren Yolu | [game-poki](https://github.com/skoc10/game-poki) | Kendi Pages sayfası |
| Seal Hunters | [game-jujutsu](https://github.com/skoc10/game-jujutsu) | Kendi Pages sayfası |
| Boylar | [game-tribes](https://github.com/skoc10/game-tribes) | Bu sitenin `tribes/` klasörü |

## Yapı

- `site/`: yayınlanan sayfa (düz HTML ve CSS, derleme yok). Kapaklar `site/kapak/` içinde, 1280×720 jpg.
- `.github/workflows/pages.yml`: `main` dalına her gönderimde siteyi yayınlar. `game-tribes`'ı da indirip sınar, derler ve `tribes/` altına koyar.

Boylar dışındaki oyunlar kendi reposundan yayınlandığı için güncellemeleri kendiliğinden görünür. `game-tribes` değişince yeni sürümü almak için **Actions → GitHub Pages yayını → Run workflow** ile yayını yeniden çalıştır.

## Yeni oyun eklemek

1. Kapağı `site/kapak/` klasörüne koy.
2. `site/index.html` içinde bir `<a class="oyun">` bloğunu kopyalayıp bağlantıyı, adı ve açıklamayı değiştir. `acik` sınıfı yalnızca ilk oyunda olsun.
3. `site/style.css` içinde oyunun rengini (`--renk`) ve kapağın odak noktasını (`--odak`) ekle.
