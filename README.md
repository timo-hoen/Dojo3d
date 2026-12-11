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
 N  ┌──────────NA────────NA──┬─────────────NA───┬─────┐
    │ Osaka  90 m²  (teilbar)│ Tora  72 m²      │Lager│
    NA West 45 m² ┊ Ost 45 m²│ Schlagraum       │18 m²│
    ├────Tür─────────┬─Tür───┴Tür─┬─────────────┴─────┤
    │ Flur 11 m²     │  Display   │  Kaze 39 m²       │
    ├────────────────┤            │  Mehrzweck        NA
    NA Sora 34 m²    │  Genkan    ├─────────┐         │
    │ Mehrzweck      │  Lobby     │ ♿ WC+   │         │
    ├────────────────┤  55 m²     │ Dusche  │         │
    │ Damen 37,5 m²  │            ├─────────┴─────────┤
    │ 48 Spinde      │            │ Herren 37,5 m²    │
    │ 6 Duschen 2 WC │            │ 48 Spinde ...     │
 S  └────────────────┴─ Eingang ──┴───────────────────┘
    NA = Notausgang ins Freie
```

| Raum | Fläche | Nutzung | max. Personen |
|---|---|---|---|
| Osaka | 90 m² (teilbar 2 × 45 m²) | Judo, Jiu-Jitsu, Aikido, Matte 8 × 7 m | 14 (geteilt 2 × 7) |
| Tora | 72 m² | Boxen, Karate, Kickboxen | 15 |
| Sora | 34 m² | neutraler Raum: Yoga, Meditation, Kurse | 10 |
| Kaze | 39 m² | neutraler Raum mit Gummiboden, Spiegel | 11 |
| Genkan | 55 m² | Lobby, Wartebereich, Empfang, Automaten, Display | ca. 20 Sitzplätze |
| Damen / Herren | je 37,5 m² | 48 PIN-Spinde, 6 Duschen, 2 WC (Herren + 2 Urinale) | – |
| WC + Dusche ♿ | 6,5 m² | barrierefrei, unisex | – |
| Flur, Lager | 29 m² | Zugang Osaka West, Technik, Material | – |

### Auslastung

Bei Vollbelegung trainieren gleichzeitig bis zu 50 Personen (14 + 15 + 10 + 11) plus ca. 4 Trainer. Beim Gruppenwechsel überschneiden sich ankommende und gehende Gruppen, daher ist der Sanitärbereich auf ca. 90 Personen ausgelegt: 96 Spinde, 12 Duschen, 4 WC + 2 Urinale + 1 barrierefreies WC.

### Barrierefreiheit (Orientierung an DIN 18040-1)

Stufenlos, automatische Schiebetüren mit 1,20 m Breite, Bewegungsflächen ≥ 1,50 m, barrierefreies Bad mit WC und bodengleicher Dusche, breite Dusche mit Klappsitz in jeder Umkleide, unterfahrbare Theke und Waschtische, gekennzeichnete rollstuhlgerechte Spinde in der untersten Reihe, taktiles Bodenleitsystem vom Eingang zu allen Türen.

### Brandschutz und Rettungswege

Jeder Trainingsraum hat einen zweiten Rettungsweg über einen eigenen Notausgang ins Freie (Osaka West und Ost getrennt), die Rettungsweglänge liegt überall deutlich unter 35 m. Dazu Rettungszeichen, Feuerlöscher in jedem Bereich, Rauchmelder, Handfeuermelder am Eingang und ein Flucht- und Rettungsplan in der Lobby.

> Das Modell ist eine Planungsvisualisierung. Brandschutzkonzept und Barrierefreiheit müssen von Fachplanern nach Landesbauordnung bzw. Sonderbauvorschriften geprüft werden.

## Räume im Code

Die Raumdaten stehen im Array `ROOMS` (stabile `id`s, Flag `bookable`), die beiden Hälften des teilbaren Mattenraums in `HALVES`, der Beispiel-Belegungsplan für das Lobby-Display in `PLAN`. Darauf kann später ein Buchungssystem für Raum- und Zeitslots aufsetzen.
