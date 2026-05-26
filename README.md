# 🚀 Setup Flutter - 42 Málaga (Goinfre)

Un script interactivo para automatizar la instalación y configuración del entorno de desarrollo de **Flutter y Dart** en el disco local (`goinfre`) de los ordenadores del campus 42 Málaga.

## ⚠️ El Problema

Por defecto, nuestro espacio personal se guarda en un almacenamiento en red. Esto es fantástico para no perder código, pero **terrible para el rendimiento de las herramientas de compilación**. 

Si instalas el SDK de Flutter y el de Android en el almacenamiento en red, te enfrentarás a:
- Tiempos de descarga y compilación eternos.
- Congelaciones constantes en editores como Antigravity o VS Code (debido a que el *Dart Analysis Server* colapsa la red leyendo miles de archivos por segundo).
- Errores de caché y rutas fantasma en herramientas nativas (Ninja, CMake, Snap).

## 💡 La Solución

Este script mueve toda la carga pesada al `goinfre` (el disco duro sólido local de la máquina donde estás sentado), consiguiendo que el autocompletado sea instantáneo y las compilaciones vuelen.

### 📥 Instalación Rápida (One-Liner)

Abre una terminal limpia en tu Mac/Ubuntu y ejecuta este comando para lanzar el asistente interactivo:

```bash
curl -sO https://gist.githubusercontent.com/pablovilchez/d91c235acf417a4f44bd20eb6f356839/raw/setup_flutter_42mlg.sh && chmod +x setup_flutter_42mlg.sh && ./setup_flutter_42mlg.sh
```

## 🛠️ ¿Qué hace este script bajo el capó?

Al elegir la **Opción 1** en el menú, el script realiza las siguientes tareas de forma segura y automatizada:

1. **Estructura de carpetas:** Crea el entorno base en `~/goinfre/flutter_dev`.
2. **Descarga del SDK:** Clona la rama estable de Flutter directamente de GitHub.
3. **Optimización de caché:** Crea enlaces simbólicos para reubicar las carpetas ocultas `.gradle` y `.android` al disco rápido.
4. **Toolchain de Linux:** Instala el binario de compilación `ninja` y crea un bypass para `eglinfo` (resolviendo los errores clásicos de *mesa-utils* en Ubuntu).
5. **Configuración de Android:** Abre un asistente guiado para que instales las *Command-line Tools* en Android Studio y acepta automáticamente las licencias de Google.
6. **Persistencia del PATH:** Inyecta las variables de entorno necesarias en tu archivo `~/.zshrc` (con una marca identificativa para poder borrarlas fácilmente).

## 🔄 Persistencia y Hábitos de Trabajo

El `goinfre` es un almacenamiento **temporal**. Al cerrar sesión o reiniciar la máquina, el sistema borra todo su contenido para liberar espacio.

**¿Cómo trabajar sin perder nada?**
- Guarda siempre el código fuente de **tus proyectos** en tu repositorio remoto o en tu espacio persistente (por ejemplo, `/sgoinfre/students/tu_usuario/`).
- Las **herramientas de compilación** y los SDKs se quedarán en el `goinfre`.
- Cada vez que te sientes en una máquina nueva o reinicies, simplemente vuelve a lanzar el comando de instalación rápida antes de abrir tu IDE. El script detectará tu configuración anterior y te dejará el entorno listo en segundos.

## 🧹 Modo Limpieza

Si alguna vez necesitas resetear tu entorno por completo o liberar espacio, puedes lanzar el script con el argumento `clean` (o seleccionando la opción 2 en el menú principal). Esto borrará la carpeta del goinfre y limpiará automáticamente tu `.zshrc`.

## 👤 Autor

Creado por **Pablo Vilchez** (`pvilchez`).
Si tienes alguna duda, encuentras un bug o quieres mejorar el script, búscame por el campus, o escríbeme por Slack.
