# Dogfight Aereo 3D (Three.js)

Demo HTML5 single-file di un combattimento aereo 3D basato su Three.js.

## Requisiti
- Browser moderno con WebGL.
- Nessuna installazione: Three.js viene caricato via CDN.

## Avvio rapido
Apri `index.html` in un browser oppure avvia un server statico:

```bash
python -m http.server 8000 --directory .
```

Poi visita: `http://127.0.0.1:8000/index.html`.

## Controlli
- **Mouse**: controlla **Pitch** (beccheggio) e **Roll** (rollio).
- **W / S**: throttle (accelerazione/decelerazione).
- **Click sinistro**: fuoco.

## Funzionalità
- Fisica di volo con quaternioni e inerzia.
- Terreno procedurale Perlin con rigenerazione continua e fog per profondità.
- Nemici con IA base (inseguimento o orbita).
- Collisioni (proiettili vs nemici, aereo vs suolo) e particelle di esplosione.
- HUD militare con mirino, altimetro, IAS e barra salute.
