<p align="center">
  <picture>
    <source srcset="icon-dark.png" media="(prefers-color-scheme: dark)">
    <img src="icon.png" width="128" alt="Control Z logo">
  </picture>
</p>

<h1 align="center">Control Z</h1>

<p align="center">
  <strong>A monitor and remote control for Z-series mirrorless cameras, on iPhone and iPad.</strong><br>
  Live view, every video setting, framing guides, exposure tools and timecode, over USB-C or Wi-Fi.<br>
  On iPad: live streaming over RTMP, RTMPS or SRT, with voice isolation and broadcast audio.
</p>

<p align="center">
  <a href="https://testflight.apple.com/join/hTJpQxHR"><img src="https://img.shields.io/badge/TestFlight-Join_the_beta-0D96F6?logo=apple&logoColor=white" alt="Join the TestFlight beta"></a>
  <img src="https://img.shields.io/badge/App_Store-coming_soon-555?logo=apple&logoColor=white" alt="App Store: coming soon">
  <img src="https://img.shields.io/badge/iOS_%7C_iPadOS-17%2B-black?logo=apple" alt="iOS and iPadOS 17 or later">
  <img src="https://img.shields.io/badge/USB--C_%7C_Wi--Fi-PTP-2ea44f" alt="USB-C and Wi-Fi">
  <img src="https://img.shields.io/badge/Live-RTMP_%7C_RTMPS_%7C_SRT-c0392b" alt="Live streaming over RTMP, RTMPS and SRT">
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#supported-cameras">Cameras</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#join-the-beta">Beta</a> ·
  <a href="#reporting-a-bug">Report a bug</a> ·
  <a href="https://julienl-it.github.io/control-z/">Website</a> ·
  <a href="#français">Français</a>
</p>

<p align="center">
  <img src="img/shot-2.jpg" width="420" alt="Live view while recording: timecode, audio meters and histogram">
</p>

Control Z turns an iPhone or iPad into a field monitor and remote control for a Z-series camera. Plug in a USB-C cable or join the camera over Wi-Fi: the live view fills the screen, the shooting information sits on top of it, and every setting the camera offers is one tap away. No account, no ads, no tracking: the app only talks to your camera, and to the streaming server you choose when you go live.

> This repository holds the app's website, documentation and issue tracker. The app's source code is not published here.

## Features

### Live view and HUD

- Large live view over USB-C or Wi-Fi, in landscape and portrait, on iPhone and iPad.
- Heads-up display: focal length, frame rate, shutter speed or angle, aperture, ISO, white balance, exposure compensation, battery, codec and tone mode.
- Timecode in `HH:MM:SS:FF`: the camera's own timecode when it is enabled (`;` separator in drop frame), otherwise the clip duration with frames.
- Audio meters and live AF frames; tap the image to move the AF area.

### Exposure and focus assists

- LUTs: built-in N-Log, HLG and R3D previews, or your own `.cube` files.
- False color, zebras (70 to 100 IRE), focus peaking (three levels, five colors).
- Scopes: histogram, waveform, RGB parade, vectorscope.

### Framing guides

- Several aspect ratios at once (2.39, 2.35, 2:1, 1.85, 16:9, 1.66, 4:3, 1:1, 4:5, 9:16), each in its own color, plus custom frames.
- Mask outside the main frame (50 %, 85 %, 100 %).
- Thirds, golden ratio or 4 × 4 grid, crosshair, action and title safe areas.
- Electronic level from the camera's tilt sensor.
- Anamorphic de-squeeze from 1.25× to 2×.

### Settings and shooting

- Codec, resolution and frame rate, tone mode (SDR, N-Log, HLG), Picture Control, exposure, white balance, focus, audio, stabilization.
- Custom, setup and photo menus: only the settings your camera actually offers are shown; instant search across all of them.
- Start and stop recording, with checks for card and mode issues.
- Motorized manual focus and power zoom on compatible lenses.

### Media

- Card free space and the latest recorded clips.
- Play a clip straight from the card, export the original or export it with the current LUT applied.

### Live streaming (iPad)

With the camera connected over USB in video mode (UVC/UAC), the iPad streams directly, without a computer or capture card.

- **RTMP, RTMPS or SRT**, to YouTube, Twitch or your own server (OBS, MediaMTX, SRS…).
- **Presets** per platform in 1080p or 720p; adaptive bitrate that drops when the network weakens, then comes back.
- **Low latency**: low-latency encoding, one keyframe per second, adjustable SRT latency (120 ms by default); H.264, or HEVC on a custom server.
- **Look**: the LUT chosen in the assists is burned into the stream; logo, lower third, "Pause" and "Be right back" screens.
- **Health**: bitrate, frame rate, dropped frames, round-trip time and loudness on screen; automatic reconnection.
- **Backup recording** on the iPad (H.264), even if the connection drops, in the Files app › Control Z › Directs.
- Stream keys are stored in the iOS Keychain only.

### Audio

