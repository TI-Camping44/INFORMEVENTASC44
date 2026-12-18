# Dashboard Comercial BI YTD — Camping 44

## Documento de traspaso para migración a Vercel + Supabase

> **Fecha:** 18/12/2026
> **Propósito:** dejar por escrito todo lo que se sabe del funcionamiento actual del informe de ventas, para rehacerlo en Vercel + Supabase y dejar de usar Google Sheets + Apps Script.
>
> ### ⚠️ Nivel de certeza (leer primero)
> Este documento mezcla cosas **verificadas en el código/datos** con cosas que **existen pero no están en este repo**. Lo marco en cada sección:
> - ✅ **VERIFICADO** = leído directo del `index.html` o de la planilla en esta sesión.
> - 🟡 **INFERIDO** = deducido del comportamiento o de la data de salida, no del código fuente.
> - 🔴 **NO LO TENGO** = hay que pedírselo a la persona que lo mantiene (sobre todo el **sync de Odoo**, que es de César Aguilera y **no está en este repositorio**).

---

## 0. Arquitectura actual (resumen)

```
   ODOO 17  ──(Apps Script [dueño a confirmar], JSON-RPC)──▶  Google Sheets (hoja DATA)
                                                         │
   Sergio carga objetivos a mano  ──────────────▶  Google Sheets (hoja CONFIG)
                                                         │
   BlindajeMensual.gs (archiva objetivos del mes)  ◀────┘  (dentro del CONFIG, base64)
                                                         │
                                          Publicar en la web (CSV)
                                                         │
                                                         ▼
   index.html (GitHub Pages)  ──fetch CSV──▶  Todo el cálculo pasa EN EL NAVEGADOR (JS)
```

**Puntos clave para la migración:**
- **Todo el cálculo del negocio vive en el frontend** (`index.html`, ~430 KB, un solo archivo). La planilla solo guarda datos crudos (DATA) y objetivos (CONFIG). Al migrar, esa lógica JS hay que llevarla al backend (Supabase/Postgres o funciones) o mantenerla en el front de Vercel.
- El dashboard **no lee la planilla privada**: lee los **CSV publicados** ("Publicar en la Web").
- No hay base de datos hoy: la "base" es la hoja DATA, que el sync **reescribe**.

---

## 1. La planilla de Google

✅ **VERIFICADO**

| Cosa | Valor |
|---|---|
| **ID de edición** (URL `/spreadsheets/d/ID/edit`) | `10l8OiZ0M92W2CtB6j1RLtA0q7gLmx4gTK6uESTyXaPo` |
| **ID de publicación** (URL `/spreadsheets/d/e/…/pub`) | `2PACX-1vSp2zrO1KG9ReWEdh5COq97li6O19H-ff3L-rDLblngpBf-SZVGrAIWrthhWkFu9Wd8E9MUofy91vvf` |

El dashboard baja 3 CSV publicados (con cache-buster `&cb=timestamp`):

| Hoja | gid | URL que usa el dashboard |
|---|---|---|
| **CONFIG** | `456712392` | `…/pub?gid=456712392&single=true&output=csv` |
| **DATA** | `171657140` | `…/pub?gid=171657140&single=true&output=csv` |
| **PLAN** | `424299` | `…/pub?gid=424299&single=true&output=csv` |

### Hoja DATA — ventas crudas de Odoo
Es la tabla de hechos. La **reescribe el sync**. 42 columnas (A→AP). Fila 1 = encabezados; el dashboard detecta varias columnas **por nombre de encabezado**, no por posición (robusto a reordenamientos).

