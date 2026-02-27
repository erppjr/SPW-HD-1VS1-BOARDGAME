# Helion Delta 🚀

<p align="center">
  <img src="assets/cover.png" alt="Helion Delta Cover">
</p>

Un juego de estrategia sci-fi por turnos para dos jugadores en navegador (Rojo vs Verde), donde los almirantes comandan flotas, conquistan planetas y emplean cartas tácticas para exterminar a la flota rival en una galaxia con cuadrícula hexagonal.

---

## 📑 ÍNDICE

1. [Objetivo del Juego](#1-objetivo-del-juego)
2. [El Tablero y los Planetas (Economía)](#2-el-tablero-y-los-planetas-economía)
3. [Naves y Flotas](#3-naves-y-flotas)
4. [Movimiento de Flotas](#4-movimiento-de-flotas)
5. [Sistema de Combate](#5-sistema-de-combate)
6. [El Mazo Táctico (Cartas)](#6-el-mazo-táctico-cartas)
7. [Eventos Globales: Bosses y Portales](#7-eventos-globales-bosses-y-portales)
8. [Modo Desarrollador (Debug)](#8-modo-desarrollador-debug)

---

## 1. OBJETIVO DEL JUEGO 🏆

La encarnizada lucha concluye irreversiblemente cuando un jugador logra **conquistar y permanecer en la Base Natal enemiga** (`10,10` para el Rojo o `0,0` para el Verde). En ese momento se lanzará la Pantalla de Game Over, visualizando las estadísticas de combate, planetas, compras y uso de cartas.

---

## 2. EL TABLERO Y LOS PLANETAS (ECONOMÍA) 🪐

La partida se disputa en un extenso entramado hexagonal que funciona tanto de campo de vuelo como de zonas de recursos. A lo largo del mapa existen diversos planetas que generarán ganancias pasivas, sumando 💰 (monedas) al contador de cada jugador al inicio de su turno.

Existen 4 tipos de planetas conquistables:
- **Bases Inexpugnables (Natal):** Casillas `0,0` y `10,10`. Tienen tu color base, generan **1 moneda / turno** y determinan el punto de inicio desde donde debes materializar tus naves compradas.
- **Puestos de Despliegue Avanzado:** Casillas adyacentes a la base (`1,1` y `9,9`). Generan **1 moneda / turno**.
- **Planetas Terrestres (Normales/Puntos azules):** Esparcidos a los lados y en los bordes. Generan **1 moneda / turno** y pueden cambiar de propietario al pisarlos con tus flotas.
- **Nexo Central (Planeta Oro):** Ubicado exactamente en el medio `[5, 5]`. Es el principal punto de disputa y genera generosamente **2 monedas / turno**.

---

## 3. NAVES Y FLOTAS 🛸

A través del panel derecho, los jugadores utilizan sus monedas ganadas para comprar nuevas unidades. Todas las naves compradas deben materializarse sobre hexágonos de "Área Aliada Inicial" iluminados en amarillo (salvo que una carta o nave indique lo contrario).

Se permite agrupar **un máximo de 5 naves por casilla** conformando una de tus flotas.

### Catálogo de Naves:
- **Nave Ligera (Nivel 1):** `3 Monedas` | Velocidad: **2** | Fuerza Base: **2**
- **Crucero (Nivel 2):** `6 Monedas` | Velocidad: **2** | Fuerza Base: **4**
- **Acorazado (Nivel 3):** `15 Monedas` | Velocidad: **1** | Fuerza Base: **6**
  - *Habilidad Pasiva [Apoyo Táctico]:* Aporta pasivamente un modificador de **+3 de Fuerza** a cualquier combate cuerpo a cuerpo aliado que se esté librando a una distancia de 3 hexágonos o menos.
- **Titán (Nivel 4):** `20 Monedas` | Velocidad: **1** | Fuerza Base: **8**
  - *Habilidad Pasiva [Nave Nodriza]:* Sirve como base de despliegue móvil. Permite invocar naves recién compradas (siempre que sean ligeras de Nivel 1 o 2) aterrizando directamente en la casilla del propio Titán (si el jugador tiene espacio en esa flota para llegar al tope de 5).

---

## 4. MOVIMIENTO DE FLOTAS 🗺️

Haciendo clic sobre un hexágono con tus unidades, entrarás en el modo Despliegue de Ruta.

1. **La Ecuación de la Lenteza:** La agilidad máxima de una flota viene determinada por "el eslabón más débil" de esa casilla. Si agrupas veloces Naves Ligeras (Vel 2) con un lento Titán Pesado (Vel 1) y los envías como grupo cerrado en la UI, el escuadrón entero solo podrá saltar 1 casilla de distancia conjunta. 
2. **Separación Táctica:** El Panel de Movimiento permite separar naves exactas si el jugador desea avanzar la nave ligera velozmente y dejar el Titán de patrulla atrás.
3. **Cansancio de Motores:** Una vez que una nave ha ejecutado movimiento no podrá moverse de nuevo en la misma ronda, oscureciendo su icono.
4. **Colisión Asteroides:** Las casillas ocupadas por escombros/asteroides son infranqueables y no navegables, obligando a rodearlos.

---

## 5. SISTEMA DE COMBATE ⚔️

Cuando la flota activa en movimiento decide irrumpir en un hexágono perimetral ocupado por el enemigo, el juego invoca instantáneamente el **Modal de Batalla Frontal**.

1. **Fuerza Bruta Inicial:** El Panel de Batalla calculará la suma bruta de Fuerza de Tensión de ambos bandos basándose en las naves presentes en la escaramuza. A esto se le suma cualquier [Apoyo Táctico] por naves aliadas de Nivel 3 ajenas al propio hexagono pero instaladas en el perímetro cercano (Distancia 3 o menos).
2. **Uso de Cartas Reactivas:** Los jugadores tienen la oportunidad en este punto de consumir Cartas Tácticas de +Fuerza de sus propias manos ocultas para potenciar el valor y sorprender.
3. **Lanzamiento de Dados y Resolución:** Finalmente se tiran los Dados Caóticos. El juego añade el número aleatorio de D6 (`1-6`) al multiplicador de ambos. Quien tenga un monto global superior será el vencedor. La flota perdedora entera explota para siempre (a excepción de un milagro). En caso de empate no hay bajas.

### 🎲 Milagros Desesperados (Escape Salvífica al 33%)
Incluso con la completa destrucción de tu agrupación, no todo está perdido:
Cuando una escuadra falla fatalmente y debe ser ejecutada, tiene una probabilidad interna del **33% (2/6)** de evacuar los restos de una única nave y escapar.
- De darse este milagro, **1 nave aleatoria** sobrevive milagrosamente.
- El jugador derrotado entra velozmente en fase de *Escape de Emergencia* debiendo señalar en las celdas adyacentes un hexágono seguro sin enemigos en rango < 2 para asentar su nave herida a salvo, donde esperará el fin del turno.
- Este milagro también puede salvar tu vida frente a jefes pPvE territoriales.

---

## 6. EL MAZO TÁCTICO (CARTAS) 🃏

El jugador puede visitar la Tienda y comprar por **3 Monedas** cartas al azar para sumar a su mano de habilidades. Tienen un botón verde (`JUGAR`) en la interfaz de inventario. El jugador que posea copias limitadas ocultas siempre va a ganar una fuerte ventaja. Cuando un jugador adquiere una carta de la Tienda, el juego anunciará globalmente la compra pero **ocultará su nombre real**, manteniendo la niebla de guerra psíquica.

**Restricción y Purga de Cartas Límite:**
El inventario de cada almirante tiene un Límite de **6 Cartas Máximas**. A diferencia de otros juegos, el sistema te restringe es en la finalización del turno: te permite robar o almacenar más de 6 si así lo permitiera el juego, pero **es obligatorio haber vaciado o gastado cartas (botón derecho para vender por 1 plata) si superas ese límite hasta llegar a la barrera de 6** antes de poder pulsar "Terminar Turno". Un Modal te bloqueará impidiendo el salto de turno hasta cumplir la purga. Además, el propio botón de ceder turno cuenta con un **Modal de Confirmación final** que evita clics accidentales.

### Existen 5 grandres arquetipos de cartas:

**A. Mejoras de Motor (Movimiento):**
Modifican temporalmente el rango vital de una flota de cansada o fresa aportándole impulso reactivo.
- *Propulsores Ligeros* (+1 casilla)
- *Motor Hiperespacial* (+2 casillas)
- *Salto Cuántico* (+3 casillas)

**B. Modificadoras de Combate (Boosts Militares):**
Interrumpen en la Fase de Batalla desde la mano potenciando el cálculo numérico.
- *Fuego Cobertura* (+1) | *Escudos Sobrecargados* (+2) | *Misiles Perforantes* (+3) | *Rayo de Iones* (+4) | *Fusión Masiva* (+5)

**C. Explotación Económica (Monopolio de recursos):**
Se inyectan clicando en Casillas Neutrales Grises pacificadas por tus tropas. Ese planeta creará un campo minero generándote Oro adicional por las rondas que perdure la carta. Si ese planeta es robado enemigo y lo pierdes, el oponente acaparará TUS ganancias multiplicadoras por tener el control territorial de tu estructura. O te la auto-destruirá con "Sabotaje".
- *X2 Monedas Temporales* (Otorga 1r, 2r o 3r duración). *X2 Infinito* (El planeta produce +3oro vitaliciamente extra).
- *Sabotaje* (Elimina las minas de un planeta u oro del enemigo).
- *Cambiar Monedas* (Intercambia tu contador de oro actual por el total actual de tu odiado rival directo de la partida).

**D. Inteligencia y Guerra Especial:**
- *Infiltración:* Muestra los secretos de la mano enemiga en tu interfaz.
- *Despliegue Avanzado:* Rompe las reglas de Base Madre 0,0 y permite invocar en turnos a las naves nuevas de la Tienda sobre cualquier planeta territorial neutral.
- *Bloqueos 1R o 2R:* Hace clic en una tropa del jugador y coloca un 🔒 congelando sus motores e impidiendo interactuar a ellas. *Anti-bloqueo* libera todas las maldiciones de tu barco asediado.
- *(Dorada Mitica)* *Robar Nave:* Absolutamente opresivo. Si estropeas un escuadrón enemigo pero se te permite elegir 1 Nave pesada muerta... el juego se congela, resucitas al rival asesinado pero de tu lado y entra en tu escuadrón instantáneamente convertida a tus colores sin costo por hurto mecánico.
- *Flotas Gratuitas:* Las robas del mazo de nivel 1 al 4, las canjeas gratis pulsando el botón sin desembolsar 30 oros de las tiendas.
- *Kamikaze:* Exige a tu flota moverse en rigida linea recta hasta colisionar de lleno con un enemigo estallando en el acto causando muerte aleatoria según el azar (`N/6` de destruir).

---

## 7. EVENTOS GLOBALES: BOSSES Y PORTALES 🐉

El mazo esconde **3 Copias Legendarias Dorado Oscuro** únicas de invocación neutral. Estas fungen como amenazas externas sobre la que los dos jugadores han de sobrevivir.

### 💀 El Gusano Cósmico
Al comprar o robar una de estar cartas malditas (y recibir tú su compensación de oro normal para subsanarla en robo):
1. Desaparecen temporalmente las estrellas y **4 Portales Celestes Misteriosos** se anclarán en todo el perímetro simétrico de la galaxia. Estos portales llegaron para quedarse todo lo restante de juego.
2. Desde las fauces del espacio un Gusano Colosal con cabeza aparecerá cerca de la ubicación al Azar de la zona norte/sur y devorará hexágonos de la galaxia asediando toda forma de vida.
3. El gusano cobrará su propia vida. Al finalizar todos los turnos humanos, avanzará arrastrando lentamente a su cuerpo gigante conformando el cuello y generando tramos de cola con el tiempo hasta alcanzar tamaño masivo de 5 colas.

**Combate Boss y Recompensas:**
Su Fuerza destructiva son 10 putos (Cabeza) + 1 (Cuello) y +1 por cada tramo de la Cola masiva aglomerada.
Destruyelo atacándole y conseguirás Cartas de Recompensa a raudales para el jugador Asesino rompiendo tu límite de Mano Máxima del estado como premio de Rey de la Selva.
Al matarlo la pieza estelar de la amenaza te dropeará automáticamente la carta in-hallable de tienda: **🌀 Portal Jump / Salto Cuántico Supremo**:
Gracias a que sus portales permanecieron estables, aquel humano posicionado en su Portal de Zona puede utilizar este Drop Mítico para viajar su ejército hasta 10 hexágonos directamente al Nexo opuesto a la espalda del oponente en un abrir de ojos saltándose cruceros completos del Tablero de Fuego cruzado de la Galaxia Media y arrasando a un parpadeo de su base militar inexpugnable. 

---

## 8. MODO DESARROLLADOR (DEBUG) 🛠️
Facilita la verificación para testear integridades del software para futuras implementaciones:
- Colocas naves instántaneas presionando "Modo Debug".
- Te Inyectas Oro de Tienda libre y te das robos aleatorios masivos del Deck en mano para comprobar límites usando sus botones al pie de la página.
- Evocas el Evento del Boss instantáneamente o lo ejecutas de un impacto a placer con su función directa del Panel Izquierdo para comprobar los bugs del Motor JavaScript.
