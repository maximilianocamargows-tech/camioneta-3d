# Física de manejo

El código está en `index.html`, en la sección **FÍSICA DE MANEJO**. Todos los valores se cambian en tres tablas: `FIS` (general), `SUELO` (por piso) y `MAN` (por vehículo).

## Valores iniciales: auto de rally 4x4 en tierra o ripio

| Parámetro | Valor | Qué hace |
| --- | --- | --- |
| `FIS.agarre` | 1.24 | Agarre general de todos los pisos |
| `SUELO.ripio.mu` | 0.90 | Agarre del ripio |
| `SUELO.ripio.py` | 0.25 | Cuánto se puede cruzar antes de perder agarre |
| `SUELO.ripio.cae` | 0.90 | Agarre que queda deslizando a fondo |
| `MAN.del` | 0.28 | Parte de la fuerza que va adelante |
| `MAN.btra` | 0.80 | Bloqueo del diferencial trasero |
| `MAN.dur` | 0.85 | Dureza de la suspensión |
| `MAN.ct` | 0.08 | Control de tracción |
| `FIS.dirEntra` | 4.2 | Rapidez de la dirección |
| `FIS.manoInercia` | 0.55 | Cuánto frena el freno de mano (menos = conserva velocidad) |
| `FIS.contra` | 0.62 | Contravolante automático con la ayuda al 100 % |

## Qué tocar

| Si se siente… | Cambiá | Hacia |
| --- | --- | --- |
| Muy resbaladizo | `FIS.agarre` | 1.35 |
| | `MAN.ct` | 0.30 |
| | `cae` del piso | 0.95 |
| Muy pegado al piso | `FIS.agarre` | 1.10 |
| | `MAN.del` | 0.20 |
| | `MAN.btra` | 0.95 |
| Lento para responder | `FIS.dirEntra` | 6 |
| | `FIS.dirMargen` | 1.5 |
| | `MAN.dur` | 1.10 |
| Hace trompos | `FIS.trompo` | 4 |
| | Ayuda de contravolante | 100 % |
| Se va de trompa | `FIS.repFreno` | 0.55 |
| | `MAN.del` | 0.20 |
| Se inclina demasiado | `MAN.bar` y `MAN.barT` | 0.50 |
| Rebota | `FIS.rebote` | 0.80 |
| El freno de mano lo para | `FIS.manoInercia` | 0.40 |

## Panel de física

Se prende en la pestaña **Manejo** o con la tecla **T** al manejar. Muestra el ángulo de derrape y, en cada rueda, la carga, el empuje, el agarre lateral y el porcentaje de uso. Más de 100 % quiere decir que esa rueda desliza.

Las líneas: blanco es la carga, verde el empuje o el frenado, rojo el agarre lateral y amarillo la dirección real del auto.
