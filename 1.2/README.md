# Neo Commander 1.2 · Windows x64

[Descargar ZIP · Download ZIP](https://raw.githubusercontent.com/alcaide215-source/NeoCommander-Preview/main/1.2/NeoCommander-1.2-Windows-x64.zip) · [SHA-256](SHA256.txt) · [Beta 11](../beta-11/README.md)

## Español

Edición portátil estable 1.2.0.442 para Windows x64 con .NET Framework 4.8. Extrae el ZIP en una carpeta local y abre **NeoCommander.exe**. El ejecutable está sin firma digital. Mantén activas las protecciones de Windows y comprueba la huella de la descarga. Si Windows lo bloquea o la huella no coincide, evita ejecutarlo. La gestión de archivos funciona sin modelos de IA. Pulsa **F1** para consultar la guía.

**Novedades de Neo Commander 1.2**

- **Ctrl+V** guarda una captura como PNG o texto como TXT en una carpeta NTFS local. Escribe el nombre y confirma. Si has copiado archivos, se mantiene el pegado de archivos.
- Pulsa una columna y usa **Mayús y clic** en otra. Por ejemplo, ordena por extensión y después por fecha. Repite en la segunda para invertir el orden.
- **Espacio → Galería** muestra 24 fotos por página sin deformarlas. Pulsa una miniatura para verla en el otro panel.
- **Más → Herramientas → Uso de espacio** permite explorar el mapa de carpetas. En **Archivos grandes**, selecciona un archivo y pulsa **Localizar en panel**. Cada análisis cubre hasta 10.000 entradas locales en NTFS.
- **Ctrl+Z** y **Ctrl+Y** permiten deshacer y rehacer la última transferencia de hasta 500 archivos normales en discos NTFS locales durante la sesión. Las carpetas y los lotes mixtos quedan excluidos. Desactiva **Proteger originales** para estas operaciones y comprueba las rutas antes de confirmar. Al deshacer una copia, se conserva en una carpeta «Neo Recuperacion» dentro del destino y sigue ocupando espacio. Puedes recuperarla manualmente al terminar la sesión.

La última batería local superó 20 fases de interfaz con 162 capturas. Quedan pendientes las pruebas de instalación en Windows limpio, USB físico, el selector de aplicaciones nativo y la eliminación real en Papelera. Conserva una copia de seguridad antes de realizar operaciones por lotes.

## English

Stable portable release 1.2.0.442 for Windows x64 with .NET Framework 4.8. Extract the ZIP to a local folder and open **NeoCommander.exe**. The executable is unsigned. Keep Windows protections enabled and verify the checksum. If Windows blocks it or the digest differs, do not run it. File management works without AI models. Press **F1** for the guide.

**What's new in Neo Commander 1.2**

- **Ctrl+V** saves a screenshot as PNG or text as TXT on local NTFS. Enter a name and confirm. Copied files still take precedence.
- Click a column and **Shift+click** another to break ties. Try extension followed by date. Repeat on the second column to reverse it.
- **Space → Gallery** displays 24 photos per page at their original proportions. Choose a thumbnail to preview it in the other pane.
- Open **More → Tools → Space usage** to explore the folder map. In **Large files**, select a file and choose **Show in pane**. Each scan covers up to 10,000 local NTFS entries.
- **Ctrl+Z** and **Ctrl+Y** undo and redo the last transfer of up to 500 regular local NTFS files during the current session. Folders and mixed batches are excluded. Clear **Protect originals** for these actions and review paths before confirming. Undoing a copy moves it to a “Neo Recuperacion” folder at the destination, where it still takes up space. You can restore it manually after your session ends.

The latest local interface suite passed all 20 phases with 162 screenshots. Clean Windows installation, physical USB, native application picker and actual Recycle Bin deletion tests remain pending. Keep a backup before performing batch operations.

## 7-Zip

7-Zip 26.06 x64 © Igor Pavlov · [Licencias / Licenses](7-Zip-License.txt) · [Código fuente / Source](https://github.com/ip7z/7zip/tree/26.06)

Para algunos formatos, Neo Commander carga una copia temporal verificada de 7z.dll en una unidad fija e intenta borrarla al terminar.

For some formats, Neo Commander loads a verified temporary copy of 7z.dll on a fixed drive and attempts to remove it after use.
