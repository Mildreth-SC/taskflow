# TaskFlow - Entrega final, sesión 16

Autora: Guanoluisa Moreira Mildreth Xiomara. Fecha de preparación: 5 de diciembre de 2026.

## Repositorio y avance

https://github.com/Mildreth-SC/taskflow

El historial tiene más de 16 commits reales. Consultar: https://github.com/Mildreth-SC/taskflow/commits/main/

## Problema y solución

TaskFlow permite organizar tareas desde Android: consultar lista y detalle, crear, editar, completar y eliminar, buscar por título y filtrar por estado y prioridad. Incluye preferencias de nombre, tema y último filtro, mensajes de error y reintento.

## Arquitectura

Se usa MVVM: pantallas y widgets observan TasksViewModel y SettingsViewModel con Provider. TaskRepository separa la presentación de los datos. RemoteTaskRepository llama a TaskApiService, que utiliza Dio. UserPreferences guarda las preferencias con shared_preferences. Las pruebas sustituyen dependencias con repositorios falsos y MemoryStore.

![Arquitectura](evidencias/sesion-15-arquitectura.png)

## API

JSONPlaceholder: https://jsonplaceholder.typicode.com/todos

Se realizan GET, POST, PATCH y DELETE. El servicio simula las escrituras: los cambios no quedan guardados en el servidor al recargar. No requiere autenticación.

## Construcción e instalación

```sh
flutter pub get
flutter analyze
flutter test
flutter build apk --release
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

APK de curso: [Descargar APK](../entrega/TaskFlow-release.apk). Versión 1.0.0+1, paquete com.example.taskflow. Compilación release firmada con la clave de depuración, adecuada para la evaluación, no para publicar en una tienda.

## Pruebas y evidencias

La sesión 15 dejó 75 pruebas correctas y análisis limpio. Las nuevas salidas de análisis, pruebas y compilación se conservan en docs/evidencias/sesion-16-*.txt.

Las cuatro capturas siguientes son evidencias reales ya incluidas en el repositorio de las sesiones 10, 11 y 14; se reutilizan con su procedencia explícita. No son capturas nuevas del APK release ni de un Redmi.

### Lista y filtros

![Lista y filtros](evidencias/sesion-14-02-todas.png)

### Detalle de tarea

![Detalle de tarea](evidencias/sesion-10-05-detalle-antes.png)

### Formulario de creación

![Formulario de creación](evidencias/sesion-10-02-formulario-crear.png)

### Error recuperable

![Error recuperable](evidencias/sesion-11-01-error-sin-conexion.png)

## Aceptación y límites de verificación

Las pruebas automatizadas cubren lista, detalle, navegación, validación, creación y errores recuperables. La comprobación manual de esos cuatro flujos en un Redmi queda pendiente: no se encontró un teléfono conectado. El APK release se instaló correctamente con adb install -r (Success) en el emulador Pixel 10 el 5 de diciembre de 2026. Se verificó versión 1.0.0 y ausencia de DEBUGGABLE; registro: evidencias/sesion-16-instalacion.txt. No se ejecutó una nueva aceptación manual de los cuatro flujos en esta compilación; las capturas anteriores no acreditan esa comprobación.

## Limitaciones y próximos pasos

- La API no conserva escrituras; hace falta un backend persistente para producción.
- El nombre guardado no constituye una sesión autenticada.
- No existe base de datos local de tareas ni sincronización sin conexión.
- Para distribución pública falta una firma propia de publicación.
- Próximas mejoras: base de datos local, autenticación, notificaciones y publicación.

## Integridad del APK

SHA-256: `4aaa114c01e8e3ff9b06b060b0ff4ed013f84140205dda795268adaa16be2122`

Tamaño: 54,315,129 bytes.
