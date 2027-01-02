# Pac-Man 3D 5.4.0 · Informe técnico

Eituprogamer · 2 de enero de 2027

## Cambios sobre 5.3.0

El juego conserva el laberinto, las reglas de red, los modelos 3D, el audio y el contenedor Android de la versión anterior. Se amplió la IA de los participantes de relleno. La inteligencia de los fantasmas y las rutinas de los jefes siguen siendo sistemas independientes.

El anfitrión controla los bots. Al elegir **Fill maximum**, calcula los huecos disponibles al comenzar la ronda. **Fill room** sigue disponible como alias. Si hay tres personas en Quads entran 13 bots. Si hay tres en CE Co-op entra uno. En Trios el límite es 15. El anfitrión puede ver el cálculo antes de iniciar. Una sala con bots queda fuera de la liga y las clasificaciones competitivas. Conserva XP y misiones.

| Nivel | Decisiones principales |
| --- | --- |
| LOW | Sigue rutas básicas, busca puntos y reacciona a amenazas inmediatas. |
| MEDIUM | Considera pellets, poder, enemigos vulnerables y rutas de escape. |
| HIGH | Estima movimientos, penaliza rutas con amenazas y reparte objetivos. Puede donar una vida cuando le quedan dos o más. |
| ULTRA | Combina las rutas y acciones válidas con una política neuronal local. Si el Worker falla, usa HIGH. |

El dash utiliza la rutina de desplazamiento del jugador, con comprobaciones de paredes cada 0,38 unidades como máximo. Dura 240 ms y se recarga en 10 segundos. Se vuelve a comprobar la legalidad del salto y del dash al ejecutar una decisión. Los bots solo saltan desde el suelo, incluso en Easy. Los jugadores conservan sus propias físicas.

## Jefes

La función central adventureCombat540 asigna el perfil de Adventure. En Co-op toma la dificultad que eligió el anfitrión. Boss Rush y Co-op Boss Rush consultan su propio selector. La última especificación denomina NIGHTMARE al nivel superior.

| Adventure | Combate | Velocidad de persecución | Espera entre habilidades | Aviso de ataque |
| --- | --- | ---: | ---: | ---: |
| Auto, Easy | EASY | ×0,82 | ×1,32 | 1,35 s |
| Classic, Medium | NORMAL | ×1 | ×1 | 1,00 s |
| Hard, Extreme, Pro | HARD | ×1,13 | ×0,77 | 0,80 s |
| Max, Impossible | NIGHTMARE | ×1,28 | ×0,55 | 0,60 s |

Se modifican también la recuperación tras ataques y el ritmo de los refuerzos. La vida sigue aumentando de 100 a 340 en Rush. El jefe final de Adventure conserva 350 HP. Se mantienen la neutralización en 1 HP y el remate mediante Power Pellet. Las partidas de Rush se guardan por perfil. NORMAL puede importar el guardado anterior asociado a la dificultad individual seleccionada. HARD y NIGHTMARE deshabilitan el salto en Rush. El temporizador de Adventure no se hereda en Rush.

## Entrenamiento y aprendizaje

TensorFlow.js 4.22.0 usa el backend CPU dentro de un Worker. La red densa 24 → 32 → 24 → 16 recibe el modo, objetivos disponibles, proximidad de amenazas, advertencias, fase del jefe, seguridad de la ruta, aliados y disponibilidad de habilidades. Las 16 salidas combinan un objetivo de recolección, ataque, retirada o apoyo con desplazamiento normal, salto, dash o ambos. Un filtro descarta acciones ilegales. Las rutas y objetivos candidatos se generan con reglas del juego. La IA neuronal elige entre esas alternativas.

El entrenamiento inicial se ejecutó en Node.js con TensorFlow.js. Se generaron 61.579 transiciones sintéticas en 3.200 iteraciones. Se seleccionó el modelo del paso 2.499. Su recompensa media inmediata en los 128 casos de selección pasó de −0,167 a 1,464. Los casos son sintéticos y se usaron para elegir el modelo. Este número no mide victorias en partidas reales.

