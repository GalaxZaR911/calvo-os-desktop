<div align="center">

# CaLvo.OS

### DARK GOLD PROJECT

**Sin pelo, sin problemas.**

![Debian](https://img.shields.io/badge/Base-Debian%2013-A81D33?style=for-the-badge&logo=debian)
![Linux](https://img.shields.io/badge/Sistema-Linux-F4C95D?style=for-the-badge&logo=linux&logoColor=black)
![Architecture](https://img.shields.io/badge/Arquitectura-AMD64-101820?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-V2.2-F4C95D?style=for-the-badge)
![WM](https://img.shields.io/badge/Window%20Manager-i3-56B4FF?style=for-the-badge)
![Installer](https://img.shields.io/badge/Instalador-Calamares-202D3A?style=for-the-badge)

Una distribución Linux personalizada, ligera y con identidad propia.

[Descargar CaLvo.OS](#descargas-oficiales) |
[Versiones](#evolución-del-proyecto) |
[Instalación](#instalación-de-calvoos-v22) |
[Atajos](#atajos-de-teclado-v22)

</div>

---

## Índice

- [Acerca del proyecto](#acerca-del-proyecto)
- [Objetivos](#objetivos-del-proyecto)
- [Evolución](#evolución-del-proyecto)
- [V0.1 Genesis](#calvoos-v01--genesis)
- [V0.2 First Desktop](#calvoos-v02--first-desktop-alpha)
- [V2.2 Dark Gold WM](#calvoos-v22--dark-gold-wm)
- [Comparativa](#comparativa-de-versiones)
- [Descargas](#descargas-oficiales)
- [Instalación](#instalación-de-calvoos-v22)
- [Integridad](#verificación-de-integridad)
- [Tecnologías](#tecnologías-utilizadas)
- [Identidad visual](#identidad-visual)
- [Desarrollo futuro](#desarrollo-futuro)

---

## Acerca del proyecto

CaLvo.OS es una distribución GNU/Linux personalizada
basada en Debian 13 Trixie, desarrollada como proyecto
académico de Sistemas Operativos.

Su propósito es demostrar que es posible construir
un sistema operativo personalizado a partir de una
distribución existente, seleccionando sus componentes,
optimizando recursos y creando una identidad visual propia.

El proyecto comienza con un sistema básico por terminal
y evoluciona hacia una experiencia gráfica minimalista,
funcional e instalable.

La temática Dark Gold combina tonos oscuros, dorados
y azules con una identidad humorística representada
por nuestra mascota Calvito.

> Sin pelo, sin problemas.

## Objetivos del proyecto

### Objetivo general

Desarrollar una distribución GNU/Linux personalizada
basada en Debian, capaz de ofrecer una experiencia
ligera, funcional, instalable y visualmente diferenciada.

### Objetivos específicos

- Comprender la arquitectura de un sistema GNU/Linux.
- Construir imágenes ISO Live personalizadas.
- Seleccionar y configurar los paquetes del sistema.
- Implementar un gestor de ventanas minimalista.
- Desarrollar una identidad gráfica propia.
- Personalizar la terminal y las aplicaciones.
- Optimizar el tamaño de la imagen ISO.
- Incorporar un instalador gráfico.
- Permitir el uso desde USB y la instalación permanente.
- Documentar y publicar la evolución del proyecto.
- Desarrollar una futura edición con entorno de
  escritorio completo (DE).

---

## Evolución del proyecto

| Versión | Nombre | Etapa | Estado |
|---|---|---|---|
| V0.1 | Genesis | Sistema base por terminal | Histórica |
| V0.2 | First Desktop Alpha | Primer escritorio gráfico | Histórica |
| V2.2 | Dark Gold WM | Sistema personalizado e instalable | Principal |

Las tres versiones representan diferentes etapas
del aprendizaje y desarrollo de CaLvo.OS.

---

## CaLvo.OS V0.1 — Genesis

> El nacimiento de nuestra distribución.

Genesis representa la primera construcción funcional
del proyecto. Su objetivo fue generar un sistema
GNU/Linux Live mínimo, sin entorno gráfico.

### Información técnica

| Característica | Especificación |
|---|---|
| Base | Debian 13 Trixie |
| Arquitectura | AMD64 |
| Interfaz | Terminal TTY |
| Entorno gráfico | No incluido |
| Modalidad | Live |
| Tamaño | 363,86 MB |
| Instalador gráfico | No incluido |

### Características

- Sistema base Debian.
- Kernel Linux.
- Herramientas básicas de consola.
- Arranque en modo Live.
- Inicio de sesión del usuario Live.
- Sistema de archivos temporal mediante overlay.
- Ausencia de aplicaciones gráficas innecesarias.

### Requisitos de referencia

| Componente | Configuración orientativa |
|---|---|
| Procesador | Compatible con AMD64 |
| CPU virtual | 2 procesadores virtuales |
| RAM | 2 GB |
| Almacenamiento para ISO | 400 MB disponibles |
| Disco virtual | No obligatorio para el modo Live |
| Virtualización | VirtualBox o equivalente |

Estos valores son referencias de uso, no requisitos
mínimos certificados mediante pruebas de rendimiento.

### Funcionalidades

Genesis permite familiarizarse con la terminal Linux,
explorar el sistema de archivos y ejecutar comandos
básicos de administración y diagnóstico.

### Comandos útiles

| Comando | Funcionalidad |
|---|---|
| `ls` | Listar archivos y directorios |
| `pwd` | Mostrar el directorio actual |
| `cd` | Cambiar de directorio |
| `mkdir` | Crear directorios |
| `cat /etc/os-release` | Consultar la distribución |
| `uname -r` | Consultar el kernel |
| `lsblk` | Consultar dispositivos de almacenamiento |
| `clear` | Limpiar la terminal |
| `exit` | Cerrar la sesión de terminal |

### Atajos de terminal

| Atajo | Funcionalidad |
|---|---|
| Ctrl + C | Interrumpir un comando |
| Ctrl + L | Limpiar la pantalla |
| Ctrl + A | Ir al inicio de la línea |
| Ctrl + E | Ir al final de la línea |
| Flecha arriba | Recuperar comandos anteriores |
| Tab | Autocompletar comandos o rutas |

No dispone de atajos de escritorio porque no
incluye un entorno gráfico.

### Descargar Genesis

[Descargar ISO V0.1 — 363,86 MB](https://github.com/GalaxZaR911/calvo-os/releases/download/v0.1.0-minimal/live-image-amd64.hybrid.iso)

---

## CaLvo.OS V0.2 — First Desktop Alpha

> De la terminal al primer escritorio gráfico.

Esta versión incorpora la primera experiencia gráfica
del proyecto mediante i3 y el sistema de ventanas X11.

Representa la transición entre un sistema básico
de consola y una distribución de escritorio.

### Información técnica

| Característica | Especificación |
|---|---|
| Base | Debian 13 Trixie |
| Arquitectura | AMD64 |
| Servidor gráfico | X11 / Xorg |
| Gestor de ventanas | i3 |
| Gestor de inicio | LightDM |
| Barra de estado | Polybar |
| Terminal | XTerm |
| Tamaño | 1.406,53 MB |
| Estado | Alpha |

### Aplicaciones y componentes

| Componente | Funcionalidad |
|---|---|
| i3 | Organización de ventanas |
| Xorg | Sistema gráfico |
| LightDM | Gestión de sesiones gráficas |
| Polybar | Barra de información |
| XTerm | Terminal gráfica |
| Firefox ESR | Navegación web |
| Thunar | Administración de archivos |
| NetworkManager | Gestión de redes |
| Feh | Gestión del fondo de escritorio |

### Características

- Primera interfaz gráfica del proyecto.
- Organización automática de ventanas.
- Espacios de trabajo independientes.
- Navegador web.
- Explorador gráfico de archivos.
- Administración de red.
- Uso del teclado para controlar el escritorio.
- Ejecución en modo Live.

### Requisitos de referencia

| Componente | Configuración orientativa |
|---|---|
| Procesador | AMD64 |
| CPU virtual | 2 procesadores virtuales |
| RAM | 2 GB o más |
| Almacenamiento para ISO | 1,5 GB disponibles |
| Gráficos | Compatibles con X11 |
| Virtualización | VirtualBox o equivalente |

No son requisitos mínimos certificados.

### Atajos de teclado V0.2

| Atajo | Funcionalidad |
|---|---|
| Super + Enter | Abrir terminal |
| Super + Shift + Q | Cerrar ventana |
| Super + 1 | Espacio de trabajo 1 |
| Super + 2 | Espacio de trabajo 2 |
| Super + 3 | Espacio de trabajo 3 |
| Super + 4 | Espacio de trabajo 4 |

Super corresponde normalmente a la tecla Windows.

### Limitaciones

First Desktop es una versión Alpha conservada
como referencia histórica. No incorpora todas las
personalizaciones ni el instalador gráfico de V2.2.

### Descargar First Desktop

[Descargar ISO V0.2 — 1.406,53 MB](https://github.com/GalaxZaR911/calvo-os-desktop/releases/download/v0.2.0-desktop-alpha/CaLvo.OS-desktop-amd64.iso)

---

## CaLvo.OS V2.2 — Dark Gold WM

> Menos peso. Más personalidad.

Dark Gold WM es la versión principal del proyecto.

Combina un gestor de ventanas minimalista con una
identidad gráfica personalizada, aplicaciones de uso
cotidiano y un instalador gráfico Calamares.

### Información técnica

| Característica | Especificación |
|---|---|
| Base | Debian 13 Trixie |
| Arquitectura | AMD64 |
| Sistema gráfico | X11 |
| Gestor de ventanas | i3 |
| Barra de estado | Polybar |
| Lanzador | Rofi |
| Inicio de sesión | LightDM |
| Terminal | XTerm personalizada |
| Instalador | Calamares |
| Imagen | ISO Hybrid Live |
| Tamaño exacto | 981467136 bytes |
| Tamaño aproximado | 981,47 MB |

### Características principales

- Imagen ISO inferior a 1 GB.
- Experiencia gráfica minimalista.
- Temática Dark Gold.
- Logotipo Golden Calvo.
- Mascota Calvito.
- Fondo de escritorio personalizado.
- Terminal con identidad propia.
- Información del sistema mediante CalvoFetch.
- Lanzador de aplicaciones personalizado.
- Barra superior con información del equipo.
- Menú gráfico de energía.
- Navegación web.
- Administración gráfica de archivos.
- Gestión de red y sonido.
- Modo Live.
- Instalador gráfico personalizado.

### Aplicaciones y funcionalidades

| Aplicación | Funcionalidad |
|---|---|
| i3 | Gestión de ventanas y espacios de trabajo |
| Polybar | CPU, RAM, red, sonido y hora |
| Rofi | Búsqueda y apertura de aplicaciones |
| Firefox ESR | Navegación web |
| Thunar | Administración de archivos |
| XTerm | Ejecución de comandos |
| CalvoFetch | Información del sistema |
| NetworkManager | Gestión de conexiones |
| PipeWire | Administración del sonido |
| i3lock | Bloqueo de pantalla |
| iDesk | Icono de instalación en modo Live |
| Calamares | Instalación gráfica del sistema |

### Aplicaciones con identidad CaLvo.OS

| Nombre personalizado | Aplicación |
|---|---|
| Terminal sin cabello | Terminal |
| Explorador de calvaturas | Thunar |
| Navegar sin despeinarnos | Firefox ESR |
| Centro de operaciones calvas | Rofi |
| Descansar la calva | Menú de energía |
| CalvoFetch | Información del sistema |
| Instalar CaLvo.OS | Calamares |

### Requisitos recomendados

La siguiente configuración está orientada a
la instalación y evaluación en máquinas virtuales.

| Componente | Configuración recomendada |
|---|---|
| Procesador | AMD64 de 64 bits |
| CPU | 2 núcleos o CPU virtuales |
| RAM | 4 GB o más |
| Disco para instalar | 25 GB |
| Memoria gráfica en VirtualBox | 128 MB |
| Controlador gráfico virtual | VMSVGA |
| Medio de arranque | USB de 2 GB o superior, o ISO virtual |
| Conexión a Internet | Útil para actualizaciones |

Los requisitos mínimos definitivos todavía
no han sido certificados.

La compatibilidad con equipos físicos, firmware,
tarjetas gráficas y dispositivos inalámbricos
puede variar según el hardware.

### Atajos de teclado V2.2

| Atajo | Funcionalidad |
|---|---|
| Super + Enter | Abrir terminal |
| Super + D | Abrir menú de aplicaciones |
| Super + E | Abrir explorador de archivos |
| Super + B | Abrir navegador web |
| Super + P | Abrir menú de energía |
| Super + Shift + Q | Cerrar ventana activa |
| Super + 1 | Cambiar al espacio de trabajo 1 |
| Super + 2 | Cambiar al espacio de trabajo 2 |
| Super + 3 | Cambiar al espacio de trabajo 3 |
| Super + 4 | Cambiar al espacio de trabajo 4 |

La tecla Super corresponde normalmente a Windows.

### CalvoFetch

Para consultar la información del sistema,
abre la terminal personalizada y ejecuta:

```bash
calvofetch
```

CalvoFetch presenta información como:

- Nombre de la distribución.
- Base Debian.
- Usuario y nombre del equipo.
- Kernel Linux.
- Tipo de sesión gráfica.
- Procesadores disponibles.
- Memoria RAM.
- Identidad visual de Calvito.

### Modo Live e instalador

El modo Live permite iniciar CaLvo.OS desde
la imagen ISO sin instalarlo inmediatamente.

El instalador se encuentra preparado para
acceder desde:

- Icono Instalar CaLvo.OS en el escritorio.
- Botón INSTALAR en Polybar.
- Menú de aplicaciones Rofi.

Calamares permite configurar el idioma, teclado,
particionado, usuario y contraseña para la
instalación permanente.

### Descargar Dark Gold WM

[Descargar ISO V2.2 — 981,47 MB](https://github.com/GalaxZaR911/calvo-os-desktop/releases/download/v2.2.0/CaLvo.OS-v2.2-CalvoApps-InstallFix-amd64.iso)

[Consultar publicación oficial](https://github.com/GalaxZaR911/calvo-os-desktop/releases/tag/v2.2.0)

---

<!-- CALVO-V22-FINAL-INICIO -->
### V2.2 — Actualización final: CalvoStore, CalvoApps e InstallFix

La edición principal WM mantiene i3/X11, Debian 13 Trixie AMD64 y la temática Dark Gold. Esta actualización sustituye la imagen anterior de V2.2; no es una cuarta versión.

**[Descargar ISO actual — 981,47 MB](https://github.com/GalaxZaR911/calvo-os-desktop/releases/download/v2.2.0/CaLvo.OS-v2.2-CalvoApps-InstallFix-amd64.iso)** · [SHA256](https://github.com/GalaxZaR911/calvo-os-desktop/releases/download/v2.2.0/SHA256SUMS-InstallFix.txt)

| Herramienta | Funcionalidad |
|---|---|
| Calamares | Instalación gráfica permanente; protección de `sudo` y de componentes necesarios durante la limpieza Live. |
| CalvoStore 1.1 | Centro gráfico con 49 aplicaciones, 8 categorías y 8 CalvoPacks; instala bajo demanda desde los repositorios Debian. |
| Motor APT | Actualización de índices, simulación de dependencias, confirmación, autorización y verificación posterior mediante dpkg. |
| CalvoApps | Inventario de lanzadores gráficos reales, búsqueda y apertura de aplicaciones instaladas, incluso externas al catálogo. |
| CalvoList / CalvoInfo | Consulta de aplicaciones, paquetes y versiones. |
| CalvoOpen | Apertura por identificador de lanzador o herramienta de terminal compatible. |
| CalvoFetch | Información del sistema con identidad Calvito. |
| Rofi / Polybar / LightDM | Lanzador, barra de estado y gestión de sesiones. |
| Firefox ESR / Thunar / XTerm | Navegación, archivos y terminal personalizada. |

**Requisitos orientativos:** procesador AMD64, 2 CPU virtuales, 4 GB de RAM, disco virtual de 25 GB, VMSVGA con 128 MB de memoria gráfica en VirtualBox, red NAT o conexión a Internet para descargar aplicaciones. No son mínimos certificados. Arrancar en modo Live para probar el escritorio; instalar CaLvo.OS con Calamares y retirar la ISO para usar CalvoStore con instalaciones permanentes.

| Atajo | Acción |
|---|---|
| Super + Enter | Terminal sin cabello |
| Super + D | Rofi / menú de aplicaciones |
| Super + T | CalvoStore |
| Super + A | Mis aplicaciones (CalvoApps) |
| Super + E | Thunar |
| Super + B | Firefox ESR |
| Super + P | Menú de energía |
| Super + Shift + Q | Cerrar ventana activa |
| Super + 1 a 4 | Cambiar espacio de trabajo |

Super es la tecla Windows.

```bash
calvofetch
calvostore
calvoapps
calvolist
calvolist --packages
calvolist firefox
calvoopen firefox-esr
calvoinfo firefox-esr
```

`calvolist` muestra los identificadores que acepta `calvoopen`. No todos los paquetes son aplicaciones ejecutables; los servicios y bibliotecas no se abren como programas gráficos.

**CalvoPacks:** Esencial, Universitario, Programador, Full Stack, Ciberseguro, Creativo, Streamer y Técnico. Las aplicaciones de los packs se descargan cuando el usuario las solicita. Anki fue retirado al no contar con candidato en la auditoría de Trixie.

**Limitaciones:** las instalaciones de CalvoStore se realizan en el sistema instalado, no en modo Live. La desinstalación desde CalvoStore es una simulación. Se verificó la compilación, el contenido y el plan de limpieza de la ISO; el desarrollador informó que la prueba posterior funcionó. No constituye una certificación de todo el catálogo ni de todos los equipos físicos.

SHA256 de la ISO actual:

```text
5fc26fcf8b043e517bd5034b56586fe61f842b54e2f92880d5da10bb086c8b17
```
<!-- CALVO-V22-FINAL-FIN -->

---

## Comparativa de versiones

| Característica | Genesis | First Desktop | Dark Gold WM |
|---|---|---|---|
| Versión | V0.1 | V0.2 | V2.2 |
| Base Debian 13 | Sí | Sí | Sí |
| AMD64 | Sí | Sí | Sí |
| Modo Live | Sí | Sí | Sí |
| Interfaz gráfica | No | Sí | Sí |
| Gestor i3 | No | Sí | Sí |
| Polybar | No | Sí | Sí |
| Navegador web | No | Sí | Sí |
| Explorador gráfico | No | Sí | Sí |
| Identidad Dark Gold completa | No | No | Sí |
| CalvoFetch personalizado | No | No documentado | Sí |
| Calamares | No | No | Sí |
| Tamaño | 363,86 MB | 1.406,53 MB | 981,47 MB |

V2.2 reduce aproximadamente un 30,2 % el tamaño
de la imagen respecto a First Desktop Alpha,
a pesar de incorporar un instalador gráfico
y nuevas personalizaciones.

---

## Descargas oficiales

| Versión | Tamaño | Descargar |
|---|---:|---|
| V0.1 Genesis | 363,86 MB | [ISO](https://github.com/GalaxZaR911/calvo-os/releases/download/v0.1.0-minimal/live-image-amd64.hybrid.iso) |
| V0.2 First Desktop | 1.406,53 MB | [ISO](https://github.com/GalaxZaR911/calvo-os-desktop/releases/download/v0.2.0-desktop-alpha/CaLvo.OS-desktop-amd64.iso) |
| V2.2 Dark Gold WM | 981,47 MB | [ISO](https://github.com/GalaxZaR911/calvo-os-desktop/releases/download/v2.2.0/CaLvo.OS-v2.2-CalvoApps-InstallFix-amd64.iso) |

Los tamaños se expresan en unidades decimales.

**Versión recomendada del proyecto: V2.2 Dark Gold WM.**

---

## Instalación de CaLvo.OS V2.2

### Mediante VirtualBox

1. Descargar la imagen ISO.
2. Crear una nueva máquina virtual Linux Debian de 64 bits.
3. Asignar 4 GB de RAM y 2 CPU virtuales.
4. Crear un disco virtual de 25 GB.
5. Seleccionar la ISO como medio de arranque.
6. Iniciar la máquina virtual.
7. Probar CaLvo.OS en modo Live.
8. Abrir el instalador Calamares.
9. Configurar idioma, teclado y cuenta de usuario.
10. Seleccionar el disco virtual destinado a CaLvo.OS.
11. Completar la instalación.
12. Apagar la máquina y retirar la ISO virtual.
13. Arrancar desde el disco instalado.

### Mediante memoria USB

La ISO Hybrid puede escribirse en una memoria USB
utilizando una herramienta compatible.

Realizar primero una copia de seguridad de la memoria
USB, ya que el procedimiento puede borrar su contenido.

Antes de instalar en un equipo físico, verificar
la compatibilidad del hardware y respaldar los datos.

> El particionado y formateo pueden eliminar archivos.
> Verifica siempre el disco seleccionado.

---

## Verificación de integridad

Los códigos SHA256 permiten comprobar que una ISO
coincide con el archivo original de referencia.

### V0.1 Genesis

```text
a2739c0c0ce9f6ec0fa8f6826af02cf233eb219241394b4f8f3d769d78807955
```

### V0.2 First Desktop

```text
7b5a7b756cf18516667dd13e6c803a9eddf5b3f203fce051c72e0b55ef242027
```

### V2.2 Dark Gold WM

```text
5fc26fcf8b043e517bd5034b56586fe61f842b54e2f92880d5da10bb086c8b17
```

### Comprobar desde Linux

```bash
sha256sum CaLvo.OS-v2.2-CalvoApps-InstallFix-amd64.iso
```

### Comprobar desde Windows PowerShell

```powershell
Get-FileHash .\CaLvo.OS-v2.2-CalvoApps-InstallFix-amd64.iso -Algorithm SHA256
```

El resultado debe coincidir con el código
correspondiente a la versión descargada.

---

## Tecnologías utilizadas

| Tecnología | Uso en el proyecto |
|---|---|
| Debian 13 | Base del sistema operativo |
| Linux Kernel | Núcleo del sistema |
| Live Build | Construcción de imágenes ISO |
| APT | Administración de paquetes |
| Bash | Automatización y personalización |
| SquashFS | Compresión del sistema Live |
| Xorriso | Generación de imágenes ISO |
| Xorg | Sistema gráfico |
| i3 | Gestión de ventanas |
| Polybar | Barra de estado |
| Rofi | Lanzador de aplicaciones |
| Calamares | Instalación gráfica |
| GRUB | Arranque del sistema instalado |
| VirtualBox | Desarrollo y pruebas |
| Git | Control de versiones |
| GitHub | Repositorio y distribución de ISO |

---

## Identidad visual

Dark Gold combina una estética oscura con
detalles dorados y azules.

| Color | Código | Uso |
|---|---|---|
| Golden Calvo | `#F4C95D` | Identidad principal |
| Midnight | `#101820` | Fondo |
| Dark Panel | `#202D3A` | Paneles |
| Electric Blue | `#56B4FF` | Elementos destacados |
| Frost White | `#F2F6FA` | Texto |
| Alert Red | `#FF6B6B` | Advertencias |
| Calvo Green | `#5CC9A7` | Estados positivos |

La identidad se aplica al escritorio, la terminal,
los menús, la barra de estado y el instalador.

---

## Desarrollo futuro

El proyecto contempla dos tipos de edición:

### WM — Window Manager

- Gestor de ventanas minimalista.
- Control mediante teclado.
- Optimización de recursos.
- Identidad Dark Gold.
- Edición i3 disponible públicamente.

### DE — Desktop Environment

- Entorno de escritorio completo.
- Interfaz gráfica convencional.
- Identidad Dark Gold compartida.
- Desarrollo previsto.

La selección definitiva del entorno DE
se realizará en una etapa posterior.

También se contempla mejorar la compatibilidad,
documentación y reproducibilidad de las imágenes ISO.

---

## Créditos

CaLvo.OS es un proyecto académico construido sobre
Debian GNU/Linux y tecnologías de software libre.

El proyecto agradece a las comunidades de Debian,
Linux, i3, Calamares y a los desarrolladores de
las aplicaciones utilizadas.

Cada componente conserva su licencia correspondiente.

Repositorio de la primera versión:

https://github.com/GalaxZaR911/calvo-os

Repositorio principal:

https://github.com/GalaxZaR911/calvo-os-desktop

---

<div align="center">

## CaLvo.OS — Dark Gold

**Una distribución con personalidad propia.**

### Sin pelo, sin problemas.

</div>
