# bingo-999 — Contexto del proyecto y registro de cambios

> **Cómo se usa este archivo:** es la memoria del proyecto. Después de CADA cambio se agrega una entrada en la sección 5 (Registro de cambios) y se actualizan las secciones 6 (estado), 7 (defectos) y 9 (roadmap) si corresponde. Es el documento que se le pasa a cualquier revisor externo para que entienda qué es la app, qué decisiones están cerradas y por qué.

- **Última actualización:** 2026-11-15
- **Archivo de trabajo:** `~/Documentos/bingo-999/bingo-999-v3.html`
- **Copias de seguridad:** `bingo-999-v3.pre-limpieza.bak`, `bingo-999-v3.bak`
- **Original intacto (NO modificar):** `~/Descargas/bingo-999(2).html`
- **Datos reales del usuario:** `Partida_sin_nombre_2026-12-03.csv` y su respaldo `Partida_sin_nombre_2026-12-03.json` — **751 números**, todos con persona y color, **10 personas**, iniciada el 14/11/2026 06:35. Cobros: 27 efectivo, 35 transferencia, 689 pendientes.

---

## 1. Qué es esta app (y qué NO es)

Archivo único HTML+CSS+JS inline, sin dependencias ni build, que funciona 100 % offline abriéndolo con doble clic (`file://`).

**No es una app de sorteo de bingo.** Es un **registro de entrega de números**: alguien reparte talonarios numerados del 000 al 999 entre personas, y la app lleva la cuenta de qué número tiene quién, si está ubicado, devuelto o extraviado, y si ya se cobró o no.

El usuario es el administrador del juego. Su flujo real: anota en el talonario el nombre, la dirección y el teléfono de la persona a la que le entrega un rango de números, y después necesita saber, de un vistazo, qué entregó, qué le devolvieron, qué se perdió y quién le debe plata.

---

## 2. Requisitos del usuario, en orden cronológico

**a) Conversión de propósito.** Textual: *"la función que quiero hacer con esta grilla es llevar el registro de los números entregados, no el de utilizarlo para el sorteo"*. La grilla de 1.000 números deja de ser un tablero de sorteo y pasa a ser un mapa de distribución.

**b) Un color = una persona.** Cada persona tiene un color propio. Una persona puede tener varios talonarios (varios rangos). **El mismo color puede repetirse en personas distintas** cuando sus rangos no son consecutivos — es un requisito explícito, no un defecto. Por eso el nombre de la persona es obligatorio y debe ser visible en todo momento.

**c) Dos ejes independientes.** Textual: *"acá se utiliza la frase 'el número está ubicado pero falta cobrar'"* y *"la mayoría ubica o entrega los números anotando a quién se le dio, pues en el talonario están los espacios para anotar el nombre, la dirección y el teléfono de la persona, así que prácticamente todos los que están coloreados actualmente están ubicados pero falta cobrar y los que no están coloreados faltan entregar todavía"*.

De ahí salen dos ejes que **no se pisan**:
- **Estado de entrega:** `ubicado` / `devuelto` / `extraviado`.
- **Cobro:** `falta cobrar` (pendiente) / `efectivo` / `transferencia`.

"Falta cobrar" es un estado **derivado** de `ubicado + pendiente`, nunca se almacena como campo propio.

**d) La grilla siempre muestra la distribución.** Se descartó un modo "Partida vs Distribución". No hay modos.

**e) Rangos correlativos al registrar.** El input acepta `042`, `00-09`, `120`, `200-205`, listas separadas por coma y espacios (`000-019, 120, 200-205`), con vista previa en vivo y validación atómica (si algo es inválido, no se aplica nada). Tope de 1.000 números.

**f) Multiselección con Shift.** Clic marca un número; Shift+clic entre dos números completa el tramo. Los tramos se rellenan **solo si todos los intermedios ya están registrados** (para no arrastrar cientos de números al unir dos bloques lejanos).

**g) Layout.** Celdas grandes (mínimo 46 px), scroll interno dentro de la grilla, y la columna de la grilla debe tener exactamente el mismo alto que la barra lateral.

**h) Todo en español.** UI, textos, mensajes y toasts. Los commits son Conventional Commits y **sin atribución de IA**.

**i) La tarjeta "Registrar números" sobra.** Textual: *"noto que ya quedó redundante la casilla de registrar números, pues al poner un número que todavía no registré en la casilla de registrar entrega lo mismo me lo colorea y además me permite editar antes de agregar ... así que mantén tal cual como está ahora la caja de registrar entrega ... que puedes eliminarla y luego vamos por la casilla de configuración"*. Consecuencia: registrar entrega también **da de alta** los números que no existían.

**j) La tarjeta "Configuración" también sobra.** Pedido de reescaneo general para detectar y eliminar código muerto.

**k) Filtros rápidos en el header.** Textual: *"en la parte superior de la grilla donde dice registrados, restantes, falta cobrar, también puedes agregar efectivo, transferencia, y también al clickear sobre cualquiera de esas opciones que resalten los números a los que hace referencia y opacando los que son distintos a lo seleccionado, por ejemplo, al seleccionar la opción de transferencia solo resaltan los números que tienen la etiqueta de transferencia y todos los demás se vuelven opacos"*. Los cinco contadores son a la vez filtros: clic filtra, segundo clic quita el filtro.

---

## 3. Modelo de datos actual

```js
state = {
  name, startedAt,
  numbers: ["042", ...],        // orden de registro
  series: [{ id, name, color, phone, address }],
  dist: { "042": { s: seriesId, st, p, at } }
}
settings = { theme: 'light', customColors: [] }
```

- `st ∈ { placed, returned, lost }` → etiquetas `Ubicado / Devuelto / Extraviado`.
- `p ∈ { pending, cash, transfer }` → etiquetas `Falta cobrar / Efectivo / Transferencia`.
- Límites: `MAX_SERIES = 200`, `MAX_CUSTOM_COLORS = 40`, `MAX_TOTAL = 1000`, `MAX_INPUT_LEN = 80`.
- Storage: `bingo-999-session-v2` y `bingo-999-settings-v2` (los nombres v2 se mantienen por compatibilidad con guardados existentes).

---

## 4. Decisiones de diseño cerradas (y por qué)

| Decisión | Motivo |
|---|---|
| Rojo `#e11d48` = registrado **sin** persona ("falta entregar") | Es el único estado que significa "todavía no salió de mis manos" |
| El color de la celda lo define la persona | Un color = una persona es la unidad mental del usuario |
| Devuelto = rayas diagonales blancas | Se distingue sobre cualquier color de persona |
| Extraviado = opacidad 42 % + anillo | Se lee como "atenuado" sin perder el color |
| Último registrado = anillo ámbar | Marca dónde quedó el cursor de trabajo |
| Cobro con `::before` en `currentColor`: relleno = efectivo, anillo = transferencia | Funciona sobre colores claros y oscuros sin tabla de contraste |
| Migración v2→v3 automática | Los guardados viejos solo tenían colores sueltos: cada color se vuelve `Persona N`, cada número coloreado pasa a `ubicado + falta cobrar` |
| CSV con lectura **por nombre de columna** | Tolera archivos v2 y v3 |
| La paleta (12 base + propios + `+`) vive en el editor de personas | Es el único lugar donde se elige un color ahora |

---

## 5. Registro de cambios

### F1 — Base: conversión a registro
- Rangos correlativos con vista previa y validación atómica (`parseRanges`, `fillRangePreview`).
- Grilla de celdas de mínimo 46 px con scroll interno y alto igualado a la barra lateral (`syncBoardHeight()` + `aside { align-self: start }` para evitar realimentación).
- Paleta editable persistida (`settings.customColors`, máximo 40) con chip `+` y arreglo del recorte del chip 12.
- Multiselección con Shift, incluidos tramos completos (relleno solo si todos los intermedios están registrados).

### F2 — Personas / series
- CRUD completo de personas: `nombre`, `teléfono`, `dirección`, `color`.
- Asignación por rango; una persona puede tener varios talonarios.
- Leyenda dinámica bajo la grilla con el color y el conteo de cada persona.
- Migración automática desde los colores sueltos del modelo anterior (`migrateColorsToSeries`).

