# app-flutter-catalogo-firebase

Aplicación móvil Flutter de catálogo de productos, conectada a una base de datos externa **Firebase (Cloud Firestore)** para almacenamiento y consulta en tiempo real. Proyecto de laboratorio universitario (2.1 — Crear un proyecto de aplicación móvil y conectarse a base de datos Firebase externa).

## Stack

- **Flutter** 3.x / **Dart** ^3.10.1
- **firebase_core** ^4.4.0
- **cloud_firestore** ^6.1.2 — base de datos NoSQL en tiempo real
- Arquitectura por capas: `models/` (entidades), `services/` (acceso a Firestore), `views/` (UI)

## Cómo ejecutar

Requisitos: [Flutter SDK](https://docs.flutter.dev/get-started/install) y un proyecto propio de Firebase.

> ⚠️ **Importante — configuración de Firebase requerida.** Este repositorio **no incluye** un `lib/firebase_options.dart` funcional: ese archivo lo genera el FlutterFire CLI y contiene identificadores propios de un proyecto Firebase concreto (no es código genérico reutilizable tal cual). Para ejecutar la app necesitas tu propio proyecto Firebase. Ver la sección "Credenciales y configuración de Firebase" más abajo.

```bash
# 1. Instalar dependencias
flutter pub get

# 2. Generar tu propio lib/firebase_options.dart (requiere cuenta de Firebase)
dart pub global activate flutterfire_cli
firebase login
flutterfire configure

# 3. Ejecutar la app
flutter run
```

Para verificar el análisis estático del código:

```bash
flutter analyze
```

## Estado actual

- `flutter analyze` corre con **0 errores**. Quedan 3 avisos `info` preexistentes de estilo/lint (parámetro con guion bajo inicial, nombre de clase `inicio` que no sigue `UpperCamelCase`, falta de anotación de tipo) — sin impacto funcional; ver detalle en `lib/services/README.md` y `lib/views/README.md`.
- Funcionalidad: pantalla de inicio informativa, registro de nuevos productos (formulario con validación) y listado en tiempo real de productos vía `StreamBuilder` sobre Firestore, con vista de detalle.
- Persistencia: únicamente creación y lectura de productos (`Producto { nombre, descripcion }`); no incluye edición ni borrado desde la UI.

## Credenciales y configuración de Firebase

`lib/firebase_options.dart` es generado automáticamente por el FlutterFire CLI y contiene los identificadores (`apiKey`, `appId`, `projectId`, `messagingSenderId`, `storageBucket`) de un proyecto Firebase de **pruebas/laboratorio** usado para desarrollar este ejercicio.

Contexto de la decisión tomada sobre este archivo:

- Las `apiKey` de Firebase para apps cliente (Android/iOS/Web) **no son secretos por diseño** de Google: identifican el proyecto ante los servicios de Firebase, pero el acceso real a los datos está controlado por las **reglas de seguridad de Firestore**, no por la privacidad de esta clave ([documentación oficial](https://firebase.google.com/docs/projects/api-keys)). Por eso no se trató como un secreto crítico que haya que "revocar" o rotar.
- Aun así, se decidió **no dejarlo como configuración por defecto versionada del repo**, para no acoplar a cualquier persona que clone este proyecto a la base de datos Firebase de pruebas del autor original (evita consumo de cuota ajena y mezcla de datos de prueba de terceros).
- Acciones tomadas:
  - `lib/firebase_options.dart` se añadió a `.gitignore` (se mantiene en el disco local para que el proyecto siga compilando aquí mismo, pero no se subirá si este directorio se convierte en repositorio git).
  - Se dejó `lib/firebase_options.dart.example` con la misma forma del archivo real pero con valores placeholder, como referencia de qué debe generar `flutterfire configure`.
  - Se copiaron los valores actuales (del proyecto Firebase de pruebas) a `CREDENCIALES_NO_SUBIR.txt`, también ignorado por git, únicamente como referencia de lo que había configurado originalmente el laboratorio.
- No se encontró ningún otro secreto real hardcodeado en el proyecto (se revisó exhaustivamente por API keys, tokens, contraseñas, reglas de Firestore con credenciales de administrador, etc. — no hay archivo de reglas de Firestore ni `google-services.json` en este repositorio).

## Estructura del repositorio

Convención de idioma adoptada en este proyecto: los nombres de carpeta (`models`, `services`, `views`) se mantienen en inglés (términos de arquitectura estándar en Flutter) pero en minúsculas snake_case; el resto del código (clases de dominio, variables, comentarios y textos de UI) está y permanece en **español**, que es el idioma predominante real del código (`Producto`, `nombre`, `descripcion`, `Registro`, mensajes de validación, etc.).

```
app-flutter-catalogo-firebase/
├── README.md
├── CREDENCIALES_NO_SUBIR.txt      (ignorado por git — referencia local, no subir)
├── .gitignore
├── analysis_options.yaml
├── pubspec.yaml
├── pubspec.lock
├── lib/
│   ├── main.dart
│   ├── firebase_options.dart          (generado por FlutterFire CLI — ignorado por git)
│   ├── firebase_options.dart.example  (plantilla con placeholders, sí versionada)
│   ├── models/
│   │   ├── README.md
│   │   └── producto_model.dart
│   ├── services/
│   │   ├── README.md
│   │   └── firebase_service.dart
│   └── views/
│       ├── README.md
│       ├── inicio.dart
│       ├── registro.dart
│       ├── lista.dart
│       ├── producto_card.dart
│       └── producto_page.dart
├── test/
│   └── widget_test.dart
├── android/   (no modificado)
└── ios/       (no modificado)
```

### Tabla de cambios de nombre

| Original | Nuevo | Motivo |
|---|---|---|
| `lib/Models/` | `lib/models/` | Unificar carpetas a minúsculas snake_case, convención estándar de Dart/Flutter. |
| `lib/Services/` | `lib/services/` | Igual que arriba. |
| `lib/Views/` | `lib/views/` | Igual que arriba. |
| `lib/Models/Producto_Model.dart` | `lib/models/producto_model.dart` | Nombre de archivo a snake_case minúsculas estándar de Dart. |
| `lib/Views/Lista.dart` | `lib/views/lista.dart` | Igual que arriba. |
| `lib/Views/Producto_card.dart` | `lib/views/producto_card.dart` | Igual que arriba. |
| `lib/Views/Producto_page.dart` | `lib/views/producto_page.dart` | Igual que arriba. |
| `lib/Views/Registro.dart` | `lib/views/registro.dart` | Igual que arriba. |
| `lib/Views/inicio.dart` | `lib/views/inicio.dart` | Ya estaba en minúsculas; solo cambió de carpeta. |
| `lib/Services/firebase_service.dart` | `lib/services/firebase_service.dart` | Ya estaba en minúsculas; solo cambió de carpeta. |

### Carpetas creadas/eliminadas

- Creadas (resultado final tras renombrar): `lib/models/`, `lib/services/`, `lib/views/`.
- Eliminadas (renombradas, ya no existen con su casing original): `lib/Models/`, `lib/Services/`, `lib/Views/`.
- No quedaron carpetas vacías tras el proceso.

### Archivos movidos

Todos los archivos de `lib/Models/`, `lib/Services/` y `lib/Views/` se movieron (y renombraron según la tabla anterior) a `lib/models/`, `lib/services/` y `lib/views/` respectivamente. `lib/firebase_options.dart` y `lib/main.dart` se dejaron intactos en la raíz de `lib/` (no se movieron, según recomendación explícita de la tarea).

### Código eliminado

- `lib/Views/Logo.dart` (widget `Logo`, `Placeholder`): se eliminó por ser código muerto. Verificado exhaustivamente con búsqueda de texto en todo `lib/` y `test/`: no existía ningún `import` ni referencia a `Logo` fuera de su propio archivo de definición.

### Mejoras arquitectónicas realizadas

- Estructura de carpetas consistente con la convención estándar de Dart/Flutter (minúsculas, snake_case).
- Todos los imports internos del paquete (`package:laboratorio2u3/...`) actualizados y verificados con búsqueda exhaustiva (no quedan referencias a rutas o nombres antiguos).
- Documentación (`README.md`) agregada en cada carpeta de `lib/` explicando propósito, responsabilidades, arquitectura y dependencias.
- Eliminación de código muerto (`Logo.dart`) que no aportaba valor y podía confundir a futuros mantenedores.
- `lib/firebase_options.dart` movido fuera del control de versiones (`.gitignore`) con plantilla `.example` y copia de referencia en `CREDENCIALES_NO_SUBIR.txt`, evitando acoplar a futuros clonadores al proyecto Firebase de pruebas del autor.
- `flutter analyze` corre limpio de errores tras el refactor (solo quedan 3 avisos `info` preexistentes, no relacionados con el renombrado — ver sección de verificación abajo).

### Verificación realizada

- `flutter analyze` ejecutado desde la raíz del proyecto: **0 errores**. Solo 3 hallazgos de nivel `info` (preexistentes al refactor, no introducidos por el renombrado):
  - `lib/services/firebase_service.dart:12` — parámetro con guion bajo inicial (`no_leading_underscores_for_local_identifiers`).
  - `lib/views/inicio.dart:3` — nombre de clase `inicio` no sigue UpperCamelCase (`camel_case_types`).
  - `lib/views/registro.dart:36` — falta anotación de tipo en `_saveForm()` (`strict_top_level_inference`).
- Búsqueda exhaustiva (`grep`) confirmó que no quedan referencias a `Models/`, `Services/`, `Views/` (con mayúscula) ni a los nombres de archivo antiguos (`Producto_Model`, `Producto_card`, `Producto_page`) en `lib/` ni `test/`.
- `lib/firebase_options.dart` no fue movido ni renombrado; se verificó que `lib/main.dart` no lo importa directamente (Firebase se inicializa con `Firebase.initializeApp()` sin pasar `options`), por lo que no había ningún import que actualizar en `main.dart`.
- Revisión de seguridad: se buscó exhaustivamente (`apiKey`, `password`, `secret`, `token`, `private_key`, etc.) en todo el código y archivos de configuración del proyecto. El único hallazgo fueron las `apiKey` cliente de Firebase en `lib/firebase_options.dart`, tratadas según lo descrito en la sección "Credenciales y configuración de Firebase". No se encontraron reglas de Firestore, `google-services.json`, tokens de servicio ni contraseñas en el repositorio.

## Tareas futuras sugeridas

- Corregir los 3 avisos de `flutter analyze` listados arriba (no se tocaron en este refactor por ser cambios de lógica/nomenclatura de clases, fuera del alcance de "solo renombrar archivos/carpetas").
- Mover el acceso directo a Firestore en `lib/views/lista.dart` hacia `lib/services/firebase_service.dart` para respetar mejor la separación de capas (ver `lib/views/README.md`).
- Renombrar las funciones `menuFromJson`/`menuToJson` en `lib/models/producto_model.dart` a `productoFromJson`/`productoToJson` (nombre heredado de una plantilla genérica).
- Ampliar `FirestoreServices` con operaciones de lectura/actualización/eliminación (actualmente solo soporta creación).
- Agregar pruebas de widget reales para `Registro`, `Lista`, `ProductoPage` y `CardProducto` (el `test/widget_test.dart` actual es la plantilla por defecto de Flutter y no corresponde a la app real).
- Añadir reglas de seguridad de Firestore explícitas al repositorio (por ejemplo en un archivo `firestore.rules` versionado) en vez de depender de la configuración por defecto de la consola de Firebase.
- Corregir el `appId` de iOS en la configuración de Firebase (actualmente usa un identificador de tipo `android:...`, ver nota en `CREDENCIALES_NO_SUBIR.txt`).

## Licencia y autor

- **Autor**: _(placeholder — completar con el nombre del autor)_
- **Licencia**: _(placeholder — este proyecto no define una licencia explícita; añadir un archivo `LICENSE` si se desea publicar formalmente, por ejemplo MIT)_
