# TaskFlow

App de tareas del curso de Flutter. La entrega final reúne búsqueda, filtros, preferencias y accesibilidad; el APK release y el documento de entrega se incluyen en la sesión 16. La guía del laboratorio sigue en [LEEME.md](LEEME.md). La procedencia de las capturas está en [EVIDENCIAS.md](EVIDENCIAS.md).

**Evidencias de la entrega final:** [docs/evidencias](docs/evidencias).

## Entregas de las primeras cuatro sesiones

Cada sesión se entrega con su propia rama de https://github.com/Mildreth-SC/taskflow. La rama muestra el código, el README, las evidencias y el video de esa sesión. Estas ramas se armaron el 7 de noviembre de 2026 a partir de las instantáneas ya publicadas. Los commits nuevos tienen la fecha de esta reconstrucción. Las capturas y los videos son los archivos reales de cada sesión.

| Sesión | Qué muestra la rama | Rama para entregar | Video |
| --- | --- | --- | --- |
| 1 | Pantalla de bienvenida | https://github.com/Mildreth-SC/taskflow/tree/sesion-01 | https://github.com/Mildreth-SC/taskflow/blob/sesion-01/docs/evidencias/sesion-01-ejecucion.mp4 |
| 2 | Panel con `setState`, meta de 5 y sin negativos | https://github.com/Mildreth-SC/taskflow/tree/sesion-02 | https://github.com/Mildreth-SC/taskflow/blob/sesion-02/docs/evidencias/sesion-02-ejecucion.mp4 |
| 3 | Listado con `TaskCard`, sin navegación | https://github.com/Mildreth-SC/taskflow/tree/sesion-03 | https://github.com/Mildreth-SC/taskflow/blob/sesion-03/docs/evidencias/sesion-03-ejecucion.mp4 |
| 4 | Detalle con `go_router` | https://github.com/Mildreth-SC/taskflow/tree/sesion-04 | https://github.com/Mildreth-SC/taskflow/blob/sesion-04/docs/evidencias/sesion-04-ejecucion.mp4 |

## Entrega final

- Repositorio: https://github.com/Mildreth-SC/taskflow
- Evidencias: [docs/evidencias](docs/evidencias)
- Arquitectura, pruebas y limitaciones: en este README.
- [Documento de entrega final](docs/entrega-final.md)
- [APK release de curso](entrega/TaskFlow-release.apk)

## Qué hace la app

TaskFlow lista tareas, permite buscar por título y filtrar por estado y prioridad, abre el detalle, crea y edita tareas, y guarda el nombre, el tema y el filtro entre ejecuciones. La API es JSONPlaceholder; la app muestra errores y un botón para reintentar cuando falla la red. En **Configuración** se cambia el nombre y el tema (Sistema, Claro u Oscuro).

## Requisitos

Declarados en `pubspec.yaml`:

| Paquete | Restricción |
| --- | --- |
| Dart | `sdk: ^3.13.7` |
| Flutter | SDK |
| `go_router` | `^18.1.3` |
| `provider` | `^6.1.5+1` |
| `dio` | `^5.11.1` |
| `shared_preferences` | `^2.5.6` |
| `cupertino_icons` | `^1.0.8` |
| `flutter_test` | SDK, dependencia de desarrollo |
| `flutter_lints` | `^6.0.0`, dependencia de desarrollo |

`pubspec.lock` deja resueltos `go_router` 18.1.3, `provider` 6.1.5+1, `dio` 5.11.1, `shared_preferences` 2.5.6, `cupertino_icons` 1.0.9 y `flutter_lints` 6.0.0. El mismo archivo anota Dart `>=3.13.7 <4.0.0` y Flutter `>=3.47.0`. La app usa `publish_to: none` y la versión `1.0.0+1`.

## Ejecutar

```bash
flutter pub get
flutter run
```

## Comprobar

Los comandos que ya indica [LEEME.md](LEEME.md):

```bash
dart format lib test
flutter analyze
flutter test
```

`flutter test` ejecuta 75 pruebas: modelo y JSON, preferencias y `MemoryStore`, filtros por estado, búsqueda con tildes y mayúsculas, `TasksViewModel`, repositorios falsos, navegación, formulario, errores, CRUD con la API simulada y accesibilidad (contraste, objetivos táctiles, etiquetas, texto al 200 % y filtros con texto grande). Las pruebas no llaman a internet.

## Estructura

- `lib/main.dart` — arranque, lectura de preferencias y `MultiProvider`
- `lib/app/taskflow_app.dart` — rutas y tema
- `lib/core/` — tema, preferencias, `SettingsViewModel` y pantalla de configuración
- `lib/features/tasks/domain/` — modelo `Task`
- `lib/features/tasks/data/` — repositorios y `TaskApiService`
- `lib/features/tasks/presentation/` — pantallas, widgets y `TasksViewModel`
- `test/` — 75 pruebas de modelo, datos, ViewModel, widgets y accesibilidad
- `docs/evidencias/` — capturas y consolas de las sesiones
- `android/` — aplicación `com.example.taskflow`
- `ios/`, `linux/`, `macos/`, `web/`, `windows/` — plataformas del proyecto Flutter

## Evidencias en el emulador

Capturas del emulador Android remoto AVD `taskflow_api35` (Android 15, API 35), tomadas con Flutter 3.47.9. El detalle está en [EVIDENCIAS.md](EVIDENCIAS.md). La entrega de esta sección es https://github.com/Mildreth-SC/taskflow/tree/sesion-04.

### Listado

Ruta `/`. Título **Mis tareas**. Las dos primeras tarjetas están completadas y las tres siguientes pendientes. Cada una muestra prioridad y descripción.

![Listado Mis tareas: cinco tarjetas con prioridad y estado](docs/evidencias/sesion-04-listado.png)