- **Voice isolation**: on-device neural noise reduction (fans, traffic, hiss), adjustable from 0 to 100 % to keep some ambience.
- **Broadcast chain**: low cut, noise gate, de-esser, compressor, automatic loudness at −14 LUFS, limiter at −1 dBFS.
- **Presets**: Voice, Interview, Music (or Raw).
- Applied to the live stream, to headphone monitoring (about 30 ms delay) and to clip export ("Export with enhanced audio").

### Connection

- **USB-C**: direct, no third-party app needed.
- **Wi-Fi on your network**: automatic discovery, one-time pairing with a code shown on both screens.
- **Wi-Fi without a router**: join the network the camera creates, from inside the app.
- Manual IP address, saved cameras and automatic reconnection.
- **HD video (UVC/UAC)**: when the camera is set to USB video mode, the iPad shows its HD video and sound with framing guides and audio meters, and can go live from there.
- Demo mode to try the app without a camera.

## Supported cameras

Z9, Z8, Z6III, Z7II, Z6II, Z7, Z6, Z5II, Z5IIC, Z5, Zf, Z50II, Z50, Z30, Zfc, ZR.

Available features depend on the camera and its firmware: the app reads what the camera reports and hides what it does not support.

## How it works

Control Z speaks the camera's standard remote control protocol (PTP over USB, PTP/IP over Wi-Fi), the same family of protocols that tethering software uses.

1. **Connect.** Plug the camera into the iPhone or iPad with a USB-C cable, or pick it from the list of cameras found on the network. The first Wi-Fi connection asks you to confirm a pairing code on both screens.
2. **Read the camera.** The app asks the camera which settings it supports and their current values, then keeps them up to date while you shoot.
3. **Live view.** The camera streams its live view; each frame carries focus, level, timecode and recording information that the app draws on screen.
4. **Change settings.** Every tap sends the new value to the camera, and the HUD shows what the camera actually applied.
5. **Go live (iPad).** In USB video mode, the app processes the picture (scaling, LUT, overlays) and the sound (voice isolation, broadcast chain) on the iPad, encodes them in hardware and sends them to the server you chose.

Nothing goes through a server of ours: the phone and the camera talk to each other directly, and a live stream goes straight from the iPad to the destination you set. The Wi-Fi password of the camera's own network and your stream keys are stored in the iOS Keychain.

## Privacy

