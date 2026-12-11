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
 N  ┌───────────────────────┬──────────────────┬─────┐
    │ Osaka  90 m²          │ Tora  72 m²      │Lager│
    │ Mattenraum, teilbar   │ Schlagraum       │18 m²│
    │ (Trennwand → 2×45 m²) │ Boxen/Karate     │     │
    ├──────────┬─Tür──Tür───┴──Tür─────────────┴─────┤
    │ Flur     │  Display (Raumbelegung)  │          │
    ├──────────┤                          │ Kaze     │
    │ Sora     │  Genkan · Lobby 88 m²    │ 45 m²    │
    │ 36 m²    │  Wartebereich ~30 Plätze │ Mehrzweck│
    │ Mehrzweck│  Theke, Automaten        │ Gummibod.│
    ├──────────┤                          ├──────────┤
    │ Damen    │                          │ Herren   │
    │ 21 m²    │                          │ 21 m²    │
 S  └──────────┴────── Eingang (Milchglas) ┴──────────┘
```

| Raum | Fläche | Nutzung | Gruppengröße |
|---|---|---|---|
| Osaka | 90 m² (teilbar 2 × 45 m²) | Judo, Jiu-Jitsu, Aikido, Matte 8 × 7 m | bis 14 (geteilt je ca. 7) |
| Tora | 72 m² | Boxen, Karate, Kickboxen, Sandsäcke | bis 15 |
| Sora | 36 m² | neutraler Raum: Yoga, Meditation, Kurse | bis 12 |
| Kaze | 45 m² | neutraler Raum mit Gummiboden, Spiegel | bis 12 |
| Genkan | 88 m² | Lobby, Wartebereich, Theke, Automaten, Display | ca. 30 Sitzplätze |
| Damen / Herren | je 21 m² | Umkleide mit PIN-Spinden, WC, 3 Duschen | je 18 Spinde |
| Flur, Lager | 27 m² | Zugang Osaka West, Technik, Material | – |

Faustregel: Wurf-/Bodenkampf ca. 6–7 m² pro Person, Schlagsport 4–5 m², Yoga/Meditation 3–4 m².

## Räume im Code

Die Raumdaten stehen im Array `ROOMS` (stabile `id`s, Flag `bookable`), die beiden Hälften des teilbaren Mattenraums in `HALVES`, der Beispiel-Belegungsplan für das Lobby-Display in `PLAN`. Darauf kann später ein Buchungssystem für Raum- und Zeitslots aufsetzen.
