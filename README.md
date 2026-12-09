# Orden y Caos V3.0 — Proyecto Android

Este paquete contiene el juego web V3.0 y la configuración para generar una APK Android mediante GitHub Actions. No requiere instalar Android Studio en tu computadora.

## Subir a GitHub
1. Descomprime este ZIP en tu computadora.
2. En el repositorio `orden-y-caos-android`, pulsa **Add file → Upload files** (si el repositorio está vacío, usa el enlace **upload an existing file**).
3. Abre la carpeta descomprimida y arrastra **todo su contenido** al área de carga. Deben incluirse `package.json`, `capacitor.config.json`, la carpeta `www` y la carpeta `.github`.
4. Pulsa **Commit changes**.

## Obtener la APK
1. En GitHub, abre la pestaña **Actions** del repositorio.
2. Selecciona **Construir APK de Orden y Caos**.
3. Si no comenzó automáticamente, pulsa **Run workflow** y confirma con el botón verde.
4. Espera a que el trabajo termine con marca verde.
5. Abre la ejecución completada, baja a **Artifacts** y descarga `Orden-y-Caos-V3.0-APK`.
6. Descomprime el ZIP descargado. Dentro estará `app-debug.apk`, que puedes transferir a tu Android para instalar y probar.

## Importante
- Esta es una APK de depuración para pruebas, no una versión firmada para publicar en Google Play.
- La compilación ocurre en los servidores de GitHub Actions.
- La primera compilación puede tardar varios minutos.
- Si GitHub muestra un error, comparte una captura de la pestaña **Actions** para revisar el mensaje.
