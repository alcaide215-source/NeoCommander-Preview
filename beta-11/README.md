# Neo Commander 1.2 Beta 11 · dev440

[Descargar para Windows x64 · Download ZIP](https://raw.githubusercontent.com/alcaide215-source/NeoCommander-Preview/main/beta-11/NeoCommander-1.2-dev440-Windows-x64.zip) · [SHA-256](SHA256.txt) · [Beta 10 · dev408](../beta-10/README.md)

## Español

Beta portátil sin firma para Windows x64 con .NET Framework 4.8. Comprueba la huella del ZIP, extrae `NeoCommander.exe` y ábrelo desde una carpeta local. No necesitas la carpeta Motor ni un modelo de IA. Mantén activas las protecciones de Windows. Si el sistema bloquea el archivo o la huella difiere, detente.

El EXE es el mismo que se probó en privado. Por eso F1 conserva la frase «Distribución privada». Para identificar esta beta pública, comprueba la versión **1.2.0.440** y la huella SHA-256.

**Beta 11 · dev440.** Abre una foto con **Espacio** y pulsa **Marcar fotos**. Usa las casillas para marcar y las miniaturas para ver otras imágenes. **F5** copia las marcadas. Pulsa **Listo** para terminar.

- La barra se adapta a la selección. Al hacer clic derecho sobre un archivo, encontrarás **Abrir con…** debajo de **Abrir**.
- En **Selección** puedes pegar una lista de nombres, asignar etiquetas de color o explorar juntas varias carpetas marcadas. Las etiquetas funcionan en NTFS local. En modo portátil duran una sesión.
- **Más → Archivos y carpetas** permite deshacer el último renombrado en serie desde la carpeta original y durante la misma sesión.
- Haz clic derecho en una pestaña para cambiar de ruta o revisar las duplicadas de ese panel.
- **Alt+F10** muestra el árbol y sigue la carpeta activa. **Esc** recupera el segundo listado.
- **Supr**, **F8** o el menú contextual permiten enviar un solo elemento local a la Papelera. Requiere desactivar «Proteger originales» y confirmar la ruta. Cancela si Windows propone borrarlo definitivamente.

La integración con Windows es opcional. En **Ctrl+, → General → Integración con Windows** puedes configurar Win+E mientras Neo Commander está abierto. Usa una carpeta estable antes de activarlo. Las pruebas simularon la entrega a la Papelera. Quedan pendientes el borrado real y la prueba en Windows limpio.

### Trabajar dentro de un comprimido

- Haz clic en el archivo para explorarlo en el panel. Ctrl+clic lo selecciona sin abrirlo. Retroceso sube un nivel y Esc vuelve al directorio original.
- **F3** muestra texto, fotos y otros documentos compatibles. En los ZIP, 7z y RAR protegidos compatibles se pide la contraseña. El ARJ cifrado queda fuera.
- **F4** permite editar texto. Ctrl+S guarda una copia independiente sin cifrar. Para escribir en un ZIP utiliza «Actualizar ZIP». Con «Proteger originales» activo se crea otro ZIP. Se admiten ZIP ordinarios sin cifrar, de un volumen, hasta 1 GiB de archivo y de datos descomprimidos en NTFS local fijo.
- **F5** extrae la selección sin cifrar. Elige una carpeta privada para documentos confidenciales.

La última prueba local de dev440 superó las 20 fases en Windows x64, con 162 capturas y 17 comprobaciones de cierre. En una beta anterior, dos ensayos de copia agotaron el tiempo, uno durante la retirada simulada de un dispositivo. Las repeticiones pasaron. La causa sigue pendiente de diagnóstico. Prueba con copias prescindibles y conserva tus originales.

## English

Unsigned portable beta for Windows x64 with .NET Framework 4.8. Verify the ZIP digest, extract `NeoCommander.exe` and open it from a local folder. No Motor folder or AI model is required. Keep Windows protections enabled. Stop if Windows blocks the file or the digest differs.

This public beta uses the exact executable tested privately, so F1 still says “Private distribution”. Check file version **1.2.0.440** and the SHA-256 digest to identify this build.

**Beta 11 · dev440.** Press **Space** on a photo and choose **Mark photos**. Tick boxes to select files and click thumbnails to preview other images. **F5** copies the marked files. Click **Done** to finish.

- The action bar adapts to your selection. Right-click a file to find **Open with…** just below **Open**.
- In **Selection**, paste a list of names, assign color labels or browse selected folders together. Labels work on local NTFS drives. In portable mode they last for one session.
- Use **More → Files and folders** in the original folder to undo the last batch rename in the same session.
- Right-click a tab to switch folders or review duplicate tabs in that pane.
- **Alt+F10** shows a folder tree that follows the active folder. **Esc** restores the second file list.
- **Delete**, **F8** or the context menu can send a single local item to the Recycle Bin. Clear “Protect originals” and confirm the path. Cancel if Windows offers permanent deletion.

Windows integration is optional. Open **Ctrl+, → General → Windows integration** to configure Win+E while Neo Commander is running. Choose a stable location for the executable first. Tests simulated the final Recycle Bin operation. Real deletion and a clean Windows installation remain untested.

### Working inside archives

- Click an archive to browse it in place. Ctrl+click selects it. Backspace goes up one level and Esc returns to the original folder.
- **F3** displays supported text, images and documents. Supported encrypted ZIP, 7z and RAR files prompt for a password. Encrypted ARJ is unsupported.
- **F4** edits text. Ctrl+S saves a separate, unencrypted copy. Use “Update ZIP” to write to a ZIP. With “Protect originals” enabled this creates a new archive. Updates support ordinary unencrypted, single-volume ZIP files on fixed local NTFS storage, up to 1 GiB each for the archive and its uncompressed data.
- **F5** extracts the selection without encryption. Choose a private location for confidential documents.

The final local Windows x64 run passed all 20 phases, with 162 screenshots and 17 window closure checks. In an earlier beta, two copy tests timed out, one during simulated device removal. The reruns passed. The cause remains open. Test with disposable copies and keep your originals.

## 7-Zip

7-Zip 26.06 x64 © Igor Pavlov · [Licencias / Licenses](7-Zip-License.txt) · [Código fuente / Source](https://github.com/ip7z/7zip/tree/26.06)

Para algunos formatos, Neo Commander carga una copia temporal verificada de 7z.dll en una unidad fija e intenta borrarla al terminar.

For some formats, Neo Commander loads a verified temporary copy of 7z.dll on a fixed drive and attempts to remove it after use.

## SHA-256

```text
c62af267a27e690b4ec150ffb03d6003dd4afbbf302898305288a8fc6ade7b84  NeoCommander-1.2-dev440-Windows-x64.zip
5d17534e91693eef3947c002ec9b937c286733b63a23c34e85968fac5834b765  NeoCommander.exe
```
