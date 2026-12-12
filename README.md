# Dojo 3D

Begehbares 3D-Modell eines Dojos in einer umgebauten 20 × 20 m Lagerhalle (400 m²), gebaut mit [Three.js](https://threejs.org) (0.170, per CDN). Die ganze Anwendung steckt in `public/index.html`, es gibt keinen Build-Schritt.

## Lokal ansehen

```sh
npm install
npm run dev        # wrangler dev, öffnet http://localhost:8787
```

Alternativ reicht jeder statische Webserver, z. B. `npx serve public`.

## Deployment auf Cloudflare

Die Seite läuft als Cloudflare Worker mit Static Assets (`wrangler.jsonc`, Ordner `public/`).

```sh
npx wrangler login
npm run deploy
```

Für automatisches Deployment über die Git-Integration im Cloudflare-Dashboard (Workers & Pages → Create → Import a repository): Build-Befehl leer lassen, Deploy-Befehl `npx wrangler deploy`.

## Steuerung

- **Computer:** WASD/Pfeiltasten laufen, Maus schauen (ins Bild klicken), Shift rennen, `M` Grundriss, `O` Übersicht, `T` Trennwand im Dojo, `1`–`7` Räume.
- **Smartphone:** Joystick links laufen, wischen zum Umsehen.
- **Übersicht:** ziehen dreht, Zoom per Mausrad oder zwei Fingern, Doppelklick/Doppeltipp betritt einen Raum.

## Grundriss (20 × 20 m = 400 m²)

```
 N  ┌───────────────NA───┬───────────────NA─┐
    │ Osaka  90 m²       ┊ Tora  90 m²      │
    │ Mattenraum         ┊ Schlagraum       │
    │          Trennwand ┊ (zu 180 m² offen)│
    ├──Tür─────────┬Tür──┴Tür┬──────────────┤
    │ Flur 11 m²   │ Display │ Kaze 51 m²   │
    ├────┬───────┬─┤        Tür heller Holz-│
    │Lag.│Warte- │EH│ Genkan │ boden, Spie- NA
    NA9m²│zone   ├─┤ Lobby  │ gelwand      │
    │    │13,5m² │♿│ 49 m²  ├┬─────────────┤
    ├────┴───────┴─┤         │ Herren       │
    │ Damen 37,5 m²│         │ 37,5 m²      │
    │ 48 Spinde ...│         │ 48 Spinde    │
 S  └──────────────┴─Eingang─┴──────────────┘
    NA = Notausgang ins Freie, EH = Erste Hilfe, ♿ = barrierefreies Bad
```

| Raum | Fläche | Nutzung | max. Personen |
|---|---|---|---|
| Osaka | 90 m² | Judo, Jiu-Jitsu, Aikido, Matte 8 × 7 m | 14 |
| Tora | 90 m² | Boxen, Karate, Kickboxen, Sandsäcke | 20 |
| Osaka + Tora | 180 m² | Trennwand offen: Lehrgänge, Prüfungen, große Gruppen | ca. 34 |
| Kaze | 51 m² | neutraler Raum mit hellem Holzboden und 7,6 m Spiegelwand: Yoga, Fitness, Kurse | 15 |
| Genkan | 49 m² | Lobby, Automaten, Display, Wandbank am Eingang statt Theke (im Nordteil 4 m breit zugunsten von Kaze) | ca. 14 Sitzplätze |
| Wartezone | 13,5 m² | Eltern und Begleitpersonen, sichtgeschützt, U-förmige Sitzbank | ca. 12 Sitzplätze |
| Damen / Herren | je 37,5 m² | 48 PIN-Spinde, 6 Duschen, 2 WC (Herren + 2 Urinale) | – |
| Bad ♿, Erste Hilfe | 6,5 + 4,8 m² | barrierefrei, unisex | – |
| Flur, Lager | 11 + 9 m² | Zugang Osaka, Material | – |

### Auslastung

Bei Vollbelegung trainieren gleichzeitig bis zu 49 Personen (14 + 20 + 15) plus ca. 4 Trainer. Der Sanitärbereich ist für den Gruppenwechsel auf ca. 90 Personen ausgelegt: 96 Spinde, 12 Duschen, 4 WC + 2 Urinale + 1 barrierefreies WC.

### Barrierefreiheit (Orientierung an DIN 18040-1)

Stufenlos, automatische Schiebetüren mit 1,20 m Breite, Bewegungsflächen ≥ 1,50 m, barrierefreies Bad mit WC und bodengleicher Dusche, breite Dusche mit Klappsitz in jeder Umkleide, unterfahrbare Waschtische, gekennzeichnete rollstuhlgerechte Spinde in der untersten Reihe, taktiles Bodenleitsystem vom Eingang zu allen Türen.

### Brandschutz und Rettungswege

Jeder Trainingsraum hat einen eigenen Notausgang ins Freie: Osaka und Tora an der Nordwand (auch bei verbundener 180-m²-Halle), Kaze an der Ostwand, dazu das Lager an der Westwand. Erster Rettungsweg ist jeweils die Tür zur Lobby und weiter zum Haupteingang; die Rettungsweglänge liegt überall deutlich unter 35 m. Dazu Rettungszeichen, Feuerlöscher, Rauchmelder, Handfeuermelder am Eingang und ein Flucht- und Rettungsplan in der Lobby.

> Das Modell ist eine Planungsvisualisierung. Brandschutzkonzept und Barrierefreiheit müssen von Fachplanern nach Landesbauordnung bzw. Sonderbauvorschriften geprüft werden.

## Räume im Code

Die Raumdaten stehen im Array `ROOMS` (stabile `id`s, Flag `bookable`), der verbundene Raum Osaka + Tora in `COMBINED`, der Beispiel-Belegungsplan für das Lobby-Display in `PLAN`. Darauf kann später ein Buchungssystem für Raum- und Zeitslots aufsetzen.
