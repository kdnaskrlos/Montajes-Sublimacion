# Regresión de I0 a 1.31.2

Desde la raíz del repositorio, con Node.js 22 o superior, Chromium y las herramientas `pdftotext` y `pdfinfo` (Poppler) disponibles:

```sh
node tests/i0.mjs
```

Si el ejecutable se llama distinto, indica su ruta con `CHROMIUM`. En la instancia aislada de Codex donde Chromium no pudo iniciar su sandbox interno, el comando verificado fue `node tests/i0.mjs --no-sandbox`. Usa ese argumento solo dentro de un entorno de pruebas aislado.

GitHub Actions ejecuta las 55 pruebas con Google Chrome en Ubuntu 24.04 y registra las versiones del navegador y Node. El script abre CDP mediante un WebSocket de loopback, con un puerto efímero y un perfil temporal. Espera hasta 45 s a que Chrome anuncie su endpoint y se abra la conexión. Luego comprueba `Browser.getVersion` antes de crear el primer contexto. Cada comando CDP conserva el límite de 12 s. Un fallo de ejecución, salida de Chrome o cierre de la conexión se informa en cuanto se detecta.

La prueba sirve el HTML de la rama en un puerto efímero de loopback, bloquea las fuentes remotas y usa perfiles temporales. Crea un SVG y pedidos ficticios, comprueba el almacenamiento, maneja las descargas del navegador e importa el respaldo en un contexto limpio. Los archivos y perfiles temporales se eliminan al terminar.

La comprobación de impresión registra la llamada del botón al iframe y valida el texto del PDF que Chromium produce desde la hoja descargada. Para revisar el diálogo nativo y la paginación visual, abre un pedido ficticio con imagen en un navegador con interfaz gráfica, selecciónalo en Producción, pulsa **Imprimir** y revisa la vista previa o guarda un PDF.

I1 simula rechazos de cuota en cada clave de almacenamiento, verifica la última versión confirmada, los reintentos y la protección frente al vaciado fallido. Comprueba una recarga inmediata, el evento de ocultación simulado y el cierre normal de una pestaña. Un adaptador de Claude simulado permite rechazar y confirmar escrituras asíncronas durante nuevas ediciones.

I2 verifica la exportación y restauración de pedidos, lotes, ajustes, tema y portadas en un perfil limpio. También cubre formato 1 original, JSON inválido, imágenes faltantes o corruptas, fallos parciales y de confirmación, recuperación tras recargar, reimportación, aislamiento del lote activo y tratamiento de contenido importado en la app, la hoja HTML y el CSV. El adaptador de Claude simulado verifica que la restauración se deriva a la aplicación local antes de iniciar escrituras.

I3/I4 añade siete comprobaciones de cantidades, conversiones, chemis, datos heredados, aislamiento de lotes y portadas, guardado entre pestañas y legibilidad de indicaciones en el PDF. La última prueba intenta abrir el HTML mediante `file://`. Si Chromium devuelve `ERR_BLOCKED_BY_ADMINISTRATOR`, se informa y se ejecuta el flujo de imágenes, respaldo y PDF por HTTP de loopback.

`OK` indica que la comprobación pasó. Cualquier `FALLO` produce un código de salida distinto de cero.

La versión 1.30.0 adapta las comprobaciones de unidades a las columnas independientes y añade tres casos. Comprueba cada una de las 16 categorías, la combinación de 34 piezas en 5XL en todas las vistas, CSV, hoja y PDF, y la migración de pedidos locales y lotes con modos y cantidades por short distintos. También verifica el icono incrustado y restaura la combinación de 5XL en un perfil limpio.

La versión 1.31.0 conserva esas 38 comprobaciones y añade seis para la PWA. Sirve la compilación de Pages en `/Montajes-Sublimacion/` y comprueba los criterios de instalación y los iconos en un perfil normal de Chromium. Simula la llamada al aviso de instalación y la pérdida de conexión con el servidor. Verifica la descarga del HTML, la fuente local, el respaldo formato 1 en ambas direcciones y el aislamiento de datos y caché. Compila una segunda versión para probar un despliegue con archivos mezclados, los errores de cuota, los formularios pendientes y la conservación de un borrador en otra pestaña durante la actualización. La instalación desde el diálogo del sistema requiere un navegador con interfaz gráfica.

I5 añade una comprobación de paginación en carta. Genera PDF a partir del HTML del iframe de **Imprimir** y del archivo de **Descargar hoja**. Verifica las distribuciones de 4, 8, 12 y 13 pedidos estándar con imagen, además de un pedido intercalado con 16 tipos de prenda e indicaciones extensas. Comprueba el orden, la cabecera en la primera página y que el inicio y el cierre de cada pedido aparezcan juntos.

La versión 1.31.1 conserva las 45 comprobaciones de la base y añade dos para Resumen. Cubre la suma de pedidos ficticios en las 17 tallas y 16 categorías, los totales, las altas, ediciones y bajas, los encabezados compartidos y el desplazamiento de la tabla a 1800 y 390 px. Las pruebas existentes comprueban también la lectura de datos heredados en Resumen y conservan las verificaciones de piezas físicas, CSV, respaldo, impresión y paginación.

La versión 1.31.2 añade ocho comprobaciones. Usa eventos reales de ratón y eventos táctiles de Chromium para probar el arrastre de las 16 columnas, la persistencia y el restablecimiento del orden, la independencia de Pedidos y la consulta por talla. Verifica la importación de ajustes antiguos y la exportación y restauración del nuevo orden en el respaldo formato 1. También comprueba la navegación al pedido y que un arrastre o un desplazamiento horizontal no abran el detalle.
