# Neo Commander

[English](README.md) · **Español**  |  [Hoja de ruta](#hoja-de-ruta) · [Participa](#participa)

Gestor de archivos portátil de dos paneles para Windows x64. Puedes ver el origen y el destino a la vez, proteger los originales desde el primer momento y revisar una copia interrumpida antes de continuar.

![Neo Commander dev164 en vista moderna: dos paneles con carpetas, PDF, imágenes, ZIP, audio y documentos, con Proteger originales activado.](modern164-es.png)

[![Descargar para Windows x64 · Neo Commander 1.2 (ZIP)](download-es.svg)](https://raw.githubusercontent.com/alcaide215-source/NeoCommander-Preview/main/1.2/NeoCommander-1.2-Windows-x64.zip)

[Notas de la versión estable](1.2/README.md) · [Descarga directa del ZIP](https://raw.githubusercontent.com/alcaide215-source/NeoCommander-Preview/main/1.2/NeoCommander-1.2-Windows-x64.zip)

Extrae el ZIP completo y abre `NeoCommander.exe`. Requiere .NET Framework 4.8. No incluye instalador ni firma digital. SmartScreen puede mostrar un aviso de reputación. Conserva activas las protecciones de Windows, analiza el archivo y verifica su huella. Si Windows bloquea el archivo o la huella no coincide, no lo ejecutes. Prueba con copias prescindibles. El código sigue en privado.

**Novedades de Neo Commander 1.2**

- **Ctrl+V** guarda una captura como PNG o texto como TXT en una carpeta NTFS local. Escribe el nombre y confirma. Si has copiado archivos, se mantiene el pegado de archivos.
- Pulsa una columna y usa **Mayús y clic** en otra. Por ejemplo, ordena por extensión y después por fecha. Repite en la segunda para invertir el orden.
- **Espacio → Galería** muestra 24 fotos por página sin deformarlas. Pulsa una miniatura para verla en el otro panel.
- **Más → Herramientas → Uso de espacio** permite explorar el mapa de carpetas. En **Archivos grandes**, selecciona un archivo y pulsa **Localizar en panel**. Cada análisis cubre hasta 10.000 entradas locales en NTFS.
- **Ctrl+Z** y **Ctrl+Y** permiten deshacer y rehacer la última transferencia de hasta 500 archivos normales en discos NTFS locales durante la sesión. Las carpetas y los lotes mixtos quedan excluidos. Desactiva **Proteger originales** para estas operaciones y comprueba las rutas antes de confirmar. Al deshacer una copia, se conserva en una carpeta «Neo Recuperacion» dentro del destino y sigue ocupando espacio. Puedes recuperarla manualmente al terminar la sesión.

Abre una foto con **Espacio** y pulsa **Marcar fotos**. Usa las casillas para marcar y las miniaturas para ver otras imágenes. **F5** copia las marcadas. Pulsa **Listo** para terminar.

- La barra se adapta a la selección. Al hacer clic derecho sobre un archivo, encontrarás **Abrir con…** debajo de **Abrir**.
- En **Selección** puedes pegar una lista de nombres, asignar etiquetas de color o explorar juntas varias carpetas marcadas. Las etiquetas funcionan en NTFS local. En modo portátil duran una sesión.
- **Más → Archivos y carpetas** permite deshacer el último renombrado en serie desde la carpeta original y durante la misma sesión.
- Haz clic derecho en una pestaña para cambiar de ruta o revisar las duplicadas de ese panel.
- **Alt+F10** muestra el árbol y sigue la carpeta activa. **Esc** recupera el segundo listado.
- **Supr**, **F8** o el menú contextual permiten enviar un solo elemento local a la Papelera. Requiere desactivar «Proteger originales» y confirmar la ruta. Cancela si Windows propone borrarlo definitivamente.

La integración con Windows es opcional. En **Ctrl+, → General → Integración con Windows** puedes configurar Win+E mientras Neo Commander está abierto. Usa una carpeta estable antes de activarlo. Las pruebas simularon la entrega a la Papelera. Quedan pendientes el borrado real y la prueba en Windows limpio.

Abre un comprimido en el panel y pulsa **F3** para leer un TXT. **F4** permite editar texto y **F5** extrae la selección. Los formatos ZIP, 7z y RAR compatibles piden la contraseña cuando hace falta. El ZIP de descarga contiene un único ejecutable con el motor integrado.

Pulsa **F1** para consultar la guía de la edición estable 1.2 (442).

**F12** abre Herramientas y complementos. También puedes usar el botón junto a F11. Descargas se identifica con una flecha hacia abajo y muestra su nombre al pasar el ratón.

**Copias en cola.** Si otro programa está escribiendo en el archivo, Neo detiene la copia. Guarda tus cambios, cierra el editor y revisa Transferencias. La reserva protege el archivo en curso. Al copiar carpetas, Neo comprueba también los archivos de las subcarpetas y se detiene si detecta una sustitución. Si al reanudar o cancelar una transferencia Neo no puede confirmar la carpeta de destino registrada, detiene el lote y puede conservar un archivo parcial. En Historial, pulsa **Comprobar temporal** para consultar si el identificador y la fecha de creación siguen coincidiendo. La comprobación no valida el contenido ni reanuda la copia.

**Comparar byte a byte.** Marca dos archivos en un panel o uno en cada panel. En el menú de acciones elige **Comparar byte a byte**. Neo muestra la posición de la primera diferencia, contando desde 1. Esc cancela la lectura. Si uno termina antes, indica el primer byte que falta. No cambia los archivos.

<details>
<summary>Verificar la descarga con SHA-256</summary>

SHA-256 (NeoCommander.exe) · `a8a42f601ed96a7af37d2077fd001fd53eac5fed397d6b2f80da37bd4bcf3e40`

SHA-256 (ZIP) · `8cfe95fb8f1586b5f3e2200cbd659381c7d571c499b1baf9bf2a0b057dd9845a`

</details>

**Descarga actual · 1.2.0.442.** [Beta anterior](beta-11/README.md).

**Perfil y selección**

La edición ZIP conserva tus ajustes portátiles. La preparación de la edición MSIX se prueba por separado. Esta descarga incluye solo la edición ZIP.

Al recibir una petición de otra aplicación, Neo evita reutilizar una selección si detecta que han sustituido el archivo o la carpeta. Comprueba el identificador, el tipo, la fecha y el tamaño antes de señalar el archivo. Sin identificador fiable, abre la carpeta sin marcarlo. Ctrl+R actualiza una lista obsoleta. La comprobación no lee el contenido ni garantiza que no cambie después.

## Vista moderna: dos paneles para trabajar

**¿Te faltan archivos en una copia?** En Más, elige Comprobar copias por contenido. Puedes localizar archivos renombrados y guardar un inventario para comprobarlos cuando el original ya no esté conectado.

- Empieza en Descargas y Documentos. Usa las pestañas para mantener abiertas otras carpetas.
- Pulsa **F3** para ver, **F4** para editar o **F5** para copiar. Para mover dentro de la misma unidad con **F6** tienes que desactivar **Proteger originales**.
- Cambia de español a inglés y viceversa sin reiniciar. El resumen de la última copia conserva las cifras en el idioma elegido. Algunos mensajes siguen en español.

## Dos paneles y diez teclas

¿Usabas gestores de archivos en MS-DOS? Pulsa **F11** o **Clásico** para ver las columnas sobre fondo azul y la selección en cian. La fila inferior muestra las acciones de **F1 a F10**. Usa **Tab** para cambiar de lado. **F9** abre el menú y **F10** pregunta antes de salir.

![Vista clásica en español con dos carpetas de prueba y la barra de teclas](classic164-es.png)

Pulsa **F11** otra vez para recuperar la vista moderna sin perder tu selección. La preferencia se guarda en tu perfil. Los nombres se ordenan por número, así que Track 2 aparece antes que Track 10.

## ¿Qué pasa si una copia se queda a medias?

Los lotes recuperados quedan en pausa. En **Transferencias**, pulsa **Verificar cola sin copiar** para comprobar el orden guardado, los destinos y los datos disponibles de los originales.

![Dos lotes en pausa. Un elemento carece de identidad guardada y el botón Continuar cola está desactivado.](transfers-es.png)

En este ejemplo, los dos destinos han pasado la comprobación, pero solo uno de los dos elementos tenía una identidad guardada. Si alguien sustituyó el otro por un archivo del mismo tamaño y fecha, el cambio podría pasar inadvertido. Puedes aplazar el segundo lote o revisar sus originales y confirmar. Al continuar, Neo Commander repite la comprobación.

Marca **Solo por revisar** y pulsa Intro o **Ver lote** para localizarlo en su posición original. Continuar comprueba también los lotes ocultos.

Esta revisión no compara el contenido de los archivos ni recorre las subcarpetas. Comprueba por separado los archivos ya copiados.

*Las capturas moderna y clásica proceden de dev164 con datos temporales. Transferencias corresponde a una versión anterior.*

## Hoja de ruta

La última prueba local de 1.2 superó las 20 fases en Windows x64, con 162 capturas y 17 comprobaciones de cierre. En una beta anterior, dos ensayos de copia agotaron el tiempo, uno durante la retirada simulada de un dispositivo. Las repeticiones pasaron. La causa sigue pendiente de diagnóstico. Prueba con copias prescindibles y conserva tus originales.

- **Próximo paso** · Probar la navegación externa y el cierre en Windows de escritorio, y mejorar el rendimiento en carpetas grandes.
- **Recuperación** · Probar unidades extraíbles, caídas de red y cortes de alimentación.
- **Facilidad de uso** · Revisar el manejo por teclado, la accesibilidad y las traducciones pendientes.
- **Distribución** · La edición portátil sigue sin firma digital. Queda pendiente comprobar la instalación en un equipo limpio.

## Participa

¿Qué te gustaría comprobar antes de reanudar una copia? Puedes escribir en español o en inglés.

[Sugerir una mejora](https://github.com/alcaide215-source/NeoCommander-Preview/issues/new?title=Mejora%20%C2%B7%20&body=%3C%21--%20Mensaje%20p%C3%BAblico.%20Omite%20datos%20privados%2C%20rutas%20y%20registros.%20--%3E%0A%0A%23%23%23%20%C2%BFQu%C3%A9%20tarea%20quieres%20hacer%3F%0A%0A%0A%23%23%23%20%C2%BFQu%C3%A9%20te%20cuesta%20ahora%3F%0A%0A%0A%23%23%23%20%C2%BFQu%C3%A9%20cambio%20te%20ayudar%C3%ADa%3F%0A) · [Comunicar un problema](https://github.com/alcaide215-source/NeoCommander-Preview/issues/new?title=Problema%20%C2%B7%20&body=%3C%21--%20Mensaje%20p%C3%BAblico.%20Omite%20datos%20privados%2C%20rutas%20y%20registros.%20--%3E%0A%0A%23%23%23%20Versi%C3%B3n%20de%20Neo%20Commander%20y%20Windows%2C%20si%20procede%0A%0A%0A%23%23%23%20Pasos%20para%20reproducirlo%20con%20archivos%20de%20prueba%0A%0A%0A%23%23%23%20Qu%C3%A9%20esperabas%0A%0A%0A%23%23%23%20Qu%C3%A9%20ocurri%C3%B3%0A) · [Ver las propuestas e incidencias](https://github.com/alcaide215-source/NeoCommander-Preview/issues)

**Los comentarios son públicos.** Usa nombres de archivo inventados. Evita datos personales, rutas reales, registros y capturas privadas.