### Detalle

Detalle de **Probar el panel de tareas** (id 3, ruta `/task/3`): descripción, chip **Prioridad: Alta**, **Estado: pendiente**, acción contextual de tarea pendiente y el botón **Volver al listado**.

![Detalle de Probar el panel de tareas, prioridad Alta y estado pendiente](docs/evidencias/sesion-04-detalle.png)

### Regreso

El listado **Mis tareas** otra vez, después de **Volver al listado**. Las cinco tarjetas siguen en pantalla.

![Listado Mis tareas después de volver del detalle](docs/evidencias/sesion-04-regreso.png)

### Video de la ejecución

Enlace principal. `sesion-04-ejecucion.mp4` dura 15,2 s (15,17 s medidos). Es H.264, 1080×2400, grabado en el emulador Android remoto (Android 15, API 35) con Flutter 3.47.9. El recorrido es este: el listado **Mis tareas**, el detalle de **Probar el panel de tareas** (chip **Prioridad: Alta**, **Estado: pendiente**, acción contextual de tarea pendiente) y el regreso con **Volver al listado**.

[Abrir o descargar sesion-04-ejecucion.mp4](docs/evidencias/sesion-04-ejecucion.mp4)

Enlace de esta rama para entregar el video: https://github.com/Mildreth-SC/taskflow/blob/sesion-04/docs/evidencias/sesion-04-ejecucion.mp4

GitHub no reproduce este MP4 dentro del README. El enlace abre el archivo para verlo o descargarlo.

### Video anterior de 9 s

Se conserva `sesion-04-listado-detalle-regreso.mp4` (9,13 s). Es la grabación anterior del mismo recorrido, con la barra de estado en las 5:33. El video de 15,2 s, con la barra en las 7:02, es el de la ejecución de arriba.

[Abrir o descargar sesion-04-listado-detalle-regreso.mp4](docs/evidencias/sesion-04-listado-detalle-regreso.mp4)

Enlace en esta rama: https://github.com/Mildreth-SC/taskflow/blob/sesion-04/docs/evidencias/sesion-04-listado-detalle-regreso.mp4

## Sesión 5 · Alcance y modelo de TaskFlow

La entidad `Task` vive en `lib/task.dart` (id, title, description, priority, isCompleted, userId y `Task.fromJson`). `lib/main.dart` la importa para la lista y el detalle. Si la ruta `/task/:id` recibe un id que no existe, el detalle muestra "No se encontró esta tarea." en vez de cerrar la app.

## Alcance de TaskFlow

Problema: necesito organizar mis actividades académicas y saber cuáles siguen pendientes.
Usuario objetivo: estudiante universitaria que planifica sus entregas semanales.

### Historias de usuario y criterios de aceptación
1. Como estudiante, quiero listar mis tareas para ver qué debo hacer.
   Criterio: la lista muestra título, prioridad y estado de cada tarea.
2. Como estudiante, quiero abrir una tarea para leer su descripción.
   Criterio: al tocar una tarjeta aparece el detalle de la tarea elegida, con su usuario.
3. Como estudiante, quiero crear una tarea para registrar un pendiente.
   Criterio: el formulario guarda una tarea válida y la lista la muestra.
4. Como estudiante, quiero editar una tarea para corregir sus datos.
   Criterio: los cambios guardados aparecen en lista y detalle.
5. Como estudiante, quiero eliminar una tarea terminada para limpiar la lista.
   Criterio: después de confirmar, la tarea desaparece de la lista.

Las historias 1 y 2 ya funcionan; las 3 a 5 se implementarán en sesiones posteriores.

### Modelo de datos
Task: id (entero único), title (texto), description (texto),
priority (Alta, Media o Baja), isCompleted (verdadero/falso),
userId (entero que identifica al usuario de prueba).

### Pantallas previstas
- Lista: tarjetas de tareas y acción para crear.
- Detalle: información completa y futuras acciones de editar o eliminar.
- Formulario: campos de título, descripción y prioridad.

### Requisitos no funcionales
- La navegación debe tener textos comprensibles.
- Un id inexistente debe mostrar un mensaje en vez de cerrar la app.

### Contrato de API que necesitaremos
| Método | Ruta | Operación |
| --- | --- | --- |
| GET | /tasks | listar tareas |
| GET | /tasks/:id | consultar detalle |
| POST | /tasks | crear tarea |
| PATCH | /tasks/:id | actualizar tarea |
| DELETE | /tasks/:id | eliminar tarea |

La API concreta se elegirá después. Estas rutas son requisitos, no direcciones de un servidor ya conectado.
## Evidencias de la sesión 5

Capturas del emulador Android (Pixel, emulator-5554) tomadas el 18 de noviembre de 2026 con la app en ejecución.

### Listado con cinco tareas propias

![Listado Mis tareas con cinco tareas propias](docs/evidencias/sesion-05-listado.png)

### Detalle con el usuario de la tarea

El detalle muestra prioridad, estado y `Usuario: 1`, que viene del campo `userId` del modelo `Task`.

![Detalle de Crear el proyecto TaskFlow con Usuario: 1](docs/evidencias/sesion-05-detalle.png)

![Detalle de Personalizar la bienvenida en Android Studio con Usuario: 1](docs/evidencias/sesion-05-detalle-android-studio.png)

## Sesión 6 · Arquitectura MVVM con Provider

TaskFlow se reorganizó por funcionalidades. La lista y el detalle ya no leen una lista global: comparten un único `TasksViewModel` que entrega `ChangeNotifierProvider`, y el ViewModel pide los datos a un `TaskRepository`.

