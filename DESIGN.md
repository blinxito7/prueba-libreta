# Diseño de la Libreta

Cómo se ve y cómo se comporta la Libreta. Antes de tocar la interfaz, léelo; si un cambio choca con una regla, se cambia
la regla aquí primero, en el mismo commit. Desde F3-00 (09-12-2026).

## La idea

**Una app de bolsillo para una persona que concilia con su banco.** Se usa con una mano, de pie, en el iPhone y
desde el icono de la pantalla de inicio. Lo que más se hace es apuntar; lo segundo, mirar el mes. Todo lo demás
(histórico, inversiones, ajustes) está a un toque, pero no estorba.

Lo que la diferencia de otras apps de gastos, y el diseño no debe esconder:

- **Cuadra con el banco.** Saldos por cuenta, cierre de mes y ajustes explícitos. No es una libreta de «lo que yo
  apunto», es la contabilidad de la casa.
- **Los datos no salen del iPhone.** Nada en la interfaz puede depender de la red (ni fuentes, ni iconos, ni voz).

## Estructura

```
┌──────────────────────────────┐
│ Gastos                    ⚙  │  ← cabecera: título grande del apartado y Ajustes
│ [Mes][Histórico][Sectores]…  │  ← pestañas del apartado, fijas arriba al desplazar
│                              │
│   contenido de la pestaña    │
│                              │
├──────────────────────────────┤
│  ▤ Gastos    (＋)   ◔ Invers. │  ← barra de la app, fija abajo
└──────────────────────────────┘
```

- **Barra de la app** (abajo, `nav.secsw`): los dos apartados y, en medio, el botón de apuntar. Es la única
  navegación principal. Respeta el área segura de abajo del iPhone.
  - Apartados: `.secbtn[data-sec="gastos"]` y `.secbtn[data-sec="inversiones"]`, con icono y nombre.
  - Apuntar: `#btnAdd`, redondo y destacado, en el color del apartado. En Gastos apunta un movimiento y en
    Inversiones una operación.
- **Cabecera** (`header.top`): el nombre del apartado en grande y el botón de Ajustes (`#btnAjustes`).
- **Pestañas del apartado** (`#tabsG`, `#tabsI`): un control segmentado fijo arriba al desplazar, para cambiar de
  pestaña sin volver arriba.
- **Hojas** (`dialog.scrim > .sheet`): todo lo que pide datos sube desde abajo. Apuntar ocupa la pantalla entera en el
  móvil.

Los identificadores de arriba los usan las pruebas: si cambian, cambian también las pruebas, en el mismo commit.

## Color

Un color por significado. Ninguno decora. Los colores salen de `src/styles/tokens.css`, con su versión clara y
oscura en el mismo token (`light-dark()`); nada lleva un color suelto.

| Token | Significa |
|---|---|
| `--accent` (azul) | Gastos: acción principal, lo elegido |
| `--inv` (verde azulado) | Inversiones; en ese apartado sustituye a `--accent` |
| `--ok` (verde) | Dinero que entra, ahorro, ir bien |
| `--over` (rojo) | Pasarse, dinero en negativo, borrar |
| `--warn` (ámbar) | Aviso: revisar algo, sin que sea malo |
| `--s0`…`--s7`, `--s-otros` | Conceptos en gráficos y listas. Solo identifican, no juzgan |
| `--bg`, `--surface`, `--sunk`, `--line`, `--ink`, `--muted` | Fondo, tarjetas, huecos, líneas, texto y texto secundario |

- Las cifras de gasto van en tinta normal; el rojo es para pasarse o quedar en negativo, no para «gasto».
- El tema oscuro no se diseña aparte: cada token ya lo lleva.

## Tipografía

Las del sistema, sin descargar nada (la CSP no deja y los datos no salen):

- `--f-display` (redondeada del sistema): títulos y la cifra grande.
- `--f-body`: todo el texto.
- `--f-num` (monoespaciada) con `tabular-nums`: importes en listas y tablas, para que las columnas no bailen.

Tamaños en uso: 11,5 (etiquetas en mayúsculas), 12,5-13,5 (ayudas), 15 (cuerpo), 17 (títulos de sección),
19-28 (títulos de hoja y de apartado) y la cifra grande (`clamp`). No se añaden tamaños sueltos.

Los campos de texto miden 16 px como mínimo: con menos, Safari acerca la pantalla al tocarlos.

## Tacto

- Todo lo que se toca mide **44 × 44 px** como mínimo (WCAG 2.5.8 pide 24; 44 es lo que pide Apple).
- Al pulsar, los botones se hunden un poco (`scale(.97)`); la respuesta tiene que verse antes de soltar el dedo.
- Nada se selecciona ni abre el menú del sistema al pulsar seguido (teclado de Apuntar, barra de la app).
- La página no rebota por detrás de una hoja abierta (`overscroll-behavior: contain`).

## Apuntar

Lo más usado de la app, así que es lo más cuidado:

1. **Tipo arriba** (Gasto, Ingreso, Inversión, Me devuelven, Traspaso).
2. **Importe en grande**, en el color del tipo.
3. **Conceptos habituales** en una rejilla de 6: los que más usas de ese tipo. Cada uno conserva su sitio para
   que el pulgar lo aprenda. El concepto ya elegido (el último que usaste) siempre está y sale marcado. El
   desplegable completo sigue debajo para el resto. Cuentan los apuntes del último año, sin los del cierre de mes.
4. **Importes habituales**: al elegir un concepto sin haber escrito importe, los dos importes que más repites en él,
   de un toque.
5. **Teclado numérico propio** en el móvil (`pointer: coarse`): no sube el del sistema, no tapa nada y no hace
   zoom. Coma decimal, dos decimales como mucho, siete cifras enteras. Al escribir la nota o la fecha sale el del
   sistema y el propio se aparta.
6. **Guardar** siempre visible abajo.

El campo del importe sigue siendo un `<input>` normal: en el ordenador se escribe con el teclado y las pruebas lo
rellenan como siempre. En el móvil lleva `inputmode="none"`; las teclas son botones de verdad, así que VoiceOver
las lee y se pueden usar sin ver la pantalla.

## Hojas

- Suben desde abajo en 0,22 s sobre el fondo oscurecido; en el ordenador (más de 600 px) se quedan centradas abajo.
- **Se cierran arrastrando hacia abajo** desde el asa o la cabecera, **solo si no has escrito nada**. Si has
  cambiado algo, vuelven a su sitio: así no se pierde lo escrito por un gesto.
- También se cierran con Cancelar, con Escape y tocando el fondo, como hasta ahora.
- Un `<dialog>` con `showModal()`: lo de detrás queda inerte y el foco no se escapa (F1-20).

## Movimiento

- Solo se mueve lo que responde a un gesto: abrir y cerrar una hoja, pulsar un botón, arrastrar.
- 0,2 s para lo que aparece o cambia de color; 0,22 s para lo que se desplaza.
- Con «reducir movimiento» del sistema no hay transiciones.
- Ninguna cifra se anima: un importe nunca enseña un valor que no es.

## Lo que no se hace

- Fuentes, iconos o imágenes de internet: todo va dentro de la app.
- Dictado por voz (el reconocimiento del navegador envía el audio a un servidor) ni compartir desde otras apps
  (Safari en el iPhone no lo deja hacer a una web instalada).
- Sombras, degradados o colores de adorno. La única sombra marca lo que flota: la barra de la app y el botón de apuntar.
- Estilos en línea o selectores por id en el CSS (lo comprueba `tests/estilos.test.mjs`).
