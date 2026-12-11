# Muutoshistoria

## 2026-12-11 – Voitto (v5.03)

### Lisätty
- **Voittoruutu:** kun kolmas avain kerätään (Dig Game → Dig Däsh → Blue Mäx),
  ruutuun tulee iso kultainen **VOITTO!**-ikkuna + fanfaari. Ruutu on
  iframe-tason yllä, koska avain nousee aina alapelistä. Sulkeutuu
  napautuksella / klikkauksella / millä tahansa näppäimellä.
- **Ikuiset 10 🍔:** voiton jälkeen nälkä ei enää kulu eikä osuma (auto,
  sähkökaappi, kukkaruukku, oviukko/rosvo) vie burgeria; HUD näyttää
  `🏆 VOITTO!`. Sama lopetus kuin AI CHAOS STREET -pelissä (v11.73).

### Muutettu
- `gameState.js`: uusi tallennettu kenttä `victory` (F5 säilyttää voiton;
  ✕-reset ja kuolema nollaavat sen kuten muun edistyksen).
- Salainen lamppucheat (5 potkua viimeiseen lamppuun) antaa kaikki avaimet
  → antaa nyt myös voiton (testikäyttöön).

## 2026-09-10 – Pääportaalin rakennus, versio 0.1.0

### Luotu
- `index.html` – Pääportaali (CRT-retro-teema, iframe-overlay, D-pad)
- `style.css` – Tyylit (CRT-scanline, mobiiliohjaimet, reset-nappi)
- `street.js` – "Pimeä Katu" -peli: 9 taloa, 5 lamppua, hahmo + potku-animaatio, kolikko
- `gameState.js` – localStorage-pohjainen tilanhallinta
- `.gitignore` – Versionhallinnan ignooraukset
- `PROJECT.md`, `README.md`, `CHANGELOG.md`, `docs/plan.md`

### Muutettu
- `digGame1/.git` ja `digGame2/.git` **poistettu** → yksi yhteinen git juureen
- `digGame1/MEMO.md` → `docs/dig-game-memo.md`
- `digGame2/MEMO.md` → `docs/bd-memo.md`
- `digGame1/JATKOKEHITYS.md` → `docs/dig-game-roadmap.md`

### Poistettu
- `digGame1/.gitignore`, `digGame1/build_single.js`, `digGame1/git_backup.ps1`
- `digGame2/.gitignore`, `digGame2/build_single.js`, `digGame2/git_backup.ps1`

### Bugikorjaukset (street.js)
1. Lamppujen varret piirretään nyt oikein (puinen tolppa, kupu, valokeila)
2. Potku ei enää laukea oven kohdalla – ovesta kävellään sisään ilman potkua
3. Ovidialogi tulee vain oven edessä, ei kaukana
4. Tyhjään potkaiseminen ei näytä ilmoitusta
5. Potku-animaatio: jalka heilahtaa `sin(π·t)`-kaarella ~170ms
6. Iframe-pelit eivät enää jää jumiin aloitusdialogiin (overlay näytetään ennen iframen latausta)
7. Pelaajalle lisättiin lippis, jonka lippa osoittaa kulkusuuntaan
8. Reset-nappi (✕) oikeassa yläkulmassa: tyhjentää localStorage + reload

### Pelaaja-animaatiot
- Kävelyanimaatio (4 frameä)
- Potku-animaatio (jalka heilahtaa eteen + kenkä irtoaa)
- Lippis kulkusuunnan mukaan