```
lib/
  main.dart
  app/taskflow_app.dart
  core/app_theme.dart
  features/tasks/
    domain/task.dart
    data/task_repository.dart
    data/local_task_repository.dart
    presentation/tasks_view_model.dart
    presentation/task_list_screen.dart
    presentation/task_detail_screen.dart
```

- **Model:** `Task` (`domain/task.dart`) conserva sus seis campos y `fromJson`, y añade `copyWith(isCompleted:)`.
- **Repository:** `TaskRepository` es el contrato (`getTasks`, `save`). `LocalTaskRepository` lo implementa en memoria con las cinco tareas propias de la sesión 5 (ids 1 a 5).
- **ViewModel:** `TasksViewModel` (`ChangeNotifier`) expone `tasks`, `findTask(id)` y `toggleCompleted(id)`, que guarda en el repositorio y llama a `notifyListeners()`.
- **View:** `TaskListScreen` y `TaskDetailScreen` leen el ViewModel con `context.watch`. El botón del detalle usa `context.read` para llamar a `toggleCompleted`.
- **Provider:** `main.dart` crea el repositorio, lo inyecta al ViewModel y envuelve `TaskFlowApp` con `ChangeNotifierProvider`.
- `core/app_theme.dart` conserva la paleta propia (semilla `#1F6F5B`) y `app/taskflow_app.dart` las rutas `/` y `/task/:id`.

Recorrido del dato: `onPressed` → `toggleCompleted` → `save` → `notifyListeners` → `build`. Los datos siguen en memoria: al reiniciar la app vuelven a su valor inicial. Todavía no hay solicitudes de red ni API.

Dependencia nueva: `provider`, agregada con `flutter pub add provider`.

Comprobaciones: `dart format lib`, `flutter analyze` sin errores y `flutter test` con 7 pruebas (modelo, `copyWith`, repositorio, ViewModel, cambio de estado entre detalle y lista, navegación e id inexistente).

## Evidencias de la sesión 6

Capturas del emulador Android (Pixel 10, API 37, `emulator-5554`) tomadas el 19 de noviembre de 2026 con `adb exec-out screencap`, con la app en ejecución.

### Lista inicial con cinco tareas propias

![Lista inicial: dos tareas completadas y tres pendientes](docs/evidencias/sesion-06-listado-inicial.png)

### Detalle antes de cambiar el estado

![Detalle de Probar el panel de tareas: Estado pendiente y botón Marcar como completada](docs/evidencias/sesion-06-detalle-pendiente.png)

### Detalle después de cambiar el estado

El texto pasa a `Estado: completada`, cambian el icono de la acción contextual y el botón (`Marcar como pendiente`).

![Detalle de Probar el panel de tareas: Estado completada y botón Marcar como pendiente](docs/evidencias/sesion-06-detalle-completada.png)

### Lista actualizada

Al volver, la tarjeta de la tarea muestra el icono de completada: lista y detalle comparten el mismo ViewModel.

![Lista actualizada: tres tareas completadas](docs/evidencias/sesion-06-listado-actualizado.png)

## Sesión 7 · Consultar tareas desde API

TaskFlow ya no usa la lista local al iniciar: consulta una API REST por HTTPS con Dio. La arquitectura MVVM de la sesión 6 se conserva y solo cambia la fuente de datos en `main.dart`.

```
lib/features/tasks/
  data/task_api_service.dart        ← nuevo: conoce la URL y hace GET con Dio
  data/remote_task_repository.dart  ← nuevo: pide al Service y guarda copia en memoria
  data/task_repository.dart         ← contrato asíncrono: Future<List<Task>> getTasks()
  data/local_task_repository.dart   ← conserva las cinco tareas propias (respaldo)
  presentation/tasks_view_model.dart← loadTasks(), isLoading y errorMessage
```

Recorrido del dato: `main.dart` construye `RemoteTaskRepository(TaskApiService())` → `TasksViewModel.loadTasks()` → `getTasks()` del Repository → `TaskApiService.getTasks()` → Dio hace `GET` → `Task.fromJson()` crea cada tarea → `notifyListeners()` redibuja la lista → la ruta `/task/:id` abre el detalle.

### API de tareas

- **API:** JSONPlaceholder, API pública de datos de prueba.
- **URL exacta:** `https://jsonplaceholder.typicode.com/todos?userId=2`
- **URL base en Dio:** `https://jsonplaceholder.typicode.com`, con `connectTimeout` y `receiveTimeout` de 10 s.
- **Parámetro `userId`:** el codelab usa `1`; en el trabajo autónomo se cambió la constante `TaskApiService.userId` a **2**. La API devuelve 20 tareas de ese usuario (ids 21 a 40).
- **Campos que llegan:** `userId`, `id`, `title` y `completed` (`completed` se lee como `isCompleted`).
- **Valores que completa TaskFlow por defecto:** la API no envía `description` ni `priority`, así que `Task.fromJson` usa `Sin descripción (API)` y `Sin prioridad (API)`. No vienen del servidor.
- **Marcar una tarea sigue siendo local:** `toggleCompleted` cambia la copia en memoria del Repository. JSONPlaceholder no guarda cambios; al reiniciar la app la tarea vuelve a su valor remoto. El CRUD remoto llega en la sesión 10.
- **Permiso Android:** `android.permission.INTERNET` en `android/app/src/main/AndroidManifest.xml`.
- **Dependencia nueva:** `dio`, agregada con `flutter pub add dio`.

Si la red falla, la lista muestra `No se pudieron cargar las tareas.` y la consola registra el error. La sesión 8 agregará estados más completos y el botón Reintentar.

Comprobaciones: `dart format lib test`, `flutter analyze` sin problemas y `flutter test` con 10 pruebas (JSON local y de JSONPlaceholder, `copyWith`, repositorio local asíncrono, carga del ViewModel, error de carga, lista con error, cambio de estado, navegación e id inexistente). Las pruebas no llaman a internet.