| # | Col | Encabezado | Qué es / uso en el dashboard |
|---|---|---|---|
| 0 | A | Origen | "Odoo" |
| 1 | B | Fecha | fecha factura (dd/mm/aaaa). Clave para mes/rango |
| 2 | C | Año | |
| 3 | D | Mes | |
| 4 | E | Día | |
| 5 | F | Documento | "Factura" / "Nota de Crédito" / **"CONCILIACION"** (ver §3) |
| 6 | G | Nro. Movimiento | nº comprobante. **Si empieza con `SALDO` → es saldo de anticipo** |
| 7 | H | Fecha Vencimiento | |
| 8 | I | Días Vencimiento | |
| 9 | J | Condición | Crédito / Contado |
| 10 | K | Total en Divisa | |
| 11 | L | Total Firmado | |
| 12 | M | Tipo Cambio | |
| 13 | N | Cliente | |
| 14 | O | **Marca Original** | marca cruda de Odoo → pasa por `aliasMarca()` |
| 15 | P | **Filtro Marca** | marca normalizada del lado del sync (uso secundario) |
| 16 | Q | **Unidad de Negocio** | "MARCAS" / "ARMAS Y MUNICIONES" / etc. |
| 17 | R | **Vendedor** | nombre del vendedor (puede traer canal pegado "- ONLINE") |
| 18 | S | **Equipo/Canal** | canal Odoo → se normaliza con `obtenerCanalReal()` |
| 19 | T | Categoría | |
| 20 | U | Producto | se usa para detectar HONORARIOS/[HPS] |
| 21 | V | Precio Unitario | |
| 22 | W | Descuento | |
| 23 | X | Precio Promedio | |
| 24 | Y | Cantidad | |
| 25 | Z | Subtotal | |
| 26 | AA | Total | |
| 27 | AB | Total Factura | |
| 28 | AC | Subtotal | **SIN IVA** (price_subtotal de Odoo) → toggle Con/Sin IVA |
| 29 | AD | Moneda | PYG |
| 30 | AE | **TOTAL GS** | **el monto que suma el dashboard** (con IVA) |
| 31 | AF | Grupo E-commerce | marca grupo **Contimarket** (ver §3) |
| 32 | AG | **ROTACION** | A / B / C / (vacío) — rotación ABC |
| 33 | AH | Es Anticipo | "SI" si la fila es de un anticipo |
| 34 | AI | Nº Orden | nº de la orden de venta (Sxxxxx) |
| 35 | AJ | Venta Completa | monto total de la cotización (para "venta completa") |
| 36 | AK | Monto Anticipo | lo cobrado del anticipo |
| 37 | AL | Pendiente Cliente | saldo pendiente del anticipo |
| 38 | AM | Estado Anticipo | "Confirmada" / "Saldo pendiente sumado" / etc. |
| 39 | AN | Monto Excluido | monto de filas CONCILIACION (reconstruir bruto Odoo) |
| 40 | AO | Motivo Exclusion | motivo de la exclusión/conciliación |
| 41 | AP | Vendedor Odoo | vendedor REAL de Odoo (`invoice_user_id`) |

> 🔴 **Advertencia crítica (bug conocido):** las filas de **anticipos / saldos / notas de crédito** llegan con **columnas desalineadas** desde el sync: en una misma fila, el Nro. Movimiento, el Nº Orden, el Cliente y hasta el **monto** pueden pertenecer a órdenes distintas (ver §6). Esto hay que arreglarlo en la migración (traer cada fila de un solo registro de Odoo).

### Hoja CONFIG — objetivos del mes + histórico
✅ **VERIFICADO**. Layout (el dashboard la parsea por posición y por etiquetas de texto):

