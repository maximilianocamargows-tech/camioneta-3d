# Camioneta en 3D

Juego de manejo en 3D para el navegador, hecho con three.js. No hay que instalar ni compilar nada.

## Vehículos

- IKA Gladiator 1967
- Audi A3 Sportback 2018
- Ford EcoSport
- KTM Duke 200
- QJ Motor SRK 400
- KTM Super Duke R
- Honda Twister 300

## Pistas

Al tocar Manejar se elige la pista. También se puede cambiar en plena manejada con el botón Pista. Cada una guarda su mejor vuelta.

| Pista | Largo | Cómo es |
| --- | --- | --- |
| Desierto | 430 m | Asfalto y tierra, con vado, salto y trepada |
| Autódromo | 750 m | Asfalto ancho, con pianitos, tribuna y muro de boxes |
| Montaña | 940 m | Camino que sube 24 metros, con guardarraíl |
| Rally en el bosque | 780 m | Barro entre los pinos, con dos vados y cuatro saltos |

## Controles

| Tecla | Acción |
| --- | --- |
| Flechas o WASD | Manejar |
| Abajo, con el auto quieto | Marcha atrás (autos y camioneta) |
| Espacio | Freno de mano (autos y camioneta) |
| Abajo mantenido, con la moto quieta | Retroceder con los pies |
| T | Panel de física |
| Arrastrar | Mover la cámara |

En el celular se maneja con los controles de la pantalla. Con el giroscopio activado, el juego se ve en horizontal y se dobla inclinando el teléfono, con el freno a la izquierda y el acelerador a la derecha. La caja es automática y la palanca muestra la marcha. En la pestaña Imagen se cambia la calidad y se muestran los FPS.

## Manejo

En la pestaña Manejo se elige la tracción (4x4, trasera o delantera), la ayuda de contravolante y el panel de física. Los valores y cómo afinarlos están en [FISICA.md](FISICA.md).

## Pantalla completa

Hay un interruptor en el garage y otro al manejar (tecla F en la computadora). En iPhone, si Safari no lo permite, tocá Compartir → Agregar a inicio y abrí el juego desde ese ícono.

## Clima, suciedad y daño

- En la pestaña Escena se elige día, atardecer o noche, y soleado, nublado, lluvia o nieve. De noche, con lluvia y con nieve las luces se prenden solas.
- Los vehículos se ensucian a medida que se maneja. Se limpian con el control Suciedad.
- Los choques abollan la chapa, rompen faros y vidrios y restan fuerza. El botón Reparar deja todo como nuevo.

## Probarlo en tu computadora

Abrir `index.html` con doble clic no alcanza, porque el navegador bloquea la carga de archivos locales. Hay que levantar un servidor en la carpeta del juego:

```bash
python3 -m http.server 8000
```

Después entrá a http://localhost:8000. Hace falta internet, porque three.js y las tipografías se cargan desde afuera.

## Publicarlo con GitHub Pages

En el repositorio, entrá a Settings → Pages, elegí "Deploy from a branch", la rama `main` y la carpeta `/ (root)`.

## Créditos

- Motor 3D: [three.js](https://threejs.org) (licencia MIT)
- Texturas, árboles, rocas y cielo: Poly Haven (CC0)
- Audi A3: “2017 Audi A3 Sportback” de Cashyor (CC BY 4.0), modificado
- EcoSport: “Ford ecosport 2014 lowpad” de ithaishabarcelo (CC BY 4.0), modificada
- SRK 400: basada en la Kawasaki Z250/Z300 de Ulfangz (CC BY 4.0), modificada
- Twister 300: [“Honda Twister 300”](https://sketchfab.com/3d-models/honda-twister-300-00113e0c1e724703ab14ebaaeb9aa1c5) de DevanirGrau, usada con su permiso, modificada
- Super Duke R: modelo de terceros, usado con permiso de su autor, modificado
- Casco: “Elementza Bike Helmet” de BaseOptimal (CC BY 4.0), modificado
- Mecánica de la Duke 200: [MOTOLAB](https://github.com/Tony-CORE/MOTOLAB) (MIT), modificada

El detalle y las licencias completas están en [CREDITOS.md](CREDITOS.md).

Los nombres de marcas y modelos pertenecen a sus dueños. Este proyecto no está asociado a ninguna de ellas.
