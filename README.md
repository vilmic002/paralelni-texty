# Parallels

Není to oficiální aplikace Spotify.

Stránka, která najde text písně a zobrazí ho spolu s anglickým překladem, vedle sebe nebo pod řádky.

Adresa: https://vilmic002.github.io/paralelni-texty/

Celý nástroj je v souboru `index.html`. Texty písní v repozitáři nejsou, stránka je načítá až při hledání z LRCLIB a lyrics.ovh. Překládá Google Translate, záložně MyMemory.

## Připojení Spotify

1. Na https://developer.spotify.com/dashboard vytvořte aplikaci a zaškrtněte Web API.
2. Do Redirect URIs vložte `https://vilmic002.github.io/paralelni-texty/`.
3. Client ID vložte na stránce do části „Připojit Spotify“. Client Secret není potřeba.

Přihlášení se ukládá jen v prohlížeči.

## Verze

| Verze | Datum | Změna |
|---|---|---|
| 4.2 | 18. 12. 2026 | Černo-zelená paleta |
| 4.1 | 18. 12. 2026 | Název Parallels, opravené tlačítko textu v přehrávači |
| 4.0 | 18. 12. 2026 | Nový název Dvojzpěv, nové rozložení a vzhled, animace, domovská stránka, seznamy skladeb |
| 3.0 | 18. 12. 2026 | Knihovna a playlisty, přehrávač, zařízení, ukládání skladeb, fronta |
| 2.4 | 18. 12. 2026 | Napojení na Spotify, první verze na webu |