| Celda / zona | Contenido |
|---|---|
| `A3`=`Fecha Inicio:` `B3` | inicio del mes (dd/mm/aaaa) |
| `A4`=`Fecha Fin:` `B4` | fin del mes → **de aquí sale qué MES representa el CONFIG** |
| `A5`=`Fecha Actual (Corte):` `B5` | fecha de corte (suele ser `=HOY()`) → base del cálculo de días hábiles |
| `A6`=`Días Hábiles del Mes:` `B6` | fallback (el dashboard igual recalcula, ver §4) |
| `A7`=`Días Hábiles Transcurridos:` `B7` | fallback |
| Col C (bloque feriados) | fechas de feriados del mes (se restan de hábiles) |
| `D4` | **META GLOBAL de la compañía** (del mes) |
| Cols F / G (desde fila 4) | **metas por canal**: F=canal, G=monto. Suma = global |
| Cols I / J (desde fila 5) | **metas totales por vendedor**: I=nombre, J=monto |
| Col K | canal fijo del vendedor (opcional) |
| Bloques "METAS INDIVIDUALES POR VENDEDOR Y MARCA" | columnas L/O/R/U/X/AA…: arriba el nombre del vendedor, una fila "MARCA"/"MARCAS" como header, y debajo `marca | monto`. Hoy casi todas en ₲0 |
| Filas `HISTORICO_B64_0..n` (col A/B) | **histórico blindado** de objetivos de meses pasados, en **base64** (JSON comprimido). Ver §4 |

### Hoja PLAN
🟡 **INFERIDO**. Se baja (gid 424299) y alimenta la pestaña **"Plan Estratégico"** (Visión/Misión/Valores/FODA/ejes). **No inspeccioné su estructura celda por celda** — revisar al migrar. Si está vacía, la pestaña muestra "pendiente de carga".

---

## 2. El sync de Odoo → hoja DATA

🔴 **NO LO TENGO — ES LO MÁS IMPORTANTE A CONSEGUIR.**

- **De quién es:** 🔴 **A CONFIRMAR.** Inferí "César Aguilera" por dos pistas débiles (la skill del proyecto menciona "los scripts de Cesar", y el usuario reportó que César trabaja/modifica en Odoo), **pero no está verificado que César haya escrito el sync**. Puede ser otra persona, incluso el propio equipo de TI. Lo seguro: existe un Apps Script, ligado a la planilla, que trae Odoo a DATA — hay que conseguir su código de **quien lo mantenga**. 
- **Dónde está:** en un **proyecto de Apps Script aparte, ligado a la planilla** (Extensiones → Apps Script de ESTE Sheet, pero **no es** el `BlindajeMensual.gs` del repo). **No está en este repositorio.**
- **Qué hace:** lee Odoo 17 por **JSON-RPC** (`execute_kw`) y **reescribe la hoja DATA**. Produce las 42 columnas de §1, incluidas las columnas calculadas (Filtro Marca, Unidad de Negocio, Grupo E-commerce, ROTACION, y las de anticipo/conciliación).
- **Cada cuánto corre / full vs incremental:** 🔴 **no lo sé.** Hay que mirar los activadores (triggers) del proyecto de Apps Script de César. El banner del dashboard dice "Sincronizado YTD … a las HH:MM", pero eso es la hora en que **el dashboard** bajó el CSV, no la del sync.

**Para la migración necesitan de César, sí o sí:**
1. El **código del sync** (entero).
2. Credenciales/That modelo Odoo: `ODOO_URL`, `ODOO_DB`, usuario, y **qué modelos y campos** consulta (probable: `account.move` / `account.move.line` / `sale.order`).
3. Los **triggers** (frecuencia, si es full o incremental).
4. **Cómo calcula** Marca Original→Filtro Marca, Unidad de Negocio, Grupo E-commerce (Contimarket), ROTACION (A/B/C), y las columnas de anticipo (Venta Completa, Monto Anticipo, Pendiente, Estado) y de conciliación (Monto/Motivo Exclusión, Vendedor Odoo).

> La convención del proyecto (skill `odoo-jsonrpc`): credenciales en `PropertiesService`, prefijos por área (`stk` stock/rotación, `MK_` marketing, `cnc` cuentas), caché de UID, `search_read` con `fields`, escrituras con dry-run. El sync probablemente sigue eso.

---

## 3. Reglas de negocio (TODAS las que aplica el dashboard)

