# Helion Delta 🚀

<p align="center">
  <img src="assets/cover.png" alt="Helion Delta Cover">
</p>

## Descripción del Proyecto

**Helion Delta** es un juego de estrategia de ciencia ficción por turnos para dos jugadores (Rojo vs Verde), diseñado para jugarse directamente en el navegador web. En este juego, cada jugador toma el rol de un estratega al mando de una flota espacial. El objetivo principal es la conquista y gestión de recursos a lo largo de una galaxia estructurada en un tablero de cuadrícula hexagonal. 

Los jugadores deberán gestionar su economía reclamando planetas, adquirir tropas y naves, y utilizar de manera astuta un sistema de cartas tácticas ocultas para superar al rival en el campo de batalla y asegurar la victoria.

## Características Principales

- **Gestión Económica:** Conquista planetas y nexos centrales para generar ingresos moneda a moneda por cada turno transcurrido.
- **Creación de Flotas Asteroidales:** Adquiere y despliega diferentes tipos de naves, desde veloces cazas ligeros hasta imponentes titanes, cada uno con atributos y habilidades pasivas únicas.
- **Sistema de Combate Táctico:** Un modelo de resolución de batallas basado en fuerza bruta temporal, potenciado por el despliegue de cartas tácticas, unidades de apoyo lejano y un modificador de dados aleatorio para decidir el resultado de la escaramuza.
- **Mazo Táctico Modular:** Compra cartas sorpresa para alterar el flujo de la partida, aplicar mejoras temporales a tus tropas, sabotear la economía enemiga o realizar maniobras de inteligencia.
- **Eventos Globales (PvE):** Sobrevive a amenazas externas y neutrales (como Jefes controlados por el sistema) que surgirán para asediar el tablero, ofreciendo poderosas recompensas a quienes logren derrotarlos.

---

## Reglas del Juego

### 1. Objetivo Principal 🏆
La victoria se consigue de forma inmediata cuando un jugador logra **conquistar la Base Natal del enemigo** (casilla `10,10` para el jugador Rojo o `0,0` para el jugador Verde) logrando irrumpir y mantener sus naves en esa posición principal.

### 2. Economía y Planetas 🪐
El tablero cuenta con casillas que otorgan ventajas económicas y monedas (🪙) pasivas al inicio del turno del jugador que mantiene su control territorial:
- **Base Natal:** Genera 1 moneda por turno y es el punto de reaparición nativo invariable.
- **Puestos Avanzados / Planetas Múltiples:** Generan 1 moneda por turno tras ser conquistados (pasando flotas por encima para cambiar su color y propietario).
- **Nexo Central (Centro del mapa):** Localizado en la zona central, genera 2 monedas por turno, constituyendo un punto conflictivo vital económico a gobernar.

### 3. Acciones del Turno ⏱️
Durante tu turno activo, dispones de libertad para repartir o combinar las siguientes decisiones:
1. **Comprar Unidades:** Invierte tus recursos desde la tienda para reclutar unidades nuevas. Las nuevas compras aparecen en la "Zona Aliada" inicial o directamente sobre naves con habilidades especiales de Base Móvil. Se pueden acumular hasta un límite normativo de **5 naves de la misma flota** en cada única casilla hexagonal.
2. **Mover Flotas:** Selecciona un escuadrón y elige el destino hasta donde la unidad más lenta de ese grupo te permita viajar. (Una vez validado el desplazamiento de unas naves estas pasarán a un estado de inactividad que marca su fatiga hasta la ronda siguiente).
3. **Atacar Escuadras:** Dirige tus unidades interactivas hacia casillas ya invadidas por flotas del oponente o criaturas enemigas para desencadenar el Panel de Combate frontal.
4. **Adquirir y Activar Cartas:** Compra cartas a ciegas por `3 Monedas` y utilízalas para obtener ventaja asimétrica en momentos sorpresivos. Al acabar tu turno, estás sujeto a la restricción formal de vaciar tu mano si tienes más de **6 cartas acumuladas**.

### 4. Resolución de Combates ⚔️
Cuando dos unidades armadas colisionan, el juego procesa el combate a través de una interfaz dedicada:
- Se evalúa la **Fuerza Bruta Inicial** obtenida de sumar el poderío de todas las naves aglomeradas en los respectivos hexágonos de la pelea.
- Se contabilizan los **Apoyos Tácticos**: la fuerza prestada por habilidades pasivas de naves aliadas estáticas adyacentes a la escena (a distancia prudencial de 3 hexágonos o menos de la guerra).
- Fase de **Cartas Reactivas**: Los jugadores pueden consumir efectos de mano ocultos para aumentar drásticamente su letalidad en ese turno instantáneo.
- **Tirada de Sistema**: Se lanza un dado virtual (dado 6, de 1 a 6 puntos) al total de la fuerza de cada bando.
- **Veredicto:** El multiplicador más alto arrasa y destruye la flota por completo de quien tenga menos puntuación global, desapareciendo la tropa perdedora, salvo la aparición especial y eventual de la habilidad curativa un % menor de evacuar la nave al milagro a casillas anexas al combate. (En caso de empate final, no existen penalizaciones para nadie y ambos conviven y retroceden sin daños).

### 5. Unidades Espaciales 🛸
- **Nave Ligera (Nivel 1):** Coste 3 | Movimiento 2 | Fuerza 2
- **Crucero de Batalla (Nivel 2):** Coste 6 | Movimiento 2 | Fuerza 4
- **Acorazado Estelar (Nivel 3):** Coste 15 | Movimiento 1 | Fuerza 6 | *Habilidad:* +3 de Fuerza a batallas cercanas (distancia ≤ 3 hexágonos).
- **Titán Nodriza (Nivel 4):** Coste 20 | Movimiento 1 | Fuerza 8 | *Habilidad:* Sirve como zona de aterrizaje móvil capaz de materializar nuevas naves que compres sobre este vehículo sin pasar por el origen inicial del mapa.

### 6. Cartas Tácticas 🃏
El mazo global contiene múltiples arquetipos que pueden favorecerte drásticamente durante un duelo y que el rival ignorará porque tu compra es privada a la vista, incluyendo:
- Mejoras de Movimiento Temporal.
- Interrupciones de Combate Táctico de +1 a +5 puntos críticos.
- Explotaciones de Mono-economía alteradoras del planeta.
- Guerra e Inteligencia de espionaje o limitación inmovilizante rival.

### 7. Bosses (Eventos Globales) 🐉
Existen cartas en el ecosistema, como por ejemplo las anomalías del "Gusano Cósmico", capaces de sumir al mapa en altercados universales que perturban áreas del juego (ej. devorando zonas jugables). Derrotar a estos elementos compartidos se convierte en una vía alterna de conseguir Cartas Míticas y superar la regla del máximo de cartas por turno que posee cada Almirante por defecto, volviéndote una entidad militar abismal.

---
*Para fines técnicos e investigación del código existe un **Modo Desarrollador (Debug)** escondido para alterar monedas o despliegues libres instantáneos para testeo de bugs.*