No account, no analytics, no advertising, no data collection. When you go live, the video and sound go only to the server you chose (YouTube, Twitch or your own). The full privacy policy is on the [website](https://julienl-it.github.io/control-z/#privacy-en).

## Join the beta

Control Z is in public beta on TestFlight. Testers with as many different bodies as possible are very welcome: **[join the beta](https://testflight.apple.com/join/hTJpQxHR)** (install TestFlight first). Then report what works and what doesn't with your camera model and firmware version.

**Feedback goes on GitHub only**, in the [Issues](https://github.com/julienL-IT/control-z/issues) tab. Please don't use TestFlight's feedback button (screenshot or email): it isn't monitored.

## Reporting a bug

Bug reports are very welcome: the app is tested on a limited number of bodies, and your camera may behave differently.

1. Open the [Issues](https://github.com/julienL-IT/control-z/issues) tab and choose **Bug report**.
2. Fill in the camera model and **firmware version**, the connection type (USB-C, Wi-Fi, camera's own Wi-Fi, UVC), for live streaming the protocol and destination (RTMP, RTMPS or SRT; YouTube, Twitch, OBS…), the app version and build, and your iOS version and device.
3. Describe the steps, what you expected and what happened. A screenshot or screen recording helps a lot.

Ideas and feature requests are welcome too: choose **Feature request**. Security issues should be reported privately, see [SECURITY.md](SECURITY.md).

---

Control Z is an independent app and is not affiliated with, endorsed by or sponsored by Nikon Corporation. Nikon and Nikon Z are trademarks of Nikon Corporation.

---

## Français

Control Z transforme un iPhone ou un iPad en moniteur de terrain et télécommande pour les hybrides de la série Z. Branchez un câble USB-C ou rejoignez l'appareil en Wi-Fi : la visée en direct occupe l'écran, les informations de prise de vue s'affichent par-dessus, et chaque réglage du boîtier est à portée de doigt. Pas de compte, pas de publicité, pas de pistage : l'app ne parle qu'à votre appareil, et au serveur de diffusion que vous choisissez quand vous passez en direct.

> Ce dépôt contient le site, la documentation et le suivi des bugs de l'app. Le code source de l'app n'y est pas publié.

### Fonctions

- **Visée et bandeau** : visée en direct en USB-C ou Wi-Fi, en paysage et en portrait ; focale, cadence, vitesse ou angle, iris, ISO, balance des blancs, exposition, batterie, codec ; timecode `HH:MM:SS:FF` (celui de l'appareil s'il est actif, sinon la durée du clip) ; vu-mètres ; zones AF, toucher l'image pour déplacer l'AF.
- **Assistants** : LUT intégrées (N-Log, HLG, R3D) ou fichiers `.cube` ; fausses couleurs, zébras, focus peaking ; histogramme, forme d'onde, parade RVB, vectorscope.
- **Cadrage** : plusieurs formats superposés (2.39 à 9:16) et cadres personnalisés, masque, grille (tiers, nombre d'or, 4 × 4), réticule, zones de sécurité, niveau électronique, désanamorphose de 1,25× à 2×.
- **Réglages** : codec, définition et cadence, mode de tonalité, Picture Control, exposition, balance des blancs, mise au point, audio, stabilisation ; menus personnalisés, configuration et photo ; recherche instantanée. Démarrage et arrêt de l'enregistrement, MF et zoom motorisés.
- **Médias** : espace libre sur la carte, derniers clips, lecture depuis la carte, export de l'original ou avec la LUT.
- **Direct (iPad)** : appareil branché en USB en mode vidéo (UVC/UAC), l'iPad diffuse seul, sans ordinateur ni carte d'acquisition. RTMP, RTMPS ou SRT vers YouTube, Twitch ou votre serveur (OBS, MediaMTX, SRS…) ; préréglages 1080p ou 720p, débit adaptatif ; encodage basse latence, une image clé par seconde, latence SRT réglable (120 ms par défaut), H.264 ou HEVC ; LUT incrustée, logo, bandeau, écrans « Pause » et « On revient » ; débit, cadence, images perdues, ping et LUFS à l'écran ; reconnexion automatique ; copie de secours sur l'iPad (app Fichiers › Control Z › Directs). Les clés de diffusion restent dans le trousseau iOS.
- **Audio** : isolation de la voix (réduction de bruit neuronale sur l'appareil, dosable de 0 à 100 %) ; chaîne broadcast : coupe-bas, porte de bruit, de-esser, compresseur, volume automatique à −14 LUFS, limiteur à −1 dBFS ; préréglages Voix, Interview, Musique (ou Brut). Appliquée au direct, à l'écoute au casque (environ 30 ms de décalage) et à l'export des clips (« audio amélioré »).
- **Connexion** : USB-C direct ; Wi-Fi avec découverte automatique et appairage par code ; Wi-Fi de l'appareil sans box ; adresse IP manuelle ; appareils mémorisés et reconnexion automatique ; vidéo et son HD en mode UVC/UAC sur iPad, avec vu-mètres, et départ du direct ; mode démo.

### Appareils pris en charge

Z9, Z8, Z6III, Z7II, Z6II, Z7, Z6, Z5II, Z5IIC, Z5, Zf, Z50II, Z50, Z30, Zfc, ZR. Les fonctions dépendent du boîtier et de son firmware.

### Fonctionnement

L'app utilise le protocole standard de pilotage à distance des appareils (PTP en USB, PTP/IP en Wi-Fi). Elle lit la liste des réglages que propose le boîtier, reçoit la visée en direct avec les informations de mise au point, de niveau et de timecode, et envoie chaque modification au boîtier. En direct, l'iPad traite l'image (mise à l'échelle, LUT, habillage) et le son (isolation, chaîne broadcast), les encode en matériel et les envoie au serveur choisi. Rien ne passe par un serveur à nous : le téléphone et l'appareil communiquent directement, et le direct part de l'iPad vers la destination que vous avez réglée.

### Rejoindre la bêta

Control Z est en bêta publique sur TestFlight. Les testeurs avec des boîtiers variés sont les bienvenus : **[rejoindre la bêta](https://testflight.apple.com/join/hTJpQxHR)** (installez d'abord TestFlight), puis signalez ce qui marche ou non, avec le modèle du boîtier et sa version de firmware.

**Les retours se font uniquement sur GitHub**, dans l'onglet [Issues](https://github.com/julienL-IT/control-z/issues). Merci de ne pas utiliser le bouton de retour de TestFlight (capture ou e-mail) : il n'est pas suivi.

### Signaler un bug

1. Ouvrez l'onglet [Issues](https://github.com/julienL-IT/control-z/issues) et choisissez **Bug report / Signaler un bug**.
2. Indiquez le modèle d'appareil et sa **version de firmware**, le type de connexion (USB-C, Wi-Fi, Wi-Fi de l'appareil, UVC), pour le direct le protocole et la destination (RTMP, RTMPS ou SRT ; YouTube, Twitch, OBS…), la version et le build de l'app, la version d'iOS et l'appareil iOS.
3. Décrivez les étapes, ce que vous attendiez et ce qui s'est passé. Une capture ou un enregistrement d'écran aide beaucoup.

Les idées d'amélioration sont aussi les bienvenues (**Feature request / Suggestion**). Les failles de sécurité se signalent en privé : voir [SECURITY.md](SECURITY.md).

Control Z est une app indépendante, sans lien avec Nikon Corporation. Nikon et Nikon Z sont des marques de Nikon Corporation.
