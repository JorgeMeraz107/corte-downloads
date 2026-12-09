# Corte — Editor de video para Windows

[![Descargar para Windows](https://img.shields.io/badge/Descargar-Windows%2010%2F11%20x64-ff5a3c?style=for-the-badge&logo=windows)](https://github.com/JorgeMeraz107/corte-downloads/releases/latest/download/Corte-Setup-1.2.4.exe)
[![Licencia](https://img.shields.io/badge/Licencia-Propietaria%20JMdev-black?style=for-the-badge)](LICENSE)

**Corte** es un editor de video para Windows con línea de tiempo multipista, efectos, texto, plantillas e imágenes de stock. Todo funciona en tu equipo: sin cuentas, sin telemetría y sin subir tus archivos a la nube.

> © 2026 **JMdev** (Jorge Meraz). Todos los derechos reservados.

![Editor de video Corte](assets/editor.jpg)

## Descargar e instalar

1. Pulsa **[Descargar Corte 1.2.4](https://github.com/JorgeMeraz107/corte-downloads/releases/latest/download/Corte-Setup-1.2.4.exe)**. Se descarga directamente **`Corte-Setup-1.2.4.exe`** (Windows 10 u 11, 64 bits).
2. Ejecuta el instalador y sigue el asistente. Se instala sobre la versión anterior y conserva tus proyectos.
3. Abre **Corte** desde el menú Inicio o desde el acceso directo del escritorio.

Corte requiere Windows 10 u 11 de 64 bits. El instalador ocupa **118 MB**, se instala por usuario (no necesita permisos de administrador) e incluye desinstalador y accesos directos.

> En la página de la release verás otros archivos (`latest.yml`, `.blockmap`, `update-manifest.json` y su firma). Son metadatos técnicos para que la app se actualice sola: **no necesitas descargarlos**.

### Verificación del instalador

Puedes comprobar la integridad del archivo con este hash SHA-256:

```text
771A22B290C5D596BA65D19E0969752CC2929F50F0ACC06BF1A805B159744E8B
```

En PowerShell puedes comprobarlo con:

```powershell
Get-FileHash .\Corte-Setup-1.2.4.exe -Algorithm SHA256
```

El resultado debe coincidir con el hash anterior.

> El instalador todavía no está firmado digitalmente. La primera vez, Windows SmartScreen puede mostrar un aviso: selecciona **Más información → Ejecutar de todos modos**. Descarga Corte únicamente desde este repositorio.

## Capturas

| Subtítulos automáticos | Transiciones |
| :---: | :---: |
| ![Subtítulos automáticos](assets/subtitulos.jpg) | ![Transiciones](assets/transiciones.jpg) |

| Keyframes | Fundidos de audio |
| :---: | :---: |
| ![Keyframes](assets/keyframes.jpg) | ![Fundidos de audio](assets/fundidos-audio.jpg) |

| Propiedades del clip | Línea de tiempo ampliada |
| :---: | :---: |
| ![Propiedades del clip](assets/propiedades-clip.jpg) | ![Línea de tiempo](assets/linea-de-tiempo.jpg) |

| Biblioteca de texto | Tipografías |
| :---: | :---: |
| ![Estilos de texto](assets/biblioteca-texto.jpg) | ![Tipografías](assets/biblioteca-fuentes.jpg) |

| Figuras y formas | Plantillas listas para usar |
| :---: | :---: |
| ![Figuras](assets/biblioteca-figuras.jpg) | ![Plantillas](assets/biblioteca-plantillas.jpg) |

| Imágenes de stock | Efectos y estilos de color |
| :---: | :---: |
| ![Imágenes de stock](assets/biblioteca-imagenes.jpg) | ![Efectos](assets/biblioteca-efectos.jpg) |

| Plantilla aplicada | Exportación de video |
| :---: | :---: |
| ![Plantilla aplicada](assets/plantilla-aplicada.jpg) | ![Exportar](assets/exportar.jpg) |

### Biblioteca de proyectos

![Biblioteca de proyectos](assets/proyectos.jpg)

## Funciones

- **Proyectos organizados**: crea, abre y elimina proyectos; el trabajo se guarda automáticamente.
- **Edición multipista**: corta, duplica, arrastra y recorta clips en una línea de tiempo con ajuste magnético.
- **Vista previa en alta definición**: revisa el resultado a 1920 × 1080 con reproducción en tiempo real.
- **Texto y diseño**: añade texto, elige tipografías, usa figuras y aplica plantillas listas para usar.
- **Imágenes de stock**: busca y añade imágenes sin salir de la aplicación.
- **Efectos y estilos**: aplica efectos, transiciones y keyframes, además de ajustes de color por clip, con deshacer y rehacer.
- **Audio**: ajusta el volumen, silencia y aplica fundidos de entrada y salida.
- **Subtítulos automáticos**: genera subtítulos en tu equipo, sin subir el audio a servidores, y edítalos como cualquier texto.
- **Exportación rápida**: guarda en MP4 (H.264/AAC) o WebM (VP9/VP8 + Opus), incluso en proyectos largos.
- **Ventana maximizada**: abre maximizada y recuerda su tamaño cuando la restauras.
- **Actualizaciones verificadas**: busca nuevas versiones desde **Ayuda → Buscar actualizaciones…**; Corte comprueba la autenticidad antes de instalar.
- **Menú completo**: accede a Archivo, Editar, Ver, Ventana y Ayuda con atajos de teclado.

## Privacidad

Tus proyectos, medios y miniaturas se guardan localmente en tu equipo y puedes gestionarlos desde el botón **Proyectos**. Las búsquedas de imágenes consultan catálogos públicos y las tipografías se cargan desde Google Fonts. La primera vez que generas subtítulos automáticos se descarga el modelo de reconocimiento de voz; después puedes usarlos sin conexión. Corte solo comprueba si hay actualizaciones cuando pulsas **Ayuda → Buscar actualizaciones…** y no recopila telemetría.

## Soporte

¿Tienes un problema o una sugerencia? Abre un [issue](https://github.com/JorgeMeraz107/corte-downloads/issues).

## Autor

**JMdev — Jorge Meraz**  
[GitHub](https://github.com/JorgeMeraz107)

## Licencia

Software propietario. Se permite el uso personal del instalador oficial. Quedan prohibidas la redistribución, la modificación y la explotación comercial sin autorización escrita de JMdev. Consulta el archivo [LICENSE](LICENSE).