## Evidencias de la sesión 7

Capturas del emulador Android (Pixel 10, `emulator-5554`) tomadas el 21 de noviembre de 2026 con `adb shell screencap`, con la app en ejecución (`flutter run`).

### Listado remoto del usuario 2

![Listado con las tareas remotas de JSONPlaceholder del usuario 2](docs/evidencias/sesion-07-listado-remoto.png)

### Detalle de una tarea remota

Muestra los valores por defecto de descripción y prioridad, y `Usuario: 2`.

![Detalle de la tarea 21 con Usuario 2](docs/evidencias/sesion-07-detalle-remoto.png)

### Error sin conexión

En el primer arranque el emulador estaba en modo avión: la consulta falló y la lista mostró el mensaje de error.

![Lista con el mensaje No se pudieron cargar las tareas](docs/evidencias/sesion-07-error-sin-red.png)

### Consola

Salida real de `flutter run` y `flutter analyze`: [sesion-07-consola.txt](docs/evidencias/sesion-07-consola.txt)

```
I/flutter (15268): GET /todos?userId=2 → HTTP 200
```

## Sesión 8 · Estados de carga, lista, vacío y error

La lista remota ahora distingue cuatro situaciones y permite repetir la consulta sin reiniciar TaskFlow. Solo cambiaron el ViewModel y la lista: el modelo, el Service, el Repository, las rutas y el detalle siguen igual. Ningún widget hace solicitudes HTTP: la vista lee el estado con `context.watch` y llama a `loadTasks()` con `context.read`.

| Estado | Cuándo ocurre | Qué muestra TaskFlow | Acción |
|---|---|---|---|
| Carga | `isLoading` es verdadero mientras espera la red | Indicador y `Cargando tus tareas…`; el botón de la barra se desactiva | Ninguna (no se repite la solicitud) |
| Lista | La API respondió con tareas | Contador de tareas y una tarjeta por `Task` | Tocar una tarjeta, botón Actualizar de la barra o deslizar hacia abajo |
| Vacío | La API respondió bien con `[]` | Icono de bandeja y `Todavía no hay tareas para mostrar.` | **Actualizar** |
| Error | Falló la red, el servidor o el formato | Icono de nube tachada, `No se pudieron cargar las tareas.` y una pista | **Reintentar** |

- `TasksViewModel.isEmpty` es verdadero solo si no hay carga, no hay error y la lista está vacía: **vacío no es error**.
- `loadTasks()` sale de inmediato si ya hay una carga en curso (`if (isLoading) return;`), limpia `errorMessage` antes de cada intento y, si falla, deja la lista vacía y el detalle técnico en la consola.
- `TaskStateMessage` es un widget reutilizable para los estados de error y vacío (icono, título, explicación y botón).
- Actualizar vuelve a leer el servidor; por eso una marca local de completada se pierde, como en la sesión 7.

Comprobaciones: `dart format lib test`, `flutter analyze` sin problemas y `flutter test` con 15 pruebas. Las nuevas usan repositorios falsos sin internet: vacío frente a error, Reintentar recupera la lista, no se repite una carga en curso, la lista vacía ofrece Actualizar y no Reintentar, y Reintentar en pantalla recupera las tareas.

### Cómo se provocó cada estado

Emulador Android Pixel 10 (`emulator-5554`), 21 de noviembre de 2026, capturas con `adb shell screencap`:

1. **Lista:** `userId = 2` con internet. La consola muestra `GET /todos?userId=2 → HTTP 200` y aparecen 20 tareas.
2. **Carga:** se limitó la red del emulador (`adb emu network speed gsm` y `adb emu network delay gprs`) y se tocó Actualizar. No se agregó ninguna espera artificial al código. Después se restauró la red (`speed full`, `delay none`).
3. **Error:** se activó el modo avión del emulador (`adb shell cmd connectivity airplane-mode enable`) y se tocó Actualizar. La consola registra `Failed host lookup`.
4. **Reintentar:** se desactivó el modo avión y se tocó **Reintentar** en la misma ejecución, sin reiniciar la app: volvió la lista con `HTTP 200`.
5. **Vacío:** se cambió temporalmente `TaskApiService.userId` a `9999` y se reinició la app. La API respondió `HTTP 200` con una lista vacía. Después se restauró `userId = 2`, que es el valor que queda en el código.

## Evidencias de la sesión 8

### Lista con tareas remotas

![Lista con 20 tareas del usuario 2](docs/evidencias/sesion-08-lista.png)

### Carga con red limitada

![Indicador de carga con el texto Cargando tus tareas](docs/evidencias/sesion-08-carga.png)

### Error sin conexión

![Error con icono de nube, mensaje y botón Reintentar](docs/evidencias/sesion-08-error.png)

### Reintentar recupera la lista sin reiniciar

![Lista recuperada después de tocar Reintentar](docs/evidencias/sesion-08-reintentar-recupera.png)

### Respuesta vacía (userId 9999)

![Estado vacío con botón Actualizar](docs/evidencias/sesion-08-vacio.png)

Salida real de consola: [sesion-08-consola.txt](docs/evidencias/sesion-08-consola.txt)

## Sesión 9 · Formulario de tareas

TaskFlow tiene la pantalla **Nueva tarea** en la ruta `/new`. Se abre con el botón flotante de la lista, valida los datos antes de guardar y devuelve un borrador (`TaskDraft`) a la lista con `context.pop(draft)`. **Todavía no se envía nada a la API:** el mensaje de retorno lo aclara y la sesión 10 conectará Guardar con `POST`.

```
lib/features/tasks/presentation/
  task_form_screen.dart   ← nuevo: TaskDraft, TaskFormValidators y TaskFormScreen
  task_list_screen.dart   ← botón flotante "Nueva tarea" y SnackBar de retorno
lib/app/taskflow_app.dart ← nueva ruta /new (se conservan / y /task/:id)
```