✅ **VERIFICADO** — están en `index.html`, función de parseo de DATA (approx. líneas 3000–3100) y helpers. **Esto es lo que hay que replicar exactamente en la migración.**

### 3.1 Normalización de nombres
- `limpiarNombre(t)`: quita acentos (NFD), pasa a MAYÚSCULAS, **recorta el sufijo de canal** pegado al nombre (`- SALON | - ONLINE | - E-COMMERCE | - MAYORISTAS | - VENTA EXTERNA | - REPARACIONES | - DIRECTORIO`) y hace trim.
- `claveMarca(t)` = `limpiarNombre` + quita todo lo no alfanumérico. Así "B.E. Armor" == "B.E ARMOR", "Sellier & Bellot" == "SELLIER BELLOT".
- `sonElMismoVendedor(a,b)`: fusiona nombres por **palabras completas** (uno subconjunto del otro y ≥2 palabras en común). Evita juntar dos "Oscar David …" distintos.

### 3.2 Alias de marcas (`aliasMarca`)
- `BWC` y `WALKER*` → cuentan **dentro de GSM**.
- contiene `AITOR` → `Aitor`; `OSIGHT` → `Osight`; `VAULTEK` → `Vaultek`; `DOBERMAN` → `Doberman`.
- `marcaEnDesglose()`: **Camping 44** e **"Intereses"** NO se muestran como marca, pero **sí suman** al total del vendedor y al global.

### 3.3 Canal real (`obtenerCanalReal(vendedor, canalCSV)`)
Orden de prioridad (primero mira el nombre del vendedor, luego el canal):
- **Barbara Casco** → SIEMPRE "Mayoristas" (ventas y objetivo).
- Contimarket → "E-commerce".
- Palabras clave → Directorio / Venta Externa / Reparaciones (taller/servicio) / Mayoristas / E-commerce / Online / Salon.
- Default: el canal del CSV, o "Salon".

### 3.4 Exclusiones (filas que NO entran al panel)
Dentro del loop principal de ventas (approx. líneas 3480–3500) y el parseo:
- **Documento = "CONCILIACION"**: no son ventas (TOTAL GS = 0). Se guardan aparte (`__reconExcl`) para reconstruir el bruto de Odoo. Se detectan por Documento.
- **Vendedor contiene "DERLIS"** → excluido totalmente, en cualquier canal.
- **Producto contiene "HONORARIO" o "[HPS]"** → honorarios profesionales, no es mercadería → fuera.
- **Vendedor contiene "KEMPER"** → fuera, **salvo** canal = Directorio (las ventas de Directorio de los directores sí cuentan). Esto es el "No Pagar Comisión" / equipo "Personal Camping" (Ariel/Diego Kemper).
- **Bucket fantasma "SALON"** (facturas sin vendedor real, internas de Camping 44 SA): `limpiarNombre(vendedor) === "SALON"` → no suma.
- **RRHH / Sin Comisión** (administrativos, no suman):
  - "MOREL CANDIA" (Guillermo Augusto Morel Candia)
  - "CESAR FABIAN" (Cesar Fabian Aguilera Inostroza — **el dev**; OJO: NO confundir con **Cesar Alejandro Rahi**, que SÍ cuenta)
  - "GONZALEZ VALLEJOS" (Iliana González Vallejos)
  - "PINEDA VALLEJOS" (Jorge Pineda Vallejos)

### 3.5 Reubicaciones de canal por fecha
- **TI-0105:** **Diego A. López Rojas** y **Héctor Quintana Cantero** pasan de "Venta Externa" a **"Mayoristas"** para ventas **desde el 01/11/2026**. Lo anterior queda en Venta Externa. El corte es por **fecha de la factura** (el histórico no se mueve).

