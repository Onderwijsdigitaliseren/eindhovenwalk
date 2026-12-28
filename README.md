# Eindhovenwalk

Twee stadswandelingen door Eindhoven, van Enigma Mystery. Statische site voor GitHub Pages.

- **Eindhoven Achterom** (nieuw, op `/`): vrije wandeling zonder vaste route, net als Amsterdam Achterom. 38 plekken en 48 losse weetjes (waarvan 7 mythes en legendes) op de kaart, elk met een kort verhaal. Nederlands en Engels in één bestand (knop rechtsboven).
- **De Gloeidraad / The Filament** (oud, op `/oud/` en `/oud/en/`): de puzzelwandeling met Tonnie, vaste routes van 1, 1,5 en 2 uur en de lampenkist. Blijft werken; link onderaan Lijstjes in de nieuwe wandeling.

```
/index.html          Eindhoven Achterom; NIET met de hand aanpassen, wordt gemaakt door _tools/build.py
/sw.js               offline (service worker); ook gemaakt door _tools/build.py
/manifest.webmanifest
/_src/app.html       schermen, kaart, knopteksten (T.nl / T.en), getekende plattegrond (CANALS, STREETS, AREAS), IMG en CREDITS
/_src/places.js      plekken (PLACES, met adres in a), kant-en-klare lijstjes (SETS) en Onderweg spotten (SPOT), NL + EN
/_src/weetjes.js     losse weetjes (WEETJES); out:1 = buiten de binnenstad, m:1 = mythe of legende (paars vraagteken, eigen filter)
/_src/handig.js      wc, koffie, kroeg, bankjes uit OpenStreetMap; nu nog leeg
/_src/tiles.js       kaartgegevens uit OpenStreetMap-vectortegels (OpenFreeMap); kopie van shared/tiles.js
/_src/sw.js          bron van /sw.js
/_tools/build.py     python3 _tools/build.py  →  index.html en sw.js
/_tools/handig-ophalen.html   in de browser openen om handig.js te maken
/oud/                De Gloeidraad (oud/index.html, oud/en/index.html, oud/_tools/ met en.js en build_en.py)
/shared/tiles.js     gebruikt door de oude wandeling
/img/                artwork, zie img/ARTWORK.md en img/BRONNEN.md
```

## Eindhoven Achterom
- Gebied: standaard de binnenstad (zones `plein`, `markt`, `stratum`, `station`: 28 plekken, 36 weetjes). Onder Lijstjes "Ook daarbuiten" voor Strijp en verder (`strijp`, `buiten`: 10 plekken, 12 weetjes). Lijstjes met een plek daarbuiten zetten dat vanzelf aan.
- Kaart rond 51.4410, 5.4790: binnenstad R 1750 m, met "Ook daarbuiten" R 3200 m, allebei vanaf hetzelfde middelpunt. Lukt laden niet, dan een getekende plattegrond.
- Spelden en weetjes staan op geschatte coördinaten. Testhulp: vijf keer op de titel "Achterom" tikken, een plek openen, "Test: speld verplaatsen", de goede plek op de kaart aantikken. De lijst staat daarna onderaan Lijstjes; neem die over in `PLACES`.
- Locatie: binnen 40 m van een plek die je nog niet zag (nauwkeurigheid onder 80 m) gaat het verhaal vanzelf open, met een trilling. Binnen 80 m verdwijnt "Open in Maps". Weetjes geven een melding binnen ~35 m.
- Foto's: `img/<id>.webp`, aanzetten in `IMG`, bron in `CREDITS` (bovenaan het script in `_src/app.html`). Foto's van Wikimedia Commons die niet in `img/` staan: adres in `REMOTE`; de service worker bewaart ze voor offline.
- Handig onderweg (☕-knop): de knop verschijnt pas als `_src/handig.js` gevuld is. Open `_tools/handig-ophalen.html` in de browser (ook op de Pages-site), download `handig.js`, zet het in `_src/` en draai `build.py`.
- Offline werkt alleen op de Pages-site. De service worker bewaart alleen de nieuwe wandeling, niet `/oud/`. Cachenamen beginnen met `ehv-`, zodat ze niet botsen met Amsterdam (zelfde domein).
- Opslag in de browser: `achterom.ehv.v1` (taal, gezien, lijstje, spotlijst, gebied), `achterom.ehv.pins` (verplaatste spelden). Anders dan Amsterdam, want het domein is hetzelfde.
- Nog niet: toegangscode/ticket, koppeling met enigmamystery.com. De pagina staat op `noindex`.

## De Gloeidraad (oud)
- Na een wijziging van `oud/index.html`: `python3 oud/_tools/build_en.py` maakt `oud/en/index.html`.
- Voortgang onder `gloeidraad.v1` / `gloeidraad.en.v1`; dat is niet veranderd door de verhuizing.
- Testhulp met `?test` achter het adres.
