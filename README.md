# 🦖 Dino Clicker

Juego de disparos en el navegador: **elimina dinosaurios antes de que se acabe el tiempo**, gana monedas y gástalas en poderes. Tiene 5 niveles, cada uno más difícil que el anterior.

### 🎮 [Jugar ahora](https://cliker-rekt.onrender.com)

![Dino Clicker](docs/juego.png)

**Tecnologías:** Ionic · Angular · TypeScript · SCSS · JSON · localStorage · Render

---

## Cómo se juega

1. Apunta con la mira y **haz clic en los dinosaurios** que cruzan la pantalla.
2. Cada dinosaurio eliminado te da **puntos y monedas**.
3. Supera los **5 niveles** antes de que se agote el tiempo. En cada nivel hay más dinosaurios, van más rápido y tienes menos tiempo.
4. En la **tienda** gastas las monedas en poderes.

## Niveles

| Nivel | Nombre | Tiempo | Dinosaurios |
|:---:|---|:---:|:---:|
| 1 | El despertar jurásico | 30 s | 15 |
| 2 | Peligro en la jungla | 30 s | 20 |
| 3 | El valle perdido | 25 s | 25 |
| 4 | La estampida | 25 s | 30 |
| 5 | Rey de los dinosaurios | 20 s | 35 |

## Poderes de la tienda

| Poder | Precio | Efecto |
|---|:---:|---|
| ❄️ Congelación | 100 | Detiene a todos los dinosaurios durante 5 segundos |
| 🐢 Lentitud jurásica | 200 | Reduce su velocidad un 50 % durante 10 segundos |
| ⏱️ Tiempo extra | 250 | Añade 15 segundos a la partida |
| 💰 Doble recompensa | 300 | Duplica puntos y monedas durante 15 segundos |

## Capturas

| Partida | Tienda |
|---|---|
| ![Partida](docs/juego.png) | ![Tienda](docs/tienda.png) |

## Cómo está hecho

- **Configuración del juego en JSON:** los niveles (`levels.json`), los dinosaurios (`dino.json`) y los poderes (`powers.json`) se cargan con `HttpClient`. Así, para cambiar la dificultad o añadir un poder basta con editar el JSON, sin tocar el código.
- **Las monedas y el inventario se guardan en `localStorage`**, para que no se pierdan al cerrar el navegador.
- **La tienda es un componente aparte** que se abre como modal de Ionic.
- **Los sonidos están en un servicio propio** (`services/sonidos.ts`).
- **Temporizadores** para el tiempo de la partida y la duración de cada poder.

```
src/
├── app/
│   ├── home/                # Pantalla de juego
│   ├── components/shop/     # Tienda de poderes (modal)
│   └── services/sonidos.ts  # Efectos de sonido
└── assets/
    ├── data/                # levels.json, dino.json, powers.json
    ├── img/                 # Fondos, dinosaurios, poderes
    └── sounds/
```

## Puesta en marcha en local

Necesitas **Node.js** y **npm**.

```bash
git clone https://github.com/juankei/cliker.git
cd cliker
npm install
npm start
```

Después abre <http://localhost:4200>. Si solo quieres jugar, no hace falta instalar nada: usa el enlace de **Jugar ahora**.


## Autor

**Juan Camilo Cárdenas** · [GitHub](https://github.com/juankei)
