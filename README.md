# Hormiga Exploradora - Cambios Realizados

## Resumen de Modificaciones

### Eliminados:
- **Mariquitas (ladybugs)**: Se eliminó completamente el sistema de mariquitas del juego
  - Código de creación procedural de mariquitas
  - Sistema de bonus de velocidad por mariquitas
  - Inteligencia artificial de mariquitas
  - Referencias a wingL, wingR, ladybugs array

### Modificados:
- **Hormiga (ant)**: Se reemplazó el diseño procedural con modelo 3D (ant.glb)
  - Eliminado: Todo el código de geometría procedural (abdomen, tórax, cabeza, mandíbulas, ojos, antenas, patas)
  - Eliminado: Variables `eyes`, `antennae`, `legs`, `jaws`
  - Eliminado: Animaciones de parpadeo de ojos y movimiento de antenas
  - Eliminado: Animación de retorno de patas (`legs.forEach`)
  - Mantenido: Anchors para accesorios (carryAnchor, hatAnchor, backAnchor, faceAnchor, capeAnchor, auraAnchor)
  - Agregado: Código para agrandar ojos del modelo 3D (1.8x)
  - El modelo 3D ant.glb (1.5MB) ahora es el diseño principal

### Archivos Principales:
- `index.html` - Archivo principal del juego con todos los cambios
- `models/ant.glb` - Modelo 3D de la hormiga
- `models/ladybug.glb` - Modelo 3D de mariquita (no usado actualmente)
- `garden-models.json` - Bundle de modelos del jardín

### Errores Corregidos:
- `blackGlossMat is not defined` - Agregada definición faltante
- `detailSphere is not defined` - Agregada definición faltante
- `eyes is not defined` - Eliminada animación de parpadeo
- `legs is not defined` - Eliminada animación de patas

## Estructura del Proyecto
```
hormiga-exploradora/
├── index.html          # Juego principal (HTML + JavaScript inline)
├── garden-models.json  # Bundle de modelos 3D
├── models/             # Modelos GLB adicionales
│   ├── ant.glb        # Modelo 3D de hormiga
│   ├── ladybug.glb    # Modelo 3D de mariquita
│   └── ...
└── README.md          # Este archivo
```

## Notas Técnicas
- El juego usa Three.js para renderizado 3D
- Los modelos se cargan desde garden-models.json (base64 encoded)
- El modelo de la hormiga se escala con `placeModel('ant', bodyVisual, { width: 2.58 })`
- Los ojos del modelo 3D se agrandan 1.8x después de la carga
