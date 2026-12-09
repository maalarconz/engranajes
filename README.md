# Tren de engranajes

Simulador web de trenes de engranajes que funciona en el navegador, sin instalar nada.

**Demo:** https://maalarconz.github.io/engranajes/

## Qué hace

- Conecta engranajes con distinto número de dientes arrastrándolos: junto a otra rueda engranan, sobre su centro se montan en el mismo eje (trenes compuestos).
- Dibuja ruedas a mano con el modo **✎ Dibujar** (tecla D): un círculo se convierte en una rueda cuyos dientes salen de su tamaño, y si dibujas la rueda con dientes, se cuentan. Trazada junto a otra rueda queda engranada; sobre su centro, en el mismo eje.
- Une ruedas con **cadena** dibujando una silueta cerrada alrededor de dos o más de ellas: giran en el mismo sentido y la velocidad se transmite según sus dientes (`n₂ = n₁ · Z₁ / Z₂`). Incluye el ejemplo de una bicicleta (plato 44, piñón 16).
- Fija la velocidad (rpm) y el sentido del engranaje motor.
- Calcula la velocidad y el sentido de la rueda de salida, la relación de transmisión `i` (con el desglose, p. ej. `i = (45/15) · (45/15) = 9`) y la multiplicación ideal del par.
- Anima el giro de todas las ruedas, sincronizado diente a diente, con cámara lenta ajustable.
- Detecta ruedas que chocan y trenes bloqueados (bucles con un número impar de engranes).
- Incluye ejemplos: reductora simple, tren compuesto, rueda loca, multiplicadora y triángulo bloqueado.
- Deshacer (Ctrl+Z), zoom, desplazamiento y guardado automático en el navegador.

## Uso

Abre `index.html` en cualquier navegador moderno, o visita la demo de GitHub Pages.

| Acción | Cómo |
|---|---|
| Engranar una rueda | Arrástrala hasta tocar el borde de otra |
| Montar en el mismo eje | Suéltala sobre el centro de otra rueda |
| Soltar una rueda engranada | Aléjala de su compañera o pulsa «Desconectar» |
| Dibujar una rueda | Pulsa «✎ Dibujar» (o D) y traza su silueta de una vuelta |
| Unir ruedas con cadena | En modo dibujo, rodea dos o más ruedas con una línea cerrada |
| Moverse por el plano | Arrastra el fondo; rueda del ratón para zoom |
| Borrar la rueda seleccionada | Tecla Supr o botón «Eliminar» |

## Fórmulas

Para dos ruedas engranadas, `n₂ = −n₁ · Z₁ / Z₂` (giran en sentidos opuestos). Las ruedas en el mismo eje comparten velocidad. Con cadena, `n₂ = n₁ · Z₁ / Z₂` y el mismo sentido. La relación total es el producto de `Z_conducida / Z_conductora` de cada par engranado entre el motor y la salida.