### F3 — Estado de entrega y cobro
- Dos ejes por número en `state.dist`: `st` (ubicado/devuelto/extraviado) y `p` (falta cobrar/efectivo/transferencia).
- Edición en bloque (rango + selects) y por número (modal "Editar entrega").
- Contador de deuda en el header (`N falta cobrar`).
- Lista lateral con etiquetas `DEVUELTO / EXTRAVIADO / EFECTIVO / TRANSFERENCIA / FALTA COBRAR`.
- Estilos de celda: `.placed` con color de persona, `.returned` (rayas), `.lost` (opacidad), `.pay-cash` / `.pay-transfer` (`::before`).

### CSV v3
- Export: `Orden,Numero,Color,Persona,Estado,Cobro`.
- Import: lee columnas **por nombre**, tolera v2 (sin columna Persona) y reconstruye personas y entregas.

### Limpieza 1 — Tarjeta "Registrar números" eliminada
- Borrada la tarjeta completa y su código muerto (`updateRangePreview`, `addNumbersFromInput`).
- `autofocus` y el atajo `/` reapuntados a `#deliver-input`.
- Hint de entrega reescrito: los números desconocidos se dan de alta solos.

### Limpieza 2 — Tarjeta "Configuración" y modelos legados eliminados
- Tarjeta Configuración completa (switch "Comprobante de pago", 4 selectores de color, reset, gestor de paleta).
- Modelo `verified` completo: `state.verified`, `toggleVerified`, botón de verificar, `settings.verifyEnabled`, columna `Verificado` del CSV.
- Modelo `colors` suelto: `state.colors`; `migrateColorsToSeries(legacyColors)` ahora recibe el mapa por parámetro.
- `settings.colors`, `DEFAULT_COLORS`, `applyColors()`, `applySettings()`, `setupColorPicker()`, `isBaseColor()`, `refreshPalettes()`, `renderSettingsPalette()`, `var gridBody`.
- 38 reglas CSS eliminadas; renombres `.verified-tag` → `.item-tag`, `--color-called` → `--color-unassigned`, `--color-verified` → `--color-success`.
- `render()` pasó de O(n²) a O(n) con un mapa de pertenencia.
- **Tamaño:** 117 205 → 97 271 bytes.

### Revisión externa (Sonnet 5.5)
- 7 hallazgos verificados contra el código; ver sección 7 para el detalle y el estado de cada uno.

### Correcciones del review externo (2026-11-16)
- **Qué:** se corrigieron los cuatro defectos críticos del review de Sonnet 5.5 y el resto de los confirmados, salvo `too_many` (código muerto inofensivo).
- **Modal de entrega:** las selects de persona, estado y cobro tienen ahora la opción **— sin cambios —** (`__keep`). Cuando el grupo no comparte un valor se preselecciona `__keep` y el guardado solo toca los campos modificados; `Sin asignar` sigue quitando la entrega. Un grupo mixto ya no se borra al pulsar Guardar sin tocar nada.
- **Botones de personas:** `.series-row .btn-icon { opacity: 0.75 }` y `@media (hover: none) { .btn-icon { opacity: 1 } }`.
- **Colores reservados:** `COLOR_PRESETS` pasa de 12 a 10 (fuera `#e11d48` y `#f59e0b`); `RESERVED_COLORS` + `isReservedColor()`; `nextFreeColor()` los salta; al crear una persona o cambiarle el color se rechaza un reservado, pero se permite conservar el que ya tenía.
- **Impresión:** `.cell.placed`, `.placed.returned` y `.placed.lost` con `print-color-adjust: exact`; `.group-bar` oculto.
- **CSV:** `csvDelim()` autodetecta `,` o `;`; `csvSplit()` respeta comillas y `""`; se exportan `Telefono` y `Direccion`; el nombre de la partida se escapa con `csvCell()`; bloque `# Personas sin números` (`Nombre,Color,Telefono,Direccion`) que el importador reconstruye, rellenando teléfono/dirección de personas existentes y creando las que no tienen números.
- **`saveState()`/`saveSettings()`:** `warnStorageFailure()` avisa una sola vez con un toast de error.
- **Menores:** `syncBoardHeight()` al abrir/cerrar el editor de personas; `.select` a 16 px en pantallas ≤ 640 px; `scrollToNumber()` desplaza solo `.grid-body`; los números cargados de storage se validan con `/^\d{3}$/` y se deduplican; los rangos invertidos (`020-010`) se avisan en el preview y piden `confirm()` antes de aplicarse.
- **Verificación:** `node --check` OK. Chromium headless: grupo mixto de 10 números (5 en efectivo con una persona, 5 pendientes con otra) → `__keep` en las tres selects, Guardar sin cambios conserva las 10 entregas y sus cobros; `Sin asignar` quita las 10 y deja los números registrados; botones de persona a `opacity 0.75`; paleta sin rojo ni ámbar; `nextFreeColor()` devuelve `#7c3aed`; CSV exportado con `"Club, Norte"` y `"Pérez, Juan"` comillados, teléfono/dirección y bloque de personas sin números; CSV con `;` y `"Gómez; Ana"` importado con teléfono/dirección; cero errores de consola.
- **Tamaño:** 97 271 → 105 420 bytes.

### Filtros rápidos del header (2026-11-16)
- **Qué:** las píldoras del header pasan de 3 a 5 (se suman **Efectivo** y **Transferencia**) y las cinco son botones de filtro. Al hacer clic, las celdas que no cumplen se atenúan con `opacity: 0.16`; un segundo clic quita el filtro.
- **Por qué:** pedido textual del usuario (requisito ×k). Antes el header informaba pero no dejaba explorar; con los 630 números reales de esa fecha repartidos en 10 personas, ver "solo las transferencias" exigía revisar celda por celda.
- **Dónde:** 
  - CSS: `.badge-filter` (hover, `:focus-visible` con `--color-search`, `[aria-pressed="true"]` con `box-shadow: inset 0 0 0 2px currentColor`), `.badge-cash` (verde `--color-success`), `.badge-transfer` (azul `--color-search`), `.cell.dim { opacity: 0.16 !important }` y `.cell.dim { opacity: 1 !important }` dentro de `@media print`.
  - HTML: cinco `<button type="button" class="badge badge-X badge-filter" data-filter="…" aria-pressed="false">` dentro de `<div class="header-badges" role="group" aria-label="Filtros de la grilla">`, con `#count-cash` y `#count-transfer` nuevos.
  - JS: `activeFilter` y `filterButtons` junto a `cells`; en `render()` un `filterCounts` que se calcula con los mismos booleanos que deciden el atenuado (`isDebt = dist.st === 'placed' && dist.p === 'pending'`, `isCash`, `isTransfer`), de modo que el número de la píldora y las celdas resaltadas no pueden discrepar; listener delegado en `.header-badges` con toggle.
- **Responsive:** a 1280 px las cinco píldoras y el toggle de tema no entraban junto al título y el toggle caía a una segunda fila. Se añadieron dos media queries: entre 640 y 1400 px `.badge` baja a 13 px con padding compacto y el `h1` a 32 px; entre 640 y 1180 px el header hace `flex-wrap` y `.header-right` ocupa su propia fila alineado a la derecha. Verificado a 1280 px (todo en una fila) y a 1024 px (filtros en su propia fila, sin el toggle huérfano).
- **Verificación:** `node --check` OK. Chromium headless con 3 personas: contadores 15/985/3/5/5; clic efectivo → 995 atenuadas y solo 020 resaltada; clic transferencia → 995 y solo 025; clic falta cobrar → 997 y 033 (devuelto) atenuado; clic registrados → 985; clic restantes → 15; segundo clic → 0 atenuadas y todas `aria-pressed="false"`; celda `.placed.lost.dim` mide `opacity 0.16`. Con los datos reales de entonces (630 números) el filtro de transferencia deja 18 resaltadas y `dimTotal = 982`. PDF con filtro activo: la hoja impresa sale sin atenuar y conserva los colores de personas. Capturas a 1280 y 1024 px confirman el layout del header.
- **Tamaño:** 105 420 → 113 670 bytes.

### Correcciones del segundo review (2026-11-16)
- **Qué:** se aplicaron los nueve puntos del review de Sonnet sobre el archivo actual, más la limpieza señalada. Los cuatro hallazgos que yo había dado por resueltos resultaron ciertos al medirlos.
- **Pérdida de datos (lo grave):**
  - `applyDelivery()` ahora calcula qué números cambiarían de verdad (`d.s`, `d.st` o `d.p` distintos, o entrega existente con «Sin asignar») y pide `confirm()` antes de pisar: «N números ya tienen entrega. Se reemplazará por <persona> · <estado> · <cobro>. ¿Continuar?».
  - «Quitar entrega» del modal avisa con «Se quitará la entrega de N números. ¿Continuar?» y no borra nada si se cancela.
  - El aviso de fallo de storage es ahora un banner fijo (`#storage-alert`, `role="alert"`) que aparece al primer fallo, se queda visible y solo se oculta cuando un `saveState()` vuelve a funcionar.
