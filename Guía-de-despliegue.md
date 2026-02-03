# Guía de Despliegue – App Bar

---

## Introducción

Esta guía de despliegue explica cómo instalar y publicar la aplicación **App Bar**, desarrollada con **Flutter**, en las diferentes plataformas soportadas. Está orientada a desarrolladores o usuarios con conocimientos básicos que necesiten ejecutar o desplegar la aplicación correctamente.

---

## Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

* Visual Studio Code
* Flutter SDK (versión estable)
* Dart SDK (incluido con Flutter)
* Git
* Navegador web actualizado
* Emulador Android o dispositivo físico (opcional)

Para comprobar que Flutter está correctamente instalado:

```bash
flutter doctor
```

---

## Despliegue en Entorno Local (Windows / Linux / macOS)

### 1. Clonar el repositorio

```bash
git clone https://github.com/USUARIO/REPOSITORIO.git
```

Accede al directorio del proyecto:

```bash
cd app_bar
```

---

### 2. Obtener dependencias

Ejecuta el siguiente comando para instalar las dependencias del proyecto:

```bash
flutter pub get
```

---

### 3. Ejecutar la aplicación

#### En navegador (Flutter Web)

```bash
flutter run -d chrome
```

#### En emulador o dispositivo Android

```bash
flutter run
```

La aplicación se ejecutará automáticamente en el dispositivo seleccionado.

---

## Despliegue para Android (APK)

### 1. Compilar APK

```bash
flutter build apk
```

El archivo generado se encontrará en:

```
build/app/outputs/flutter-apk/app-release.apk
```

Este archivo puede instalarse directamente en un dispositivo Android.

---

## Despliegue para Web

### 1. Construir versión web

```bash
flutter build web
```

Los archivos generados se encontrarán en:

```
build/web/
```

---

### 2. Publicar en GitHub Pages

1. Copia el contenido de la carpeta `build/web`
2. Pégalo en la rama `gh-pages` del repositorio
3. Activa **GitHub Pages** desde la configuración del repositorio

La aplicación estará disponible en:

```
https://USUARIO.github.io/REPOSITORIO
```

---

## Verificación del Despliegue

* Comprobar que la aplicación inicia correctamente
* Verificar navegación y funciones principales
* Revisar posibles errores en consola

---

## Problemas Comunes

* **flutter doctor muestra errores:** revisar dependencias faltantes
* **No abre en navegador:** comprobar que Flutter Web está habilitado
* **Error de compilación:** revisar versiones de Flutter y Dart

---

## Soporte

Para cualquier problema relacionado con el despliegue, contacta con:

* **Email:** [[xoellaago@gmail.com](mailto:xoellaago@gmail.com)](mailto:xoellaago@gmail.com)

---

← [[Inicio](https://chatgpt.com/c/Home)](Home) | [[Manual de Usuario](https://chatgpt.com/c/Manual-de-Usuario)](Manual-de-Usuario)