### 3.6 Contimarket / TUPI / PORTER
- **Contimarket**: viene marcado en columna AF ("Grupo E-commerce") desde el sync (fallback: nombre del vendedor). El **vendedor sigue siendo la persona real** (ej. María Julia); Contimarket solo **agrupa** en el desglose de marcas de e-commerce y fuerza canal "E-commerce".
- **TUPI / PORTER / CONTIMARKET / UNICENTRO**: aparecen como "vendedores" en los objetivos del CONFIG (son cuentas de marketplace/grupo). Reciben objetivo propio en CONFIG (ej. TUPI 120M, PORTER 8M).

### 3.7 Anticipos — "Venta completa" vs "Solo facturado"
Toggle `window.__soloFacturado`:
- **Venta completa** (default): cuenta la cotización entera, **incluye las filas `SALDO-xxxxx`** (saldo de anticipo todavía no facturado).
- **Solo facturado**: **excluye** las filas cuyo Nro. Movimiento empieza con `SALDO` (`r.saldoAnticipo`). Cuadra 1:1 con Odoo.
- Marca de fila: `saldoAnticipo = Nro. Movimiento empieza con "SALDO"`.

### 3.8 Notas de crédito
- `Documento === "Nota de Crédito"` → se acumulan aparte (`data.nc`) y por fecha/cliente/vendedor. El TOTAL GS de una NC es **negativo** y resta del neto.

### 3.9 IVA (Con / Sin)
- `IVA_FACTOR = 1.10`.
- Con IVA = columna **TOTAL GS** (AE).
- Sin IVA = columna **Subtotal** (AC) si existe; para filas SALDO (sin subtotal real) se estima `TOTAL GS / 1.10`. Se redondea (guaraní sin decimales).
- Las comisiones/bonos se calculan **sin IVA** conceptualmente.

### 3.10 Rotación ABC
- Columna **ROTACION** (AG): valores A / B / C / vacío. Filtro `rotacionPasaFiltro`. El cálculo de a qué letra pertenece cada producto lo hace el **sync** (no el dashboard).

---

## 4. Objetivos: carga mensual, archivado y días hábiles

### 4.1 Cómo carga Sergio los objetivos (CONFIG)
✅ **VERIFICADO** (layout en §1 · hoja CONFIG). Cada mes, en la hoja CONFIG:
- `D4` = meta global de la compañía.
- Cols F/G = meta por canal (deben sumar el global).
- Cols I/J = meta total por vendedor (I nombre, J monto; formato `₲ 200.000.000`, el dashboard limpia los símbolos con `handleNum`).
- Bloques por marca (L/O/R/…): nombre de vendedor arriba, header "MARCA", filas `marca | monto`.
- `B3`/`B4` fechas inicio/fin (definen el mes), `B5` corte (`=HOY()`).

### 4.2 "Archivar objetivos" = `apps-script/BlindajeMensual.gs`
✅ **VERIFICADO — este SÍ está en el repo.**
- **Qué hace:** cada día a las 22:00 (trigger `blindarMesActual_`) toma los objetivos que representa el CONFIG y los guarda **dentro del propio CONFIG**, en filas `HISTORICO_B64_n` (base64 de un JSON). Así, cuando se cierra el mes y se cargan los objetivos del mes siguiente, **el mes anterior ya quedó archivado** con sus objetivos finales (evita que un mes pasado aparezca en ₲0).
- Calcula los objetivos con **la misma lógica que el dashboard** (`bmConstruirMetas_` ≈ `procesarMetasConfigActuales`).
- **Seguridad:** si el histórico existente no se puede leer o una fila está ocupada por otro contenido, **aborta y manda mail** (nunca pisa meses ya guardados).
- Funciones: `instalarBlindajeMensual` (crea el trigger), `blindarMesActual_` (corre), `probarBlindajeMensual` (dry-run), `desinstalarBlindajeMensual`.
- **Para la migración:** este "blindado base64 dentro del Sheet" es un parche por no tener base de datos. En Supabase, los objetivos mensuales van a una **tabla `objetivos(mes, anio, vendedor, canal, marca, monto)`** y el "histórico" es simplemente no borrar filas. El base64 desaparece.