- **Form + GlobalKey<FormState>:** `validate()` revisa todos los campos juntos al tocar Guardar.
- **TextEditingController:** lee título y descripción; se liberan en `dispose()`.
- **Validaciones propias (`TaskFormValidators`):**
  - Título obligatorio: `Ponle un nombre a tu tarea.`; menos de 3 caracteres: `El título es muy corto: usa al menos 3 caracteres.`; más de 60: `Resume el título en 60 caracteres o menos.`
  - Descripción opcional, hasta 200 caracteres.
  - Prioridad obligatoria (Alta, Media o Baja): `Elige una prioridad: Alta, Media o Baja.`
- **Fecha límite opcional** con `showDatePicker`: se puede guardar sin elegirla y se puede quitar con la ✕. Se muestra como dd/mm/aaaa sin paquetes extra.
- Después del primer intento fallido el formulario se revalida mientras se escribe, así el error desaparece al corregirlo.
- **Guardar** con datos válidos vuelve a la lista y muestra: `Tarea lista: <título> · <prioridad> · para el dd/mm/aaaa. Se enviará a la API en la sesión 10.`
- **Cancelar** (o la flecha atrás) vuelve sin mensaje. El detalle de cada tarea sigue abriendo.

Comprobaciones: `dart format lib test`, `flutter analyze` sin problemas y `flutter test` con 19 pruebas. Las nuevas cubren las reglas de validación, el formulario con errores que no regresa, el formulario válido que vuelve con mensaje y Cancelar sin mensaje.

Nota: el selector de fecha aparece en inglés porque la app aún no carga traducciones de Material (`flutter_localizations`); se puede agregar más adelante.

## Evidencias de la sesión 9

Emulador Android Pixel 10 (`emulator-5554`), 21 de noviembre de 2026, capturas con `adb shell screencap` y la app en ejecución.

### Errores de validación (Guardar con el formulario vacío)

![Formulario con los errores de título y prioridad](docs/evidencias/sesion-09-errores.png)

### Título demasiado corto

![Error de título con solo dos caracteres](docs/evidencias/sesion-09-titulo-corto.png)

### Formulario válido con fecha opcional

![Formulario con título, descripción, prioridad Alta y fecha 28/11/2026](docs/evidencias/sesion-09-formulario-valido.png)

### Mensaje al volver a la lista

![SnackBar Tarea lista con el título, la prioridad y la fecha](docs/evidencias/sesion-09-mensaje-retorno.png)

### Botón Nueva tarea y Cancelar sin mensaje

![Lista con el botón flotante Nueva tarea y sin SnackBar después de Cancelar](docs/evidencias/sesion-09-cancelar-sin-mensaje.png)

## Sesión 10 · CRUD de tareas con la API

TaskFlow ya crea, consulta, edita, marca y elimina tareas contra JSONPlaceholder. El flujo sigue siendo **Pantalla → ViewModel → Repository → ApiService → Dio**: las pantallas no llaman a Dio.

```
lib/features/tasks/
  domain/task.dart                  ← copyWith(title, isCompleted) y toJson()
  data/task_api_service.dart        ← createTask (POST), updateTask (PATCH), deleteTask (DELETE)
  data/task_repository.dart         ← contrato con createTask, updateTask y deleteTask
  data/remote_task_repository.dart  ← usa la API y mantiene la lista en memoria
  data/local_task_repository.dart   ← misma interfaz para pruebas sin red
  presentation/tasks_view_model.dart ← createTask, updateTask y deleteTask
  presentation/task_list_screen.dart ← Guardar del formulario hace POST
  presentation/task_detail_screen.dart ← Editar título, Marcar (PATCH) y Eliminar con confirmación
```

| Operación | Método y endpoint | Dónde se usa |
|---|---|---|
| Consultar | `GET /todos?userId=2` | Lista al abrir y al deslizar |
| Crear | `POST /todos` | Guardar en **Nueva tarea** |
| Editar / marcar | `PATCH /todos/{id}` | **Editar título** y **Marcar como completada/pendiente** |
| Eliminar | `DELETE /todos/{id}` | **Eliminar** (ícono o botón) tras confirmar |

- La lista solo cambia **después** de una respuesta correcta: si la petición falla no se muestra éxito y aparece `No se pudo crear la tarea`, `No se pudo actualizar` o `No se pudo eliminar la tarea`.
- **Eliminar** abre un `AlertDialog` (Cancelar / Eliminar); al confirmar vuelve a la lista con `Tarea eliminada: <título>`.
- **Editar título** usa la misma regla del formulario (mínimo 3 caracteres).

**Importante: JSONPlaceholder simula las escrituras.** Responde `201` al crear y `200` al editar o eliminar, pero no guarda nada: al reiniciar la app o deslizar para actualizar vuelven los datos originales. El `POST` siempre devuelve el id `201`; si ese id ya estuviera en la lista, el Repository usa el siguiente libre para que cada ruta `/task/:id` sea única.

Comprobaciones: `dart format lib test`, `flutter analyze` sin problemas y `flutter test` con 27 pruebas (Repository local, `copyWith`/`toJson`, ViewModel con éxito y con error, crear desde el formulario, editar título, eliminar con confirmación y error al eliminar sin mensaje de éxito).

## Evidencias de la sesión 10

Emulador Android Pixel 10 (`emulator-5554`), 24 de noviembre de 2026, capturas con `adb shell screencap` y la app en ejecución contra JSONPlaceholder. Consola: [`docs/evidencias/sesion-10-consola.txt`](docs/evidencias/sesion-10-consola.txt).

### Antes de crear (20 tareas del usuario 2)

