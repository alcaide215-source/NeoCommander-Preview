# Neo Commander

[English](README.md) · **Español**  |  [Hoja de ruta](#hoja-de-ruta) · [Participa](#participa)

Gestor de archivos portátil de dos paneles para Windows x64. Puedes ver el origen y el destino a la vez, proteger los originales desde el primer momento y revisar una copia interrumpida antes de continuar.

[![Descargar para Windows x64 · Neo Commander 0.7 Beta (ZIP)](download-es.svg)](https://github.com/alcaide215-source/NeoCommander-Preview/releases/download/v0.7-beta2/NeoCommander-0.7-Beta2-dev136-Windows-x64.zip)

[Notas de la beta y archivos](https://github.com/alcaide215-source/NeoCommander-Preview/releases/tag/v0.7-beta2) · [Descarga directa del ZIP](https://github.com/alcaide215-source/NeoCommander-Preview/releases/download/v0.7-beta2/NeoCommander-0.7-Beta2-dev136-Windows-x64.zip)

Extrae el ZIP completo y abre `NeoCommander.exe`. Requiere .NET Framework 4.8. No incluye instalador ni firma digital. SmartScreen puede mostrar un aviso de reputación. Conserva activas las protecciones de Windows, analiza el archivo y verifica su huella. Prueba con copias prescindibles. El código sigue en privado.

**F12** abre Herramientas y complementos. También puedes usar el botón junto a F11. Descargas se identifica con una flecha hacia abajo y muestra su nombre al pasar el ratón.

<details>
<summary>Verificar la descarga con SHA-256</summary>

SHA-256 (ZIP) · `d52c0236ab66020d89a0ec2d34928a434aee69007f8a4afa6594d9036a568a0b`

</details>

**Descarga actual: 0.7 Beta 2 (dev136).** [Beta anterior](https://github.com/alcaide215-source/NeoCommander-Preview/releases/tag/v0.7-beta).

## Vista moderna: dos paneles para trabajar

![Neo Commander Beta 2 en vista moderna: dos paneles con carpetas, PDF, imágenes, ZIP, audio y documentos, con Proteger originales activado.](modern136-es.png)

- Empieza en Descargas y Documentos. Usa las pestañas para mantener abiertas otras carpetas.
- Pulsa **F3** para ver, **F4** para editar o **F5** para copiar. Para mover dentro de la misma unidad con **F6** tienes que desactivar **Proteger originales**.
- Cambia de español a inglés y viceversa sin reiniciar. El resumen de la última copia conserva las cifras en el idioma elegido. Algunos mensajes siguen en español.

## Dos paneles y diez teclas

¿Usabas gestores de archivos en MS-DOS? Pulsa **F11** o **Clásico** para ver las columnas sobre fondo azul y la selección en cian. La fila inferior muestra las acciones de **F1 a F10**. Usa **Tab** para cambiar de lado. **F9** abre el menú y **F10** pregunta antes de salir.

![Vista clásica en español con dos carpetas de prueba y la barra de teclas](classic-es.png)

Pulsa **F11** otra vez para recuperar la vista moderna sin perder tu selección. La preferencia se guarda en tu perfil. Los nombres se ordenan por número, así que Track 2 aparece antes que Track 10.

## ¿Qué pasa si una copia se queda a medias?

Los lotes recuperados quedan en pausa. En **Transferencias**, pulsa **Verificar cola sin copiar** para comprobar el orden guardado, los destinos y los datos disponibles de los originales.

![Dos lotes en pausa. Un elemento carece de identidad guardada y el botón Continuar cola está desactivado.](transfers-es.png)

En este ejemplo, los dos destinos han pasado la comprobación, pero solo uno de los dos elementos tenía una identidad guardada. Si alguien sustituyó el otro por un archivo del mismo tamaño y fecha, el cambio podría pasar inadvertido. Puedes aplazar el segundo lote o revisar sus originales y confirmar. Al continuar, Neo Commander repite la comprobación.

Esta revisión no compara el contenido de los archivos ni recorre las subcarpetas. Comprueba por separado los archivos ya copiados.

*La captura moderna corresponde a Beta 2 (dev136), con 20 elementos temporales en cada panel. Las capturas del modo clásico y Transferencias corresponden a revisiones anteriores. La de Transferencias está recortada para ocultar las rutas de prueba.*

## Hoja de ruta

Dev136 superó 14 de 14 fases en Windows Server 2022 x64, 11 cierres WPF y 70 capturas verificadas automáticamente. Se han comprobado el ejecutable publicado y el ZIP extraído. Se han revisado visualmente las dos nuevas capturas modernas. Quedan pruebas en equipos físicos, cortes reales y revisión visual completa de las demás capturas.

- **Próximo paso** · Probar la navegación externa y el cierre en Windows de escritorio, y mejorar el rendimiento en carpetas grandes.
- **Recuperación** · Probar unidades extraíbles, caídas de red y cortes de alimentación.
- **Facilidad de uso** · Revisar el manejo por teclado, la accesibilidad y las traducciones pendientes.
- **Antes de la versión estable** · Publicar comparativas reproducibles cuando estén disponibles, revisar dependencias y licencias y completar la guía de uso.

## Participa

¿Qué te gustaría comprobar antes de reanudar una copia? Puedes escribir en español o en inglés.

[Sugerir una mejora](https://github.com/alcaide215-source/NeoCommander-Preview/issues/new?title=Mejora%20%C2%B7%20&body=%3C%21--%20Mensaje%20p%C3%BAblico.%20Omite%20datos%20privados%2C%20rutas%20y%20registros.%20--%3E%0A%0A%23%23%23%20%C2%BFQu%C3%A9%20tarea%20quieres%20hacer%3F%0A%0A%0A%23%23%23%20%C2%BFQu%C3%A9%20te%20cuesta%20ahora%3F%0A%0A%0A%23%23%23%20%C2%BFQu%C3%A9%20cambio%20te%20ayudar%C3%ADa%3F%0A) · [Comunicar un problema](https://github.com/alcaide215-source/NeoCommander-Preview/issues/new?title=Problema%20%C2%B7%20&body=%3C%21--%20Mensaje%20p%C3%BAblico.%20Omite%20datos%20privados%2C%20rutas%20y%20registros.%20--%3E%0A%0A%23%23%23%20Versi%C3%B3n%20de%20Neo%20Commander%20y%20Windows%2C%20si%20procede%0A%0A%0A%23%23%23%20Pasos%20para%20reproducirlo%20con%20archivos%20de%20prueba%0A%0A%0A%23%23%23%20Qu%C3%A9%20esperabas%0A%0A%0A%23%23%23%20Qu%C3%A9%20ocurri%C3%B3%0A) · [Ver las propuestas e incidencias](https://github.com/alcaide215-source/NeoCommander-Preview/issues)

**Los comentarios son públicos.** Usa nombres de archivo inventados. Evita datos personales, rutas reales, registros y capturas privadas.
