# Estándar: Reportes Excel con ExcelJS (Angular)

Cómo generar archivos `.xlsx` desde el navegador con **ExcelJS** en las aplicaciones Angular. Incluye la instalación, la estructura recomendada, una plantilla completa lista para copiar y la referencia de todo lo que usan los reportes (estilos, formatos, celdas combinadas, filtros, fórmulas, imágenes y descarga).

| | |
|---|---|
| **Versión** | 1.0.1 — 2026-12-07 |
| **Origen** | Servicios de exportación del portal *Business* (Angular 20), en particular `cierre-export.service.ts` (cierre de inventario) |
| **Dependencias** | `exceljs` ^4.4.0 · `file-saver` ^2.0.5 |
| **Estándares relacionados** | Flutter: [flutter/reportes-excel.md](../flutter/reportes-excel.md) (librería `excel`) · [Componente de carga](componente-carga.md) (cuándo **no** usar el overlay de pantalla completa al exportar) |

El código es una **plantilla**: los servicios marcados con `// PROYECTO` (`LoginService`, `ErrorModalService`, el servicio que consulta el API) y las clases CSS del botón son los de *Business*; cada proyecto los reemplaza por los suyos. Lo que el estándar fija es el resultado del archivo (encabezado, paleta, formatos, nombre) y las reglas de las secciones 5 y 18.

---

## Índice

