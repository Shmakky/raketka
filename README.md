<p align="center">
  <img src="docs/screenshot.png" alt="Raketka" width="720">
</p>

# Raketka

Malá arkádová střílečka na motivy Asteroids. Řídíte raketku, sestřelujete
asteroidy, uhýbáte létajícím talířům a sbíráte bonusy. Napsané v C# s
[MonoGame](https://monogame.net/) (DesktopGL), takže běží na Windows, Linuxu
i macOS.

## Ovládání

| Akce | Klávesa / myš |
| --- | --- |
| Start hry | `Enter` nebo kliknutí |
| Pohyb | myš, nebo šipky |
| Střelba | levé tlačítko myši nebo `Space` |
| Konec | `Esc` |

Ve hře jde o skóre. Když se dostanete do nejlepší desítky, hra si vyžádá
jméno – píše se na klávesnici, potvrzuje `Enter`.

## Co ve hře je

- nekonečné vlny asteroidů, které se postupně zrychlují a přibývají
- tři velikosti asteroidů – velký se po zásahu rozpadne na menší
- létající talíře, které střílí zpět
- bonusy: život navíc a posílení střely (až trojitá salva)
- tabulka nejlepších deseti skóre, kterou hra zobrazuje na titulní obrazovce
- pět životů, exploze, hudba a zvuky

## Spuštění

Potřebujete [.NET 8 SDK](https://dotnet.microsoft.com/download) (nebo novější,
které umí cílit na `net8.0`).

```bash
git clone https://github.com/Shmakky/raketka.git
cd raketka
dotnet run
```

Ve Visual Studiu (2022 17.13 a novější) jde otevřít `Raketka.slnx`, ve VS Code
stačí `F5` – konfigurace je v `.vscode/`.

Hotové buildy pro Windows, Linux a macOS najdete v
[Releases](https://github.com/Shmakky/raketka/releases).

## Kde se ukládá skóre

| Systém | Cesta |
| --- | --- |
| Windows | `%LOCALAPPDATA%\Raketka\scores.txt` |
| Linux / macOS | `~/.Raketka/scores.txt` |

Na Windows hra použije sdílený soubor `W:\_\scores.txt`, pokud je dostupný pro čtení
i zápis. Jinou sdílenou cestu lze nastavit proměnnou `RAKETKA_SHARED_SCORES`.
Při nedostupnosti sdíleného souboru hra použije místní cestu z tabulky.

## Struktura projektu

| Soubor | Co dělá |
| --- | --- |
| `Game1.cs` | celá hra – smyčka, entity, vykreslování, HUD |
| `ScoreBoardStore.cs` | čtení a zápis tabulky skóre (bezpečné i pro souběžný zápis) |
| `Program.cs` | vstupní bod |
| `raketka.dat` | archiv s grafikou, hudbou a zvuky (ZIP) |

## Licence

Zdrojový kód je pod licencí [MIT](LICENSE). Grafika, hudba a zvuky
v `raketka.dat` jsou autorovy a k dalšímu použití je nelze bez svolení vzít.

Autor: Petr Smejkal
