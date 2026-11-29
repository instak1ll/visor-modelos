# Visor de modelos 3D

Visor web autocontenido para abrir modelos 3D arrastrándolos a la ventana. No necesita servidor ni instalación.

## Formatos

`.gltf` · `.glb` · `.obj` · `.stl` · `.ply` · `.js` (modelos construidos por código con Three.js)

## Uso

- Abre `index.html` o la versión publicada.
- Arrastra un modelo a la ventana, o pulsa para elegir un archivo.
- Arrastrar: girar. Rueda: zoom. Doble clic: centrar.
- Panel: centrar la vista, animar o repetir, aristas on/off, fondo claro u oscuro, quitar todos.

## Qué incluye

Three.js r187, OrbitControls, GLTFLoader, OBJLoader, STLLoader, PLYLoader, MTLLoader, DRACOLoader, MeshoptDecoder y RoomEnvironment, empaquetados dentro del propio `index.html`. El visor no descarga nada de la red para arrancar.

## Modelos de serie

`modelos.json` es el manifiesto opcional de modelos que se sirven junto al visor. Por defecto está vacío: los modelos se cargan arrastrándolos o eligiéndolos desde el disco del visitante.
