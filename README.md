# Camioneta en 3D

Juego de manejo en 3D para el navegador, hecho con three.js. No hay que instalar ni compilar nada.

## Vehículos

- IKA Gladiator 1967
- Audi A3 Sportback 2018
- Ford EcoSport
- KTM Duke 200
- QJ Motor SRK 400

## Controles

| Tecla | Acción |
| --- | --- |
| Flechas o WASD | Manejar |
| Abajo, con el auto quieto | Marcha atrás (autos y camioneta) |
| Espacio | Freno de mano (autos y camioneta) |
| Arrastrar | Mover la cámara |

En el celular se maneja con los controles de la pantalla. Con el giroscopio activado, el juego se ve en horizontal y se dobla inclinando el teléfono, con el freno a la izquierda y el acelerador a la derecha. La caja es automática y la palanca muestra la marcha. En la pestaña Imagen se cambia la calidad y se muestran los FPS.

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
- Texturas, rocas y cielo: Poly Haven (CC0)

Los nombres de marcas y modelos pertenecen a sus dueños. Este proyecto no está asociado a ninguna de ellas.
