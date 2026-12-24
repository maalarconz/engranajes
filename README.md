# Tren de engranajes

Simulador web de transmisiones (engranajes, cadenas, poleas, correas y ruedas de fricción) que funciona en el navegador, sin instalar nada.

**Demo:** https://maalarconz.github.io/engranajes/

## Qué hace

- Conecta engranajes con distinto número de dientes arrastrándolos: junto a otra rueda engranan, sobre su centro se montan en el mismo eje (trenes compuestos).
- Dibuja ruedas a mano con el modo **✎ Dibujar** (tecla D): un círculo se convierte en una rueda cuyos dientes salen de su tamaño, y si dibujas la rueda con dientes, se cuentan. Trazada junto a otra rueda queda engranada; sobre su centro, en el mismo eje.
- Añade **poleas** (definidas por su diámetro) y únelas con **correa** dibujando una silueta cerrada alrededor: la correa abierta conserva el sentido y la cruzada lo invierte (botón «Cruzar la correa» con dos poleas). Cada polea admite una sola correa; para poner otra, monta otra polea en su mismo eje. Se pueden montar poleas y engranajes en el mismo eje.
- Añade **ruedas de fricción** (lisas, con banda de goma, definidas por su diámetro): transmiten el giro por contacto con otras ruedas de fricción (no con engranajes ni poleas; para combinarlas, móntalas en el mismo eje), invierten el sentido y la velocidad depende de los diámetros. Se arrastran junto a otra rueda, se dibujan eligiendo «Fricción» en el panel o se añaden con «+ En contacto».
- Une ruedas con **cadena** dibujando una silueta cerrada alrededor de dos o más de ellas: giran en el mismo sentido y la velocidad se transmite según sus dientes (`n₂ = n₁ · Z₁ / Z₂`). Incluye el ejemplo de una bicicleta (plato 44, piñón 16). Cada engranaje admite una sola cadena; para poner otra, monta otro engranaje en su mismo eje.
- Fija la velocidad (rpm) y el sentido del engranaje motor.
- **Varios motores**: toca una rueda y pulsa «Hacer motor» («Quitar motor» lo retira). Puede haber tantos como quieras, cada uno con su velocidad y su sentido; con más de uno, el panel Motor muestra un botón por motor para elegir cuál se regula. Si dos motores están en el mismo tren tienen que girar a velocidades compatibles: el nuevo arranca a la que ya lleva su rueda y, si después no cuadran, ese tren se bloquea y un aviso dice a cuántas rpm debería ir. Los demás trenes siguen girando. En los ficheros `.json` los motores añadidos van en `extraMotors`.
- **Tornillo sin fin con motor** (panel Motor → «⚙ Tornillo sin fin con motor», o los ejemplos de tornillo sin fin): el primer elemento puede ser un tornillo sin fin visto de lado, con el motor en un extremo, que hace girar una corona tangente a él. Por cada vuelta del tornillo la corona avanza tantos dientes como entradas tenga el tornillo (1 a 4), así que `i = Z corona / entradas` (p. ej. 40 : 1 con una entrada). Puede llevar una corona a cada lado (giran en sentidos contrarios), se gira 90° desde el panel y a la corona se le pueden engranar o montar en su eje más ruedas. Es irreversible: si el motor está en otra rueda y el giro llega a la corona, el tren se bloquea. También se ve en la vista 3D.
- **Modo vehículo** (panel Motor → «Vehículo con chasis»): el motor y todo el mecanismo van montados en un chasis visto de perfil con dos neumáticos sobre el suelo. Si la transmisión llega a un neumático (correa o cadena hasta una rueda montada en su eje, un engranaje en su eje o una rueda de fricción que lo toque), el chasis avanza o retrocede a la velocidad lineal `v = n · π · D / 60`; si no llega, se queda quieto. Los dos neumáticos ruedan sobre el mismo suelo, así que el que no recibe el motor gira arrastrado por él. «Volver al inicio» devuelve el vehículo a su posición y «Motor fijo» quita el chasis y los neumáticos.
- **Obstáculos** (en modo vehículo): añade escalones, rampas, rocas y zanjas, arrástralos por el suelo y cambia su altura y anchura. El vehículo los supera o se atasca según sus prestaciones: una rueda remonta un borde si el ángulo de ataque no supera el máximo (45° con neumáticos, 62° con **orugas**, que se ponen rodeando los dos neumáticos con una cadena en el modo ✎ Dibujar, más un pequeño impulso con la velocidad), así que el escalón máximo es `h ≈ r · (1 − cos θ)`; el chasis es un sólido rígido que bascula por gravedad hasta apoyarse (nunca queda en equilibrio sobre un punto); si un obstáculo toca los bajos y la rueda motriz queda en el aire, se queda varado, las ruedas pequeñas caen en las zanjas anchas y las orugas cruzan las zanjas más cortas que ellas. El panel indica el escalón y la rampa máximos que puede subir.
- **Vista 3D** (botón «🧊 3D» o tecla V): muestra el montaje en volumen, solo para mirarlo. El mecanismo va entre dos paredes, la delantera transparente, para que se vea que cada eje necesita dos puntos de apoyo (casquillos de bronce). Con bielas, el eje sigue al otro lado de la muñequilla como en un cigüeñal. Si otra pieza le tapa el paso a un eje y se queda con un solo apoyo, se avisa.
- Calcula la velocidad y el sentido de la rueda de salida, la relación de transmisión `i` (con el desglose, p. ej. `i = (45/15) · (45/15) = 9`) y la multiplicación ideal del par.
- Anima el giro de todas las ruedas, sincronizado diente a diente, con cámara lenta ajustable.
- Detecta ruedas que chocan y trenes bloqueados (bucles con un número impar de engranes).
- Incluye ejemplos: reductora simple, tren compuesto, rueda loca, multiplicadora y triángulo bloqueado.
- Añade **etiquetas de texto** en cualquier punto del lienzo con el botón **Aa Etiqueta** (tecla T): se pueden mover, editar y borrar, y se guardan con el diseño.
- **Seleccionar, copiar y pegar varias piezas**: con la tecla **Mayúsculas** pulsada, toca todas las piezas que quieras (otra vez para quitarla) o arrastra un recuadro sobre el fondo; Ctrl+A las selecciona todas. **Ctrl+C** copia y **Ctrl+V** muestra la silueta de la copia bajo el cursor: haz clic donde la quieras (Esc cancela). Se copian también las uniones entre las piezas elegidas, sus cadenas, correas y motores. Arrastrando una pieza del grupo se mueven todas y Supr las borra. Los neumáticos del vehículo no se copian y solo puede haber un tornillo sin fin.
- Deshacer (Ctrl+Z), zoom y desplazamiento. Al abrir o refrescar la página aparece un lienzo en blanco con solo un engranaje motor.
- **Ejercicios por URL**: añade a la dirección el nombre de un fichero de la carpeta `ejercicios/` y se abre directamente, p. ej. `https://maalarconz.github.io/engranajes/?ejercicio=bicicleta` (también vale `?f=bicicleta`, `?bicicleta` o la dirección corta `https://maalarconz.github.io/engranajes/bicicleta`, que funciona gracias a `404.html`) abre `ejercicios/bicicleta.json`. Para crear un ejercicio, guarda el diseño en .json y súbelo a esa carpeta.