- **Impresión atenuada:** la regla de pantalla pasó a `.cell.dim, .cell.dim.placed.lost { opacity: 0.16 }` **sin `!important`**, así la de `@media print` (`opacity: 1 !important`) gana siempre. Verificado comparando los PDF con y sin filtro: el área de la grilla sale **pixel-idéntica**.
- **CSV:** eliminada la línea vieja que hacía `replace(/^"|"$/g, '')` sobre el nombre ya descomillado; `Ana "la Flaca"` sobrevive la ida y vuelta.
- **Botón de aplicar:** `.btn-add.btn-lg { padding: 0 }`; el SVG vuelve a medir 16 px (estaba en 4 px porque `.btn-lg` pisaba el `padding: 0` de `.btn-add`).
- **Búsqueda en móvil (causa real distinta a la sospechada):** `scrollToNumber()` usaba `cell.parentNode`, pero las celdas cuelgan de `#bingo-grid`, no de `.grid-body`, así que el guard abortaba **siempre**. Ahora usa `cell.closest('.grid-body')`. Además, si la celda centrada no quedaría en pantalla, se desplaza la página hasta la tarjeta. Verificado a 390 y 1280 px: la celda 500 queda visible en ambos.
- **Header móvil:** los cinco filtros pasan a una fila con scroll horizontal (`overflow-x: auto`, sin barra), el botón de tema se posiciona arriba a la derecha y las píldoras bajan a 12 px. Alto medido: **128 px** (antes 257).
- **Búsqueda:** solo busca con tres dígitos (`/^\d{3}$/`), así «2» ya no salta a 002; se quitó `!isLast` para que el anillo azul también marque el último registrado.
- **Detalles:** tooltip por celda con persona · estado · cobro; `role="dialog"`, `aria-modal` y `aria-labelledby` en el modal; `aria-label` en los tres campos sin etiqueta; `#e11d47` y cualquier tono a menos de 16 por canal del rojo/ámbar reservados quedan rechazados; pie de página en voseo y sin «cantados».
- **Limpieza:** eliminadas las ramas `too_many` (3 sitios) y el campo `error` de `parseRanges`; `distNumberCount()` devuelve solo `{paid, returned, lost}`; fusionados los dos listeners de `#called-list`; borradas 7 declaraciones de variables CSS sin uso; comentarios «Themeable colors» y «verde - comprobante» corregidos; el contador de restantes usa `MAX_TOTAL`.
- **No aplicado, con motivo:** el renombrado de `.cell.called` / `renderCalledList` / `openColorModal` / `data-edit-color` es cosmético y toca CSS+HTML+JS a la vez; la pila de deshacer es una función nueva y queda en el roadmap. Los tres `catch (e) {}` restantes son guardas deliberadas de `JSON.parse` sobre storage corrupto.
- **Verificación:** `node --check` OK; prueba funcional en Chromium con confirmaciones aceptadas y canceladas, modal, banner forzando un fallo de storage, CSV con comillas, búsqueda de 2 y 3 dígitos, tooltip, color casi-rojo, PDF comparado con PIL; móvil 390×844 y escritorio 1280 px. Cero errores de consola.
- **Tamaño:** 110 227 → 113 670 bytes.

### Confirmaciones de borrado y CSV con identidad de persona (2026-11-22)
- **Qué:** se cerraron los tres caminos de pérdida de datos que quedaban abiertos: el × de «Números registrados», «Sin asignar» en el modal, y el colapso de homónimos al importar un CSV.
- **Por qué:** los tres borraban o corrompían datos sin preguntar. Los dos primeros ya estaban resueltos en el formulario y en «Quitar entrega»; faltaban justo en los caminos más usados. El tercero corrompía en silencio en la ida y vuelta por CSV.
- **Dónde:**
  - `removeNumber()`: calcula la entrega existente antes de mutar y confirma con el detalle: «El número 042 tiene entrega (Ana · Ubicado · Efectivo). Se perderá la persona, el estado y el cobro. ¿Continuar?». Sin entrega, avisa solo «El número N se quitará de la grilla.».
  - `modalSave()`: cuando el grupo queda en «Sin asignar» y alguno de los números tiene entrega, confirma antes del borrado en grupo («N números tienen entrega. Se perderá la persona, el estado y el cobro de cada uno. ¿Continuar?»). Cancelar no cierra el modal ni guarda nada.
  - `exportCSV()` / `loadCSV()`: el CSV lleva ahora una columna `Id` al final (`Orden,Numero,Color,Persona,Telefono,Direccion,Estado,Cobro,Id`), y el bloque de personas sin números también (`Nombre,Color,Telefono,Direccion,Id`). Al importar, si la fila trae id, el id manda y no se cae nunca al agrupamiento por nombre; si el id ya pertenece a otra persona con nombre distinto se genera uno nuevo. Un CSV sin columna `Id` se agrupa por nombre como antes.
- **Compatibilidad:** la importación acepta los CSV anteriores sin `Id`. Probado con `Partida_sin_nombre_2026-11-17.csv` (BOM, CRLF, 670 números, 10 personas): la versión anterior y la nueva producen el mismo estado, con las 670 filas idénticas. Un CSV v2 de solo colores reconstruye las mismas `Persona 1..4`.
- **Verificación:** `node --check` OK. Arnés propio en Chromium headless por CDP, sin dependencias. En el archivo anterior fallaban 8 de 10 aserciones: el × quitaba el 042 sin diálogo (`calls: 0`, `dist042: null`), «Sin asignar» borraba el 043 sin diálogo, y el round-trip con dos personas llamadas «Ana» colapsaba a una. En el archivo nuevo pasan las 10: cancelar conserva número y entrega, aceptar borra, el header exportado incluye `Id`, y el round-trip devuelve `count: 2` con cada «Ana» y su id propios.
- **Dato corregido:** el CSV real tiene **670 números**, no 630 como decía este documento.
- **Tamaño:** 113 670 → 116 433 bytes (3 114 → 3 169 líneas).

### Fechas de entrega en el CSV, editor honesto y fechas inválidas (2026-11-30)
- **Qué:** tres correcciones de pérdida silenciosa de datos sobre el archivo actual.
- **`At` en el CSV:** el export agrega la columna `At` al final (`csvCell(d.at)`) y el import la lee con `!isNaN(Date.parse(...))`, cayendo a `state.startedAt` solo cuando falta (CSVs viejos). Antes el round-trip pisaba la fecha real de cada entrega con la fecha de inicio de la partida.
- **Editor de personas honesto:** si la persona en edición ya no existe (se borró o se cargó un CSV con el editor abierto), guardar ahora cierra el editor y muestra un toast de error en vez de no hacer nada y avisar éxito. El toast lee `wasEditing`, capturado antes de `closeSeriesEditor()`, así «Persona actualizada» aparece de verdad.
- **`deleteSeries` cierra el editor:** si se borra la persona que se está editando, el editor se cierra; antes `editingSeriesId` quedaba apuntando a un id inexistente.
- **`formatDate` con guard:** `isNaN(d.getTime())` devuelve «—». El `try/catch` anterior nunca se activaba porque `new Date()` no lanza, así que un `startedAt` corrupto imprimía «NaN/NaN/NaN NaN:NaN» en el header, el PDF y el CSV.
- **Verificación:** Chromium headless con 3 números y fechas de entrega distintas; el export sale con `...,Id,At` y las fechas exactas, el reimport las conserva (`at010` y `at099` iguales al original y distintas de `startedAt`), el toast de edición dice «Persona actualizada», el editor queda cerrado tras borrar (`is-open` = false) y con `startedAt: "no-es-fecha"` el header y `#session-date` muestran «—». Cero errores de consola. `node --check` OK.
- **Tamaño:** 134 763 → 135 281 bytes (3 473 → 3 491 líneas).