- DQN con selección ε-greedy, pérdida Huber, descuento 0,78 y sincronización de red objetivo cada 40 actualizaciones.
- Hasta 512 experiencias en RAM y 64 guardadas. Como máximo un lote de predicción cada 240 ms y una actualización de pesos cada 3 segundos si hay datos suficientes.
- El anfitrión guarda los pesos, una copia de recuperación y experiencias locales aproximadamente cada 45 segundos cuando hay cambios, y solicita un guardado al finalizar o salir. Un cierre forzoso puede perder las últimas experiencias.
- El control de regresión compara el modelo con el mejor checkpoint en un banco fijo de escenarios. Los datos incompatibles se descartan. El aprendizaje puede mejorar o empeorar en partidas reales. Los pesos no se comparten con otros jugadores.

## Pruebas ejecutadas

| Prueba | Resultado y alcance |
| --- | --- |
| JavaScript | Sintaxis del módulo web, módulo Android y Worker correcta. |
| Movimiento y modos | Se ejecutaron 2.000 fotogramas simulados por versión con funciones del juego, vectores Three.js, cuatro inteligencias y diez modos. Se comprobó desplazamiento, colisiones, un desvío por peligro, dash de 8,16 unidades, recarga, bloqueo por derrota y combinación con salto. |
| Salas | Se recorrieron los cuatro ajustes de relleno con todas las cantidades legales de jugadores humanos. Se comprobaron equipos, autoridad del anfitrión y rechazo de estados antiguos. Se serializaron y aplicaron mensajes entre anfitrión e invitado simulados. |
| Combates | Se verificaron las nueve correspondencias de Adventure en individual y cooperativo, los 25 niveles de Rush en los cuatro perfiles y las cuatro Power Pellets del escenario. Se ejecutó el primer ciclo de ataque de cada combinación, el aviso de habilidad y el cálculo de las 16 zonas de peligro. |
| DQN | Se ejecutaron el modelo y el Worker en Node.js. Se observó una actualización local, recuperación al reiniciar, rechazo de versión incompatible, recuperación desde un modelo degradado y las cuatro combinaciones de movimiento. |
| Rendimiento orientativo | Un ensayo de 55 lotes de 16 decisiones en Node.js dio una mediana de 1,31 ms y un percentil 95 de 6,72 ms por lote. Incluye mensajería del Worker. No es una medición de FPS ni de Android. |
| Versión anterior | Se repitieron las pruebas automatizadas de pellets, CE, brújula, idioma, liga y mensajes MQTT simulados. |
| APK y PWA | Se validaron el ZIP, la firma APK v2 con el mismo certificado, la alineación, los tres DEX y los recursos nativos sin cambios, el Worker idéntico en ambas versiones y la presencia de 36 archivos del caché. |

## Verificaciones pendientes

Quedan pendientes una instalación y actualización en Android físico, pruebas de FPS, temperatura y batería, revisión visual WebGL, sesiones reales con HiveMQ y PeerJS, reconexión entre dispositivos y pruebas prolongadas de eficacia. La prueba de los combates cubrió ciclos de ataque y reglas, no 100 partidas completas ni una reproducción visual de las cinemáticas. El proyecto nativo original de Android no estaba disponible. Se entrega el código completo del juego con el contenedor Android compilado y sin la clave de firma.

## Integración y publicación

1. Descomprimí el paquete de código. Incluye la web lista en **dist**, los módulos de la actualización, las bases de 5.3.0, el modelo, el entrenador y las pruebas. Para regenerar los archivos ejecutá `sh verify540.sh` con Python 3.10 o superior y Node.js 20 o superior. Se probó con Node.js 24.
2. Para volver a entrenar guardá una copia del modelo y ejecutá `node ai/train.cjs 3200`. Después repetí la verificación. Si cambiás el formato de entrada o acciones, cambiá también la versión del modelo y su clave de almacenamiento.
3. Para publicar en otro alojamiento serví únicamente **dist** por HTTPS. Conservá las rutas, el Worker y la licencia. Todos los jugadores deben instalar la misma versión.
4. La APK entregada ya está firmada. Para reconstruirla consultá **ANDROID.md**. El contenedor incluye el manifiesto de 5.4.0 con código 56. Usá tu propia clave de distribución sin subirla al repositorio. Para otra versión incrementá también el código y actualizá el manifiesto.
5. Para distribuir desde GitHub revisá la actualización sobre una instalación 5.3.0 de prueba y adjuntá la APK firmada a la release APK del proyecto. La distribución en GitHub queda separada de la publicación de la web.
