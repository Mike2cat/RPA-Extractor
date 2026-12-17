# RPA Extractor

Aplicación de escritorio para extraer el contenido de archivos `.rpa` de
Ren'Py. Interfaz minimalista en gris oscuro con acentos rojos, hecha con
**PyQt6**.

## Ejecutar

Abre **`RPA Extractor.exe`**, que está en la carpeta principal del proyecto:

```
RPA Extractor.exe   ← doble clic aquí
runtime/            ← dependencias; debe quedar junto al .exe
```

No hace falta instalar Python ni nada más. La carpeta `runtime/` contiene
Python, Qt y el resto de dependencias: **no la borres ni muevas el `.exe` sin
ella**.

Para usar la app en otro PC, copia o comprime juntos el `.exe` y la carpeta
`runtime/`.

> El ejecutable no está firmado digitalmente. Si lo descargas desde Internet,
> SmartScreen puede avisar la primera vez («Más información» → «Ejecutar de
> todas formas»). También se puede firmar con un certificado de código.

## Características

- Selector de archivo `.rpa` y de carpeta de destino.
- Arrastrar y soltar: suelta un `.rpa` sobre la ventana para cargarlo.
- Botón de extracción con barra de progreso y registro de actividad.
- Posibilidad de cancelar una extracción en curso.
- Detecta automáticamente una carpeta de salida sugerida
  (`<nombre_del_rpa>_extraido`).
- Soporta los formatos **RPA-1.0**, **RPA-2.0** y **RPA-3.0**.
- Reconstruye archivos con prefijo y entradas repartidas en varias partes.
- Extracción por bloques de 1 MiB, apta para archivos grandes.
- Protección contra *path traversal*: ninguna entrada puede escribir fuera de
  la carpeta de destino y los nombres inválidos de Windows se sanean.
- Índice `pickle` desempaquetado con un *unpickler* restringido.
- Icono propio y propiedades de versión en el ejecutable.
- Recuerda el tamaño de la ventana y la última carpeta usada.

## Pruebas

Las pruebas unitarias usan `unittest` (incluido en Python) y generan archivos
`.rpa` sintéticos con los tres formatos soportados:

```bash
python -m unittest discover -s tests -t . -v
```

Cubren:

- Extracción con estructura de carpetas, prefijos, nombres UTF-8 y archivos
  vacíos.
- Reconstrucción de entradas en varias partes.
- Progreso, sobrescritura, idempotencia y carpetas de destino nuevas.
- Formatos RPA-1.0, RPA-2.0 y RPA-3.0 con distintas claves.
- Errores de cabecera, índice corrupto, archivos truncados y cancelación.
- Saneado y rechazo de rutas peligrosas (`..`, rutas absolutas, unidades de
  Windows, nombres reservados).