![Lista remota con 20 tareas](docs/evidencias/sesion-10-01-lista-antes.png)

### Crear: formulario y resultado del POST

![Formulario Publicar el CRUD con prioridad Alta](docs/evidencias/sesion-10-02-formulario-crear.png)

![SnackBar Tarea creada y contador en 21 tareas](docs/evidencias/sesion-10-03-tarea-creada.png)

![La tarea creada aparece al final de la lista](docs/evidencias/sesion-10-04-creada-al-final.png)

### Editar: antes, diálogo y después del PATCH

![Detalle de Publicar el CRUD antes de editar](docs/evidencias/sesion-10-05-detalle-antes.png)

![Diálogo Editar título con el nuevo texto](docs/evidencias/sesion-10-06-editar-dialogo.png)

![Detalle con el título Publicar el CRUD completo](docs/evidencias/sesion-10-07-tarea-editada.png)

![Estado completada después del PATCH con su SnackBar](docs/evidencias/sesion-10-08-marcada-patch.png)

### Eliminar: confirmación y lista sin la tarea

![AlertDialog Eliminar tarea con Cancelar y Eliminar](docs/evidencias/sesion-10-09-eliminar-confirmacion.png)

![Final de la lista sin Publicar el CRUD completo](docs/evidencias/sesion-10-10-tarea-eliminada.png)

### Consola

```
POST /todos → HTTP 201
PATCH /todos/201 → HTTP 200   (editar título)
PATCH /todos/201 → HTTP 200   (marcar como completada)
DELETE /todos/201 → HTTP 200
```

## Sesión 11 · Manejo de errores y recuperación

TaskFlow explica qué falló y deja recuperarse sin reiniciar la app. Los errores técnicos de Dio se traducen en el **Repository** a una excepción propia, `TaskFailure` (`lib/core/task_failure.dart`); la vista solo muestra su mensaje y el detalle técnico queda en la consola.

```
lib/core/task_failure.dart              ← nuevo: TaskFailure y TaskFailureKind
lib/features/tasks/data/remote_task_repository.dart ← traduce DioException y FormatException
lib/features/tasks/presentation/tasks_view_model.dart ← on TaskFailure, isSaving, saveErrorText
lib/features/tasks/presentation/task_list_screen.dart ← icono y título según el tipo de error
lib/features/tasks/presentation/task_form_screen.dart ← el formulario hace el POST y deshabilita Guardar
lib/features/tasks/presentation/task_detail_screen.dart ← acciones deshabilitadas mientras se envía
```

| Situación | Tipo | Mensaje en pantalla |
|---|---|---|
| Sin internet (modo avión) | `network` | **Sin conexión** · Revisa tu conexión a internet. |
| Espera mayor a 10 s (`connectTimeout`, `sendTimeout`, `receiveTimeout`) | `timeout` | **El servidor no respondió a tiempo** · El servidor tardó demasiado. Inténtalo de nuevo en unos segundos. |
| Respuesta 4xx / 5xx | `server` | **La API respondió con error** · La API respondió con HTTP 404: no se encontró la ruta solicitada. (5xx: el servidor tuvo un problema; otro 4xx: la solicitud no es válida) |
| JSON con otra forma | `data` | La API devolvió datos inesperados. |
| Cualquier otro error | `unexpected` | Ocurrió un problema inesperado. |

- **Reintentar** vuelve a llamar a `loadTasks()`; con la red restaurada la lista aparece sin reiniciar.
- **Guardar deshabilitado mientras se envía:** el ViewModel tiene `isSaving`. Mientras es `true` el botón muestra *Guardando…*, los campos y Cancelar se bloquean y un segundo toque no envía otro POST (el método devuelve `false`). `isSaving` vuelve a `false` en `finally`, así ninguna pantalla queda en espera permanente.
- Si el POST falla, **el formulario sigue abierto con los datos** y muestra `No se pudo crear la tarea. <motivo>`; al volver la red basta tocar Guardar otra vez. En el detalle, Marcar, Editar título y Eliminar también se deshabilitan durante la solicitud y muestran el motivo si fallan.
- No se reintenta un POST automáticamente: repetirlo podría duplicar la tarea.

Comprobaciones: `dart format lib test`, `flutter analyze` sin problemas y `flutter test` con 37 pruebas (traducción de cada `DioException`, Repository que nunca entrega `DioException`, ViewModel con `TaskFailure` y error desconocido, doble envío ignorado, Guardar deshabilitado, formulario abierto tras un fallo y Reintentar después de cada tipo de error).

## Evidencias de la sesión 11

Emulador Android Pixel 10 (`emulator-5554`), 24 de noviembre de 2026, capturas con `adb shell screencap`. Fallos provocados de verdad: modo avión (`adb shell cmd connectivity airplane-mode enable`), ruta temporal `/ruta-inexistente` en el Service (restaurada antes del commit) y latencia de 15 s con `adb emu network delay 15000:15000`. Consola: [`docs/evidencias/sesion-11-consola.txt`](docs/evidencias/sesion-11-consola.txt).

### Error 1: sin conexión

![Sin conexión · Revisa tu conexión a internet, con Reintentar](docs/evidencias/sesion-11-01-error-sin-conexion.png)

### Recuperación con Reintentar

![Lista con 20 tareas después de Reintentar con la red restaurada](docs/evidencias/sesion-11-02-recuperada-reintentar.png)

### Error 2: la API responde HTTP 404

![La API respondió con error · HTTP 404 no se encontró la ruta solicitada](docs/evidencias/sesion-11-07-error-http-404.png)

### Error 3: tiempo de espera agotado y recuperación

![El servidor no respondió a tiempo](docs/evidencias/sesion-11-08-error-tiempo-agotado.png)

