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


<html>
<body>
<!--StartFragment--><html><head></head><body><h2><span>Actualización de pruebas técnicas del 18 de octubre de 2026</span></h2><p><span>Estas verificaciones fueron realizadas por el desarrollador en Unity y en un nuevo ejecutable de Windows. No corresponden a las sesiones de pensando en voz alta con cinco jugadores, que siguen pendientes.</span></p><h3><span>Resultados registrados</span></h3>
Prueba | Resultado observado | Estado
-- | -- | --
Salto desde el suelo | Después de ajustar GroundCheck, Tato salta con una sola pulsación de Espacio. Comprobado en Unity y en el nuevo ejecutable. | Aprobado en la prueba técnica
Vida y HUD | Se incorporó ZonaDano_Prueba con DamageZone2D y daño de 25 por entrada. Al tocarla, la vida disminuye y la barra se actualiza. | Aprobado en la prueba técnica
Color de la barra de vida | Al salir de la zona, esperar dos segundos y volver a entrar, la vida disminuye nuevamente y la barra cambia a ámbar al llegar a 50 de vida. | Aprobado en la prueba técnica
Caída y reaparición | Después de retirar el componente faltante de CheckpointManager, se comprobó la reaparición en el checkpoint al caer al vacío, tanto en Unity como en el nuevo ejecutable. | Aprobado en la prueba técnica
Invencibilidad ante contactos rápidos | La prueba de daño con dos segundos de separación no comprueba el bloqueo de golpes durante el intervalo de invencibilidad. | Pendiente de prueba específica
Segundo checkpoint | No se ha documentado una prueba de actualización entre dos checkpoints. | Pendiente
Entropía | No se ha registrado una comprobación específica de sus valores y umbrales de color. | Pendiente de documentación

<h3><span>SAL01 — Respuesta irregular del salto</span></h3><p><strong><span>Hallazgo:</span></strong><span> Tato requería varias pulsaciones de Espacio y, en ocasiones, combinarlo con las flechas para saltar.</span></p><p><strong><span>Ajuste:</span></strong><span> se cambió la posición local de GroundCheck de X = 0, Y = 0.05, Z = 0 a X = 0.14, Y = -0.36, Z = 0, ubicándolo aproximadamente en la base del CapsuleCollider2D. Se conservaron el radio y la fuerza de salto.</span></p><p><strong><span>Verificación:</span></strong><span> el desarrollador confirmó la respuesta al primer intento en Unity y en el nuevo ejecutable.</span></p><p><strong><span>Estado:</span></strong><span> corregido y verificado. Incidencia SAL01 registrada en Done, con capturas del antes y después.</span></p><h3><span>CHK01 — Componente faltante en CheckpointManager</span></h3><p><strong><span>Hallazgo:</span></strong><span> CheckpointManager contenía un componente Missing (Mono Script), además del componente Checkpoint System 2D configurado. No se confirmó un fallo de reaparición causado por esa referencia faltante.</span></p><p><strong><span>Ajuste:</span></strong><span> se eliminó únicamente el componente faltante, conservando el sistema de checkpoints y su referencia a Checkpoint_1.</span></p><p><strong><span>Verificación:</span></strong><span> el desarrollador confirmó la reaparición al caer al vacío en Unity y en un nuevo ejecutable generado después del ajuste.</span></p><p><strong><span>Estado:</span></strong><span> ajuste realizado y funcionamiento comprobado. Incidencia CHK01 registrada en Done, con capturas del antes y después.</span></p><h3><span>Gestión en Kanban</span></h3><p><span>Tablero: </span><a href="https://github.com/users/maicolletrado-dotcom/projects/2"><span>Tato — TI5 Validación y ajustes</span></a></p><ul><li><p><strong><span>Done:</span></strong><span> SAL01 y CHK01.</span></p></li><li><p><strong><span>Todo:</span></strong><span> UX01 — Realizar y grabar pruebas con cinco jugadores.</span></p></li></ul><h3><span>Validación con jugadores pendiente</span></h3><p><span>No se han realizado las cinco sesiones grabadas. Se prevé utilizar el mismo ejecutable para todos los participantes y grabar al menos diez minutos por persona, con rostro, pantalla y voz, aplicando la técnica de pensando en voz alta.</span></p><p><span>Los resultados de esas sesiones y sus posibles ajustes se incorporarán después de ejecutarlas. Se consultará al instructor sobre su entrega posterior; todavía no se dispone de una autorización que modifique este requisito.</span></p></body></html><!--EndFragment-->
</body>
</html>## Actualización de pruebas técnicas del 18 de octubre de 2026