## Uso

Abre `index.html` en cualquier navegador moderno, o visita la demo de GitHub Pages. (Los ejercicios por URL necesitan servir la página desde un servidor web, como GitHub Pages; abriendo el fichero directamente desde el disco no se pueden leer.)

| Acción | Cómo |
|---|---|
| Engranar una rueda | Arrástrala hasta tocar el borde de otra |
| Montar en el mismo eje | Suéltala sobre el centro de otra rueda |
| Soltar una rueda engranada | Aléjala de su compañera o pulsa «Desconectar» |
| Dibujar una rueda | Pulsa «✎ Dibujar» (o D) y traza su silueta de una vuelta |
| Unir ruedas con cadena o correa | En modo dibujo, rodea dos o más engranajes (cadena) o poleas (correa) con una línea cerrada |
| Añadir o dibujar poleas o ruedas de fricción | Elige «Polea» o «Fricción» en el panel antes de añadir o dibujar |
| Poner una rueda de fricción en contacto | Arrástrala hasta tocar el borde de otra rueda |
| Moverse por el plano | Arrastra el fondo; rueda del ratón para zoom |
| Añadir una etiqueta | Pulsa «Aa Etiqueta» (o T), toca el lienzo y escribe; Intro para terminar |
| Mover o editar una etiqueta | Arrástrala; doble clic (o el panel «Etiqueta») para cambiar el texto |
| Montar el motor en un vehículo | Panel Motor → «Vehículo con chasis» y conecta la rueda motora con un neumático |
| Borrar la rueda o etiqueta seleccionada | Tecla Supr o botón «Eliminar» |

## Fórmulas

Para dos ruedas engranadas, `n₂ = −n₁ · Z₁ / Z₂` (giran en sentidos opuestos). Las ruedas en el mismo eje comparten velocidad. Con cadena, `n₂ = n₁ · Z₁ / Z₂` y el mismo sentido. Con poleas, `n₁ · D₁ = n₂ · D₂`: correa abierta, mismo sentido; correa cruzada, sentido contrario. Con ruedas de fricción, `n₂ = −n₁ · D₁ / D₂` (sentido contrario). La relación total es el producto de `Z_conducida / Z_conductora` de cada par engranado entre el motor y la salida.
