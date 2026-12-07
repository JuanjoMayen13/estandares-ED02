# Estándar: Reportes Excel con la librería `excel` (Flutter)

Cómo generar archivos `.xlsx` en las aplicaciones Flutter con la librería `excel`: tipos de celda, estilos, formatos, celdas combinadas, anchos, lectura de archivos y producción del archivo final.

| | |
|---|---|
| **Versión** | 1.0.0 — 2026-12-07 |
| **Origen** | App móvil *Business* (Flutter): `excel: ^4.0.6` en `business/pubspec.yaml`, resuelta en **4.0.6** |
| **Librería** | [`excel`](https://pub.dev/packages/excel) |
| **Formato que produce** | `.xlsx` (OOXML, Excel 2007 en adelante) |
| **Plataformas** | Android, iOS, web, Windows, macOS y Linux |
| **Documentación oficial** | <https://pub.dev/documentation/excel/4.0.6/> |
| **Estándares relacionados** | Angular: [angular/reportes-excel.md](../angular/reportes-excel.md) (con ExcelJS) |

---

## Índice

1. [Qué es y qué resuelve](#1-qué-es-y-qué-resuelve)
2. [Instalación e importación](#2-instalación-e-importación)
3. [El libro y sus hojas](#3-el-libro-y-sus-hojas)
4. [Escribir valores: los tipos de celda](#4-escribir-valores-los-tipos-de-celda)
5. [Las dos formas de escribir una fila](#5-las-dos-formas-de-escribir-una-fila)
6. [Combinar celdas](#6-combinar-celdas)
7. [Estilos](#7-estilos)
8. [Formatos de número y fecha](#8-formatos-de-número-y-fecha)
9. [Ancho de columnas y alto de filas](#9-ancho-de-columnas-y-alto-de-filas)
10. [Leer o modificar un archivo existente](#10-leer-o-modificar-un-archivo-existente)
11. [Producir el archivo final](#11-producir-el-archivo-final)
12. [Errores comunes](#12-errores-comunes)
13. [Referencia rápida de la API](#13-referencia-rápida-de-la-api)

---

## 1. Qué es y qué resuelve

`excel` es una librería escrita **en Dart puro**: no envuelve ninguna librería nativa ni necesita que haya Excel instalado. Por dentro arma el ZIP de archivos XML que componen un libro de Excel, y lo devuelve como bytes.

Eso tiene tres consecuencias prácticas:

- **No hay plugin que configurar.** No toca `android/`, `ios/` ni los `CMakeLists` de escritorio, así que no se rompe al subir de versión de Flutter y el mismo código corre en todas las plataformas, web incluida.
- **Todo se arma en memoria.** El resultado es una lista de bytes. La librería no escribe en disco ni pide permisos: qué se hace con esos bytes —guardarlos, compartirlos, subirlos— ya no es asunto suyo.
- **Produce y consume `.xlsx`.** No genera PDF, ni CSV, ni el formato viejo `.xls`.

## 2. Instalación e importación

En el `pubspec.yaml`:

```yaml
dependencies:
  excel: ^4.0.6
```

En el archivo:

```dart
import 'dart:typed_data';
import 'package:excel/excel.dart';
```

Un detalle a tener presente: `package:excel` exporta una clase `Border`, y Flutter tiene la suya en `package:flutter/material.dart`. Si un archivo importa los dos, el nombre queda ambiguo y no compila. En un servicio que solo genera el archivo lo normal es no importar `material.dart`; si hace falta, se desambigua con prefijo:

```dart
import 'package:excel/excel.dart' as xls;
```

## 3. El libro y sus hojas

`Excel.createExcel()` devuelve un libro nuevo que **ya trae una hoja llamada `Sheet1`**.

El operador `[]` sobre el libro devuelve la hoja con ese nombre, y la crea si no existe:

```dart
final excel = Excel.createExcel();
final hoja = excel['Resumen'];        // la crea
excel.setDefaultSheet('Resumen');     // la que se ve al abrir el archivo
excel.delete('Sheet1');               // fuera la predefinida
```

Los dos últimos pasos importan:

- **`setDefaultSheet`** decide en qué hoja queda parado el usuario al abrir. Sin esto puede abrir en una hoja distinta de la que interesa.
- **`excel.delete('Sheet1')`** quita la hoja de fábrica. Si no se borra, el archivo sale con una hoja vacía de más.

Otras operaciones sobre el libro: `excel.rename(viejo, nuevo)`, `excel.copy(origen, destino)`, `excel.sheets` (el mapa de todas las hojas) y `excel.getDefaultSheet()`.

Para varias hojas, basta pedirlas por nombre:

```dart
final detalle = excel['Detalle'];
final totales = excel['Totales'];
```

## 4. Escribir valores: los tipos de celda

El valor de una celda **no es un `String` ni un `num`**: es un `CellValue`. La versión 4.0.6 define ocho:

| Tipo | Para qué | Ejemplo |
|---|---|---|
| `TextCellValue` | Texto | `TextCellValue('Producto')` |
| `IntCellValue` | Enteros | `IntCellValue(42)` |
| `DoubleCellValue` | Decimales | `DoubleCellValue(1234.56)` |
| `DateCellValue` | Fecha sin hora | `DateCellValue(year: 2026, month: 12, day: 7)` |
| `TimeCellValue` | Hora sin fecha | `TimeCellValue(hour: 14, minute: 30)` |
| `DateTimeCellValue` | Fecha con hora | `DateTimeCellValue(year: 2026, month: 12, day: 7, hour: 14, minute: 30)` |
| `BoolCellValue` | Verdadero / falso | `BoolCellValue(true)` |
| `FormulaCellValue` | Fórmula de Excel | `FormulaCellValue('SUM(D2:D40)')` |

**Elegir bien el tipo es la decisión más importante de todo el archivo.** Un monto escrito como `TextCellValue('Q 1,234.56')` es, para Excel, una cadena de texto: no se puede sumar, ni ordenar de mayor a menor, ni meter en una tabla dinámica, ni graficar. Lo mismo con una fecha formateada con `DateFormat` y escrita como texto: se ordena alfabéticamente, no cronológicamente.

La regla es: **el número va como número y el formato se resuelve con el estilo** (§8).

```dart
// Mal: el usuario recibe texto con pinta de número
celda.value = TextCellValue('Q ${fmt(monto)}');

// Bien: es un número, y se ve como moneda
celda.value = DoubleCellValue(monto);
celda.cellStyle = CellStyle(
  numberFormat: const CustomNumericNumFormat(formatCode: 'Q#,##0.00'),
);
```

Con `FormulaCellValue` se puede además dejar que Excel calcule los totales, en vez de calcularlos en Dart y escribir el resultado:

```dart
hoja.cell(CellIndex.indexByColumnRow(columnIndex: 3, rowIndex: 40)).value =
    FormulaCellValue('SUM(D2:D40)');
```

La librería escribe la fórmula; el valor lo calcula Excel al abrir el archivo.

## 5. Las dos formas de escribir una fila

**`appendRow`** agrega una fila al final de lo que haya. Cómodo para filas completas y uniformes:

```dart
hoja.appendRow([
  TextCellValue('Código'),
  TextCellValue('Descripción'),
  DoubleCellValue(0),
]);
hoja.appendRow([]);   // una fila en blanco, para separar bloques
```

**`cell(CellIndex...)`** apunta a una celda concreta, y es la que hace falta para asignar estilo:

```dart
final celda = hoja.cell(
  CellIndex.indexByColumnRow(columnIndex: 2, rowIndex: 5),
);
celda.value = TextCellValue('Total:');
celda.cellStyle = estiloTotal;
```

`CellIndex` se construye de dos maneras, equivalentes:

```dart
CellIndex.indexByColumnRow(columnIndex: 2, rowIndex: 5)  // ambos desde 0
CellIndex.indexByString('C6')                            // notación de Excel
```

Ojo con la diferencia: `columnIndex: 2, rowIndex: 5` es la celda **C6**, porque los índices empiezan en 0 y Excel numera las filas desde 1.

**Mezclar las dos formas es la causa más común de filas escritas una encima de otra.** `appendRow` avanza su propio contador interno; `cell()` no lo mueve. Si se usan ambas, hay que llevar un contador propio e incrementarlo en cada fila escrita, o apoyarse en `hoja.maxRows` para saber dónde quedó:

```dart
int fila = hoja.maxRows;   // la siguiente fila libre
```

También existen `insertRow`, `removeRow`, `insertColumn`, `removeColumn` y `updateCell`, útiles al modificar un archivo ya armado.

## 6. Combinar celdas

`merge` recibe la celda inicial y la final del rango:

```dart
hoja.merge(
  CellIndex.indexByColumnRow(columnIndex: 0, rowIndex: 0),
  CellIndex.indexByColumnRow(columnIndex: 6, rowIndex: 0),
);
```

**El estilo no se propaga al combinar.** Si solo se da estilo a la primera celda, la parte restante del rango sale sin formato —se nota sobre todo con color de fondo, que queda cortado a un séptimo del ancho—. Para eso está `setMergedCellStyle`, que recibe la celda inicial del rango ya combinado y aplica el estilo a todo:

```dart
hoja.setMergedCellStyle(
  CellIndex.indexByColumnRow(columnIndex: 0, rowIndex: 0),
  estiloTitulo,
);
```

Se llama **después** de `merge`. La alternativa manual es recorrer el rango asignando `cellStyle` celda por celda, que hace lo mismo con más código.

`unMerge(CellIndex)` deshace la combinación y `getMergedCells()` lista los rangos combinados de una hoja.

## 7. Estilos

`CellStyle` es el único mecanismo de formato. Su firma completa en 4.0.6:

```dart
CellStyle({
  ExcelColor fontColorHex = ExcelColor.black,
  ExcelColor backgroundColorHex = ExcelColor.none,
  int? fontSize,
  String? fontFamily,
  FontScheme? fontScheme,
  HorizontalAlign horizontalAlign = HorizontalAlign.Left,
  VerticalAlign verticalAlign = VerticalAlign.Bottom,
  TextWrapping? textWrapping,
  bool bold = false,
  Underline underline = Underline.None,
  bool italic = false,
  int rotation = 0,
  Border? leftBorder,
  Border? rightBorder,
  Border? topBorder,
  Border? bottomBorder,
  Border? diagonalBorder,
  bool diagonalBorderUp = false,
  bool diagonalBorderDown = false,
  NumFormat numberFormat = NumFormat.standard_0,
})
```

Un `CellStyle` es inmutable y se puede reusar en tantas celdas como se quiera, así que lo práctico es declararlos todos juntos antes de empezar a escribir:

```dart
final encabezado = CellStyle(
  bold: true,
  fontColorHex: ExcelColor.white,
  backgroundColorHex: ExcelColor.fromHexString('#1F4E78'),
  horizontalAlign: HorizontalAlign.Center,
  verticalAlign: VerticalAlign.Center,
);

final monto = CellStyle(
  horizontalAlign: HorizontalAlign.Right,
  numberFormat: const CustomNumericNumFormat(formatCode: '#,##0.00'),
);

final total = CellStyle(
  bold: true,
  topBorder: Border(borderStyle: BorderStyle.Thin, borderColorHex: ExcelColor.black),
  numberFormat: const CustomNumericNumFormat(formatCode: '#,##0.00'),
);
```

**Colores.** Se dan con `ExcelColor`: o una constante (`ExcelColor.white`, `.black`, `.yellow`, `.blue`, `.none`…) o `ExcelColor.fromHexString('#RRGGBB')`.

**Bordes.** Cada lado por separado, con `Border(borderStyle: ..., borderColorHex: ...)`. `BorderStyle` trae los estilos de Excel (`Thin`, `Medium`, `Thick`, `Dashed`, `Dotted`, `Double`…).

**El estilo se asigna a la celda, no al valor**, y en una línea aparte:

```dart
final c = hoja.cell(CellIndex.indexByColumnRow(columnIndex: 3, rowIndex: fila));
c.value = DoubleCellValue(1234.56);
c.cellStyle = monto;
```

**Texto largo.** `textWrapping: TextWrapping.WrapText` parte el texto en varias líneas dentro de la celda; con `TextWrapping.Clip` se corta.

## 8. Formatos de número y fecha

El formato lo decide `numberFormat` dentro del `CellStyle`. Hay dos familias.

**Estándar** — los formatos numerados que Excel ya trae, como constantes de `NumFormat`:

| Constante | Código | Resultado |
|---|---|---|
| `NumFormat.standard_0` | `General` | el valor tal cual (es el valor por omisión) |
| `NumFormat.standard_1` | `0` | entero sin decimales |
| `NumFormat.standard_2` | `0.00` | dos decimales |
| `NumFormat.standard_3` | `#,##0` | con separador de miles |
| `NumFormat.standard_4` | `#,##0.00` | miles y dos decimales |
| `NumFormat.standard_9` | `0%` | porcentaje |
| `NumFormat.standard_10` | `0.00%` | porcentaje con decimales |
| `NumFormat.standard_14` | `mm-dd-yy` | fecha |
| `NumFormat.standard_20` | `h:mm` | hora |
| `NumFormat.standard_22` | `m/d/yy h:mm` | fecha y hora |
| `NumFormat.standard_39` | `#,##0.00;(#,##0.00)` | negativos entre paréntesis |
| `NumFormat.standard_40` | `#,##0.00;[Red](#,##0.00)` | negativos en rojo |

También hay atajos por intención: `NumFormat.defaultNumeric`, `defaultFloat`, `defaultDate`, `defaultTime`, `defaultDateTime`.

**Personalizado** — cuando ninguno sirve, se escribe el código de formato de Excel:

```dart
const CustomNumericNumFormat(formatCode: 'Q#,##0.00')       // moneda local
const CustomDateTimeNumFormat(formatCode: 'dd/mm/yyyy')     // fecha local
const CustomTimeNumFormat(formatCode: 'hh:mm:ss')
```

Nótese que el código de formato usa la notación de Excel, **en inglés y en minúsculas**: `dd/mm/yyyy`, no `dd/MM/yyyy` como en `DateFormat` de Dart.

El formato es solo presentación: el valor guardado sigue siendo el número o la fecha, así que las sumas y el ordenamiento siguen funcionando.

## 9. Ancho de columnas y alto de filas

Sin esto, todas las columnas salen al ancho por omisión: las descripciones aparecen cortadas y los números con muchos dígitos se ven como `#####`, y el usuario tiene que ajustar a mano cada vez que abre el archivo.

```dart
hoja.setColumnWidth(0, 14.0);     // columna A, en caracteres
hoja.setColumnWidth(1, 42.0);     // columna B, para descripciones
hoja.setColumnAutoFit(2);         // columna C, al ancho de su contenido
hoja.setRowHeight(0, 28.0);       // fila 1, más alta para el título
```

A nivel de hoja: `setDefaultColumnWidth(double)` y `setDefaultRowHeight(double)`. Para consultar lo asignado: `getColumnWidths`, `getRowHeights`, `getColumnAutoFits`.

La unidad de `setColumnWidth` es la de Excel: aproximadamente el ancho de un carácter de la fuente por omisión, no píxeles.

## 10. Leer o modificar un archivo existente

La librería también lee. Se decodifican los bytes y se recorre:

```dart
final excel = Excel.decodeBytes(bytes);

for (final nombreHoja in excel.sheets.keys) {
  for (final fila in excel.sheets[nombreHoja]!.rows) {
    for (final celda in fila) {
      final valor = celda?.value;     // CellValue? — hay que mirar de qué tipo es
    }
  }
}
```

Cosas a tener en cuenta al leer:

- **`rows` es `List<List<Data?>>`** y las celdas vacías vienen como `null`. Hay que contemplarlo antes de usar el valor.
- **`value` es un `CellValue?`**, así que para obtener el dato hay que comprobar el tipo (`is TextCellValue`, `is DoubleCellValue`, …) y leer su propiedad `value`.
- **`maxRows` y `maxColumns`** dan las dimensiones usadas de la hoja.
- Un libro decodificado se puede modificar y volver a codificar, lo que permite trabajar sobre una plantilla ya diseñada en vez de armar el formato desde cero.
- `findAndReplace` busca y reemplaza en una hoja o en todo el libro.

Para abrir desde un stream en vez de bytes: `Excel.decodeBuffer(InputStream)`.

## 11. Producir el archivo final

`encode()` devuelve `List<int>?` con el `.xlsx` completo:

```dart
final bytes = excel.encode();
if (bytes == null) {
  throw Exception('No se pudo generar el archivo de Excel');
}
return Uint8List.fromList(bytes);
```

**Es anulable, y conviene comprobarlo.** Un `excel.encode()!` convierte cualquier fallo en una excepción de nulo sin mensaje, que no dice nada a quien la lee en un reporte de error.

A partir de ahí el archivo son bytes y la librería ya no participa. Si se comparte o se adjunta, el tipo MIME que le corresponde a un `.xlsx` es:

```
application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
```

Declarar otro tipo hace que las apps que filtran por MIME —clientes de correo, almacenamiento en la nube, mensajería— traten el archivo como lo que dice el tipo y no como lo que es, y quien lo recibe no lo puede abrir.

## 12. Errores comunes

| Síntoma | Causa | Solución |
|---|---|---|
| El archivo abre en una hoja vacía | quedó la hoja `Sheet1` de fábrica | `excel.delete('Sheet1')` y `setDefaultSheet(...)` |
| Los montos no se pueden sumar en Excel | se escribieron con `TextCellValue` | `DoubleCellValue` / `IntCellValue` + `numberFormat` (§4, §8) |
| Las fechas se ordenan mal | se escribieron como texto formateado | `DateCellValue` + formato de fecha |
| El color de fondo del título se corta | el estilo se dio solo a la primera celda del rango combinado | `setMergedCellStyle` después de `merge` (§6) |
| Columnas cortadas o `#####` | no se definió ancho | `setColumnWidth` / `setColumnAutoFit` (§9) |
| Filas escritas una encima de otra | se mezcló `appendRow` con `cell()` sin llevar el contador | llevar el índice de fila, o leer `maxRows` (§5) |
| No compila por `Border` ambiguo | se importaron `excel.dart` y `material.dart` en el mismo archivo | importar `excel.dart` con prefijo (§2) |
| Excepción de nulo al generar | `encode()!` sobre un resultado nulo | comprobar el nulo con un mensaje claro (§11) |

## 13. Referencia rápida de la API

**Libro (`Excel`)**
`Excel.createExcel()` · `Excel.decodeBytes(List<int>)` · `Excel.decodeBuffer(InputStream)` · `excel['Hoja']` · `sheets` · `setDefaultSheet(String)` · `getDefaultSheet()` · `delete(String)` · `rename(String, String)` · `copy(String, String)` · `encode()` · `save()` · `findAndReplace(...)`

**Hoja (`Sheet`)**
`cell(CellIndex)` · `appendRow(List<CellValue?>)` · `insertRow(int)` · `removeRow(int)` · `insertColumn(int)` · `removeColumn(int)` · `updateCell(...)` · `merge(CellIndex, CellIndex)` · `unMerge(...)` · `setMergedCellStyle(CellIndex, CellStyle)` · `setColumnWidth(int, double)` · `setColumnAutoFit(int)` · `setRowHeight(int, double)` · `setDefaultColumnWidth(double)` · `setDefaultRowHeight(double)` · `rows` · `maxRows` · `maxColumns` · `sheetName` · `clearRow(int)`

**Celda**
`CellIndex.indexByColumnRow(columnIndex:, rowIndex:)` · `CellIndex.indexByString('C6')` · `.value` (un `CellValue?`) · `.cellStyle`

**Valores**
`TextCellValue` · `IntCellValue` · `DoubleCellValue` · `DateCellValue` · `TimeCellValue` · `DateTimeCellValue` · `BoolCellValue` · `FormulaCellValue`

**Formato**
`CellStyle(...)` · `ExcelColor.fromHexString('#RRGGBB')` · `HorizontalAlign` · `VerticalAlign` · `TextWrapping` · `Underline` · `Border(borderStyle:, borderColorHex:)` · `BorderStyle` · `NumFormat.standard_*` · `CustomNumericNumFormat` · `CustomDateTimeNumFormat` · `CustomTimeNumFormat`

---

## Referencias

- Paquete: <https://pub.dev/packages/excel>
- API 4.0.6: <https://pub.dev/documentation/excel/4.0.6/>
- Códigos de formato de número de Excel: <https://support.microsoft.com/es-es/office/c%C3%B3digos-de-formato-de-n%C3%BAmero-5026bbd6-04bc-48cd-bf33-80f18b4eae68>

---

## Historial

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0.0 | 2026-12-07 | Primera versión. Uso de la librería `excel` 4.0.6 tomado de la app móvil *Business*. |
