# Catálogo Digital Demo

Aplicación Flutter de catálogo de productos para Demo (filtros, refrigerantes,
sistema eléctrico y mantenimiento), multiplataforma y con enfoque *offline-first*.

## 📱 Características

- **Multiplataforma**: Android (API 24+), iOS (13+) y Web. La capa de datos es
  intercambiable; añadir escritorio requiere `sqflite_common_ffi` (no incluido).
- **Catálogo real de demo**: 48 productos sembrados en 4 categorías, 6 marcas y
  4 aplicaciones, con precios, stock, vehículos compatibles y especificaciones.
- **Arquitectura limpia**: `domain` (entidades + casos de uso) → `data`
  (repositorio + fuentes de datos) → `presentation` (Riverpod + GoRouter).
- **Persistencia por plataforma**:
  - Android/iOS: SQLite con `sqflite`.
  - Web: fuente de datos en memoria, porque `sqflite` y `path_provider` no
    existen en el navegador. El arranque es el mismo en todas las plataformas.
- **Offline-first**: las imágenes del catálogo son assets locales, no requieren
  red para verse.
- **Internacionalización** ES/EN con `flutter_localizations` y ARB.
- **Tema claro/oscuro/automático** e idioma **persistidos** con
  `shared_preferences`.
- **UI accesible y adaptable**: colores semánticos con contraste ≥ 4.5:1,
  tipografía escalable sin desbordes en el grid, contraste y temas
  comprobados con pruebas, encabezados y etiquetas semánticas, respeto a
  movimiento reducido, controles con objetivos táctiles de 44–48 px y un
  ancho máximo de contenido en escritorio.
- **Carga web cuidada**: splash de marca en `web/index.html` que se retira en
  el primer frame de Flutter, en lugar de una pantalla en blanco.
- **Arranque web optimizado**: `preconnect` a los CDN de Flutter y fuentes,
  `preload` de `main.dart.js` y sin `cached_network_image`; el build
  WebAssembly se probó y se descartó por cargar más y tardar más en el perfil
  medido.
- **Favoritos persistentes**: marca productos desde el listado, la búsqueda o
  la ficha y consúltalos en la pantalla de Favoritos.
- **Búsqueda** con debounce por nombre, descripción, SKU, código de barras,
  **marca y categoría**, con historial de búsquedas recientes persistente.
- **Orden y filtro**: ordena por relevancia, nombre o precio y filtra solo
  productos disponibles en la lista de categoría y en la búsqueda.
- **Ficha completa**: galería con transición Hero, oferta, unidades en stock,
  especificaciones, compatibilidades y copia del código del producto.
- **Contacto directo**: botones de WhatsApp y correo con mensaje prellenado
  (producto y SKU) desde cada ficha.
- **Escaneo** de códigos con `mobile_scanner` v5: abre directamente la ficha,
  controla la linterna y evita lecturas duplicadas.
- **Conteo real de productos** por categoría, calculado desde el catálogo.

## 🏗️ Tecnologías

| Área | Paquete |
|---|---|
| Estado | `flutter_riverpod` v2 |
| Navegación | `go_router` v13 |
| Persistencia | `sqflite` (móvil/escritorio), en memoria (web), `shared_preferences` (ajustes) |
| Modelos | `json_annotation` + `json_serializable` |
| Escaneo | `mobile_scanner` v5 |
| Imágenes | `Image.network` + ilustraciones locales |
| Contacto | `url_launcher` (WhatsApp y email) |
| Ajustes y favoritos | `shared_preferences` |

## 🚀 Repositorios

- **Código fuente (privado)**: https://github.com/gmolina75/catalogo-demo
- **Build web (público)**: https://github.com/gmolina75/catalogo-gio
- **Sitio**: https://catalogo.giancarlomolina.com

## 📐 Producto y diseño

- [PRODUCT.md](PRODUCT.md): usuarios, propósito, capacidades y límites del producto.
- [DESIGN.md](DESIGN.md): paleta semántica, tipografía, layout, componentes y reglas visuales.

## 📦 Estado

| Comprobación | Resultado |
|---|---|
| `flutter analyze` | ✅ 0 issues |
| `flutter test` | ✅ 112 pruebas |
| `flutter build web --release` | ✅ |
| `flutter build apk --debug` | ✅ (release requiere keystore, ver abajo) |

> El APK de release requiere un keystore propio: copia
> `android/key.properties.example` a `android/key.properties` y complétalo. Sin
> ese archivo el build de release usa la firma *debug* para que
> `flutter run --release` siga funcionando.

### Validación web

- Lighthouse 13.9.1 sobre https://catalogo.giancarlomolina.com (Chrome headless):
  móvil **71** (FCP/LCP 1.0 s, TBT 1.49 s, CLS 0) y escritorio **93**
  (FCP/LCP 0.3 s, TBT 0.2 s, CLS 0).
- Carga validada sin errores de consola en Chromium, **WebKit** (iPhone 13 y
  escritorio) y **Firefox 162**; el árbol AX expone encabezados, imágenes y
  botones con nombre.
- Pendiente: dispositivos físicos Android/iOS, Safari real, TalkBack/VoiceOver
  y flujo de permisos de cámara; el emulador Android de este host no es estable.

## 🧱 Estructura

```
lib/
  core/            # DI, router, tema, ajustes y providers globales
  features/
    catalog/
      data/        # modelos, datasources (sqflite / memoria), repositorio, seed
      domain/      # entidades y casos de uso
      presentation/# páginas, providers y widgets del catálogo
    scanner/       # escaneo de códigos
    search/        # búsqueda
    settings/      # idioma, tema, información
  l10n/            # ARB + localizaciones generadas
assets/
  data/seed_catalog.json   # catálogo sembrado
  images/products/         # imágenes locales de los productos
  icons/                   # iconos de categorías/aplicaciones
```

La selección de la fuente de datos es un *conditional export*
(`catalog_data_source_factory.dart`): `dart:io` nunca entra en el grafo del
build web.

## 🔧 Desarrollo

```bash
flutter pub get
flutter gen-l10n        # tras editar lib/l10n/*.arb
flutter analyze
flutter test
flutter run -d chrome
flutter run -d android
flutter build web --release
flutter build apk --release
```

Requisitos: Flutter 3.24+ (probado con 3.47.2 / Dart 3.13.2).

### Regenerar modelos JSON

```bash
dart run build_runner build --delete-conflicting-outputs
```

### Añadir productos

Edita `assets/data/seed_catalog.json` (mismas claves que `ProductModel`) y
coloca la imagen en `assets/images/products/`. La lista de assets de
`pubspec.yaml` incluye esa carpeta explícitamente. El seed es idempotente: se
puede llamar en cada arranque sin duplicar filas.

## ⚠️ Limitaciones conocidas

- El catálogo web es de solo lectura y se recarga desde el seed en cada visita
  (no hay base de datos en el navegador).
- El escáner necesita cámara real; en web depende del navegador y de HTTPS.
- Los contactos usan el número de WhatsApp y el correo definidos en
  `lib/core/constants/app_constants.dart`; son datos de demo.
- Las imágenes de producto son ilustraciones de categoría generadas y se
  identifican como «Imagen ilustrativa» en la ficha; no son fotografías de producto.
- Los datos son de demo; no hay integración con un backend/ERP.

## 📄 Licencia

Este proyecto es propiedad del desarrollador.
