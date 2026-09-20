Welcome to the Projectvideojuego wiki!
# Batería de Pruebas — Tato: El Horizonte de Eventos

**Tarea Integradora 5 — GA5-220501087-AA1-EV01**
**Fecha:** Septiembre 2026
**Aprendiz:** Michael Alexander Letrado Marin — Ficha 3336515

## Mecánicas nuevas integradas

| Mecánica | Conectada a UI | Script |
|---|---|---|
| Sistema de Vida (HP) | ✅ Sí — barra de vida en pantalla | `TatoHealth2D.cs` + `TatoHUD.cs` |
| Sistema de Checkpoints | No | `CheckpointSystem2D.cs` |
| Zona de Caída (Fall Death) | No | `FallDeathZone2D.cs` |

---

## Tabla de batería de pruebas

| No. Prueba | Elemento | Acción del Jugador | Comportamiento Esperado | Comportamiento No Esperado | Observaciones |
|---|---|---|---|---|---|
| 1 | Sistema de Vida (HUD) | El jugador recibe daño de un enemigo o trampa | La barra de vida en el HUD disminuye proporcionalmente al daño recibido, cambiando de color (verde→ámbar→rojo) | La barra de vida no se actualiza, se congela, o el color no cambia en los umbrales correctos | |
| 2 | Sistema de Vida (HUD) | El jugador recibe daño consecutivo muy rápido (mismo golpe, varios frames) | El sistema de invencibilidad temporal evita perder vida dos veces por el mismo impacto | El jugador pierde vida múltiples veces por un solo golpe, o queda invencible permanentemente | |
| 3 | Sistema de Vida (HUD) | La vida del jugador llega a 0 | Tato reaparece en el último checkpoint activado, con la vida restaurada al máximo | El juego se congela, el personaje desaparece sin reaparecer, o revive con vida en 0 | |
| 4 | Checkpoints | El jugador toca un punto de guardado por primera vez | El checkpoint se activa y queda registrado como punto de reaparición más reciente | El checkpoint no se activa, o se activa uno anterior por error | |
| 5 | Checkpoints | El jugador avanza y activa un segundo checkpoint más adelante | El sistema actualiza el checkpoint activo al más reciente | El jugador reaparece en un checkpoint anterior en vez del más reciente | |
| 6 | Zona de Caída | El jugador cae fuera de las plataformas del nivel | Tato recibe daño letal y reaparece automáticamente en el último checkpoint | El jugador sigue cayendo indefinidamente o aparece la pantalla azul de fondo vacío | |
| 7 | HUD — Entropía | El nivel de entropía sube con el tiempo o al recibir daño | La barra de entropía en el HUD crece y cambia de color según el nivel (orden→caos→máximo) | La barra no refleja el valor real de la variable `nivelEntropiaActual` | |

---

## Notas de la sesión de validación

_(Esta sección se completa después de las pruebas con los 5 jugadores — Pensando en Voz Alta)_

- Jugador 1:
- Jugador 2:
- Jugador 3:
- Jugador 4:
- Jugador 5:

## Ajustes derivados de la validación

_(Se documenta aquí cada corrección aplicada tras los hallazgos)_
