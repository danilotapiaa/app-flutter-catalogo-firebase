# services

## Propósito
Encapsula el acceso a servicios externos, en este caso Cloud Firestore, separando la lógica de persistencia de la capa de presentación (`views/`).

## Responsabilidades
- Realizar operaciones de escritura/lectura contra Firestore.
- Traducir errores de la capa de datos en valores simples (`bool`) que la UI pueda consumir sin conocer detalles de Firebase.
- No contiene widgets ni lógica de navegación.

## Arquitectura
Patrón "Service Layer" básico: una clase por servicio externo, con métodos asíncronos que devuelven resultados simples. La UI (`views/registro.dart`) instancia el servicio directamente (no se usa inyección de dependencias ni un `Provider`/`Riverpod`).

## Archivos

| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `firebase_service.dart` | Define `FirestoreServices`, con el método `addProducto(Producto)` que agrega un documento a la colección `"Producto"` de Firestore. | `cloud_firestore`, `dart:developer`, `models/producto_model.dart` |

## Flujo de funcionamiento
1. `views/registro.dart` construye un `Producto` desde el formulario.
2. Instancia `FirestoreServices()` y llama a `addProducto(producto)`.
3. `addProducto` serializa el modelo con `toJson()` y lo agrega a la colección `"Producto"` en Firestore.
4. Si ocurre una excepción, se registra con `developer.log` y se retorna `false`; si tiene éxito, retorna `true`.

## Dependencias
- `cloud_firestore` (paquete de Firebase).
- `lib/models/producto_model.dart` (tipo `Producto`).
- `dart:developer` (logging).

## Dependientes
- `lib/views/registro.dart`

## Clases y funciones principales
- `class FirestoreServices`: expone `db` (instancia de `FirebaseFirestore`) y `Future<bool> addProducto(Producto producto)`.

## Patrones utilizados
- Service Layer / Repository simplificado (sin abstracción de interfaz, acoplado directamente a Firestore).

## Posibles mejoras
- Extraer una interfaz (`ProductoRepository`) para poder sustituir la implementación en pruebas (mocking).
- Agregar métodos `getProductos`, `updateProducto`, `deleteProducto` para CRUD completo.
- Propagar el error real (no solo `bool`) para que la UI pueda mostrar mensajes específicos.
- Eliminar el guion bajo inicial en el parámetro `_producto` de `addProducto` (lint `no_leading_underscores_for_local_identifiers` detectado por `flutter analyze`).

## Notas técnicas
- El nombre de la colección de Firestore (`"Producto"`) está hardcodeado; convendría extraerlo a una constante compartida para evitar errores de tipeo entre `firebase_service.dart` y `views/lista.dart` (que también referencia `"Producto"` directamente).
