# Corte - Descargas oficiales para Windows

[![Descargar Corte](https://img.shields.io/badge/Descargar-Corte%20Setup%201.2.3-ff5a3c?style=for-the-badge&logo=windows)](https://github.com/JorgeMeraz107/corte-downloads/releases/latest)
[![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=for-the-badge&logo=windows11)](https://github.com/JorgeMeraz107/corte-downloads/releases/latest)
[![Licencia](https://img.shields.io/badge/Licencia-Propietaria%20JMdev-black?style=for-the-badge)](LICENSE)

**Corte** es un editor de video de escritorio para Windows con timeline multipista, efectos, texto, plantillas, imÃ¡genes de stock y exportaciÃ³n local. Sin cuentas, sin telemetrÃ­a y sin subir tus archivos a la nube.

> Â© 2026 **JMdev** (Jorge Meraz). Todos los derechos reservados.

![Editor de video Corte](assets/editor.jpg)

## Descargar

1. Entra a **[Releases](https://github.com/JorgeMeraz107/corte-downloads/releases/latest)**.
2. Descarga **`Corte-Setup-1.2.3.exe`** (Windows 10/11, 64 bits).
3. Ejecuta el instalador y sigue el asistente. Se instala encima de la versiÃ³n anterior y **conserva tus proyectos**.
4. Abre **Corte** desde el menÃº Inicio o el acceso directo del escritorio.

- TamaÃ±o: **118 MB**
- InstalaciÃ³n por usuario (no requiere permisos de administrador)
- Incluye desinstalador y accesos directos
- **SHA-256:** `68D1CE3B283098760A698ECA8B19BBA0B00ADEAD6F4814BFE41F14CAFCA269E5`

> El instalador aÃºn no estÃ¡ firmado con un certificado de cÃ³digo. Windows SmartScreen puede mostrar un aviso la primera vez: pulsa **MÃ¡s informaciÃ³n â†’ Ejecutar de todos modos**. Solo descarga desde este repositorio oficial.

## Â¿Por quÃ© una release tiene 3 o 5 archivos?

No son instaladores adicionales ni cambios extra. Desde que Corte incluye actualizaciones, cada release puede mostrar:

- **`Corte-Setup-1.2.3.exe`**: el instalador real.
- **`Corte-Setup-1.2.3.exe.blockmap`**: mapa de bloques que permite descargar solo las partes que cambiaron.
- **`latest.yml`**: metadatos que usa la app para comprobar la versiÃ³n y el SHA-512 del instalador.
- **`Source code (zip)` y `Source code (tar.gz)`**: GitHub los genera automÃ¡ticamente; no se suben a mano.

En versiones anteriores a que Corte incluyera actualizaciones solo aparecÃ­a el instalador y los dos archivos de cÃ³digo fuente que genera GitHub.

## Capturas

| Propiedades del clip | LÃ­nea de tiempo ampliada |
| :---: | :---: |
| ![Propiedades del clip](assets/propiedades-clip.jpg) | ![LÃ­nea de tiempo](assets/linea-de-tiempo.jpg) |

| Biblioteca de texto | TipografÃ­as de Google Fonts |
| :---: | :---: |
| ![Estilos de texto](assets/biblioteca-texto.jpg) | ![TipografÃ­as](assets/biblioteca-fuentes.jpg) |

| Figuras y formas | Plantillas listas para usar |
| :---: | :---: |
| ![Figuras](assets/biblioteca-figuras.jpg) | ![Plantillas](assets/biblioteca-plantillas.jpg) |

| ImÃ¡genes de stock | Efectos y looks de color |
| :---: | :---: |
| ![ImÃ¡genes de stock](assets/biblioteca-imagenes.jpg) | ![Efectos](assets/biblioteca-efectos.jpg) |

| Plantilla aplicada al proyecto | ExportaciÃ³n de video |
| :---: | :---: |
| ![Plantilla aplicada](assets/plantilla-aplicada.jpg) | ![Exportar](assets/exportar.jpg) |

### Biblioteca de proyectos

![Biblioteca de proyectos](assets/proyectos.jpg)

## CaracterÃ­sticas

- **Biblioteca de proyectos**: crea, abre y elimina proyectos; cada uno se guarda automÃ¡ticamente.
- **MenÃº de escritorio** con Archivo, Editar, Ver, Ventana y Ayuda, con atajos y acciones reales.
- La ventana abre **maximizada** y recuerda su tamaÃ±o cuando la restauras.
- Guardado automÃ¡tico al cerrar la ventana.
- Timeline multipista: cortar, duplicar, arrastrar, recortar y ajuste magnÃ©tico.
- Vista previa 1920 Ã— 1080 con reproducciÃ³n en tiempo real.
- Texto, fuentes, figuras, plantillas y biblioteca de imÃ¡genes de stock.
- Efectos y presets visuales por clip, con historial de deshacer/rehacer.
- Audio con control de volumen y silencio.
- **SubtÃ­tulos automÃ¡ticos locales** con whisper.cpp, sin subir el audio a servidores.
- **ExportaciÃ³n acelerada** a **MP4 (H.264/AAC)** o **WebM (VP9/VP8 + Opus)** con WebCodecs y Mediabunny.
- En la app de escritorio, el video se escribe directamente en el archivo que eliges, sin mantenerlo entero en memoria.
- **Actualizaciones** desde **Ayuda â†’ Buscar actualizacionesâ€¦** en la app instalada.

## CÃ³digo fuente y versiÃ³n web

El cÃ³digo fuente de Corte es **privado** y pertenece a **JMdev** (Jorge Meraz). Desde ese repositorio privado se publica la versiÃ³n web en Vercel.

## Privacidad

Los proyectos, medios y miniaturas se guardan localmente en tu equipo (IndexedDB). Puedes gestionar todos tus proyectos desde el botÃ³n **Proyectos**. Las bÃºsquedas de imÃ¡genes consultan catÃ¡logos pÃºblicos (Wikimedia Commons, Openverse, NASA y Lorem Picsum) y las tipografÃ­as se cargan desde Google Fonts. Los subtÃ­tulos automÃ¡ticos descargan whisper.cpp y el modelo la primera vez que se usan; despuÃ©s funcionan sin conexiÃ³n. En 1.2.3 la app no busca actualizaciones automÃ¡ticamente: solo consulta GitHub cuando usas **Ayuda â†’ Buscar actualizacionesâ€¦**.

## Autor

**JMdev - Jorge Meraz**
[GitHub](https://github.com/JorgeMeraz107)

## Licencia

Software propietario. Se permite el uso personal del instalador oficial. Quedan prohibidas la redistribuciÃ³n, modificaciÃ³n y explotaciÃ³n comercial sin autorizaciÃ³n escrita de JMdev. Consulta el archivo [LICENSE](LICENSE).