### Aviso entre pestañas, tope del import y CSV a prueba de fórmulas (2026-11-30)
- **Qué:** segundo lote de correcciones, todo de bajo riesgo.
- **Dos pestañas:** listener de `storage` sobre `bingo-999-session-v2`. Si otra pestaña guarda, aparece un toast y se marca `staleByOtherTab`; el siguiente guardado de esta pestaña pide `confirm()` antes de pisar la versión de la otra. Si se cancela, no se escribe y se avisa «Cambios sin guardar».
- **Persistencia del almacenamiento:** `navigator.storage.persist()` al iniciar, en `try/catch` con `.catch()` vacío. Es best effort: si el navegador niega, no hay alternativa.
- **Tope de personas en el import:** el `forEach` de `newNumbers` ahora corta en `MAX_SERIES` y cuenta las personas descartadas; al terminar avisa cuántos nombres no entraron y que sus números quedaron sin asignar. Los números sí se importan.
- **Fin del O(1000 × personas):** `render()`, `renderCalledList()` y `exportCSV()` arman un mapa `id → persona` antes de sus bucles y resuelven en O(1). `seriesById()` queda para los usos puntuales.
- **CSV a prueba de fórmulas:** `csvCell()` antepone un apóstrofo a todo valor que empiece con `=`, `+`, `-`, `@`, tab o CR, así Excel y Sheets no ejecutan nada. `csvText()`, usado al importar persona, teléfono, dirección y nombre de la partida, lo revierte: el round-trip devuelve el nombre original.
- **Toasts anunciables:** `#toast-container` pasa a `role="status"` + `aria-live="polite"`.
- **Resize con debounce:** `syncBoardHeight` deja de correr en cada evento; espera 120 ms.
- **Verificación:** Chromium headless con estado sembrado. `role`/`aria-live` presentes; el título de la celda sigue mostrando «010 · Ana · Ubicado · Efectivo» con el mapa nuevo; el export contiene `'=SUM(A1)` y la reimportación devuelve exactamente `=SUM(A1)`; un CSV de 250 personas deja **200 personas y 250 números**; el evento `storage` dispara el aviso, cancelar no escribe (`Partida sin nombre` intacto) y aceptar sí (`Local2`). Cero errores de consola. `node --check` OK.
- **Límite conocido:** si se cancela el guardado por conflicto, la vista en memoria puede quedar distinta de lo guardado hasta recargar. El «Entrega guardada» del formulario se muestra igual, porque el `confirm()` ya advirtió antes.
- **Tamaño:** 135 818 → 138 338 bytes (3 491 → 3 545 líneas). Backup previo en `/tmp/opencode/bingo-999-v3.pre-lote2.bak`.

### Import atómico, fecha visible y listas que no saltan (2026-11-30)
- **Qué:** tercer lote de correcciones sobre el mismo archivo.
- **Import atómico:** `loadCSV` ya no vacía `state` antes de parsear. Arma `newSeries` y `newDist` en locales, y recién cuando todo salió bien asigna `state.numbers`, `state.name`, `state.startedAt`, `state.series` y `state.dist` juntos. Si algo lanza en el medio, la partida anterior queda intacta en memoria. Verificado con un escaneo del cuerpo de la función: cero escrituras a `state` antes del commit.
- **`nextFreeColor(list)`:** acepta la lista de personas a considerar. Antes de este cambio el import habría dado el mismo color a todas las personas nuevas, porque las buscaba en un `state.series` que ya se había vaciado.
- **Tope en la migración de colores:** `migrateColorsToSeries` respeta `MAX_SERIES` y elige ids libres (`autoN` sin colisión) en lugar de confiar en el índice. Probado con 250 colores distintos: 200 personas, 200 ids únicos, 250 números importados y los 50 últimos registrados sin persona.
- **Fecha de entrega visible:** el tooltip de cada celda agrega `· DD/MM/AAAA HH:MM` cuando el número tiene entrega. El PDF sigue sin fecha por celda: la grilla de 40 columnas no tiene lugar para eso.
- **Listas estables:** `#called-list` y `#series-list` guardan su `scrollTop` antes de reconstruirse y lo restauran después. Borrar un número ya no devuelve la lista al principio.
- **Guardado del nombre con debounce:** `#session-name` agrupa el `saveState()` en 400 ms, con flush inmediato en `change` y `blur`. El título de impresión se sigue actualizando al instante.
- **Verificación:** Chromium headless. Import sin columna Color → tres personas con tres colores distintos; tooltip `«001 · Ana · Ubicado · Falta cobrar · 30/11/2026 21:52»`; el storage no cambia con la primera tecla y sí a los 600 ms; `scrollTop` 240 antes y después de borrar un número; CSV legado de 250 colores → 200 personas. Cero errores de consola. `node --check` OK.
- **Tamaño:** 138 338 → 139 601 bytes (3 545 → 3 582 líneas, 67 funciones: se suman `csvText` y `flushSessionName`). Backup previo en `/tmp/opencode/bingo-999-v3.pre-lote3.bak`.

