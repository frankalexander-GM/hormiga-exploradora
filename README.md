# Hormiga Exploradora

Juego 3D para navegador, compatible con computadora y controles táctiles.

## Jugar

La versión alojada está en https://hormiga-exploradora-jardin.espacio-de-t-9923.chatgpt.site/ (puede requerir iniciar sesión con la cuenta propietaria).

Para ejecutarlo localmente, abre una terminal en esta carpeta y ejecuta:

```sh
python -m http.server 8080
```

Después abre http://localhost:8080 en el navegador. Es necesario servir juntos `index.html`, `garden-models.json` y las carpetas `models/`, `textures/` y `vendor/`. El juego utiliza bibliotecas y fuentes externas, por lo que requiere conexión a internet.

## Controles

- Computadora: WASD o flechas para moverte, espacio para saltar, E para interactuar y B para abrir el diario.
- Celular: palanca izquierda para moverte, arrastra a la derecha para mirar y usa los botones Saltar, Interactuar y Centrar.

## La aventura

Lleva migas al hormiguero, explora colmenas y completa las tres misiones de la reina. Las recompensas permiten ampliar la despensa, abrir el jardín de raíces y decorar el hogar. El zapato y la cesta tienen interiores conectados bajo el mantel.

Las misiones, objetos encontrados y mejoras se guardan en el mismo navegador mediante almacenamiento local. Ese progreso no se sincroniza entre dispositivos ni dominios. El reto de diez migas comienza de nuevo en cada partida.

## Archivos

- `index.html`: interfaz, lógica, sonidos y mundo 3D.
- `garden-models.json`: geometrías, animaciones y texturas de los modelos.
- `models/`: modelos 3D con texturas, incluidos árboles y hongos.
- `textures/`: panorama del bosque y texturas del suelo.
- `vendor/`: cargadores de texturas comprimidas y del panorama.
- `CREDITS.md`: atribuciones y licencias de los recursos externos.

Los controles, misiones, guardado y diseños móviles se comprobaron en navegador con entrada táctil simulada; el rendimiento en teléfonos físicos puede variar.

## Bosque y terreno

El mapa incluye un bosque de árboles gigantes, hongos texturizados y un arroyo de curvas amplias que rodea el terreno. La cámara permanece cerca de la hormiga. Los árboles cambian de nivel de detalle según la distancia y el suelo se dibuja por sectores.

El suelo combina musgo, hojas y tierra con lomas y depresiones reales. La hormiga sigue su altura y se inclina con las pendientes. Hay seis charcos fuera de los caminos; el agua del perímetro y de los charcos impide el paso sin causar daño. Los reflejos muestran únicamente el paisaje de fondo.

## Bosque vivo y búsqueda de comida

El suelo incorpora hojas, ramitas y piedras por sectores, con un máximo de 9 llamadas de dibujo adicionales para estos detalles en calidad baja. El agua usa ondas y el panorama existente, sin reflejos que vuelvan a dibujar la escena. Hay un estanque alargado para la rana y troncos caídos que se pueden pisar.

La vegetación y los insectos pequeños tienen el doble de tamaño; la hormiga mide el 78 % de su tamaño anterior. Los árboles del mapa son un 30 % más altos y tienen mayor anchura. Cerca de un tronco, pulsa Saltar (Shift o botón móvil) para agarrarte. Adelante/atrás sube/baja, los lados rodean el tronco, y Saltar de nuevo suelta el agarre. Caminar contra un árbol no activa la escalada.

Las mariposas vuelan y descansan; las abejas viajan entre flores y nido; las avispas patrullan y avisan antes de atacar de cerca. La araña pasea, persigue al acercarse y abandona la persecución a distancia. Se conserva la inmunidad de la exploración libre.

La comida del mapa son mangos caídos bajo un arbusto en el bosque oriental, lejos del hormiguero. Se recogen y entregan con el control habitual. El reto conserva la meta de 10 entregas y dispone de más tiempo para el recorrido. La recompensa del avispero es resina protectora, no comida adicional.

Las montañas del bosque alcanzan cerca de 18 unidades de altura, conservando despejados los caminos y las entradas. El césped corto y las plantas próximas se doblan al paso de la hormiga y recuperan su posición. En calidad baja, el césped añade como máximo dos dibujos por fotograma y no usa una simulación individual por hoja.

La escalada incorpora una transición al agarrarse y al soltarse. El cuerpo mira hacia el movimiento al rodear el tronco; al invertir la dirección, primero gira. La protección al bajar ya no provoca parpadeo.

## Fauna terrestre y plantas

Ocho caracoles pasean lentamente y dejan rastros húmedos que desaparecen en unos 26 segundos. Se refugian ante los depredadores y los ataques cercanos. Sin comida en las patas, usa E o «Tocar» junto a uno para ver cómo se recoge; vuelve a salir después de unos segundos. Los rastros usan un conjunto fijo de 192 segmentos reutilizados.

Las mariquitas caminan, se detienen en plantas y escapan volando ante la araña o el escarabajo; conservan su bonificación de velocidad. La rana alterna el nado con saltos animados hasta la orilla y de regreso al agua. La mantis acecha lentamente, mira hacia la hormiga y conserva el aviso previo a su ataque. La velocidad de cada especie se ajusta al tamaño del mundo; la hormiga pasa a 8,5 unidades por segundo. Las mariposas conservan su vuelo, sus descansos y su velocidad.

Los dientes de león tienen semillas radiales finas y hojas dentadas. Los troncos caídos son más largos y gruesos, con siete hongos laterales por tronco. Las plantas carnívoras incorporan lóbulos con nervaduras, bordes verdes, cilios y trampas jóvenes; las dos hojas se cierran al atacar.
