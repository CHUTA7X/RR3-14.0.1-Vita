# Real Racing 3 v14.0.1 — PS Vita 🏎️

Port no oficial, hecho por afición. **No incluye el juego: tú aportas tus datos.**
*Unofficial fan port. **The game is not included: you provide your own data.***

## Español

**Requisitos:** PS Vita con HENkaku/Ensō y VitaShell, ~7 GB libres y tu copia del juego.

**Funciones propias**
- Línea de frenada de cuadritos.
- 4 estilos de gráficos: Nuevos (14.0.1), Clásicos (3.6.0), 2007 OG y Realista.
- Lens flare de iOS.
- Rebobinado por tramos.
- Rivales más difíciles.
- Configurador en 10 idiomas, con perfiles 60/30 FPS, MSAA y FXAA.
- Actualizador integrado: busca versiones nuevas con Wi-Fi.
- Se conserva tu partida de la 3.6.0.

**Optimizaciones**
- Hasta 60 FPS en carrera, con la lógica y el dibujo en paralelo.
- Cargas y menús más rápidos.
- Le Mans, Bathurst, Silverstone F1 y Nürburgring caben en memoria.

**Arreglos:** sonido del motor a FPS altos, vista trasera, garaje en blanco y la caída al cambiar a la cámara de cabina.

**Instalación**
1. Instala `RR3_14.0.1.vpk` con VitaShell.
2. Copia los datos del juego con esta estructura:
```
ux0:data/RR3 14.0.1/
├── .depot/            (CC_Data, Shaders, Tracks, audio, gui, gui_assets, vehicles...)
├── apk/
│   ├── res/
│   ├── res.zip
│   └── checksum.md5
├── mb/
│   └── res/
├── libRealRacing3.so
├── libNimble.so
├── libc++_shared.so
├── notifications.dat
└── .nomedia
```
3. Abre el juego. La primera vez, el configurador revisa los archivos (~1 min). Luego pulsa **Jugar**.

## English

**Requirements:** PS Vita with HENkaku/Ensō and VitaShell, ~7 GB free, and your own copy of the game.

**Own features**
- Checkered braking line.
- 4 graphics styles: New (14.0.1), Classic (3.6.0), 2007 OG and Realistic.
- iOS lens flare.
- Rewind in steps.
- Tougher rivals.
- Settings app in 10 languages, with 60/30 FPS profiles, MSAA and FXAA.
- Built-in updater: checks for new versions over Wi-Fi.
- Your 3.6.0 save carries over.

**Optimizations**
- Up to 60 FPS in races, with logic and rendering running in parallel.
- Faster loading and menus.
- Le Mans, Bathurst, Silverstone F1 and Nürburgring fit in memory.

**Fixes:** engine sound at high frame rates, rear view, blank garage, and the crash when switching to the cockpit camera.

**Installation**
1. Install `RR3_14.0.1.vpk` with VitaShell.
2. Copy the game data with this layout:
```
ux0:data/RR3 14.0.1/
├── .depot/            (CC_Data, Shaders, Tracks, audio, gui, gui_assets, vehicles...)
├── apk/
│   ├── res/
│   ├── res.zip
│   └── checksum.md5
├── mb/
│   └── res/
├── libRealRacing3.so
├── libNimble.so
├── libc++_shared.so
├── notifications.dat
└── .nomedia
```
3. Launch the game. On first run, the settings app checks the files (~1 min). Then press **Play**.

## Apoyo y redes · Support and socials

- ☕ **Buy Me a Coffee:** https://buymeacoffee.com/chuta7x
- YouTube: https://www.youtube.com/@CHUTA7X
- X: https://x.com/chuta141
- Reddit: https://www.reddit.com/r/RealRacingVita/ · https://www.reddit.com/user/chutA7X/
- GitHub: https://github.com/CHUTA7X
- Devblog: https://chuta7x.github.io/devblog/

---

<sub>*Real Racing 3* © Electronic Arts / Firemint. Proyecto sin ánimo de lucro, no afiliado a EA, sin archivos del juego. · *Non-profit, not affiliated with EA, no game files included.*</sub>

<sub>Incluye **vitaGL** © Rinnegatamante (GNU LGPL v3). Su código fuente, el kit para re-enlazarlo y las demás licencias están en `TERCEROS_RR3_14.0.1.zip`. · *Includes vitaGL (GNU LGPL v3). Its source code, the relink kit and the other licences are in `TERCEROS_RR3_14.0.1.zip`.*</sub>
