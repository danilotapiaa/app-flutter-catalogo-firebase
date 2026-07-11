# views

## Propósito
Contiene todos los widgets de pantalla (páginas) y componentes visuales de la aplicación: la navegación principal se arma en `main.dart` combinando estas vistas.

## Responsabilidades
- Renderizar la interfaz de usuario (pantallas e items de lista).
- Manejar el estado local de formularios y streams de datos.
- Delegar la persistencia a `services/` y usar los tipos de `models/` para tipar los datos mostrados.
- No debe contener lógica de acceso directo a Firestore más allá de streams de lectura simples (ver nota técnica sobre `lista.dart`).

## Arquitectura
Vistas Flutter estándar (`StatelessWidget`/`StatefulWidget`) organizadas por pantalla. La navegación entre vistas se hace con `Navigator.push` (para detalle/registro) y con un `BottomNavigationBar`/`Drawer` en `main.dart` para las tres secciones principales (Inicio, Registro, Lista).

## Archivos

| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `inicio.dart` | Pantalla de bienvenida/portada con datos institucionales y del estudiante. Widget estático, sin lógica de datos. | `flutter/material.dart` |
| `registro.dart` | Formulario para crear un nuevo `Producto` y guardarlo vía `FirestoreServices`. | `models/producto_model.dart`, `services/firebase_service.dart` |
| `lista.dart` | Lista en tiempo real de productos usando un `StreamBuilder` sobre la colección `"Producto"` de Firestore; navega a `registro.dart` (crear) y renderiza `producto_card.dart` por cada documento. | `models/producto_model.dart`, `views/producto_card.dart`, `views/registro.dart`, `cloud_firestore` |
| `producto_card.dart` | Widget `CardProducto`: tarjeta que muestra nombre/descripción de un `Producto` y navega al detalle (`producto_page.dart`) al tocarla. | `models/producto_model.dart`, `views/producto_page.dart` |
| `producto_page.dart` | Widget `ProductoPage`: pantalla de detalle de un `Producto`. | `models/producto_model.dart` |

## Flujo de funcionamiento
1. `main.dart` monta `inicio`, `Registro` y `Lista` como las tres secciones navegables.
2. En `Lista`, un `StreamBuilder` escucha la colección Firestore y construye una `CardProducto` por cada documento.
3. Al tocar una `CardProducto`, se navega a `ProductoPage` mostrando el detalle.
4. Desde `Lista` también se puede navegar a `Registro` (botón flotante) para crear un nuevo producto, que al guardarse usa `FirestoreServices.addProducto`.

## Dependencias
- `flutter/material.dart`
- `cloud_firestore` (usado directamente en `lista.dart`)
- `lib/models/producto_model.dart`
- `lib/services/firebase_service.dart` (usado por `registro.dart`)

## Dependientes
- `lib/main.dart` (importa `inicio`, `registro`, `lista`)

## Clases y funciones principales
- `class inicio` (StatelessWidget) — nombre en minúscula, ver nota técnica.
- `class Registro` / `_RegistroState` — formulario con validación (`_validateName`, `_validateDescripcion`) y guardado (`_saveForm`).
- `class Lista` / `_ListaState` — lista reactiva basada en `StreamBuilder`.
- `class CardProducto` — tarjeta de producto individual.
- `class ProductoPage` — vista de detalle de un producto.

## Patrones utilizados
- Composición de widgets Flutter estándar.
- `StreamBuilder` para UI reactiva sobre datos de Firestore.
- Navegación imperativa con `Navigator.push`/`Navigator.pop`.

## Posibles mejoras
- Mover el acceso directo a `FirebaseFirestore.instance` en `lista.dart` hacia `services/firebase_service.dart` (actualmente `lista.dart` consulta Firestore directamente en vez de pasar por la capa de servicio, rompiendo la separación de responsabilidades).
- Renombrar la clase `inicio` a `Inicio` (UpperCamelCase) — señalado por `flutter analyze` (`camel_case_types`), no se cambió en este refactor para no alterar lógica/nombres de clase fuera del alcance de renombrado de archivos.
- Agregar manejo de errores más granular en `registro.dart` (actualmente solo hay validación de campo vacío).
- Extraer estilos y textos repetidos (p. ej. `Theme.of(context).textTheme.headlineMedium`) a un tema compartido.

## Notas técnicas
- `lista.dart` consulta Firestore directamente (`FirebaseFirestore.instance.collection("Producto")`) en lugar de usar `FirestoreServices`; se documenta aquí tal cual está en el código, ya que corregirlo implicaría cambiar lógica de negocio, fuera del alcance de esta tarea de renombrado.
- El archivo `logo.dart` (antes `Views/Logo.dart`) se eliminó de este refactor por ser código muerto: definía un widget `Logo` que no era importado ni referenciado en ningún otro archivo del proyecto (confirmado con búsqueda exhaustiva en `lib/` y `test/`).
