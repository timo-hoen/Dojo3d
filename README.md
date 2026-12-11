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

- **Computer:** WASD/Pfeiltasten laufen, Maus schauen (ins Bild klicken), Shift rennen, `M` Grundriss, `O` Übersicht, `1`–`7` Räume.
- **Smartphone:** Joystick links laufen, wischen zum Umsehen.
- **Übersicht:** ziehen dreht, Zoom per Mausrad oder zwei Fingern, Doppelklick/Doppeltipp betritt einen Raum.

## Räume

Die Raumdaten stehen im Array `ROOMS` (stabile `id`s, Flag `bookable`), der Beispiel-Belegungsplan für das Lobby-Display in `PLAN`. Darauf kann später ein Buchungssystem für Raum- und Zeitslots aufsetzen.