### Accesibilidad de la grilla, foco del modal y carga de CSV (2026-12-01)
- **Qué:** cuarto lote, sobre accesibilidad y pérdida silenciosa de datos.
- **Grilla operable con teclado:** `#bingo-grid` pasa a `role="group"` con `aria-label`; cada celda lleva `role="button"` y un `tabindex` móvil (solo la primera queda en el orden de tabulación). Un único `keydown` delegado mueve el foco con ←/→/↑/↓, `Home`/`End` (extremos de la fila) y `Re Pág`/`Av Pág` (cinco filas), y `Enter`/Espacio abre el modal del número registrado o marca la celda con `nudge` si no lo está. Columnas calculadas con `getComputedStyle(gridEl).gridTemplateColumns`, con 20 como respaldo.
- **Nombre accesible por celda:** `aria-label` recibe el mismo texto del tooltip (`010 · Ana · Ubicado · Efectivo · 01/12/2026 15:16`), no solo el número.
- **Foco del modal:** `openColorModalFor` guarda `document.activeElement` antes de abrir, enfoca `#modal-series`, y `closeColorModal` devuelve el foco al disparador si sigue en el documento. Un `keydown` en el overlay atrapa `Tab`/`Shift+Tab` ciclando sobre `button, select, input, [href]` visibles y habilitados.
- **«Cargar CSV»:** el input invisible quedaba en el orden de tabulación y el botón visible no hacía nada. Ahora `#btn-csv-load` dispara `input-csv.click()` y el input real queda `tabindex="-1" aria-hidden="true"`.
- **Chips de la paleta:** cada `div.color-preset` recibe `role="button"`, `tabindex="0"`, `aria-label` («Usar el color #059669») y `aria-pressed`, que `markInlineActive` mantiene sincronizado con la clase `.active`. Enter y Espacio eligen el color. Las dos paletas se anuncian como `role="group"` con nombre.
- **Foco visible:** `.cell:focus-visible` y los chips dibujan un anillo de 2 px con `var(--color-search)` y `outline-offset: 2px`. Sin eso, la navegación por teclado era a ciegas.
- **Personas sin color al importar:** `extraPeople` las descartaba con un `return` mudo. Ahora, sin color, se les asigna uno libre con `nextFreeColor(newSeries)`; si el color viene roto se descarta igual, pero se avisa con un toast y el conteo en singular o plural.
- **Verificación:** Chromium headless, cero errores de consola. `ArrowRight` de `000` a `001` moviendo el `tabindex`; `ArrowDown` a 16 columnas cae en `017`; `Home` vuelve a `016`; Enter sobre `010` abre el modal con foco en `#modal-series`; Tab desde el último elemento vuelve al primero; Escape cierra y el foco regresa a la celda `010`; el botón de CSV dispara el input con `tabindex=-1` y `aria-hidden=true`; un CSV con una persona sin color y otra con color roto deja **Ana|Otro** y el toast dice «1 persona no se creó porque su color no era válido». `node --check` OK.
- **Verificación con datos reales:** importado `Partida_sin_nombre_2026-11-17.csv` (670 números, 10 personas): 1.000 celdas con un solo `tabindex="0"`, `End` lleva a `015` y `Re Pág` a `095` (16 columnas), Enter sobre `000` abre el modal con foco en `#modal-series` y Escape devuelve el foco a `000`, con `aria-label` completo. Cero errores de consola.
- **Verificación de los chips:** en Chromium, con el editor abierto, el primer chip se enfoca, Enter deja `#add-color-input` en `#059669` y `aria-pressed=true`, Espacio pasa a `#0ea5e9` y apaga el anterior. La celda enfocada calcula `outline: 2px solid`.
- **Tamaño:** 139 601 → 144 927 bytes (3 582 → 3 698 líneas, 67 → 69 funciones: se suman `gridColumnCount` y `moveGridFocus`). Backups previos en `/tmp/opencode/bingo-999-v3.pre-a11y.bak` y `.pre-chips.bak`.

### Respaldo JSON: exportar y restaurar la partida completa (2026-12-03)
- **Qué:** quinto lote. El CSV deja de ser la única vía de respaldo: se exporta y restaura el estado completo en JSON, personas, teléfonos, direcciones, estado, cobro y fecha de cada número incluidos.
- **Por qué:** el CSV es un formato de lectura humana; cualquier ambigüedad de parseo (comas, comillas, punto y coma, filas vacías) se paga con datos. Un JSON con versión explícita cierra ese riesgo, y los cientos de números reales lo justifican.
- **UI:** segunda `.export-row` en la tarjeta «Datos de la partida», con «Exportar JSON» (`#btn-json`) y «Cargar JSON» (`#btn-json-load` + `#input-json` invisible con `tabindex="-1"` y `aria-hidden="true"`). Se agregó una línea al `export-hint`: «**Respaldo JSON:** guarda y restaura la partida completa, personas incluidas, sin ambigüedad de formato.»
- **`exportJSON()`:** exige datos; payload `{ app: 'bingo-999', version: 3, exportedAt, state }`, `JSON.stringify(..., 2)`, descarga `safeFileName(state.name) + '_' + fecha + '.json'` y toast «Respaldo guardado». `#btn-json` se habilita con números o con personas cargadas (un respaldo de solo personas también sirve).
- **`loadJSON(file)`:** tope de 5 MB; `JSON.parse` en `try`; acepta un sobre `{ state }` o un estado suelto (exige `Array.isArray(raw.numbers)`). Sanitiza todo antes de tocar `state`: personas con nombre obligatorio y `MAX_INPUT_LEN`, tope `MAX_SERIES`, ids únicos generados con `newSeriesId()`, color `isValidHex` o `nextFreeColor(newSeries)`; números con `/^\d{1,3}$/`, `pad3`, dedupe y tope `MAX_TOTAL`; `startedAt` válido o ahora; `dist` solo con números y personas que sobrevivieron, `st` contra `SERIES_STATUS` (respaldo `placed`), `p` contra `SERIES_PAY` (respaldo `pending`) y `at` válido o `startedAt`. Pide `confirm()` con los conteos, hace commit atómico, limpia `staleByOtherTab`, guarda, renderiza e informa los descartes (`droppedSeries`, `droppedDist`) con singular y plural.
- **Verificación:** Chromium headless, cero errores de consola. Export con dos números y una persona produce `app=bingo-999`, `version=3`, números `010|011`, `pay=cash`, archivo `Partida_sin_nombre_2026-12-03.json`. Restauración hostil: `'  Restaurada  '` → `Restaurada`; `['005','005','1000','abc',999,' 7 ']` → `005|999`; color `roto` → `#059669`; persona sin nombre descartada; `dist` de número inexistente y de persona fantasma descartados; celda `005` con `cell placed pay-cash`; toasts «1 persona no se pudo restaurar…» y «1 número quedó sin persona…». `confirm=false` y JSON roto dejan el estado intacto; un estado suelto sin sobre se acepta. `node --check` OK.
- **Tamaño:** 144 927 → 152 940 bytes (3 698 → 3 875 líneas, 69 → 71 funciones: se suman `exportJSON` y `loadJSON`). Backup previo en `/tmp/opencode/bingo-999-v3.pre-json.bak`.

### Contador de vendidos: el subtotal de efectivo y transferencia (2026-12-03)
- **Qué:** sexta píldora en el header, `N vendidos`, entre «falta cobrar» y «efectivo». Es la suma exacta de los dos badges de cobro: números ubicados y cobrados en efectivo o por transferencia.
- **Por qué:** el usuario quiere ver el total vendido sin sumar mentalmente dos contadores que están separados en pantalla.
- **Derivado, no guardado:** `isSold = isCash || isTransfer` y el contador se calcula como `filterCounts.cash + filterCounts.transfer`. No hay un campo nuevo en `state`: la suma no puede desincronizarse.
- **También filtra:** `data-filter="sold"` en el mismo `keydown`/`click` delegado de `.header-badges`; al pulsarla se atenúan todas las celdas que no estén cobradas (pendientes, devueltas, extraviadas y sin persona). Segundo clic quita el filtro.
- **Color propio:** violeta `#7c3aed` en tema claro y `#a78bfa` en oscuro (`--color-sold`), porque verde y azul ya identifican efectivo y transferencia, y el ámbar está reservado a «falta cobrar».
- **Verificación:** Chromium headless, cero errores de consola. Con 3 números registrados (efectivo, transferencia, pendiente): `3 registrados | 997 restantes | 1 falta cobrar | 2 vendidos | 1 efectivo | 1 transferencia`; clic en «vendidos» deja 998 celdas atenuadas y conserva sin atenuar `010` (`cell placed pay-cash`) y `011`; segundo clic vuelve a 0 atenuadas; `efectivo + transferencia === vendidos`. A 390 px los seis filtros quedan en una fila con scroll horizontal (scrollWidth 668, sin desborde de página). `node --check` OK.
- **Tamaño:** 152 940 → 154 038 bytes (3 875 → 3 892 líneas, 71 funciones). Backup previo en `/tmp/opencode/bingo-999-v3.pre-sold.bak`.

### Efectivo y transferencia se distinguen al filtrar por vendidos (2026-12-03)
- **Qué:** con el filtro «vendidos» activo, las celdas cobradas se marcan sin perder el color de la persona: anillo verde y punto relleno para efectivo, anillo azul y punto azul para transferencia.
- **Por qué:** el usuario quiere ver de un vistazo cuál de los dos cobros es cada número, no solo el total. El color de fondo sigue siendo la identidad de la persona, así que la marca va encima y no la reemplaza.
- **Cómo:** `render()` hace `gridEl.classList.toggle('filter-sold', activeFilter === 'sold')`. El CSS dibuja un `box-shadow` interior de 2 px con `var(--color-success)` o `var(--color-search)` más una línea blanca de 1 px que lo separa del fondo (para que se lea sobre cualquier color de persona) y agranda el punto a 7 px con halo blanco. La leyenda del tablero gana `#legend-sold`, que aparece solo con ese filtro y muestra las dos cajas con el mismo borde.
- **Verificación:** Chromium headless, cero errores de consola. Con efectivo y transferencia cargados: `box-shadow` calculado = `rgb(5, 150, 105) 0 0 0 2px inset, rgba(255,255,255,0.6) 0 0 0 3px inset` en efectivo y `rgb(59, 130, 246)` en transferencia; punto de 7 px con el mismo color; leyenda `flex` con «Efectivo Transferencia»; al desactivar el filtro vuelve a `none` y el anillo desaparece. Captura de la fila 010–013 revisada al 6× y en móvil 390 px con tema oscuro.
- **Tamaño:** 154 038 → 155 660 bytes (3 892 → 3 924 líneas, 71 funciones). Backup previo en `/tmp/opencode/bingo-999-v3.pre-soldcolors.bak`.

### Todos los filtros marcan sus celdas con su propio color (2026-12-03)
- **Qué:** la marca que tenía «vendidos» pasa a las seis píldoras del header. Cada filtro activo dibuja un anillo del color de su píldora sobre las celdas que cumplen, y la leyenda del tablero aparece con el nombre del filtro.
- **Por qué:** el usuario pidió que las demás opciones «se parezcan» a la de vendidos; antes solo se atenuaban las que no cumplían y no había ninguna marca positiva.
- **Cómo:** `render()` escribe `data-active-filter` en `<body>` y el CSS resuelve `--filter-ring` por filtro (`registered` y `cash` verde `--color-success`, `remaining` gris `--muted`, `debt` ámbar `--color-last`, `transfer` azul `--color-search`). Las celdas sin `.dim` reciben un anillo interior de tres capas: hairline oscuro de 1 px, banda de color de 2 px y separador blanco de 1 px, para que se lea también cuando la persona tiene un color parecido al del filtro. Las celdas atenuadas pierden el anillo. El punto de cobro crece a 7 px en «vendidos», «efectivo» y «transferencia». «Vendidos» conserva su leyenda de dos colores (verde efectivo, azul transferencia).
- **Bug encontrado y corregido:** la primera versión usaba `data-filter` en el body y colisionaba con el selector `[data-filter]` de las píldoras: `querySelector('[data-filter="sold"]')` devolvía el `<body>` (que va antes en el árbol) y el segundo clic sobre la misma píldora se perdía en silencio. Se renombró a `data-active-filter`, que no comparte espacio de nombres con nada.
- **Impresión:** dentro de `@media print`, `body[data-active-filter] .bingo-grid .cell { box-shadow: none !important }` borra los anillos; el PDF conserva el color de cada persona y el ámbar del último registrado, sin marcas de pantalla.
- **Verificación:** Chromium headless con 7 números (efectivo, transferencia, pendiente, registrado sin persona y último registrado), transiciones desactivadas para leer el estilo final. `registered` → anillo verde en los 7 registrados y `none` en el 032; `remaining` → gris solo en el 032; `debt` → ámbar solo en el 012; `cash` → verde en 010 y 020; `transfer` → azul en 011 y 021; `sold` → verde/azul según el cobro; segundo clic deja `dims: 0`, sin anillos y con el punto de vuelta a 5 px. Leyenda correcta en cada caso (`Registrados`, `Restantes`, `Falta cobrar`, `Efectivo`, `Transferencia`) y la de vendidos solo con ese filtro. Capturas en tema claro y oscuro revisadas al 4×–6×, incluido el caso verde sobre verde. PDF rasterizado con `pdftoppm`: sin anillos. Cero errores de consola y `node --check` OK.
- **Tamaño:** 155 660 → 158 402 bytes (3 924 → 3 975 líneas, 71 funciones). Backup previo en `/tmp/opencode/bingo-999-v3.pre-filters.bak`.

### Datos reales actualizados a la partida del 2026-12-03
- **Qué:** la partida real del usuario creció: hoy son **751 números registrados, todos con persona y color, en 10 personas**. Todos están ubicados; 27 se cobraron en efectivo, 35 por transferencia y 689 siguen pendientes.
- **Dónde:** `Partida_sin_nombre_2026-12-03.csv` y su respaldo `Partida_sin_nombre_2026-12-03.json`, exportados desde la app el 3 de diciembre. La fecha de inicio de la partida es el 14/11/2026 06:35.
- **Por qué:** el documento seguía citando el CSV del 14 de noviembre (630 números) como fuente de verdad, y las cifras viejas ya no describen la partida en curso.
- **Aclaración histórica:** las entradas de §5 de noviembre conservan las cifras de la partida con la que se verificaron en su momento (630 números y, en el CSV del 17 de noviembre, 670). No son el estado actual: la fuente vigente es la de esta entrada.
- **Sin cambios de código:** el HTML no contiene datos de la partida; viven en el navegador y en estos dos archivos.

### Auditoría estructural y depuración (2026-12-03)
- **Qué:** revisión completa del HTML, CSS y JS. No había funciones muertas, declaraciones huérfanas ni selectores CSS sin uso: las 139 clases y los 62 `getElementById` están conectados. Sí había dos defectos funcionales, un error silencioso, dos problemas visuales y varias redundancias.
- **Por qué:** el usuario pidió revisar la estructura general, corregir código viejo y depurar redundancia antes de seguir ampliando.
- **Cómo:** (1) `loadCSV()` limpia `staleByOtherTab` antes de `saveState()`, igual que `loadJSON()`: el reemplazo ya se confirmó y no debe pedir una segunda confirmación que, al cancelarse, deje los datos solo en memoria. (2) El atajo `/` no enfoca la búsqueda mientras el modal está abierto, para no sacar el foco del diálogo. (3) `loadCSV()` incorpora `reader.onerror`, que antes solo existía en JSON. (4) El triángulo de selección usa `var(--slate-900)` en vez de `#0f172a` fijo, porque el tema oscuro redefine ese token a blanco. (5) `@media print` quita outline, triángulo, toasts, banner de storage y modal, y devuelve `main` a `height:auto`. (6) `data-active-filter` se elimina cuando no hay filtro, en vez de quedar como cadena vacía. (7) Se unifican tres validaciones hex en `isValidHex()`, tres mapas `id → persona` en `seriesMap()`, el mapa de números en `existingNumbersMap()` y la doble búsqueda de la persona en el editor. (8) Comentarios que citaban a `printPDF()` como autor del título impreso pasan a citar a `render()`; los textos de «cinco filtros» dicen seis e incluyen «vendidos».
- **No tocado:** los nombres heredados (`.cell.called`, `renderCalledList`, `openColorModal`, `data-edit-color`), las claves `-v2` y la migración de colores, `seriesById` lineal en el modal, la especificidad de `.cell.dim.placed.lost` y los `!important` de impresión: son decisiones vigentes, no deuda. Los mensajes de pérdida de entrega se dejaron distintos porque describen acciones distintas.
- **Verificación:** `node --check` OK. Escenario de regresión completo con seis números, dos personas y los seis filtros: salida idéntica byte por byte a la línea base anterior (contadores, anillos, foco del modal, teclado y storage). Prueba RED→GREEN: antes `/` movía el foco a `#deliver-input` y el CSV pedía 2 confirmaciones; después el foco queda en `modal-series` y solo hay 1 confirmación. `FileReader` forzado a fallar muestra «Error al leer CSV — No se pudo leer el archivo.». Tema oscuro: triángulo `rgb(255, 255, 255)`. PDF generado con filtro activo, toast visible en pantalla y tema oscuro: sin toasts ni anillos impresos. Export CSV y JSON siguen incluyendo a Ana, Beto, efectivo y transferencia. Cero errores de consola.
- **Tamaño:** 158 402 bytes / 3 975 líneas / 71 funciones → 158 913 bytes / 3 989 líneas / 72 funciones.

### Redundancias estéticas consolidadas (2026-12-03)
- **Qué:** última pasada de depuración visual: reglas CSS con declaraciones idénticas repartidas en varios selectores. No cambia ningún comportamiento ni ningún píxel.
- **Por qué:** el usuario pidió aplicar también las redundancias estéticas que quedaron fuera de la auditoría funcional.
- **Cómo:** se unificaron `.header-right` con `.header-badges`, `.card-title` con `.modal-title`, `.color-current` con `.legend-item`, el hover de `.btn-ghost`/`.btn-icon`/`.modal-close` y el verde compartido de `registered`/`cash` en `--filter-ring`. `position: relative` de `.color-preset` y de `.cell` pasó a sus reglas base, en vez de quedar como reglas sueltas. No se tocó la presunta línea duplicada de `@media print`: al verificarla resultó ser el override de `html[data-theme="dark"] body`.
- **Verificación:** capturas de pantalla antes y después en claro, oscuro y con filtro activo: **pixel-idénticas** en los tres casos. Las declaraciones CSS efectivas de los selectores fusionados (incluidos los tres hover) son las mismas antes y después. El escenario de regresión de seis números, dos personas y seis filtros sigue siendo byte-idéntico a la línea base. `node --check` OK y cero errores de consola.
- **Tamaño:** 158 913 bytes / 3 989 líneas / 72 funciones → 158 378 bytes / 3 980 líneas / 72 funciones.

### Diálogo de opciones de impresión (2026-12-07)
- **Qué:** «Imprimir / Guardar como PDF» abre primero una ventana para elegir qué números van al papel: **todos**, registrados, restantes, falta cobrar, vendidos, efectivo o transferencia. Se pueden marcar varias opciones a la vez; «Todos» y el resto se excluyen entre sí. El diálogo precarga el filtro activo de la grilla, atrapa el Tab, cierra con Escape o Cancelar y devuelve el foco al botón de origen.
- **Por qué:** el usuario pidió elegir qué imprimir en vez de exportar siempre los 1000 números.
- **Dónde:** HTML 06 (`#print-overlay`), CSS 15 y la regla `@media print` de CSS 18, JS 09 (`matchesFilter`, `filterLabel`, contadores compartidos) y JS 17 (`openPrintDialog`, `applyPrintSelection`, `clearPrintSelection`, `confirmPrint`). `FILTER_LABELS` se dejó intacto: `Vendidos` se nombra con un helper aparte.
- **Cómo:** los mismos predicados de los seis badges deciden qué celdas reciben `.print-match`; en papel las demás conservan su casilla y posición 000-999, pero con el número y el color invisibles. `#print-meta` indica el filtro elegido y `afterprint` restaura el meta original. El diálogo nunca se imprime.
- **Verificación:** RED con `modalExists=false`; después de la implementación, GREEN con apertura, foco, precarga del filtro, selección múltiple y limpieza. Matriz en el escenario de seis números: todos `000-009`, efectivo `001`, transferencia `002`, falta cobrar `003,006`, vendidos `001,002`, efectivo+transferencia `001,002`. PDF real generado con efectivo: solo `001`, meta «Efectivo: 1 número» y sin rastros del diálogo; con todos: los 1000 números. Partida real de 761 números: contadores 761/239/639/122/66/56 y 122 celdas al elegir efectivo+transferencia. Tab y Shift+Tab quedan dentro del diálogo, Escape devuelve el foco a `#btn-pdf`, el atajo `/` no roba el foco, `afterprint` limpia. La regresión de los seis filtros de la grilla sigue byte-idéntica a la línea base. `node --check` OK y cero errores de consola.
- **Tamaño:** 158 378 bytes / 3 980 líneas / 72 funciones → 167 884 bytes / 4 169 líneas / 79 funciones.

<!--
Plantilla para nuevas entradas:

### <Título del cambio>
- **Qué:** ...
- **Por qué:** ...
- **Dónde:** funciones / secciones / líneas ...
- **Verificación:** comandos y resultados observados ...
- **Tamaño:** antes → después ...
-->

---

## 6. Estado actual del archivo

- **167 884 bytes**, **4 169 líneas**, **79 funciones**.
- **Partida real del usuario (2026-12-06):** 761 números, 10 personas, todos ubicados; 66 efectivo, 56 transferencia, 639 pendientes.
- Barra lateral con 4 tarjetas: **Datos de la partida**, **Registrar entrega** (rango + persona + estado + cobro + lista de personas con editor), **Buscar en la grilla**, **Números registrados** (lista con swatch, etiqueta y botones de editar/eliminar).
- Header: seis píldoras-filtro — `N registrados`, `N restantes`, `N falta cobrar`, `N vendidos`, `N efectivo`, `N transferencia` — y el toggle de tema. Clic en una píldora atenúa las celdas que no cumplen, marca las que sí con un anillo del color de la píldora y muestra su nombre en la leyenda; segundo clic lo desactiva. En móvil los filtros van en una fila con scroll horizontal. Exportar CSV, cargar CSV, imprimir/PDF y reiniciar están en la tarjeta lateral "Datos de la partida". «Imprimir/PDF» abre un diálogo para elegir qué categorías imprimir, con selección múltiple.
- Verificado con `node --check` y Chromium headless (cero errores de consola): migración v2, flujo de entrega completo, modal con grupos mixtos, `Sin asignar`, alta/borrado de color propio, CSV con `,` y con `;`, exportación con teléfono/dirección y personas sin números, los seis filtros del header con su atenuado y su impresión, el diálogo de opciones de PDF y la impresión filtrada, la confirmación al pisar o quitar entregas, el banner de storage y la búsqueda en móvil.

---

## 7. Defectos confirmados

| # | Defecto | Evidencia | Estado |
|---|---|---|---|
| 1 | El modal borra datos en grupo: abrir un grupo mixto y pulsar Guardar sin tocar nada borra persona y cobro de todos | `openColorModalFor()` deja `modalSeries.value = ''` cuando no comparten persona; `modalSave` hace `if (!seriesId) delete state.dist[num]` | Corregido |
| 2 | Los botones editar/eliminar de cada persona son invisibles siempre | `.btn-icon { opacity: 0 }` y la única regla que la sube apunta a `.called-item:hover`, no a `.series-row`. Regresión de la limpieza 2 | Corregido |
| 3 | Rojo y ámbar duplicados en la paleta | `COLOR_PRESETS[0]` = `COLOR_UNASSIGNED` (#e11d48); `#f59e0b` = `--color-last`; `nextFreeColor()` da el rojo a la primera persona | Corregido |
| 4 | Imprimir/PDF pierde los colores de personas | `@media print` fuerza blanco y solo exceptúa `.cell.called` y `.cell.last` | Corregido |
| 5 | CSV frágil | `split(',')` rompe nombres con coma; no exporta teléfono ni dirección; pierde personas sin números; no escapa comillas del nombre de la partida; no tolera `;` regional | Corregido |
| 6 | `saveState()` traga errores | `catch (e) {}` vacío: si el storage falla no hay aviso | Corregido |
| 7 | `too_many` inalcanzable | `MAX_TOTAL = 1000` + dedupe por `seen` hace imposible superar 1000 únicos | Pendiente |
| 8 | `syncBoardHeight()` no se recalcula al abrir/cerrar el editor de personas | Solo se llama en `render()` y en el init | Corregido |
| 9 | `.select { font-size: 12px }` provoca zoom automático en iOS | Campo de 12 px en móvil | Corregido |
| 10 | `scrollToNumber()` arrastra la página además de la grilla | Usa `cell.scrollIntoView` | Corregido |
| 11 | Al cargar de storage, `numbers` solo se valida con `typeof n === 'string'` | Sin `/^\d{3}$/` ni dedupe | Corregido |

### Segundo review (Sonnet, sobre el archivo actual)

| # | Hallazgo | Estado |
|---|---|---|
| 12 | `applyDelivery()` pisa persona, estado y cobro sin avisar | Corregido (confirmación con el detalle del cambio) |
| 13 | «Quitar entrega» borra el grupo con un clic | Corregido (confirmación) |
| 14 | El aviso de fallo de guardado es efímero y no vuelve | Corregido (banner persistente hasta que un guardado funcione) |
| 15 | Imprimir con filtro activo sale atenuado | Corregido (cascada de `!important`; PDF comparado) |
| 16 | El CSV recorta comillas finales del nombre | Corregido (línea vieja eliminada) |
| 17 | El SVG del botón aplicar mide 4 px | Corregido (`.btn-add.btn-lg { padding: 0 }`) |
| 18 | En móvil buscar no muestra el número | Corregido (`closest('.grid-body')` + scroll de página si hace falta) |
| 19 | El header móvil ocupa 257 px | Corregido (fila con scroll horizontal + tema absoluto: 128 px) |
| 20 | Se acepta un rojo casi idéntico (`#e11d47`) | Corregido (distancia por canal ≤ 16) |
| 21 | El modal no tiene `role="dialog"` | Corregido |
| 22 | El tooltip de celda solo muestra el número | Corregido (persona · estado · cobro) |
| 23 | «2» resalta 002 al escribir | Corregido (solo tres dígitos) |
| 24 | El pie dice «números cantados» | Corregido |
| 25 | `too_many` es rama muerta en tres sitios | Corregido |
| 26 | `distNumberCount()` duplica la lógica de deuda | Corregido (solo `{paid, returned, lost}`) |
| 27 | Dos listeners de clic en `#called-list` | Corregido (fusionados) |
| 28 | Cuatro variables CSS sin uso | Corregido (siete declaraciones) |
| 29 | Nombres heredados del sorteo (`.called`, `openColorModal`, …) | Pendiente: cosmético y de riesgo alto |
| 30 | No hay deshacer | Pendiente: función nueva, va al roadmap |
| 31 | El × de «Números registrados» borra número, persona, estado y cobro sin confirmar | `removeNumber()` (2259): `splice` + `delete state.dist[num]` sin `confirm()` | Corregido (confirmación con persona, estado y cobro) |
| 32 | «Sin asignar» en el modal borra la entrega en grupo sin confirmar | `modalSave` (2933): `if (rawSeries === '') { delete state.dist[num]; }` | Corregido (confirmación previa al borrado en grupo) |
| 33 | El CSV fusiona personas distintas con el mismo nombre | Export escribe solo el nombre (2353); la importación agrupa por `pname.toLowerCase()` (2539) y `extraPeople` repite el patrón | Corregido (columna `Id` en export e import; sin `Id` se agrupa por nombre) |
| 34 | Dos pestañas se pisan en silencio | Cero listeners de `storage`; cada pestaña guarda su `state` completo | Corregido (aviso al cambiar otra pestaña y `confirm()` antes de pisarla) |
| 35 | Sin `navigator.storage.persist()` | El navegador puede desalojar el `localStorage` | Corregido (se pide al iniciar, best effort) |
| 36 | `loadCSV` muta `state` dentro del `try`: un error a mitad deja el estado a medias | 2527-2581 | Corregido (el import arma `newSeries`/`newDist` y commitea al final; verificado que no hay ninguna escritura a `state` antes del commit) |
| 37 | `MAX_SERIES` no se aplica al importar | `state.series.push(sr)` sin chequeo en el forEach del import | Corregido (tope + aviso de cuántas personas no se crearon) |
| 38 | Guardar el editor sobre una persona que ya no existe no hace nada y avisa éxito | `saveSeriesFromEditor` (2049-2051); además `closeSeriesEditor()` anula `editingSeriesId` antes del toast, que siempre dice «Persona creada» | Corregido (`wasEditing` antes de cerrar; persona ausente → toast de error y salida) |
| 39 | `seriesById()` lineal dentro del bucle de 1.000 celdas de `render()` | O(1000 × personas) por tecla | Corregido (mapa local en `render`, `renderCalledList` y el export) |
| 40 | La grilla no se puede usar con teclado | 1.000 `div.cell` sin `role`, `tabindex` ni nombre accesible | Corregido (`role="button"` + `tabindex` móvil; flechas, Inicio/Fin, Re/Av Pág, Enter/Espacio; `aria-label` con persona, estado y cobro) |
| 41 | El modal no mueve ni atrapa el foco ni lo devuelve al disparador | Únicos `.focus()`: `#series-name` y `#deliver-input` | Corregido (guarda `document.activeElement`, enfoca `#modal-series`, atrapa Tab/Shift+Tab y devuelve el foco al cerrar) |
| 42 | Chips de paleta y «Cargar CSV» inaccesibles con teclado | Chips `div.color-preset`; `<button>` sin handler tapado por un `input[type=file]` | Corregido el botón: `#btn-csv-load` dispara `.click()` sobre el input y el input queda `tabindex="-1" aria-hidden="true"`. Los chips pasan a `role="button"` con `tabindex`, `aria-pressed` y Enter/Espacio (fila 50) |
| 43 | `#toast-container` sin `role="status"` ni `aria-live` | Los errores de guardado no se anuncian | Corregido |
| 44 | `csvCell()` no neutraliza fórmulas (`=`, `+`, `-`, `@`) | Al abrir el CSV en Excel se ejecutan | Corregido (apóstrofo al exportar, `csvText()` lo quita al importar) |
| 45 | `dist[].at` se guarda y no se muestra | No aparece en pantalla, CSV ni PDF (`print-meta`, 1783) | Corregido en pantalla y CSV: la fecha aparece en el tooltip de la celda y en la columna `At`. El PDF no la lleva: la grilla de 40 columnas no tiene lugar para una fecha por celda |
| 46 | El scroll de las listas se resetea en cada render | `.series-list` / `.called-list` se reconstruyen con `innerHTML` | Corregido (`scrollTop` de `#called-list` y `#series-list` se guarda antes de reconstruir y se restaura después) |
| 47 | `syncBoardHeight()` fuerza reflow y `saveState()` serializa todo en cada tecla | `resize` sin debounce y `#session-name` guardando por tecla | Corregido (`resize` con debounce de 120 ms; `#session-name` guarda con debounce de 400 ms y flush en `change`/`blur`) |
| 48 | Con `startedAt` corrupto la app muestra «NaN/NaN/NaN NaN:NaN» | `formatDate` solo envolvía en `try/catch`, y `new Date()` no lanza: validaba nada. `startedAt` del storage solo se comprueba como string | Corregido (guard `isNaN(date.getTime())` devuelve «—») |
| 49 | El import descarta en silencio personas sin color o con color inválido | `extraPeople` hacía `return` sin avisar | Corregido (sin color se le asigna uno libre con `nextFreeColor`; color roto se informa por toast con el conteo) |
| 50 | Chips de la paleta inaccesibles | `div.color-preset` sin foco, sin nombre accesible y sin Enter/Espacio | Corregido (`role="button"`, `tabindex="0"`, `aria-pressed` sincronizado, `aria-label` con el hex, Enter/Espacio y anillo de foco visible) |
| 51 | Los filtros solo atenuaban: no había marca positiva en las celdas que cumplían | El atenuado dejaba la grilla en dos tonos sin señalar qué celdas entraban en el filtro | Corregido (anillo del color de cada píldora, leyenda con el nombre del filtro, punto de cobro agrandado y anillos fuera del PDF) |
| 52 | Importar CSV podía dejar la partida cargada solo en memoria | `loadCSV` no limpiaba `staleByOtherTab`; si otra pestaña había guardado, `saveState()` pedía una segunda confirmación y al cancelarla no persistía nada | Corregido (`staleByOtherTab = false` antes de guardar, como en `loadJSON`) |
| 53 | El atajo `/` robaba el foco del modal | El manejador global excluía `INPUT`/`TEXTAREA` pero no `SELECT`, y el modal abre enfocado en `#modal-series` | Corregido (el atajo se ignora mientras el modal está abierto) |
| 54 | Fallar la lectura de un CSV no mostraba ningún aviso | `loadCSV` no tenía `reader.onerror`, a diferencia de `loadJSON` | Corregido (toast «Error al leer CSV — No se pudo leer el archivo.») |
| 55 | Triángulo de selección casi invisible en tema oscuro | `border-top: 9px solid #0f172a` fijo, mientras el tema oscuro redefine `--slate-900` a blanco | Corregido (`border-top-color: var(--slate-900)`) |
| 56 | Adornos de pantalla se colaban en el PDF | Outline, triángulo de selección, toasts, banner de storage y modal no se ocultaban al imprimir | Corregido (reglas `@media print` dedicadas y `main { height: auto }`) |
| 57 | Reglas CSS repetidas (redundancia estética, no funcional) | Declaraciones idénticas en selectores distintos y dos reglas `position: relative` sueltas | Corregido (selectores fusionados y propiedades movidas a las reglas base; capturas pixel-idénticas en claro, oscuro y con filtro) |
| 58 | El PDF no permitía elegir qué números imprimir | «Imprimir / Guardar como PDF» llamaba a `window.print()` sin opciones: siempre salían los 1000 números | Corregido (diálogo con siete opciones, selección múltiple, mismos predicados que la grilla, meta con el filtro y limpieza en `afterprint`) |

---

## 8. Restricciones que cualquier reevaluación DEBE respetar

- **Un solo archivo, sin dependencias, sin build, offline.** Nada de React, frameworks, bundlers, archivos separados ni CDN.
- **No cambiar el idioma de la UI.** Todo en español, registro neutro.
- **No eliminar la repetición de color entre personas.** Es requisito, no bug.
- **Rojo = sin persona.** Cualquier propuesta de paleta debe respetar esa exclusividad.
- **La grilla siempre es distribución.** No proponer modos.
- **No romper:** migración v2→v3, import/export CSV por nombre de columna, multiselección con Shift, modal de entrega, `syncBoardHeight()`.
- **No proponer atribución de IA en commits.**
- **No tocar `~/Descargas/bingo-999(2).html`.**

---

## 9. Roadmap pendiente

- **F4 — Filtros (parcial; impresión ya cubierta):** los seis filtros rápidos del header ya cubren registrados / restantes / falta cobrar / vendidos / efectivo / transferencia, con atenuado, contadores, anillo del color de cada píldora y leyenda que nombra el filtro activo. El PDF ya imprime solo las categorías elegidas en su propio diálogo. Falta el filtro avanzado por **persona** y la búsqueda por rango.
- **F7 — Deshacer:** pila de acciones para entregas y cobros (el `confirm()` cubre el accidente, pero no reemplaza un undo real).
- **F5 — Respaldo JSON: cumplido.** Exporta y restaura el estado completo con versión de formato, sanitiza personas/números/`dist` antes de commitear y pide confirmación con los conteos. El CSV queda como formato de intercambio y lectura, no como respaldo. Validado con un payload hostil (números repetidos, fuera de rango, colores rotos, personas fantasma).
- **F6 — Accesibilidad: cumplido.** Grilla navegable por teclado con foco visible, modal que mueve/atrapa/devuelve el foco y que ya no pierde el foco con el atajo `/`, «Cargar CSV» y chips de paleta operables con Tab, Enter y Espacio. Queda como mejora menor revisar el contraste del anillo de foco en tema oscuro con la partida real cargada.

---

## 10. Lo que se espera de una revisión externa

Una mirada fresca sobre el archivo completo que responda:
1. ¿Qué está mal diseñado de raíz y no solo parchado?
2. ¿Qué queda muerto o redundante después de las dos limpiezas?
3. ¿Qué se rompe con los 751 números reales del usuario?
4. ¿Qué falta para que esto sea confiable como registro que no puede perder datos?
5. ¿Cuál es el orden correcto de trabajo, considerando que el CSV de respaldo es frágil y hay un roadmap pendiente?