![Lista recuperada con Reintentar sin latencia](docs/evidencias/sesion-11-09-recuperada-tras-timeout.png)

### Guardar deshabilitado mientras se envía

![Botón Guardando… deshabilitado con red lenta](docs/evidencias/sesion-11-03-guardando-deshabilitado.png)

![Una sola tarea creada (21 tareas) aunque se tocó Guardar tres veces](docs/evidencias/sesion-11-04-creada-una-vez.png)

### Guardar sin internet y reintentar

![Formulario abierto con No se pudo crear la tarea. Revisa tu conexión a internet.](docs/evidencias/sesion-11-05-error-al-guardar.png)

![Tarea creada al tocar Guardar otra vez con la red restaurada](docs/evidencias/sesion-11-06-reintento-guardado.png)

## Sesión 12 · Pruebas del flujo esencial

Las pruebas comprueban riesgos concretos de TaskFlow **sin depender de internet**: ninguna usa `RemoteTaskRepository` con Dio real. Para eso se creó `test/fake_task_repository.dart`, un Repository en memoria que implementa el mismo contrato y permite provocar éxito, lista vacía, error (`loadError`, `writeError`) o una carga que espera (`gate`).

| Archivo | Riesgo que cubre | Pruebas |
|---|---|---|
| `test/task_model_test.dart` | El JSON de JSONPlaceholder (`completed`, sin descripción ni prioridad) se convierte bien al modelo de seis campos; un JSON sin título falla; `toJson`/`copyWith` no cambian el original | 4 |
| `test/tasks_view_model_test.dart` | Estados del ViewModel con el fake: vacío, carga (`isLoading`), `TaskFailure` con mensaje y recuperación, error desconocido sin detalles técnicos, crear/editar/eliminar y fallo de escritura que libera `isSaving` | 6 |
| `test/task_widgets_test.dart` | Formulario: Guardar no acepta título vacío ni corto y no envía nada. Lista: indicador de carga, error con Reintentar que recupera, estado vacío | 4 |

Las cuatro pruebas pedidas en el codelab están dentro de esos archivos: conversión JSON, estado del ViewModel, validación del formulario y carga/error en la lista. Se conservan además las pruebas de sesiones anteriores (`test/widget_test.dart` y `test/task_failure_test.dart`), que ya eran de TaskFlow.

```
flutter test --reporter expanded test/task_model_test.dart test/tasks_view_model_test.dart test/task_widgets_test.dart
flutter test
```

Comprobaciones: `dart format lib test` y `flutter analyze` sin problemas; 14 pruebas esenciales y 51 en total, todas pasando. Las líneas `Error al cargar tareas…` de la salida son el `debugPrint` del ViewModel durante las pruebas de error, no fallos.

## Evidencias de la sesión 12

Salidas reales de `flutter test` en el PC, 24 de noviembre de 2026, guardadas tal cual en el momento de ejecutarlas:

- [`docs/evidencias/sesion-12-flutter-test-esenciales.txt`](docs/evidencias/sesion-12-flutter-test-esenciales.txt) — las 14 pruebas nuevas con `--reporter expanded`.
- [`docs/evidencias/sesion-12-flutter-test-completo.txt`](docs/evidencias/sesion-12-flutter-test-completo.txt) — las 51 pruebas del proyecto.

Las imágenes reproducen esas salidas (solo se abrevió la ruta `C:/Users/guano/Desktop/taskflow/test/` y se partieron las líneas largas).

![Salida de flutter test con las 14 pruebas esenciales pasando](docs/evidencias/sesion-12-flutter-test.png)

![Final de flutter test con 51 pruebas pasando](docs/evidencias/sesion-12-flutter-test-completo.png)

Nota sobre la sesión 11: en `docs/evidencias/sesion-11-consola.txt` se marcaron como **(reconstruido)** las líneas de los bloques 1 a 3, que se transcribieron de la pantalla porque el log de esa corrida no se guardó a tiempo.

## Sesión 13 · Preferencias locales del usuario

TaskFlow recuerda tres preferencias pequeñas al cerrar y volver a abrir la app: el **nombre mostrado**, el **tema** (Sistema, Claro u Oscuro) y el **último filtro** de la lista (Todas, Pendientes o Completadas). Se guardan con `shared_preferences` (`SharedPreferencesAsync`).

> **Importante: no es una sesión autenticada.** JSONPlaceholder no pide usuario ni contraseña, así que TaskFlow no inventa un token ni guarda credenciales. El nombre es solo una preferencia local de este dispositivo: no se envía a la API y cualquiera que use el teléfono puede cambiarlo. Si una API real pidiera token, se guardaría en almacenamiento seguro (`flutter_secure_storage`), nunca en preferencias simples.

```
lib/core/user_preferences.dart     ← nuevo: KeyValueStore, SharedPreferencesStore, TaskFilter y UserPreferences
lib/core/settings_view_model.dart  ← nuevo: nombre, tema y filtro para toda la app (ChangeNotifier)
lib/core/settings_screen.dart      ← nuevo: pantalla Configuración (/settings)
lib/core/app_theme.dart            ← tema oscuro con la misma semilla
lib/app/taskflow_app.dart          ← ruta /settings y themeMode desde SettingsViewModel
lib/main.dart                      ← lee las preferencias antes de runApp y usa MultiProvider
lib/features/tasks/presentation/task_list_screen.dart ← botón Configuración, saludo y filtro recordado
```

| Clave | Valor | Valor inicial |
|---|---|---|
| `user_name` | Texto sin espacios al inicio o al final | `Estudiante` |
| `theme_mode` | `system`, `light` o `dark` | `system` |
| `task_filter` | `all`, `pending` o `completed` | `all` |

