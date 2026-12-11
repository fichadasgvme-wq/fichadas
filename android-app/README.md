# GVME Fichadas · App Android

App Android (Capacitor) que abre el sistema de fichadas publicado en GitHub Pages.

- **Descarga (siempre la última versión):** https://github.com/fichadasgvme-wq/fichadas/releases/download/android/GVME-Fichadas.apk
- **Compilación:** automática con GitHub Actions (`.github/workflows/android.yml`) en cada cambio de esta carpeta. Firma con los secretos `ANDROID_KEYSTORE_BASE64` y `ANDROID_KEYSTORE_PASSWORD`.
- **Actualización obligatoria:** subir `minima` en `/android-version.json` al número de compilación que se exige; las versiones anteriores quedan bloqueadas con el botón de descarga.
- Los cambios de la app web (`index.html`) llegan solos a la app Android, sin APK nuevo.

