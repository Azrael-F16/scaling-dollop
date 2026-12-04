# Atrapa Estrellas

Juego simple para celular: mueve la canasta con el dedo, atrapa estrellas y evita las bombas.

## Opción A: compilar en la nube (sin instalar nada)
1. Crea un repositorio nuevo en github.com y sube todo el contenido de esta carpeta
   (incluida la carpeta oculta .github).
2. Ve a la pestaña Actions y espera a que termine "Compilar APK" (unos 5 minutos).
3. Entra a la ejecución terminada y descarga el archivo "atrapa-estrellas-apk" (abajo, en Artifacts).
4. Descomprime el zip, pasa app-debug.apk al celular e instálalo
   (hay que permitir "instalar apps desconocidas").

## Opción B: compilar en tu computadora
Requiere Node.js, Java 17 y Android Studio (o el Android SDK).

    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug

El APK queda en android/app/build/outputs/apk/debug/app-debug.apk

## Probar sin APK
Abre www/index.html en el navegador del celular.