1. [Por qué ExcelJS](#1-por-qué-exceljs)
2. [Instalación y configuración](#2-instalación-y-configuración)
3. [Conceptos básicos](#3-conceptos-básicos)
4. [Plantilla completa: servicio de exportación](#4-plantilla-completa-servicio-de-exportación)
5. [Uso desde el componente](#5-uso-desde-el-componente)
6. [Referencia de estilos](#6-referencia-de-estilos)
7. [Formatos numéricos y de fecha](#7-formatos-numéricos-y-de-fecha)
8. [Celdas combinadas](#8-celdas-combinadas)
9. [Congelar filas, filtros y cuadrícula](#9-congelar-filas-filtros-y-cuadrícula)
10. [Ancho de columnas automático](#10-ancho-de-columnas-automático)
11. [Fórmulas](#11-fórmulas)
12. [Imágenes y gráficos](#12-imágenes-y-gráficos)
13. [Varias hojas en un libro](#13-varias-hojas-en-un-libro)
14. [Descarga del archivo](#14-descarga-del-archivo)
15. [Leer un Excel subido por el usuario](#15-leer-un-excel-subido-por-el-usuario)
16. [Listas desplegables (validación de datos)](#16-listas-desplegables-validación-de-datos)
17. [Errores comunes](#17-errores-comunes)
18. [Lista de verificación](#18-lista-de-verificación)
19. [Mejoras propuestas](#19-mejoras-propuestas)

---

## 1. Por qué ExcelJS

ExcelJS (`exceljs` ^4.4.0) es la biblioteca con la que se generan los reportes Excel. En *Business* se usa hoy en los reportes de inventario, conciliación, colas, cierre de inventario, réplica de precio, comparativo FEL/BA, precios Truper y la plantilla de migración de productos.

Permite dar a los reportes un acabado profesional directamente desde el navegador: colores, bordes, fuentes, formatos numéricos y de fecha, celdas combinadas, filas congeladas, filtros automáticos, fórmulas e imágenes.

---

## 2. Instalación y configuración

### 2.1 Paquetes

```bash
npm install exceljs@^4.4.0 file-saver@^2.0.5
npm install -D @types/file-saver@^2.0.7
```

- `exceljs`: arma el libro. Trae sus propios tipos de TypeScript.
- `file-saver`: descarga el archivo en el navegador (`saveAs`).
- `@types/file-saver`: tipos de `file-saver`.

### 2.2 `tsconfig.json`

El proyecto debe tener activo:

```json
{
  "compilerOptions": {
    "esModuleInterop": true
  }
}
```

Con eso funcionan los dos imports que se usan en todo el proyecto:

```ts
import * as ExcelJS from 'exceljs';
import { saveAs } from 'file-saver';
```

### 2.3 Avisos de compilación (CommonJS)

ExcelJS se distribuye en formato CommonJS. Si `ng build` muestra el aviso *"CommonJS or AMD dependencies can cause optimization bailouts"*, se silencia en `angular.json` → `architect.build.options`:

```json
"allowedCommonJsDependencies": ["exceljs", "file-saver"]
```

### 2.4 Tamaño del bundle

ExcelJS pesa cerca de 1 MB minificado. Revisar que entre en el presupuesto del bundle (`budgets` en `angular.json`; en *Business* está en 8 MB). Para que no pese en la carga inicial, conviene importarlo solo desde pantallas que se cargan de forma diferida (lazy loading); así ExcelJS solo se descarga al entrar a ellas. Ver también la [mejora 19.1](#19-mejoras-propuestas).

---

## 3. Conceptos básicos

```
Workbook (libro)
 └─ Worksheet (hoja)            libro.addWorksheet('Nombre')
     ├─ Row (fila)              hoja.addRow([...]) · hoja.getRow(n)
     │   └─ Cell (celda)        fila.getCell(n) · hoja.getCell('B3')
     └─ Column (columna)        hoja.getColumn(n) · hoja.columns
```

| Concepto | Detalle |
|---|---|
| **Índices** | Filas y columnas empiezan en **1** (`getRow(1)`, `getCell(1)`). Excepción: las imágenes usan posiciones desde **0** (sección 12). |
| `addRow([...])` | Agrega una fila al final y devuelve el objeto `Row`. `fila.number` da su número, útil para combinar celdas o congelar. |
| `getCell('B3')` o `getCell(fila, col)` | Accede a una celda concreta. |
| `cell.value` | `string`, `number`, `Date`, `boolean`, `null` o un objeto (`{ formula }`, `{ richText }`, `{ text, hyperlink }`). |
| Colores | Siempre en **ARGB** de 8 dígitos: `'FF1F4E78'` (los dos primeros son la opacidad; usar siempre `FF`). |
| Generación | `await libro.xlsx.writeBuffer()` devuelve los bytes del `.xlsx`. Es asíncrono. |

---

## 4. Plantilla completa: servicio de exportación

Plantilla basada en `cierre-export.service.ts` (cierre de inventario), que es el reporte más reciente y ordenado del proyecto. Genera un libro con:

- **Hoja 1, «Datos»**: empresa, título, quién lo generó y cuándo, y secciones de pares *campo → valor*.
- **Hoja 2, tabla**: título, encabezado azul congelado, filas con borde tenue, columnas numéricas con separador de miles, mensaje si no hay datos y ancho automático.

Reemplazar `MiReporte`, los modelos y los textos por los de la pantalla.

```ts
// Estándar reportes Excel v1.0.1
import { formatDate } from '@angular/common';
import { inject, Injectable } from '@angular/core';
import * as ExcelJS from 'exceljs';
import { saveAs } from 'file-saver';
import { from, Observable, switchMap } from 'rxjs';
import { LoginService } from '../../../../core/services/login.service'; // PROYECTO: usuario y empresa de la sesión
import { MiReporteService } from './mi-reporte.service';                   // PROYECTO: servicio que consulta el API

// ── Paleta del proyecto (ARGB) ─────────────────────────────────────────────
const AZUL_HEADER = 'FF1F4E78'; // títulos y fondo del encabezado de tabla
const AZUL_CLARO = 'FFEBF2F7';  // fondo del título de sección
const BORDE_CLARO = 'FFB0C4DE'; // borde de los pares campo/valor
const GRIS_TEXTO = 'FF333333';  // texto de las celdas
const FUENTE = 'Segoe UI';

const MIME_XLSX = 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet';

export interface FilaMiReporte {
  codigo: string;
  descripcion: string;
  unidad: string;
  cantidad: number | null;
  costo: number | null;
}

export interface DatosMiReporte {
  titulo: string;
  bodega: string;
  filas: FilaMiReporte[];
}

@Injectable({ providedIn: 'root' })
export class MiReporteExportService {
  private readonly loginService = inject(LoginService);
  private readonly api = inject(MiReporteService);

  /** Pide los datos al API y descarga el Excel. */
  exportar(idProceso: number): Observable<void> {
    return this.api
      .detalle(idProceso)
      .pipe(switchMap((datos) => from(this.generar(datos))));
  }

  /** Arma el libro con datos ya cargados y lo descarga. */
  async generar(datos: DatosMiReporte): Promise<void> {
    const libro = new ExcelJS.Workbook();
    libro.creator = this.loginService.getUser() || 'Business'; // PROYECTO: nombre de la aplicación
    libro.created = new Date();

    this.hojaDatos(libro, datos);
    this.hojaTabla(
      libro,
      'Detalle',                       // nombre de la pestaña (máx. 31 caracteres)
      'DETALLE DE PRODUCTOS',          // título dentro de la hoja
      ['Código', 'Producto', 'Unidad', 'Cantidad', 'Costo'],
      // null deja la celda vacía (no 0): Excel no la cuenta como valor
      datos.filas.map((f) => [f.codigo, f.descripcion, f.unidad, f.cantidad, f.costo]),
      { centradas: [1, 3], numericas: [4, 5] },
      'No hay productos para mostrar.',
    );

    const buffer = await libro.xlsx.writeBuffer();
    saveAs(new Blob([buffer], { type: MIME_XLSX }), nombreArchivo(datos));
  }

  // ── Hoja 1: datos generales ──────────────────────────────────────────────
  private hojaDatos(libro: ExcelJS.Workbook, datos: DatosMiReporte): void {
    const hoja = libro.addWorksheet('Datos');
    const empresa = this.loginService.getEmpresa()?.nombre ?? '';
    const generadoPor = this.loginService.getUser() || 'Usuario desconocido';

    const filaEmpresa = hoja.addRow([empresa.toUpperCase()]);
    hoja.mergeCells(`A${filaEmpresa.number}:C${filaEmpresa.number}`);
    filaEmpresa.getCell(1).font = { name: FUENTE, size: 10, bold: true, color: { argb: 'FF7F8C8D' } };

    const filaTitulo = hoja.addRow([datos.titulo.toUpperCase()]);
    hoja.mergeCells(`A${filaTitulo.number}:C${filaTitulo.number}`);
    filaTitulo.height = 26;
    filaTitulo.getCell(1).font = { name: FUENTE, size: 13, bold: true, color: { argb: AZUL_HEADER } };
    filaTitulo.getCell(1).alignment = { vertical: 'middle' };

    const fecha = formatDate(new Date(), 'dd/MM/yyyy HH:mm', 'en-US');
    const filaContexto = hoja.addRow([`Generado por: ${generadoPor}   |   Fecha: ${fecha}`]);
    hoja.mergeCells(`A${filaContexto.number}:C${filaContexto.number}`);
    filaContexto.getCell(1).font = { name: FUENTE, size: 9, italic: true, color: { argb: 'FF555555' } };
    hoja.addRow([]);

    this.seccion(hoja, 'DATOS GENERALES', [
      ['Bodega', datos.bodega],
      ['Reporte', datos.titulo],
    ]);
    this.seccion(hoja, 'RESUMEN', [['Total de productos', String(datos.filas.length)]]);

    hoja.getColumn(1).width = 4;   // margen
    hoja.getColumn(2).width = 46;  // campo
    hoja.getColumn(3).width = 60;  // valor
  }

  /** Título de sección con fondo azul claro + pares campo/valor. */
  private seccion(hoja: ExcelJS.Worksheet, titulo: string, filas: [string, string][]): void {
    const filaTitulo = hoja.addRow([titulo]);
    hoja.mergeCells(`A${filaTitulo.number}:C${filaTitulo.number}`);
    filaTitulo.getCell(1).font = { name: FUENTE, size: 11, bold: true, color: { argb: AZUL_HEADER } };
    filaTitulo.getCell(1).fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: AZUL_CLARO } };

    for (const [campo, valor] of filas) {
      const fila = hoja.addRow(['', campo, valor]);
      fila.getCell(2).font = { name: FUENTE, size: 9.5, bold: true, color: { argb: GRIS_TEXTO } };
      fila.getCell(3).font = { name: FUENTE, size: 9.5, color: { argb: GRIS_TEXTO } };
      fila.getCell(2).border = { bottom: { style: 'thin', color: { argb: BORDE_CLARO } } };
      fila.getCell(3).border = { bottom: { style: 'thin', color: { argb: BORDE_CLARO } } };
      fila.getCell(3).alignment = { horizontal: 'left', wrapText: true };
    }
    hoja.addRow([]);
  }

  // ── Hoja 2: tabla de datos ───────────────────────────────────────────────
  /** Encabezado azul congelado, filas con borde tenue y columnas centradas o numéricas. */
  private hojaTabla(
    libro: ExcelJS.Workbook,
    nombreHoja: string,
    titulo: string,
    encabezados: string[],
    filas: (string | number | null)[][],
    columnas: { centradas: number[]; numericas: number[] },
    textoVacio: string,
  ): void {
    const hoja = libro.addWorksheet(nombreHoja);
    const total = encabezados.length;

    const filaTitulo = hoja.addRow([titulo]);
    hoja.mergeCells(filaTitulo.number, 1, filaTitulo.number, total);
    filaTitulo.getCell(1).font = { name: FUENTE, size: 12, bold: true, color: { argb: AZUL_HEADER } };
    hoja.addRow([]);

    const filaEncabezado = hoja.addRow(encabezados);
    filaEncabezado.height = 22;
    filaEncabezado.eachCell((celda) => {
      celda.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: AZUL_HEADER } };
      celda.font = { name: FUENTE, size: 10, bold: true, color: { argb: 'FFFFFFFF' } };
      celda.alignment = { vertical: 'middle', horizontal: 'center' };
    });

    // Al desplazarse, el título y el encabezado quedan fijos
    hoja.views = [{ state: 'frozen', ySplit: filaEncabezado.number }];
    // Flechas de filtro en el encabezado
    hoja.autoFilter = {
      from: { row: filaEncabezado.number, column: 1 },
      to: { row: filaEncabezado.number, column: total },
    };

    for (const valores of filas) {
      const fila = hoja.addRow(valores);
      fila.eachCell((celda, columna) => {
        celda.font = { name: FUENTE, size: 9.5, color: { argb: GRIS_TEXTO } };
        celda.border = { bottom: { style: 'thin', color: { argb: 'FFE0E0E0' } } };
        if (columnas.centradas.includes(columna)) celda.alignment = { horizontal: 'center' };
        if (columnas.numericas.includes(columna)) {
          celda.numFmt = '#,##0.00';
          celda.alignment = { horizontal: 'right' };
        }
      });
    }

    if (filas.length === 0) {
      const filaVacia = hoja.addRow([textoVacio]);
      hoja.mergeCells(filaVacia.number, 1, filaVacia.number, total);
      filaVacia.getCell(1).font = { name: FUENTE, size: 9.5, italic: true, color: { argb: 'FF888888' } };
    }

    // Ancho según el contenido más largo de cada columna
    hoja.columns.forEach((columna) => {
      let largo = 0;
      columna.eachCell?.({ includeEmpty: true }, (celda, numeroFila) => {
        if (numeroFila === filaTitulo.number) return; // el título combinado no cuenta
        largo = Math.max(largo, celda.value ? celda.value.toString().length : 0);
      });
      columna.width = Math.min(Math.max(largo + 4, 14), 60);
    });
  }
}

/** `MiReporte_<Bodega>_<yyyyMMdd>_<HHmmss>.xlsx` */
function nombreArchivo(datos: DatosMiReporte): string {
  const bodega = datos.bodega
    .replace(/[\\/:*?"<>|]/g, '') // caracteres no válidos en nombres de archivo
    .trim()
    .replace(/\s+/g, '_');
  const momento = formatDate(new Date(), 'yyyyMMdd_HHmmss', 'en-US');
  return ['MiReporte', bodega, momento].filter(Boolean).join('_') + '.xlsx';
}
```

---

## 5. Uso desde el componente

El componente solo controla el botón y el estado de carga. Patrón del cierre de inventario:

```ts
import { Component, inject, signal } from '@angular/core';
import { finalize } from 'rxjs';
import { ErrorModalService } from '../../../../core/services/error-modal.service'; // PROYECTO: modal de errores
import { DatosMiReporte, MiReporteExportService } from '../services/mi-reporte-export.service';

@Component({ /* ... */ })
export class MiPantallaComponent {
  private readonly exportador = inject(MiReporteExportService);
  private readonly errorModal = inject(ErrorModalService);

  readonly exportando = signal(false);

  // Variante A: hay que pedir los datos al API (Observable)
  exportarExcel(idProceso: number): void {
    if (this.exportando()) return; // evita doble clic
    this.exportando.set(true);
    this.exportador
      .exportar(idProceso)
      .pipe(finalize(() => this.exportando.set(false))) // se apaga SIEMPRE, también si falla
      .subscribe({ error: (err) => this.errorModal.mostrarError(err) });
  }

  // Variante B: los datos ya están en pantalla (Promise)
  async exportarDesdePantalla(datos: DatosMiReporte): Promise<void> {
    if (this.exportando()) return;
    this.exportando.set(true);
    try {
      await this.exportador.generar(datos);
    } catch (err) {
      this.errorModal.mostrarError(err);
    } finally {
      this.exportando.set(false);
    }
  }
}
```

```html
<!-- PROYECTO: clases del botón secundario de cada aplicación -->
<button class="btn-secondary px-4 py-2 text-base"
        (click)="exportarExcel(proceso)"
        [disabled]="exportando()">
  <i class="fa-solid" [class.fa-file-excel]="!exportando()"
     [class.fa-spinner]="exportando()" [class.fa-spin]="exportando()"></i>
  Exportar a Excel
</button>
```

- El flag se apaga en `finalize()` / `finally`, **nunca solo en el éxito**: si falla el API o la generación, el botón quedaría bloqueado.
- Exportar es una lectura que no bloquea la pantalla: se usa el **ícono girando dentro del botón** + `[disabled]`, no el overlay de pantalla completa del [componente de carga](componente-carga.md).
- Validar antes de exportar: si no hay datos, avisar al usuario en lugar de descargar un archivo vacío (o, como en la plantilla, escribir un mensaje "No hay datos" dentro de la hoja).

---

## 6. Referencia de estilos

### 6.1 Fuente

```ts
celda.font = {
  name: 'Segoe UI',
  size: 10,
  bold: true,
  italic: false,
  underline: false,
  color: { argb: 'FF333333' },
};
```

### 6.2 Relleno (fondo)

```ts
celda.fill = { type: 'pattern', pattern: 'solid', fgColor: { argb: 'FF1F4E78' } };
```

> El color de fondo va en `fgColor` (no en `bgColor`) cuando el patrón es `solid`.

### 6.3 Bordes

```ts
// Solo línea inferior (filas de datos)
celda.border = { bottom: { style: 'thin', color: { argb: 'FFE0E0E0' } } };

// Recuadro completo
const linea = { style: 'thin' as const, color: { argb: 'FFD98880' } };
celda.border = { top: linea, left: linea, bottom: linea, right: linea };
```

Estilos de línea: `'hair'`, `'thin'`, `'medium'`, `'thick'`, `'dotted'`, `'dashed'`, `'double'`.

### 6.4 Alineación

```ts
celda.alignment = {
  horizontal: 'left' | 'center' | 'right',
  vertical: 'top' | 'middle' | 'bottom',
  wrapText: true, // ajusta el texto en varias líneas (también respeta '\n')
};
```

> Asignar `alignment` **reemplaza** el objeto completo. Si a una celda ya centrada en vertical se le asigna `{ horizontal: 'right' }`, pierde el `vertical`. Escribir las dos propiedades juntas.

### 6.5 Alto de fila y ancho de columna

```ts
fila.height = 22;                 // puntos
hoja.getColumn(2).width = 40;     // caracteres aproximados
hoja.columns = [{ width: 12 }, { width: 40 }, { width: 14 }]; // todas de una vez
```

### 6.6 Paleta usada en los reportes

| Uso | ARGB |
|---|---|
| Título y fondo del encabezado de tabla | `FF1F4E78` |
| Fondo de título de sección | `FFEBF2F7` |
| Texto del encabezado de tabla | `FFFFFFFF` |
| Texto de celdas | `FF333333` |
| Nombre de la empresa / texto secundario | `FF7F8C8D` |
| "Generado por…" | `FF555555` |
| Borde de filas de datos | `FFE0E0E0` |
| Borde de pares campo/valor | `FFB0C4DE` |
| Texto "sin datos" | `FF888888` |
| Énfasis de error (texto) | `FFC0392B` |
| Énfasis de error (fondo) | `FFF9EBEA` |

### 6.7 Aplicar estilo a toda una fila

```ts
fila.eachCell((celda, numeroColumna) => {
  celda.font = { name: 'Segoe UI', size: 9.5 };
});

// eachCell se salta las celdas vacías. Para incluirlas:
fila.eachCell({ includeEmpty: true }, (celda) => { /* ... */ });
```

---

## 7. Formatos numéricos y de fecha

El valor de la celda **debe ser un número** (`number`) o una fecha (`Date`). Si se escribe como texto (`'1,250.00'`), Excel no puede sumarlo ni filtrarlo, y el formato no se aplica.

```ts
celda.value = 1250.5;
celda.numFmt = '#,##0.00';
```

| Formato | Resultado | Uso |
|---|---|---|
| `'#,##0'` | `1,251` | Cantidades enteras, conteos |
| `'#,##0.00'` | `1,250.50` | Montos y cantidades con decimales |
| `'#,##0.0000'` | `1,250.5000` | Precios con 4 decimales |
| `` `${simbolo}#,##0.00` `` | `Q1,250.50` | Montos con moneda (`simbolo` = `LoginService.getEmpresa()?.moneda_Simbolo`) |
| `'#,##0.00"%"'` | `57.14%` | Porcentaje que **ya viene multiplicado por 100** |
| `'0.00%'` | `57.14%` | Porcentaje que viene como fracción (`0.5714`) |
| `'dd/mm/yyyy'` | `01/12/2026` | Fechas |
| `'yy/mm/dd'` | `26/12/01` | Fechas cortas (conciliación de inventario) |

> Si el símbolo de moneda tiene caracteres especiales para Excel, encerrarlo entre comillas: `` `"${simbolo}"#,##0.00` ``.

### Fechas

ExcelJS guarda las fechas en **UTC**. Una fecha creada como `new Date(2026, 11, 1)` en Guatemala (UTC-6) puede aparecer en Excel con otra hora o incluso en otro día. Para fechas sin hora:

```ts
celda.value = new Date(Date.UTC(2026, 11, 1)); // 1 de diciembre, sin corrimiento
celda.numFmt = 'dd/mm/yyyy';
```

Si la fecha viene del API como texto ISO (`'2026-12-01T00:00:00'`) y solo se quiere mostrar, también puede escribirse como texto ya formateado (pierde el orden cronológico al filtrar).

### Celdas vacías

Para "sin dato" usar `null`, no `0` ni `''`: un 0 se suma en los totales y en los promedios de Excel.

```ts
const valorExcel = (v: unknown) => (v === undefined || v === '' ? null : v);
```

---

## 8. Celdas combinadas

```ts
// Por rango en letras
hoja.mergeCells('A1:E1');

// Por números: (filaInicio, colInicio, filaFin, colFin) — recomendado
hoja.mergeCells(fila.number, 1, fila.number, totalColumnas);
```

- El valor y el estilo se asignan a la **primera celda** del rango (`getCell(1)` o `getCell('A1')`).
- Combinar un rango que se cruza con otro ya combinado lanza un error.
- **Preferir la versión numérica.** Convertir el número de columna a letra con `String.fromCharCode(64 + n)` solo funciona hasta la columna 26 (`Z`); para la 27 devuelve `[`. Si se necesita la letra:

```ts
function letraColumna(n: number): string {
  let letra = '';
  while (n > 0) {
    const resto = (n - 1) % 26;
    letra = String.fromCharCode(65 + resto) + letra;
    n = Math.floor((n - 1) / 26);
  }
  return letra; // 1 → A, 26 → Z, 27 → AA
}
```

---

## 9. Congelar filas, filtros y cuadrícula

```ts
// Congela todo hasta la fila del encabezado (inclusive)
hoja.views = [{ state: 'frozen', ySplit: filaEncabezado.number, showGridLines: true }];

// Congela filas y la primera columna
hoja.views = [{ state: 'frozen', xSplit: 1, ySplit: 1 }];

// También puede definirse al crear la hoja
libro.addWorksheet('Producto', { views: [{ state: 'frozen', xSplit: 1, ySplit: 1 }] });

// Flechas de filtro sobre el encabezado
hoja.autoFilter = {
  from: { row: filaEncabezado.number, column: 1 },
  to: { row: filaEncabezado.number, column: totalColumnas },
};

// Ocultar la cuadrícula gris (hojas tipo "portada")
hoja.views = [{ showGridLines: false }];
```

---

## 10. Ancho de columnas automático

ExcelJS no tiene "autoajustar"; se calcula con el largo del texto:

```ts
hoja.columns.forEach((columna) => {
  let largo = 0;
  columna.eachCell?.({ includeEmpty: true }, (celda, numeroFila) => {
    if (numeroFila <= filaEncabezado.number - 1) return; // ignora título y metadatos combinados
    largo = Math.max(largo, celda.value ? celda.value.toString().length : 0);
  });
  columna.width = Math.min(Math.max(largo + 4, 10), 60); // mínimo 10, máximo 60
});
```

- **Excluir las filas de título combinadas**: si no, un título largo ensancha la columna A.
- Poner un **tope** (40–60) para que una descripción muy larga no genere una columna gigante; combinarlo con `wrapText: true` si hace falta.
- Alternativa (reporte de colas): calcular el ancho desde los datos en memoria, sin recorrer celdas:

```ts
columnas.forEach((c, i) => {
  const ancho = Math.max(c.encabezado.length, ...filas.map((f) => String(f[c.clave] ?? '').length));
  hoja.getColumn(i + 1).width = Math.min(Math.max(ancho + 3, 10), 40);
});
```

---

## 11. Fórmulas

```ts
celda.value = { formula: 'SUM(D5:D120)' };            // sin el "=" inicial
celda.value = { formula: 'SUM(D5:D120)', result: 4520 }; // con resultado precalculado
```

- Las fórmulas se escriben **en inglés** y con **coma** como separador (`IF`, `VLOOKUP`, `SUM`), sin importar el idioma del Excel del usuario.
- ExcelJS **no calcula** las fórmulas: Excel las calcula al abrir el archivo. Si el archivo se va a leer con otro programa que no recalcula, pasar también `result`.
- Ejemplo real (plantilla de migración de productos), que busca la descripción de un ID en otra hoja:

```ts
const lookup = (idCol: string, fila: number, hoja: string) =>
  `IF(${idCol}${fila}="","",IFERROR(VLOOKUP(${idCol}${fila},${hoja}!A:B,2,0),"ID no encontrado"))`;

row.getCell(4).value = { formula: lookup('C', 2, 'Unidad_Medida') };
```

Fila de totales con fórmula:

```ts
const primera = filaEncabezado.number + 1;
const ultima = hoja.lastRow!.number;
const filaTotal = hoja.addRow(['TOTAL', '', '', { formula: `SUM(D${primera}:D${ultima})` }]);
filaTotal.font = { name: 'Segoe UI', bold: true };
filaTotal.getCell(4).numFmt = '#,##0.00';
```

---

## 12. Imágenes y gráficos

ExcelJS **no crea gráficos nativos** de Excel (editables). Lo que se hace en el reporte de colas es dibujar el gráfico en pantalla (Chart.js o similar), convertirlo a PNG e insertarlo como imagen:

```ts
// dataUrl: 'data:image/png;base64,...' (ej. canvas.toDataURL('image/png'))
const idImagen = libro.addImage({ base64: dataUrl, extension: 'png' });

const anchoPx = 640;
hoja.addImage(idImagen, {
  tl: { col: totalColumnas + 1, row: filaEncabezado.number - 1 }, // esquina superior izquierda, ¡índices desde 0!
  ext: { width: anchoPx, height: (anchoPx * altoOriginal) / anchoOriginal }, // mantiene la proporción
});
```

- `tl` (top-left) usa posiciones **desde 0**: `col: 0` es la columna A.
- Si arriba hay filas congeladas, poner la imagen **al lado** de la tabla y no encima: una imagen alta en la zona congelada tapa los datos.
- El logo de la empresa se inserta igual (`extension: 'png'` o `'jpeg'`).

---

## 13. Varias hojas en un libro

```ts
const libro = new ExcelJS.Workbook();
const resumen = libro.addWorksheet('Resumen');
const detalle = libro.addWorksheet('Detalle');
const errores = libro.addWorksheet('Errores', { properties: { tabColor: { argb: 'FFC0392B' } } });
```

Nombres de hoja:
- Máximo **31 caracteres**.
- No pueden contener `\ / ? * [ ] :`.
- No pueden repetirse en el mismo libro (lanza error).

```ts
const nombreHojaSeguro = (texto: string) => texto.replace(/[\\/?*[\]:]/g, '').slice(0, 31);
```

---

## 14. Descarga del archivo

```ts
const buffer = await libro.xlsx.writeBuffer();
const blob = new Blob([buffer], {
  type: 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
});
saveAs(blob, 'Reporte_20261207_153045.xlsx');
```

Convención de nombre: `Prefijo_<Dato>_<yyyyMMdd>_<HHmmss>.xlsx`

- La **fecha y hora de la descarga** evita que el navegador agregue "(1)", "(2)" al bajar el mismo reporte varias veces.
- Quitar del nombre los caracteres no válidos en Windows: `\ / : * ? " < > |`.
- Usar `formatDate(new Date(), 'yyyyMMdd_HHmmss', 'en-US')` de `@angular/common`; no `toLocaleDateString()`, que cambia según el idioma del navegador y puede meter `/` en el nombre.

---

## 15. Leer un Excel subido por el usuario

> En *Business* la lectura de archivos Excel se hace hoy en el **API** (se sube el archivo). Esta sección es para el caso en que se quiera leer o validar el archivo en el navegador antes de enviarlo.

```ts
async leerExcel(archivo: File): Promise<{ hojas: string[]; filas: Record<string, unknown>[] }> {
  const libro = new ExcelJS.Workbook();
  await libro.xlsx.load(await archivo.arrayBuffer());

  const hojas = libro.worksheets.map((h) => h.name);
  const hoja = libro.worksheets[0]; // o libro.getWorksheet('Producto')
  if (!hoja) return { hojas, filas: [] };

  // Fila 1 = encabezados
  const encabezados: string[] = [];
  hoja.getRow(1).eachCell((celda, col) => (encabezados[col] = celda.text.trim()));

  const filas: Record<string, unknown>[] = [];
  hoja.eachRow({ includeEmpty: false }, (fila, numero) => {
    if (numero === 1) return;
    const registro: Record<string, unknown> = {};
    fila.eachCell({ includeEmpty: true }, (celda, col) => {
      registro[encabezados[col]] = valorPlano(celda);
    });
    filas.push(registro);
  });
  return { hojas, filas };
}
```

`cell.value` puede venir en varias formas. Esta función lo normaliza:

```ts
function valorPlano(celda: ExcelJS.Cell): string | number | boolean | Date | null {
  const v = celda.value;
  if (v === null || v === undefined) return null;
  if (v instanceof Date) return v;                          // fecha (en UTC)
  if (typeof v !== 'object') return v;                      // string, number, boolean
  if ('result' in v) return (v.result as any) ?? null;      // fórmula → su resultado
  if ('richText' in v) return v.richText.map((t) => t.text).join(''); // texto con formato
  if ('text' in v) return String(v.text);                   // hipervínculo
  if ('error' in v) return null;                            // #N/A, #DIV/0!, etc.
  return celda.text;
}
```

- `celda.text` devuelve el texto tal como se ve; útil para encabezados.
- ExcelJS solo lee `.xlsx`. Un `.xls` antiguo (Excel 97-2003) o un `.csv` no se leen con `xlsx.load` (para CSV existe `libro.csv.read`, pero en el navegador conviene leerlo como texto).
- Validar el tipo antes de leer: `archivo.name.toLowerCase().endsWith('.xlsx')`.

---

## 16. Listas desplegables (validación de datos)

> Disponible en ExcelJS; no se usa todavía en *Business*. Útil para plantillas que el usuario llena y vuelve a subir.

```ts
// Lista fija
hoja.getCell('C2').dataValidation = {
  type: 'list',
  allowBlank: true,
  formulae: ['"Sí,No"'],
  showErrorMessage: true,
  errorTitle: 'Valor no válido',
  error: 'Elija Sí o No.',
};

// Lista que sale de otra hoja (columna A de "Marca", filas 2 a 200)
hoja.getCell('E2').dataValidation = {
  type: 'list',
  allowBlank: true,
  formulae: ['Marca!$A$2:$A$200'],
};

// Número decimal mayor o igual a 0
hoja.getCell('O2').dataValidation = {
  type: 'decimal',
  operator: 'greaterThanOrEqual',
  formulae: [0],
  showErrorMessage: true,
  error: 'Debe ser un número mayor o igual a 0.',
};
```

La validación se asigna **celda por celda**: para una columna completa, recorrer las filas de la plantilla (ej. de la 2 a la 500).

---

## 17. Errores comunes

| Síntoma | Causa | Solución |
|---|---|---|
| Los números aparecen alineados a la izquierda con un triángulo verde | Se escribieron como texto (`'1250.50'`, `toFixed()`) | Escribir `number` y dar formato con `numFmt` |
| La fecha sale corrida un día | Zona horaria: ExcelJS guarda en UTC | `new Date(Date.UTC(año, mes, día))` |
| La columna A queda enorme | El ancho automático contó el título combinado | Excluir las filas de título del cálculo |
| `Cannot merge already merged cells` | Dos rangos combinados se cruzan | Revisar los números de fila; usar `fila.number` en vez de números fijos |
| Error al combinar o filtrar con más de 26 columnas | `String.fromCharCode(64 + n)` no sirve después de `Z` | Usar la versión numérica de `mergeCells` o `letraColumna()` |
| Se pierde la alineación vertical | Se reasignó `alignment` solo con `horizontal` | Asignar `{ vertical, horizontal }` juntos |
| El botón queda bloqueado tras un error | El flag se apagaba solo en el éxito | `finalize()` / `finally` |
| El navegador se congela con muchos registros | ExcelJS arma todo en memoria en el hilo principal | Ver la nota siguiente |
| Excel dice que el archivo está dañado | Nombre de hoja repetido, inválido o de más de 31 caracteres | `nombreHojaSeguro()` |
| `addImage` no muestra nada | El `base64` no es PNG/JPEG válido o la extensión no coincide | Revisar el `dataUrl` y `extension` |

**Volumen de datos:** hasta unas decenas de miles de filas con estilos funciona bien en el navegador. Para cientos de miles, el navegador puede tardar o quedarse sin memoria; en ese caso conviene que el **API genere el archivo** (el modo *streaming* de ExcelJS, `stream.xlsx.WorkbookWriter`, solo funciona en Node.js, no en el navegador).

---

## 18. Lista de verificación

Antes de entregar un reporte nuevo:

- [ ] El Excel se arma en un `*-export.service.ts`, no en el componente.
- [ ] Los colores y la fuente están en constantes al inicio del archivo.
- [ ] Encabezado con empresa, título y "Generado por / Fecha".
- [ ] Fila de encabezados congelada y con `autoFilter`.
- [ ] Los números se escriben como `number`, con `numFmt` y alineados a la derecha.
- [ ] Las celdas sin dato van en `null`, no en `0`.
- [ ] Las fechas no se corren un día.
- [ ] El ancho de columnas es automático, con mínimo y máximo.
- [ ] Si no hay datos, se avisa (en pantalla o dentro de la hoja).
- [ ] Nombre de archivo con prefijo, dato clave y `yyyyMMdd_HHmmss`, sin caracteres inválidos.
- [ ] Nombres de hoja de 31 caracteres o menos, sin `\ / ? * [ ] :`.
- [ ] Botón `[disabled]` mientras exporta, spinner en el botón y flag apagado en `finalize()` / `finally`.
- [ ] Errores mostrados con el modal de errores, no solo en consola.
- [ ] Probado abriendo el archivo en Excel (no solo en el visor del navegador).

---

## 19. Mejoras propuestas

Puntos que **no** se aplican todavía en *Business* y que se proponen para una próxima versión del estándar:

1. **Carga diferida de ExcelJS.** En lugar del import estático, cargar la biblioteca solo al presionar "Exportar". Saca ~1 MB del bundle de la pantalla:

   ```ts
   async generar(datos: DatosMiReporte): Promise<void> {
     const ExcelJS = await import('exceljs');
     const libro = new ExcelJS.Workbook();
     // ... resto igual
   }
   ```

   Para los tipos, mantener `import type * as ExcelJSTypes from 'exceljs';` (no agrega peso al bundle).

2. **Utilidades compartidas.** Hoy cada servicio repite el encabezado, la tabla, el ancho automático y la descarga. Un `ExcelBaseService` (o funciones en `shared/utils/excel.ts`) con `agregarEncabezado()`, `agregarTabla()`, `autoAjustarColumnas()` y `descargar()` uniformaría todos los reportes.

3. **Columnas después de la Z.** Algunos servicios calculan la letra de la columna con `String.fromCharCode(64 + n)`; con más de 26 columnas falla. Cambiarlos por la versión numérica de `mergeCells` o por `letraColumna()`.

4. **Fechas en el texto del encabezado.** Algunos reportes usan `toLocaleDateString()` / `toLocaleTimeString()`, cuyo formato depende del idioma del navegador. Usar `formatDate()` con un formato fijo.

---

## Historial

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0.1 | 2026-12-07 | Liga a la versión de Flutter. |
| 1.0.0 | 2026-12-07 | Primera versión. Instalación, plantilla del servicio de exportación, uso desde el componente y referencia de ExcelJS, tomados de los reportes del portal *Business*. |
