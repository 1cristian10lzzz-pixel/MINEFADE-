# Minefade 1.2 — estabilidad del streaming de chunks

## Cambio implementado

La generación asíncrona de terreno ahora utiliza una época de solicitud (generationEpoch).

Cuando el jugador cambia de chunk y el motor solicita una nueva ventana de terreno:
1. Se incrementa la época activa.
2. Los trabajos de la ventana anterior pueden terminar sin bloquear ni cancelarse de forma insegura.
3. Sus resultados se descartan si pertenecen a una época antigua.
4. Los trabajos nuevos solo consideran duplicados los trabajos que pertenecen a la época actual.
5. El camino de espera síncrona aplica la misma regla, para que una carga/guardado no reintroduzca resultados obsoletos.

Esto evita que una exploración rápida inserte chunks que ya no pertenecen a la solicitud vigente y evita que un trabajo viejo impida volver a encolar el mismo chunk para la nueva ventana.

## Archivos modificados

- app/src/main/cpp/world/VoxelWorld.h: añade la época a cada trabajo y mantiene la época vigente del mundo.
- app/src/main/cpp/world/VoxelWorld.cpp: invalida solicitudes antiguas y descarta sus resultados tanto en PumpChunkGeneration como en WaitForChunkGeneration.

## Pruebas de regresión que deben ejecutarse

- Solicitar terreno alrededor de A y cambiar rápidamente a B antes de que terminen los workers de A.
- Verificar que ningún resultado de A fuera de la ventana vigente se inserta después del cambio.
- Verificar que un chunk solicitado por la nueva época no se pierde por un trabajo antiguo con la misma coordenada.
- Verificar que WaitForChunkGeneration descarta resultados antiguos y completa la cola vigente.
- Repetir con radio 0, radio máximo y coordenadas negativas.
- Verificar que el terreno determinista y los archivos de mundo anteriores siguen cargando igual.

## Estado de verificación

El cambio está confirmado en el código del repositorio. No se declara compilación Android, ejecución de pruebas nativas ni prueba en teléfono hasta que una ejecución de CI y una prueba física lo confirmen.

## Siguientes mejoras prioritarias

1. Añadir pruebas nativas de generación concurrente y cambio rápido de región.
2. Evitar reconstruir y subir toda la malla mundial por cada bloque roto/colocado; introducir mallas por chunk con invalidación local y de vecinos.
3. Añadir límites y descarga de chunks lejanos con persistencia segura.
4. Separar generación de terreno, decoración y malla en colas con presupuesto por frame.
5. Corregir geometrías y colisiones de bloques orientables antes de ampliar el catálogo.
6. Completar IA, combate, entidades persistentes, recetas, cofres, clima y fluidos.
7. Verificar el APK en dispositivos ARM64 y ARMv7, incluidos controladores gráficos Mali.

La actualización conserva la base del repositorio antiguo. No incorpora código del repositorio Minefade 2.0.