> 🔴 **Bug conocido:** en el histórico blindado **falta OCTUBRE (mes 10)** — están los meses 1–9 y 11. Eso descuadra los objetivos YTD. Hay que blindar/cargar octubre (ver §6).

### 4.3 Días hábiles (`CALCULAR_HABILES`)
Hay **dos** cálculos y conviene saberlo:
- 🔴 **En la planilla:** el usuario menciona una función/fórmula `CALCULAR_HABILES`. **No está en este repo** (debe estar en el Apps Script de la planilla o como fórmula). Alimenta `B6`/`B7` del CONFIG.
- ✅ **En el dashboard (el que manda):** `procesarMetasConfigActuales` **recalcula los días hábiles en el navegador**, ignorando B6/B7 si puede:
  - Desde `Fecha Inicio` del mes hasta la `Fecha Corte` (y hasta fin de mes para el total).
  - **Lunes a viernes = 1 día, sábado = 0,5, domingo = 0**, y **se restan los feriados** (col C del CONFIG).
  - Blindaje: si `B5` (corte) quedó con una fecha vieja pero HOY (según el navegador) es del mismo mes y posterior, usa HOY real.
- El usuario puede **simular** los días transcurridos con el dropdown "Transcurridos (Corte)" (medios días, de 0,5 en 0,5).

---

## 5. Qué más lee / depende de esta planilla

🟡 **INFERIDO / PARCIAL** — confirmar con César y Comercial.
- ✅ **El dashboard `index.html`** (este repo) — vía CSV publicado. Es el consumidor principal que conozco con certeza.
- ✅ **Ranking 37/10**: es una **pestaña DENTRO del dashboard**, no un sistema aparte. Usa ventas YTD del DATA + objetivos anuales.
- ✅ **Bonos / comisiones de marcas**: se calculan **dentro del dashboard** (pestaña Bonos, ver §7). No vi un "sistema de comisiones" externo, pero **puede existir** (la skill menciona scripts `cnc` de cuentas por cobrar de César).
- 🔴 **"Tablero Comercial" / "Tablero de Gestión" / "Neural CRM"**: aparecían como **marcadores del navegador** en una captura, pero **no sé si leen esta planilla**. Confirmar con César/Comercial si hay otros consumidores (Looker Studio, otro Apps Script, otro Sheet que importe con `IMPORTRANGE`, etc.).

> **Acción para la migración:** antes de apagar la planilla, buscar quién más la consume: `IMPORTRANGE` desde otros Sheets, conexiones de Looker/Data Studio, y otros proyectos de Apps Script ligados. Un CSV publicado puede estar enganchado en lugares que no se ven.

---

## 6. Bugs conocidos y pendientes (IMPORTANTE para no arrastrarlos)

🔴/✅ Todo esto se detectó/confirmó en esta sesión:

1. **Desalineación de columnas en anticipos/saldos/NC (el más grave).** En las filas `SALDO-xxxxx` y en algunas Notas de Crédito, el **Nro. Movimiento, el Nº Orden, el Cliente y hasta el MONTO** no corresponden entre sí: la fila mezcla datos de órdenes distintas, a veces de **vendedores distintos**. Ejemplos confirmados contra Odoo:
   - Fila "SALDO-S23021" con Nº Orden real **S23248** y cliente que no era el de S23021.
   - NC `001-002-0001427` figuraba en la planilla con **−₲59.935.200** cuando en Odoo vale **−₲3.915.000** (tomó el monto de otra factura del mismo día). 
   - **Causa:** el sync arma esas filas juntando listas paralelas que se desalinean. **Fix en la migración:** construir cada fila desde **un solo registro** de Odoo (todos los campos del mismo objeto). Esto hoy hace que los totales por "venta completa" sean inestables.
