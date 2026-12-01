# Animaciones del instructivo

Archivos GLB que usa el instructivo, tal como se publican. Los originales de Blender no se modifican;
estas son copias con las correcciones aplicadas por las herramientas de `ilustraciones/`:

- `femur_limpio.py`: fémur con superficie continua y diáfisis con contornos suaves.
- `ajustar_animaciones.py`: el instrumental conserva el recorrido que se animó en Blender; es el hueso el que se
  acomoda a él (grupo Anatomia de cada escena): la punta del trocánter mayor (su parte más alta) queda en el punto
  de entrada, el hueso se agranda 5 % y se gira ~6,7° para que el canal siga al pin guía. El pin llega a 250 mm
  desde la superficie (1 cm más que el clavo de Φ9,4 × 240 mm), el protector se apoya sobre el hueso y la broca
  canulada de Φ16,5 mm baja hasta que su tope toca la camisa. `femur_limpio.py` tapa el orificio que traía el
  modelo en el lugar anterior.

Cada archivo lleva el número del paso del instructivo en el que se ve (etapa.subpaso). Se abren con cualquier visor de GLB, por ejemplo https://gltf-viewer.donmccurdy.com/.

| Paso | Archivo |
|---|---|
| 4.1 | Paso 4.1 - Entregar el punzón canulado.glb |
| 4.2 | Paso 4.2 - Montar y entregar el pin guía roscado.glb |
| 4.3 | Paso 4.3 - Retirar el mango y entregar el protector de tejidos.glb |
| 4.4 | Paso 4.4 - Montar y entregar la broca canulada para el fresado proximal.glb |
| 4.5 | Paso 4.5 - Montar y entregar escariador flexible en el perforador.glb |
| 5.1 y 5.2 | Paso 5.1 y 5.2 - Fijar el clavo en el mango e introducirlo.glb |
| 5.3 | Paso 5.3 - Colocar el impactor.glb |
| 5.4 | Paso 5.4 - Entregar el martillo.glb |
| 5.5 | Paso 5.5 - Retirar el impactor y recibir las piezas.glb |
| 6.1 | Paso 6.1 - Instalar y fijar el brazo de soporte.glb |
| 6.2 | Paso 6.2 - Armar y pasar el conjunto de guías.glb |
| 6.3 | Paso 6.3 - Retirar el trocar, montar el pin guía roscado y asistir la perforación.glb |
| 6.4 | Paso 6.4 - Entregar el medidor de profundidad.glb |
| 6.5 | Paso 6.5 - Entregar la broca para la cortical proximal.glb |
| 6.6 | Paso 6.6 - Montar la broca canulada con tope y perforar hasta el limitador.glb |
| 6.7 y 6.8 | Paso 6.7 y 6.8 - Acoplar la hoja al impactador e introducirla con el martillo.glb |
| 6.9 | Paso 6.9 - Recibir el instrumental proximal.glb |
| 7.1 | Paso 7.1 - Fijar el brazo de puntería distal.glb |
| 7.2 | Paso 7.2 - Pasar las guías de bloqueo distal.glb |
| 7.3 | Paso 7.3 - Entregar el pin guía y la broca de Φ4 mm.glb |
| 7.4 | Paso 7.4 - Ajustar el tope de la broca.glb |
| 7.5 | Paso 7.5 - Asistir la perforación de la cortical opuesta.glb |
| 7.6 | Paso 7.6 - Entregar el medidor de profundidad.glb |
| 7.7 | Paso 7.7 - Entregar el tornillo de bloqueo distal.glb |
| 7.8 | Paso 7.8 - Preparar el segundo tornillo si el bloqueo es estático.glb |
| 8.1 | Paso 8.1 - Recibir el instrumental no implantable.glb |
| 8.2 | Paso 8.2 - Preparar el tapón indicado.glb |
| 8.3 | Paso 8.3 - Montar y entregar el tapón.glb |

Bloqueo proximal: para que el pin guía vaya por el centro de la cabeza sin que las piezas se atraviesen, se conserva el ángulo del instrumental (CCD 130°) y `ajustar_animaciones.py` baja 25 mm el orificio de la hoja en el clavo (la parte proximal gruesa queda más larga; se aplica en todos los pasos desde el 5.1) y alarga 25 mm el tramo recto del brazo de soporte. Las guías, el perforador y el pin bajan lo mismo, sin girar.

`aligerar.py` promedia los puntos de cada pieza completa (no por partes) para que no queden rendijas entre las partes en que Blender divide las piezas grandes.

Desde el paso 5.5 no se muestran las marcas del hueso trabajado en la etapa del canal medular (hueco del abridor, túnel de la broca de Φ16,5 y canal escariado): `ilustraciones/quitar_marcas.py` se las quita a cada archivo de esos pasos después de prepararlo.