- Un nombre vacío no se guarda: Configuración muestra `Escribe un nombre para mostrar.`
- Un valor desconocido o vacío vuelve al valor inicial.
- `mounted` se comprueba después de cada `await` en la pantalla de configuración.
- Las pruebas usan `MemoryStore` (un mapa) en lugar del almacenamiento del teléfono; dos `UserPreferences` con el mismo `MemoryStore` simulan cerrar y volver a abrir.
- Hot Reload no prueba la persistencia: la evidencia se tomó cerrando la app por completo.

Comprobaciones: `dart format lib test`, `flutter analyze` sin problemas y `flutter test` con 61 pruebas (valores iniciales, guardar y recuperar al "reabrir", valores inválidos, pantalla de configuración, cambio de tema, filtro aplicado al abrir y saludo con el nombre guardado).

## Evidencias de la sesión 13

Emulador Android Pixel 10 (`emulator-5554`), 24 de noviembre de 2026. Se borraron los datos de la app (`adb shell pm clear com.example.taskflow`), se eligieron las preferencias, se cerró la app por completo con `adb shell am force-stop com.example.taskflow` y se abrió otra vez desde el lanzador. El log muestra un proceso distinto antes (31134) y después (2554) del cierre. Consola y contenido guardado: [`docs/evidencias/sesion-13-consola.txt`](docs/evidencias/sesion-13-consola.txt).

### Antes: valores iniciales

![Lista con Hola, Estudiante y filtro Todas](docs/evidencias/sesion-13-01-lista-inicial.png)

![Configuración con el nombre inicial Estudiante y tema Sistema](docs/evidencias/sesion-13-02-configuracion-inicial.png)

### Guardar nombre y tema

![SnackBar Nombre guardado: Mildreth](docs/evidencias/sesion-13-03-nombre-guardado.png)

![Tema Claro elegido](docs/evidencias/sesion-13-04-tema-claro.png)

![Lista antes de cerrar: Hola, Mildreth, tema claro y filtro Pendientes](docs/evidencias/sesion-13-05-lista-antes-de-cerrar.png)

### Después de cerrar y volver a abrir la app

![Lista tras reiniciar con Hola, Mildreth, tema claro y Pendientes](docs/evidencias/sesion-13-06-lista-tras-reiniciar.png)

![Configuración tras reiniciar con Mildreth y tema Claro](docs/evidencias/sesion-13-07-configuracion-tras-reiniciar.png)

Contenido del archivo de preferencias antes de cerrar (bytes no imprimibles como `.`):

```
....user_name..*.Mildreth....theme_mode..*.light....task_filter..*.pending
```

El emulador ya estaba en modo oscuro, por eso la opción **Sistema** se ve oscura y se eligió **Claro** para que el cambio de tema se note en las capturas.

## Sesión 14 · Búsqueda, filtros y accesibilidad

La lista incorpora búsqueda por título y filtros por estado y prioridad. `TasksViewModel` conserva la lista original y calcula `visibleTasks` con `matchesFilter`, `matchesQuery` y la prioridad; `foldText` ignora mayúsculas, tildes y espacios. `TaskSearchControls` reúne el campo de búsqueda, los segmentos Todas/Pendientes/Completadas, las opciones de prioridad y el botón Limpiar; si no hay coincidencias muestra un mensaje y Limpiar recupera la lista sin volver a pedir datos a la API.

La revisión de accesibilidad comprobó contraste, objetivos táctiles, etiquetas semánticas y texto al 200 %. Con texto grande los filtros no parten palabras: los segmentos crecen y la fila se puede desplazar de lado (`SingleChildScrollView` horizontal). El arreglo está en el commit [`d7db6c1`](https://github.com/Mildreth-SC/taskflow/commit/d7db6c1).

Comprobaciones: `dart format lib test` sin cambios, `flutter analyze` sin problemas y `flutter test` con 75 pruebas. Evidencias en [`docs/evidencias`](docs/evidencias) (`sesion-14-01` a `sesion-14-07` y `sesion-14-consola.txt`). Commit de evidencias: [`3a8e4c4`](https://github.com/Mildreth-SC/taskflow/commit/3a8e4c4).

## Sesión 15 · Refactorización, documentación y preparación de entrega

No se agregaron funciones nuevas: se ordenó la estructura por capas, se mantuvo el comportamiento y se documentó el proyecto para que otra persona pueda ejecutarlo. `dart format lib test` no cambió archivos, `flutter analyze` no reportó problemas y `flutter test` pasó las 75 pruebas.

### Arquitectura

![Diagrama de arquitectura de TaskFlow](docs/evidencias/sesion-15-arquitectura.png)

La app usa MVVM: las pantallas y widgets leen `TasksViewModel` y `SettingsViewModel` con Provider; los ViewModels llaman a `TaskRepository` (remoto o local). `RemoteTaskRepository` usa `TaskApiService` con Dio contra JSONPlaceholder. `SettingsViewModel` guarda nombre, tema y filtro en `UserPreferences`, que usa `SharedPreferencesAsync`. Las pruebas reemplazan la API y el almacenamiento por `FakeTaskRepository`, `MemoryStore` y `LocalTaskRepository`.

### Pruebas y análisis

Salida real de los comandos en [`docs/evidencias/sesion-15-consola.txt`](docs/evidencias/sesion-15-consola.txt):

- `flutter analyze`: `No issues found!`
- `flutter test`: 75 pruebas, todas pasan.

### Limitaciones conocidas

- JSONPlaceholder simula las escrituras: el POST devuelve un id y al recargar vuelven los datos originales. La app lo documenta y no promete persistencia remota.
- No hay autenticación: el nombre es una preferencia local y no se envía a la API.
- La app no guarda tareas en una base de datos local; el repositorio local solo se usa en pruebas.
- El APK release se firma con la clave de depuración para el curso; no es una firma de publicación.