2. **Falta octubre en el histórico blindado** (§4.2) → objetivos YTD descuadrados.
3. **Ranking 37/10 — doble fuente de objetivos (a verificar).** Hay un array **hardcodeado** `RANKING_ANUAL` en `index.html` (nombres como Pedro Balbuena, Nelson Rizzi, Victor Bazan, con objetivos anuales), **pero** la vista en vivo que mira el usuario mostraba objetivos que coincidían con la **suma del blindado mensual**, no con `RANKING_ANUAL` (ej. Cesar Rahi 65M, que no está en el array). **Verificar cuál alimenta realmente cada vista** y unificar en la migración.
4. **Cesar Alejandro Rahi** sale 1º del ranking con ~320% porque **solo tiene objetivo cargado en ene/feb/mar** (15/15/50M) y **nada desde abril**, mientras sus ventas son YTD. Además su "venta anual" está dominada por **una sola factura Tinck de ₲170.730.000** (posible duplicado: hay dos facturas idénticas de ese monto y una sola NC que las cruza — verificar en Odoo).
5. **"Venta de Marcas" puede superar a "Ventas Generales"** para un vendedor (ej. Cesar Rahi 231M > 208M, y **Diego Nadiv Kemper 5.917M > 4.349M**). Es un detalle de fórmula: "Generales" incluye NCs de marcas **no listadas** (ej. "Akkar") que "Marcas" no cuenta. En la migración: Venta de Marcas nunca debería superar a Generales. **El caso de Diego Kemper (diferencia de ₲1.568M) merece revisión aparte** (posible misatribución de DATA).
6. **Etiqueta de promo no llega a la planilla.** En Odoo las facturas de Black Friday llevan la etiqueta "Venta Black Friday" (promo del 27 al 30/11), pero el sync **no la trae** como columna. El dashboard solo puede filtrar BF **por fecha**. **Pendiente:** que el sync traiga un campo genérico "Etiqueta/Promoción" → filtro exacto y reutilizable (Cyber, Hot Sale, etc.). (Ver §8: se agregó un botón BF por fecha como parche.)

---

## 7. Cálculos específicos (referencia para re-implementar)

✅ **VERIFICADO** — fórmulas exactas del `index.html`.

### 7.1 Ranking 37/10
- Pestaña "Ranking 37/10". Fórmula: **80% × (% Logrado Ventas Generales YTD) + 20% × (% Logrado Venta de Marcas YTD)**.
- Ventas y venta de marcas = acumulado del año (YTD), calculadas del DATA. Objetivos = anuales.
- **Califica al "37/10" quien llega a ≥ 90%.**
- (Ver bug §6.3 sobre la fuente de objetivos.)

### 7.2 Bonos de marcas (esquema 2025)
- **Condición excluyente:** para cobrar CUALQUIER bono, el vendedor debe **alcanzar o superar su meta GENERAL del mes (100%+)** (`logroMeta = net >= obj`).
- Una **marca "activada"** = la venta de esa marca ≥ su meta (`metaPorClave`), con meta > 0. Se separan en **marcas generales** y **armas y municiones** (`LISTA_ARMAS`).
- Escalas por canal (`BONO_ESCALAS`), se paga **la escala más alta alcanzada**:

| Canal | ≥10 marcas | ≥13 marcas | ≥16 marcas | Bono A&M |
|---|---|---|---|---|
| **Mayoristas** | ₲900.000 | ₲1.800.000 | ₲3.600.000 | ₲1.800.000 |
| **Salon** | ₲350.000 | ₲700.000 | ₲1.400.000 | ₲700.000 |
| **Online** | ₲350.000 | ₲700.000 | ₲1.400.000 | ₲700.000 |

- **Bono A&M** (cascada): se paga **solo si** activó **≥10 marcas generales Y ≥9 de armas/municiones**.
- Los canales no listados (E-commerce, Directorio, etc.) **no entran** al esquema de bonos.

