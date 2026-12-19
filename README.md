# XVidCap-TRIXIE64 — PP4MNK

**A classic screen recorder adapted for Trixie64_XFCE_FUSILLI**  
**Un clásico de la grabación de pantalla adaptado a Trixie64_XFCE_FUSILLI**

[English](#english) | [Español](#español)

---

## English

### Introduction

XVidCap-TRIXIE64 is an adaptation of the classic XVidCap screen recorder for Trixie64_XFCE_FUSILLI, a Puppy Linux distribution based on Debian Trixie.

While developing Trixie64_XFCE_FUSILLI, I wanted to bring back some older applications that are still useful today. XVidCap is one of them: simple, lightweight and particularly convenient for recording selected areas of the desktop.

The purpose of this project is not to reinvent XVidCap, but to extend its useful life on a modern Linux system while respecting its original design.

### Features

- Portable 64-bit structure adapted to the Debian Trixie environment.
- Lightweight screen recording with a straightforward interface.
- Recording of selected desktop regions.
- Work on compatibility with modern libraries and the red recording-area border.
- Access to the original classic version directly from the new version.
- Dedicated `.desktop` launcher for quick integration with the XFCE panel and desktop.
- Designed to minimize unnecessary system modifications.

### New or classic version? Your choice

Users familiar with the original XVidCap can launch the classic version directly from the new version. There is no need to change your working habits if you prefer the traditional interface.

### Installation and launch

Extract the distributed portable package and place its application directory at `/opt/XVidCap-TRIXIE64`.

The expected launcher is:

```text
/opt/XVidCap-TRIXIE64/LAUNCH
```

If necessary, make it executable:

```bash
chmod +x /opt/XVidCap-TRIXIE64/LAUNCH
```

Launch it from your file manager or run:

```bash
/opt/XVidCap-TRIXIE64/LAUNCH
```

### Desktop and taskbar integration

A dedicated `.desktop` file has been created so that users can add a shortcut to their XFCE taskbar or desktop in seconds, without having to configure a launcher manually.

Copy the supplied `.desktop` file to `/usr/share/applications/` (system-wide, with appropriate permissions) or `~/.local/share/applications/` (current user). You can then locate the application in the menu and add it to the XFCE panel. Alternatively, copy the launcher to your desktop and mark it as trusted or executable if XFCE requests it.

The launcher expects the application to be installed at the path shown above.

### Compatibility and testing

The primary target is Trixie64_XFCE_FUSILLI (64-bit, XFCE, X11). Compatibility with other Puppy Linux releases or Debian-based distributions is not guaranteed. The recording-area border, recording output and classic-mode launch should be checked on each target system. Feedback from users is welcome.

### Credits and licensing

- **Original XVidCap:** credit belongs to the original XVidCap developers and contributors.
- **Trixie64 adaptation, portable integration and launcher:** PP4MNK.

Original project: https://xvidcap.sourceforge.net/

The original software and bundled components retain their respective licenses and copyright notices. This adaptation does not replace those licenses. When redistributing the adapted package, preserve applicable license notices and source-code obligations, and acknowledge the adaptation work by PP4MNK.

### Feedback

If you encounter a problem, please open a GitHub issue with your distribution, architecture, steps to reproduce it and any relevant terminal output.

**Newer does not necessarily mean better, and old does not necessarily mean obsolete.**

---

## Español

### Introducción

XVidCap-TRIXIE64 es una adaptación del clásico programa de grabación de pantalla XVidCap para Trixie64_XFCE_FUSILLI, una distribución Puppy Linux basada en Debian Trixie.

Durante el desarrollo de Trixie64_XFCE_FUSILLI he querido recuperar algunas aplicaciones antiguas que siguen siendo útiles hoy en día. XVidCap es una de ellas: sencilla, ligera y especialmente cómoda para grabar regiones seleccionadas del escritorio.

La intención de este proyecto no es reinventar XVidCap, sino prolongar su vida útil en un sistema Linux moderno, respetando su diseño original.

### Características

- Estructura portable de 64 bits adaptada al entorno Debian Trixie.
- Grabación de pantalla ligera con una interfaz sencilla.
- Grabación de regiones seleccionadas del escritorio.
- Trabajo de adaptación a bibliotecas modernas y sobre el recuadro rojo de la zona de grabación.
- Acceso a la versión clásica original directamente desde la nueva versión.
- Archivo `.desktop` específico para integrarlo rápidamente en el panel XFCE y en el escritorio.
- Diseñado para minimizar modificaciones innecesarias del sistema.

### ¿Versión nueva o clásica? Tú eliges

Si llevas años utilizando XVidCap y estás acostumbrado a su interfaz tradicional, puedes activar la versión clásica directamente desde la nueva versión. No necesitas cambiar tus hábitos de trabajo.

### Instalación y ejecución

Descomprime el paquete portable distribuido y coloca su directorio en `/opt/XVidCap-TRIXIE64`.

El lanzador previsto es:

```text
/opt/XVidCap-TRIXIE64/LAUNCH
```

Si fuera necesario, dale permisos de ejecución:

```bash
chmod +x /opt/XVidCap-TRIXIE64/LAUNCH
```

Puedes iniciarlo desde el gestor de archivos o mediante:

```bash
/opt/XVidCap-TRIXIE64/LAUNCH
```

### Integración en el escritorio y la barra de tareas

He creado un archivo `.desktop` específico para que puedas añadir un acceso directo a la barra de tareas de XFCE o al escritorio en cuestión de segundos, sin tener que configurar manualmente un lanzador.

Copia el archivo `.desktop` suministrado a `/usr/share/applications/` (para todo el sistema, con los permisos adecuados) o a `~/.local/share/applications/` (para el usuario actual). Después podrás localizar la aplicación en el menú y añadirla al panel XFCE. También puedes copiar el lanzador al escritorio y marcarlo como confiable o ejecutable si XFCE lo solicita.

El lanzador presupone que la aplicación está instalada en la ruta indicada anteriormente.

### Compatibilidad y pruebas

El sistema objetivo es Trixie64_XFCE_FUSILLI (64 bits, XFCE, X11). No se garantiza la compatibilidad con otras versiones de Puppy Linux o distribuciones basadas en Debian. Conviene comprobar el recuadro de grabación, los archivos de vídeo generados y el lanzamiento del modo clásico en cada sistema. Los comentarios de los usuarios serán bienvenidos.

### Créditos y licencias

- **XVidCap original:** reconocimiento a sus desarrolladores y colaboradores originales.
- **Adaptación a Trixie64, integración portable y lanzador:** PP4MNK.

Proyecto original: https://xvidcap.sourceforge.net/

El software original y los componentes incluidos conservan sus respectivas licencias y avisos de copyright. Esta adaptación no sustituye dichas licencias. Al redistribuir el paquete adaptado, deben conservarse los avisos y cumplirse las obligaciones de publicación del código fuente que correspondan, reconociendo el trabajo de adaptación de PP4MNK.

### Comentarios y colaboración

Si encuentras algún problema, abre una incidencia en GitHub indicando la distribución, arquitectura, pasos para reproducirlo y los mensajes relevantes de la terminal.

**Lo nuevo no es necesariamente mejor, y lo antiguo no es necesariamente obsoleto.**

---

**PP4MNK — Trixie64_XFCE_FUSILLI**
