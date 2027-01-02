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


## GymIA 3.2 · Biblioteca en español
- Traducción al español de los ejercicios de pecho con nombres en inglés que quedaban pendientes.
- Se aceptan registros del catálogo remoto aunque solo tengan nombre en inglés; se aplica traducción y normalización al mostrarlos.
- Fichas con descripción, pasos y consejos de ejecución de respaldo cuando el catálogo no aporta esos campos en español.
- Ilustraciones SVG originales en la línea verde lima de GymIA para los ejercicios sin imágenes.
- Caché renovada para forzar la actualización de la biblioteca.

Las pautas de respaldo son orientativas y generales; no sustituyen una explicación técnica específica del fabricante o de un profesional.

## GymIA 3.4 · Mapa muscular
- Nuevo apartado en Inicio con carga por grupo muscular de los últimos 7 días.
- Cuenta las series marcadas como completadas y estima el volumen registrado (kg × repeticiones).
- Clasifica el volumen semanal como bajo, medio o alto mediante umbrales orientativos.
- Conserva el almacenamiento local `gymia-data` y los entrenamientos ya guardados.


## GymIA 3.5 · Fichas de ejercicio y recuperación muscular

- Cada ejercicio de la biblioteca abre una ficha emergente con descripción, músculos, material, pasos, consejos y datos técnicos disponibles.
- Se elimina el desplegable separado de explicación y consejos de las tarjetas.
- Todos los ejercicios muestran una ilustración: se reutilizan las imágenes de la ficha cuando existen y se emplea una ilustración esquemática GymIA como alternativa.
- El mapa muscular muestra un porcentaje orientativo de recuperación: parte del 100% en reposo y desciende según las series completadas recientemente, recuperándose gradualmente con el paso del tiempo. La barra cambia de verde a rojo.
- Se conserva la clave local `gymia-data` para no borrar rutinas ni entrenamientos guardados.


## GymIA 3.8 · Calendario y generador de rutinas
- Calendario semanal configurable de lunes a domingo, con selección de rutina o descanso por día.
- El plan de hoy en Inicio consulta el calendario guardado.
- Generador local de propuestas según días disponibles, objetivo, duración y tipo de entrenamiento.
- Las rutinas generadas se pueden guardar y editar desde Mis rutinas.
- El generador es un sistema integrado basado en plantillas y reglas, no una IA conversacional ni un servicio externo; funciona sin API.


## GymIA 3.8
- Calendario semanal configurable por grupos musculares.
- El plan de hoy inicia una sesión de ejercicios del grupo elegido.
- IMC recalculado al escribir peso o altura, admitiendo coma decimal.
- Mapa muscular sin contadores de series ni volumen; al tocar un músculo muestra días, ejercicios y fechas completados.


## GymIA 3.9 · Calendario doble, cardio y natación
- Dos selectores de grupos/actividades por cada día del calendario.
- Generador local de rutinas que usa los grupos configurados y asigna las propuestas a cada día.
- Eliminación de rutinas con botón × y confirmación; conserva el historial.
- Biblioteca ampliada con cardio y estilos de natación: crol, espalda, braza, mariposa, estilos combinados y técnica con tabla.
- El buscador de la biblioteca permite localizar los ejercicios de cardio y natación en la categoría Cardio.
- Los ejercicios sin imágenes de origen mantienen ilustraciones esquemáticas generadas por GymIA como alternativa; no son fotografías reales.


## GymIA 3.11
- Fotos de evolución: dos opciones independientes, usar cámara del teléfono o seleccionar imágenes desde Fotos/biblioteca.
- La cámara solicita captura de imagen y la biblioteca permite seleccionar varias fotos.
- Las imágenes siguen guardándose localmente en IndexedDB; no se envían a ningún servidor.


## GymIA 3.12 – progreso de fuerza
- La pestaña inferior Progreso incorpora una gráfica de evolución del peso levantado por ejercicio.
- La gráfica utiliza las series marcadas como completadas y con peso registrado en los entrenamientos guardados.
- Filtros de 30 días, 3 meses, 1 año o todo el historial.
- Muestra el mejor peso del periodo, número de sesiones y volumen acumulado (peso × repeticiones).
- Se conservan las mediciones corporales y las fotografías de evolución.
- No requiere introducir los pesos de nuevo: utiliza el historial existente de GymIA.