Estas verificaciones fueron realizadas por el desarrollador en Unity y en un nuevo ejecutable de Windows. No corresponden a las sesiones de pensando en voz alta con cinco jugadores, que siguen pendientes.

### Resultados registrados

| Prueba | Resultado observado | Estado |
|---|---|---|
| Salto desde el suelo | Después de ajustar GroundCheck, Tato salta con una sola pulsación de Espacio. Comprobado en Unity y en el nuevo ejecutable. | Aprobado en la prueba técnica |
| Vida y HUD | Se incorporó ZonaDano_Prueba con DamageZone2D y daño de 25 por entrada. Al tocarla, la vida disminuye y la barra se actualiza. | Aprobado en la prueba técnica |
| Color de la barra de vida | Al salir de la zona, esperar dos segundos y volver a entrar, la vida disminuye nuevamente y la barra cambia a ámbar al llegar a 50 de vida. | Aprobado en la prueba técnica |
| Caída y reaparición | Después de retirar el componente faltante de CheckpointManager, se comprobó la reaparición en el checkpoint al caer al vacío, tanto en Unity como en el nuevo ejecutable. | Aprobado en la prueba técnica |
| Invencibilidad ante contactos rápidos | La prueba de daño con dos segundos de separación no comprueba el bloqueo de golpes durante el intervalo de invencibilidad. | Pendiente de prueba específica |
| Segundo checkpoint | No se ha documentado una prueba de actualización entre dos checkpoints. | Pendiente |
| Entropía | No se ha registrado una comprobación específica de sus valores y umbrales de color. | Pendiente de documentación |

### SAL01 — Respuesta irregular del salto

**Hallazgo:** Tato requería varias pulsaciones de Espacio y, en ocasiones, combinarlo con las flechas para saltar.

**Ajuste:** se cambió la posición local de GroundCheck de X = 0, Y = 0.05, Z = 0 a X = 0.14, Y = -0.36, Z = 0, ubicándolo aproximadamente en la base del CapsuleCollider2D. Se conservaron el radio y la fuerza de salto.

**Verificación:** el desarrollador confirmó la respuesta al primer intento en Unity y en el nuevo ejecutable.

**Estado:** corregido y verificado. Incidencia SAL01 registrada en Done, con capturas del antes y después.

### CHK01 — Componente faltante en CheckpointManager

**Hallazgo:** CheckpointManager contenía un componente Missing (Mono Script), además del componente Checkpoint System 2D configurado. No se confirmó un fallo de reaparición causado por esa referencia faltante.

**Ajuste:** se eliminó únicamente el componente faltante, conservando el sistema de checkpoints y su referencia a Checkpoint_1.

**Verificación:** el desarrollador confirmó la reaparición al caer al vacío en Unity y en un nuevo ejecutable generado después del ajuste.

**Estado:** ajuste realizado y funcionamiento comprobado. Incidencia CHK01 registrada en Done, con capturas del antes y después.

### Gestión en Kanban

Tablero: [[Tato — TI5 Validación y ajustes](https://github.com/users/maicolletrado-dotcom/projects/2)](https://github.com/users/maicolletrado-dotcom/projects/2)

- **Done:** SAL01 y CHK01.
- **Todo:** UX01 — Realizar y grabar pruebas con cinco jugadores.

### Validación con jugadores pendiente

No se han realizado las cinco sesiones grabadas. Se prevé utilizar el mismo ejecutable para todos los participantes y grabar al menos diez minutos por persona, con rostro, pantalla y voz, aplicando la técnica de pensando en voz alta.

Los resultados de esas sesiones y sus posibles ajustes se incorporarán después de ejecutarlas. Se consultará al instructor sobre su entrega posterior; todavía no se dispone de una autorización que modifique este requisito.
