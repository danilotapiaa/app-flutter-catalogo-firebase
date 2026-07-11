# models

## Propósito
Contiene las clases de datos (modelos) que representan las entidades de negocio de la aplicación y su serialización/deserialización hacia y desde JSON, para interoperar con Cloud Firestore.

## Responsabilidades
- Definir la forma de los datos que se guardan y leen de Firestore.
- Proveer métodos de conversión `fromJson` / `toJson`.
- No contiene lógica de UI ni de acceso a red/base de datos.

## Arquitectura
Sigue un patrón simple de "Modelo POJO/DTO" típico en apps Flutter pequeñas: clases planas con campos opcionales y funciones libres de ayuda (`menuFromJson`, `menuToJson`) para (de)serializar.

## Archivos

| Nombre del archivo | Función | Dependencias importantes |
|---|---|---|
| `producto_model.dart` | Define la clase `Producto` (campos `nombre`, `descripcion`), constructor `Producto.init()` con valores por defecto, y las funciones `menuFromJson`/`menuToJson` y los métodos `fromJson`/`toJson` de la clase. | `dart:convert` |

## Flujo de funcionamiento
1. `services/firebase_service.dart` recibe una instancia de `Producto` y llama a `toJson()` para enviarla a Firestore.
2. `views/lista.dart` recibe documentos crudos (`Map<String, dynamic>`) desde un `StreamBuilder` de Firestore y usa `Producto.fromJson(...)` para reconstruir el objeto tipado.
3. `views/registro.dart` crea un `Producto` vacío con `Producto.init()` para enlazarlo a un formulario.

## Dependencias
- `dart:convert` (para `json.encode` / `json.decode`).

## Dependientes
- `lib/services/firebase_service.dart`
- `lib/views/lista.dart`
- `lib/views/producto_card.dart`
- `lib/views/producto_page.dart`
- `lib/views/registro.dart`

## Clases y funciones principales
- `class Producto`: modelo principal con `nombre` y `descripcion` (ambos `String?`).
- `factory Producto.fromJson(Map<String, dynamic> json)`
- `factory Producto.init()`
- `Map<String, dynamic> toJson()`
- `Producto menuFromJson(String str)` / `String menuToJson(Producto data)`: funciones de conveniencia de nivel de archivo.

## Patrones utilizados
- Data Transfer Object (DTO) / modelo plano.
- Factory constructors para creación controlada de instancias.

## Posibles mejoras
- Marcar los campos como `required` o usar `late` si nunca deberían ser `null` una vez creado el objeto (actualmente son `String?`).
- Agregar un campo `id` para poder actualizar/eliminar documentos de Firestore (actualmente solo se soporta creación).
- Añadir pruebas unitarias de serialización/deserialización.
- Considerar `equatable` o `==`/`hashCode` para comparar instancias de `Producto`.

## Notas técnicas
- El nombre de las funciones libres (`menuFromJson`/`menuToJson`) hace referencia a "menu" y no a "Producto"; es un remanente de una plantilla genérica y podría renombrarse a `productoFromJson`/`productoToJson` en una futura limpieza (no se modificó en este refactor para no alterar lógica/API existente).
