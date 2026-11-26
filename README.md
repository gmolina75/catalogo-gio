# Inverneg Catálogo Digital

Aplicación Flutter para catálogo de productos de Inverneg S.A., especializada en filtros, refrigerantes y equipos eléctricos.

## 📱 Características

- Multiplataforma: Android (API 21+), iOS (13+), Web
- Arquitectura: Clean Architecture + Riverpod v2
- Persistencia: sqflite (offline-first con datos seed)
- Internacionalización: Español e Inglés
- Búsqueda por código de barras con Mobile Scanner v5
- Filtros por categoría

## 🏗️ Tecnologías

- Flutter 3.x
- Riverpod v2 (State Management)
- Go Router v13 (Navegación con deep linking)
- sqflite (Base de datos SQLite)
- Mobile Scanner v5 (Escaneo de códigos de barras)

## 🚀 Despliegue

Este proyecto está disponible en GitHub Pages.

### URL del sitio
https://catalogo.giancarlomolina.com

## 📦 Estado del Proyecto

✅ Build web exitoso  
✅ 42 pruebas pasando  
✅ 0 errores de análisis  
✅ 0 warnings  
⚠️ Android APK pendiente (problema SDK Android)

## 🔧 Desarrollo

### Requisitos

- Flutter 3.19+
- Dart SDK 3.13.0+
- Android Studio/IntelliJ IDEA (para Android/iOS)

### Instalación

```bash
git clone https://github.com/gmolina75/catalogo-gio.git
cd catalogo-gio
flutter pub get
flutter build web
```

### Ejecutar pruebas

```bash
flutter test
```

### Análisis estático

```bash
flutter analyze
```

## 📄 Licencia

Este proyecto es propiedad de Inverneg S.A.

## 👤 Autor

Giancarlo Molina - desarrollo Flutter