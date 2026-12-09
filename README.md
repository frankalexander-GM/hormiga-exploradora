# Hormiga Exploradora

Juego 3D para navegador, compatible con computadora y controles táctiles.

## Jugar

La versión alojada está en https://hormiga-exploradora-jardin.espacio-de-t-9923.chatgpt.site/ (puede requerir iniciar sesión con la cuenta propietaria).

Para ejecutarlo localmente, abre una terminal en esta carpeta y ejecuta:

```sh
python -m http.server 8080
```

Después abre http://localhost:8080 en el navegador. Es necesario servir juntos `index.html` y `garden-models.json`. El juego utiliza bibliotecas y fuentes externas, por lo que requiere conexión a internet.

## Controles

- Computadora: WASD o flechas para moverte, espacio para saltar, E para interactuar y B para abrir el diario.
- Celular: palanca izquierda para moverte, arrastra a la derecha para mirar y usa los botones Saltar, Interactuar y Centrar.

## La aventura

Lleva migas al hormiguero, explora colmenas y completa las tres misiones de la reina. Las recompensas permiten ampliar la despensa, abrir el jardín de raíces y decorar el hogar. El zapato y la cesta tienen interiores conectados bajo el mantel.

Las misiones, objetos encontrados y mejoras se guardan en el mismo navegador mediante almacenamiento local. Ese progreso no se sincroniza entre dispositivos ni dominios. El reto de diez migas comienza de nuevo en cada partida.

## Archivos

- `index.html`: interfaz, lógica, sonidos y mundo 3D.
- `garden-models.json`: geometrías, animaciones y texturas de los modelos.
- `CREDITS.md`: atribuciones y licencias de los recursos externos.

Los controles, misiones, guardado y diseños móviles se comprobaron en navegador con entrada táctil simulada; el rendimiento en teléfonos físicos puede variar.