### 7.3 "Esperado a hoy" y proyección
- Esperado a hoy = `objetivo × (días hábiles transcurridos / días hábiles del mes)`.
- Proyección = `venta × (días del mes / días transcurridos)`.

---

## 8. Estado del repo / despliegue actual

✅ **VERIFICADO**
- **Repo:** `TI-Camping44/INFORMEVENTASC44`. Un solo archivo que importa: **`index.html`**.
- **Deploy:** **GitHub Pages desde la rama `main`** (`.github/workflows/static.yml`). URL: `https://ti-camping44.github.io/INFORMEVENTASC44/`.
- Rama de desarrollo de esta sesión: `claude/dashboard-comercial-bi-ytd-w808my`.
- **Caché:** IndexedDB `bi_cache_v1` guarda los CSV crudos para pintar al instante; auto-refresh silencioso cada **10 min**; estado (tab + mes + filtros) va en el **hash de la URL** (deep-link).
- Otros archivos: `apps-script/BlindajeMensual.gs` (archivado de objetivos), CSVs históricos (ENERO2026.csv, etc.), logos/íconos.
- **Añadido reciente (parche):** botón **🛍️ Black Friday** en los filtros (aparece al elegir noviembre) que filtra 27–30/11/2026 excluyendo Mayoristas. Es por **fecha** (aproximado); el exacto espera la etiqueta de Odoo (§6.6).

---

## 9. Recomendación de modelo para Supabase (punto de partida)

🟡 Sugerencia, no es obligatorio:
- **`ventas`** (tabla de hechos, 1 fila = 1 línea de factura): las 42 columnas de DATA, pero con cada fila **bien atada a su registro de Odoo** (arreglando §6.1). Idealmente poblada por un **sync server-side** (edge function / cron) que reemplace el Apps Script de César, leyendo Odoo por JSON-RPC.
- **`objetivos`** (`anio, mes, tipo['global'|'canal'|'vendedor'|'marca'], canal, vendedor, marca, monto`): reemplaza CONFIG + el blindado base64.
- **`vendedores`** (nombre canónico, canal, activo, excluido_comision bool, alias[]): mueve a datos las reglas hoy hardcodeadas (Derlis, Kemper, Morel Candia, etc.).
- **`marcas`** (nombre, alias→canónica, es_arma bool, en_desglose bool): mueve `aliasMarca` y `LISTA_ARMAS` a datos.
- **`feriados`** (`fecha`): para el cálculo de días hábiles.
- **`promociones`** (`nombre`, `desde`, `hasta`) + columna `promo` en ventas: resuelve el Black Friday exacto.
- Las **reglas de negocio** (§3) van a vistas/funciones SQL o a una capa de servicio, no repartidas en el front.

---

## 10. Checklist de lo que falta conseguir (de César)

- [ ] 🔴 **Código completo del sync Odoo → DATA** (el artefacto más importante).
- [ ] 🔴 Credenciales/modelos de Odoo que consulta (URL, DB, `account.move`/`sale.order`, campos).
- [ ] 🔴 Triggers del sync (frecuencia, full vs incremental).
- [ ] 🔴 Cómo calcula ROTACION (A/B/C), Filtro Marca, Unidad de Negocio, Grupo E-commerce.
- [ ] 🔴 Cómo arma las columnas de anticipo y conciliación (y arreglar la desalineación §6.1).
- [ ] 🔴 La función/fórmula `CALCULAR_HABILES` de la planilla (si difiere del cálculo del front).
- [ ] 🔴 Estructura de la hoja PLAN.
- [ ] 🔴 Qué otros sistemas leen la planilla (IMPORTRANGE, Looker, etc.).
- [ ] ✅ Objetivos históricos: recuperables del blindado base64 del CONFIG (faltando octubre).
