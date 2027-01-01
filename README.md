# GymIA – PWA para iPhone

## Qué incluye
- Inicio y rutinas de fuerza iniciales.
- Registro de series, peso, repeticiones y series completadas.
- Historial de entrenamientos.
- Panel de demostración animada con avatar anatómico 3D esquemático y pautas de técnica por ejercicio.
- Registro de peso, cintura, pecho y cadera.
- Guardado local en el navegador mediante localStorage.
- Manifest y service worker para instalación y uso offline.

## Publicación gratuita para instalar en iPhone
La instalación PWA en iPhone requiere una URL HTTPS. Una opción gratuita es GitHub Pages:
1. Crea una cuenta en GitHub si no tienes.
2. Crea un repositorio público llamado `gymia`.
3. Sube el contenido de esta carpeta a la raíz del repositorio.
4. En Settings > Pages, activa la publicación desde la rama `main` y carpeta `/ (root)`.
5. Abre la URL HTTPS que GitHub Pages te indique en Safari en el iPhone.
6. Pulsa Compartir > Añadir a pantalla de inicio.

## Importante
Los datos se guardan en el almacenamiento local de Safari/app. Si borras los datos del sitio o desinstalas/limpias el navegador, puedes perderlos. Esta primera versión no tiene sincronización ni exportación de copia de seguridad todavía. Añadiremos exportación/importación antes de considerarla una versión estable.

## Nota sobre las demostraciones 3D
La primera integración utiliza un avatar anatómico estilizado construido con CSS 3D y animaciones esquemáticas por patrón de movimiento. No es una simulación biomecánica ni un vídeo médico realista; sirve como guía visual inicial. Una fase posterior puede sustituirlo por modelos 3D articulados y animaciones de mayor fidelidad.


## GymIA 2.1 – mejoras de entrenamiento
- Crear rutinas personalizadas con nombre, descripción y lista de ejercicios.
- Editar las rutinas existentes sin borrar el historial guardado.
- Registrar series, peso, repeticiones y series completadas.
- Temporizador de descanso de 90 segundos durante la sesión.
- Los datos siguen guardándose en el almacenamiento local del navegador/dispositivo.

Al publicar esta versión, sustituye los archivos anteriores del repositorio por el contenido de este ZIP. El cambio de caché del service worker permite descargar la nueva versión.


## Biblioteca de ejercicios (2.1)
Incluye una biblioteca integrada con búsqueda por nombre y filtros por grupo muscular. Pulsa cualquier ejercicio para añadirlo a la rutina; no hace falta escribirlo manualmente.


## Biblioteca ampliada
GymIA carga el catálogo RepDB (708 ejercicios) desde https://exercise-dataset.com/exercises.json cuando hay conexión. Incluye nombres, descripciones, instrucciones, consejos e ilustraciones en dos posiciones cuando están disponibles. La licencia gratuita exige atribución visible a RepDB: https://repdb.co. El catálogo completo se descarga al abrir la biblioteca; las imágenes se cargan bajo demanda.


## GymIA 3.1 · Renovación visual
- Interfaz oscura renovada con verde lima, tarjetas y botones de mayor contraste.
- Inicio reorganizado con acceso directo a entrenamiento, rutinas y biblioteca.
- Biblioteca y fichas con tarjetas visuales mejoradas.
- Se mantiene el almacenamiento local `gymia-data` para conservar rutinas, entrenamientos y mediciones.
- Caché del service worker actualizada para facilitar la instalación de esta versión.
