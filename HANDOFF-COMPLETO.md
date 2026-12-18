# Camping 44 — Dashboard Comercial BI YTD · HANDOFF COMPLETO

> **Todo lo que se sabe del proyecto**, para levantarlo de cero (o pasárselo a quien lo rehaga).
> **Fecha:** 18/12/2026 · **Autor del dump:** sesión de trabajo con Facundo Colman (TI, Camping 44).
>
> Este documento es el **contexto, la historia y los hallazgos**. El **detalle técnico columna-por-columna y las fórmulas exactas** están en el archivo hermano **`MIGRACION-DASHBOARD.md`** (en este mismo repo). Los dos juntos = todo.

---

## ÍNDICE
1. Qué es y para qué sirve
2. Dónde vive todo (accesos, IDs, URLs)
3. Cómo funciona, en una página
4. Reglas de negocio confirmadas por el equipo
5. 🔴 Hallazgos e incidencias (lo que se descubrió trabajando)
6. Directorio de personas (vendedores, exclusiones, casos especiales)
7. Decisiones tomadas
8. Preguntas abiertas / qué conseguir y de quién
9. Cambios hechos en esta sesión (changelog)
10. Si lo vas a rehacer en Vercel + Supabase

---

## 1. Qué es y para qué sirve

Es el **informe de ventas de Camping 44** (armería / camping / outdoor, Paraguay). Un tablero web que muestra, en vivo:
- Avance de ventas vs **objetivo del mes** y **del año (YTD)**, global, por canal y por vendedor.
- **Ranking de vendedores** (evaluación "37/10").
- **Bonos de marcas** (quién activó qué marcas y cuánto cobra).
- Desglose por **marca**, por **canal**, **notas de crédito**, **conciliación con Odoo**, **altas de clientes nuevos**, **plan estratégico**.

Lo usan **Comercial / Gerencia** (Jhamyl, Ariel, Jorge, Sergio) y **TI** (Facundo). Los números alimentan decisiones de **comisiones/bonos**, así que la exactitud importa.

Lo quieren **migrar a Vercel + Supabase** y dejar de depender de Google Sheets + Apps Script.

---

## 2. Dónde vive todo

| Qué | Dónde |
|---|---|
| **Código del dashboard** | repo GitHub `TI-Camping44/INFORMEVENTASC44`, archivo **`index.html`** (un solo archivo, ~430 KB, todo el cálculo en JS del navegador) |
| **Deploy** | GitHub Pages desde rama `main` → `https://ti-camping44.github.io/INFORMEVENTASC44/` |
| **Planilla (datos)** | Google Sheets, ID edición `10l8OiZ0M92W2CtB6j1RLtA0q7gLmx4gTK6uESTyXaPo` — hojas **DATA** (ventas de Odoo), **CONFIG** (objetivos), **PLAN** (plan estratégico) |
| **Fuente de datos** | el dashboard lee los **CSV publicados** de esas hojas (no la planilla privada). ID de publicación `2PACX-1vSp2zrO1KG9ReWEdh5COq97li6O19H-ff3L-rDLblngpBf-SZVGrAIWrthhWkFu9Wd8E9MUofy91vvf`, gids DATA `171657140` / CONFIG `456712392` / PLAN `424299` |
| **Sync Odoo → DATA** | 🔴 un **Apps Script aparte**, ligado a la planilla. **Dueño a confirmar** (ver §8). **No está en el repo.** |
| **Archivado de objetivos** | `apps-script/BlindajeMensual.gs` (SÍ está en el repo) |
| **ERP origen** | **Odoo 17 Enterprise** (se accede por JSON-RPC) |

---

## 3. Cómo funciona, en una página

```
ODOO 17 ──(Apps Script, JSON-RPC, dueño a confirmar)──▶ Sheet DATA (ventas crudas, reescritas)
Sergio carga objetivos a mano ───────────────────────▶ Sheet CONFIG (metas del mes)
BlindajeMensual.gs (diario 22:00) ──archiva────────────▶ CONFIG (histórico en base64)
         │
   Publicar en la web (CSV) ──fetch──▶ index.html ──TODO el cálculo en el navegador──▶ tablero
```

- **La planilla solo guarda datos.** Toda la lógica (exclusiones, canal, anticipos, marcas, bonos, ranking, días hábiles) está en el **frontend** `index.html`. Al migrar, esa lógica hay que llevarla al backend o reescribirla en el front de Vercel.
- El dashboard cachea en **IndexedDB** (`bi_cache_v1`), se auto-actualiza cada **10 min**, y guarda el estado (tab + mes + filtros) en el **hash de la URL** (deep-links compartibles).

---

## 4. Reglas de negocio confirmadas por el equipo

Esto **lo confirmó el equipo de Camping 44** (no es suposición):

- **Esquema de bonos 2025** (vigente): se cobra por **cantidad de marcas activadas**, en escalas de **10 / 13 / 16 marcas**, y **solo si el vendedor alcanzó el 100% de su meta general del mes** (condición excluyente).
  - **Salón y Online:** 10 marcas = **₲350.000**, 13 = ₲700.000, 16 = ₲1.400.000. Bono A&M (armas y municiones) = ₲700.000.
  - **Mayoristas:** 10 = ₲900.000, 13 = ₲1.800.000, 16 = ₲3.600.000. A&M = ₲1.800.000.
  - El **bono A&M** solo se paga si activó **≥10 marcas generales Y ≥9 de armas/municiones**.
  - El equipo confirmó explícitamente: *"es 350 por 10 marcas"*.
- **Marca "activada"** = la venta de esa marca alcanzó su meta individual (cargada en CONFIG).
- **Período de prueba:** un vendedor en período de prueba **no cobra bono** (se mencionó para el caso de Marcos Sosa).
- **Reubicación TI-0105:** Diego A. López Rojas y Héctor Quintana Cantero pasan de "Venta Externa" a **"Mayoristas"** para ventas **desde el 01/11/2026** (el histórico anterior no se mueve).
- **Marca B.E Armor:** Odoo la escribe "B.E. Armor" y las metas decían "B.E ARMOR" (sin punto). Se unificó el matching por `claveMarca` (ignora puntos/espacios) y se renombró la meta a "B.E. Armor" en todos lados. **Impacto histórico:** solo cambió el bono de **Hugo González en octubre** (pasó de 9 a 10 marcas → cobró el bono de ₲350.000). Ningún otro mes/vendedor cruzó un umbral por esto.

El detalle de TODAS las reglas (exclusiones, canal, anticipos, NC, IVA, rotación, alias de marcas) está en **`MIGRACION-DASHBOARD.md` §3**.

---

## 5. 🔴 Hallazgos e incidencias (lo que se descubrió trabajando)

**Esta es la parte más valiosa para no arrastrar problemas a la nueva versión.**

### 5.1 Desalineación de columnas en anticipos / saldos / notas de crédito — EL BUG MÁS GRAVE
En la hoja DATA, las filas de **saldos de anticipo (`SALDO-xxxxx`)** y algunas **notas de crédito** llegan **con las columnas cruzadas**: en una misma fila, el Nro. Movimiento, el Nº Orden, el Cliente y hasta el **monto** pueden pertenecer a **órdenes distintas, incluso de vendedores distintos**. Verificado contra Odoo:
- Fila "SALDO-S23021" cuyo Nº de Orden real era **S23248** y con cliente que no correspondía.
- NC `001-002-0001427` figuraba con **−₲59.935.200** cuando en Odoo vale **−₲3.915.000** (tomó el monto de otra factura del mismo día, de otro vendedor).
- **Causa:** el sync arma esas filas juntando listas paralelas que se desalinean (clásico off-by-one / orden distinto entre consultas de Odoo).
- **Efecto:** los totales en modo "venta completa" quedan **inestables** entre sincronizaciones, y por eso los vendedores ven números que "no suman" aunque en Odoo no cambió nada.
- **Fix para la nueva versión:** construir **cada fila desde un solo registro de Odoo** (todos los campos del mismo objeto), nunca de arrays separados.

### 5.2 El caso Hugo González (ejemplo real, ya reconciliado)
Hugo veía diferencias en noviembre. Se verificó **en Odoo**: **ninguna venta se perdió**, nada se canceló. Lo que confundía era:
1. La desalineación del 5.1 (saldos con cliente/monto cruzados).
2. Una **nota de crédito legítima** (cliente Chunmae Lee → Namsu Oh): fue un **cambio de titular** de una venta (misma escopeta, serie 23-PRY0887), bien hecho con NC + devolución + orden nueva, como pidió Diego. Salió **una sola escopeta** y quedó **una sola factura válida**. Pero la planilla mostraba esa NC con el monto equivocado (5.1).
- **Pendiente operativo detectado:** la orden **S22288** seguía abierta en Odoo como "A facturar" (figura como saldo pendiente de Hugo cuando ya no lo es) → conviene cancelarla. Y confirmar que el material controlado (la escopeta) quedó con carné/datos a nombre de Namsu Oh.
- **Modo correcto para auditar:** usar **"Solo facturado"** (cuadra 1:1 con Odoo), no "Venta completa".

### 5.3 Ranking / objetivos YTD — varios problemas
- **Falta OCTUBRE (mes 10) en el histórico blindado** del CONFIG (están meses 1–9 y 11). Descuadra los objetivos YTD de todos. Hay que cargar/blindar octubre.
- **Doble fuente de objetivos del ranking (a verificar):** hay un array **hardcodeado** `RANKING_ANUAL` en `index.html`, pero la vista en vivo mostraba objetivos que coincidían con la **suma del blindado mensual**, no con ese array. Unificar.
- **Cesar Alejandro Rahi** salía **1º con ~320%** porque **solo tiene objetivo cargado en ene/feb/mar** (15/15/50M) y **nada desde abril**, mientras sus ventas son YTD. Encima el **82% de su "venta anual" es UNA sola factura "Tinck" de ₲170.730.000** (posible **duplicado**: hay dos facturas idénticas de ese monto y una sola NC que las cruza → verificar en Odoo). No es que venda más que todos; es objetivo viejo + una venta grande.
- **"Venta de Marcas" > "Ventas Generales"** en algunos vendedores (imposible lógicamente). Es un detalle de fórmula: "Generales" incluye NCs de marcas **no listadas** (ej. "Akkar") que "Marcas" no resta. Caso chico: Cesar Rahi (231M > 208M). **Caso grande a revisar: Diego Nadiv Kemper, 5.917M > 4.349M (diferencia ₲1.568M)** — posible misatribución de DATA, merece auditoría aparte.

### 5.4 Black Friday
- La promo fue **del 27 al 30/11/2026**. En Odoo cada factura lleva la etiqueta **"Venta Black Friday"**, **pero el sync NO trae esa etiqueta** a la planilla → el dashboard solo puede filtrar **por fecha**, no por la promo exacta.
- **Mayoristas NO participó** de la promo (importante: el lunes 30/11 hubo un pedido mayorista grande de ₲304,5M — marca BORR — que **no es** Black Friday).
- Números (retail, sin Mayoristas, con los datos de entonces): **viernes 27/11 ≈ ₲92.202.627**; **fin de semana 27–30/11 ≈ ₲204.518.490**.
- **Pendiente:** que el sync traiga un campo genérico **"Etiqueta/Promoción"** de Odoo → filtro exacto y reutilizable (Cyber Monday, Hot Sale, etc.). Se dejó un **botón BF por fecha** como parche (§9).

---

## 6. Directorio de personas (según lo visto en datos y CONFIG)

**Vendedores con objetivo/actividad** (canales entre paréntesis): Antonio Fernández (Mayoristas, el más grande), Oscar Maldonado (Salón), Oscar Noguera (Salón), Marcelo Sánchez (Salón/Online), Hugo González (Online), Sergio Ocampos (Salón), Marcos Sosa (Online), Humberto Benítez, Dan Velastiqui, Oscar Zárate, Barbara Casco (→ siempre Mayoristas), Giovanni Jara, Diego López Rojas, Héctor Quintana, Jorge Lezcano, María Julia Olmedo (E-commerce/Contimarket), Sergio Divano, Cesar Alejandro Rahi, y cuentas de marketplace: TUPI, PORTER, CONTIMARKET, UNICENTRO.

**Excluidos del panel (no son ventas de mercadería / RRHH / no comisión):**
- **Derlis** — excluido totalmente.
- **"KEMPER"** (Ariel / Diego Kemper, "Personal Camping" / No Pagar Comisión) — fuera, salvo canal Directorio.
- **Honorarios** (producto con "HONORARIO" o "[HPS]") — fuera.
- **Cesar Fabian Aguilera Inostroza** (el que trabaja en Odoo) — excluido. ⚠️ NO confundir con **Cesar Alejandro Rahi** (ese SÍ cuenta).
- **Morel Candia** (Guillermo Augusto), **González Vallejos** (Iliana), **Pineda Vallejos** (Jorge) — administrativos/RRHH, no suman.
- Bucket fantasma **"SALON"** (facturas internas sin vendedor real) — no suma.

**Comercial / Gerencia:** Jhamyl (jefe), Ariel Kemper, Jorge Pineda, Diego. **Objetivos los carga Sergio.** **TI:** Facundo Colman.

> ⚠️ Los nombres y correos son datos internos: no publicarlos fuera de Camping 44.

---

## 7. Decisiones tomadas

- El bono de Hugo de octubre (₲350.000 por la corrección de B.E Armor) se comunicó a Jhamyl/Ariel/Jorge; el correo quedó **en borrador** (no se envió, por pedido del usuario).
- Se aclaró que la corrección de B.E Armor **no condiciona meses anteriores** (nadie más cruzó umbral).
- El modo **"Solo facturado"** es el que se usa para **auditoría / cuadrar con Odoo**; "Venta completa" es para gestión/bonos.
- El dashboard quedó con: modo oscuro (default claro), caché IndexedDB, deep-links en URL, pestaña "Altas de Clientes", ficha de bono al clickear el vendedor, auditoría de accesibilidad aplicada, y el botón Black Friday.

---

## 8. Preguntas abiertas / qué conseguir y de quién

- [ ] 🔴 **Código completo del sync Odoo → DATA** y **quién lo mantiene** (¿César? ¿TI? a confirmar). Es el artefacto más crítico.
- [ ] 🔴 Credenciales/modelos Odoo del sync (URL, DB, `account.move`/`account.move.line`/`sale.order`, campos).
- [ ] 🔴 Triggers del sync (cada cuánto corre, full vs incremental).
- [ ] 🔴 Cómo calcula el sync: ROTACION (A/B/C), Filtro Marca, Unidad de Negocio, Grupo E-commerce (Contimarket), y las columnas de anticipo/conciliación.
- [ ] 🔴 La función/fórmula **`CALCULAR_HABILES`** de la planilla (el dashboard igual recalcula días hábiles en el navegador: lun-vie=1, sáb=0,5, dom=0, menos feriados).
- [ ] 🔴 Estructura de la hoja **PLAN**.
- [ ] 🔴 **Quién más lee la planilla** (IMPORTRANGE desde otros Sheets, Looker/Data Studio, otros Apps Script) — antes de apagarla.
- [ ] Cargar/blindar **octubre** en los objetivos.
- [ ] Verificar en Odoo la factura **Tinck de ₲170.730.000** de Cesar Rahi (¿duplicada?).
- [ ] Revisar **Diego Kemper** (Marcas > Generales por ₲1.568M).
- [ ] Cancelar la orden **S22288** (Hugo) en Odoo.

---

## 9. Cambios hechos en esta sesión (changelog)

Todo en `index.html` (desplegado a `main`), salvo aclaración:
- **Fix matching de marcas por `claveMarca`** (resuelve B.E Armor; corrige bono Hugo oct).
- Renombrado "B.E ARMOR" → "B.E. Armor" en CONFIG y en el código.
- **Ficha de bono** al clickear el nombre del vendedor (modal con detalle).
- **Auditoría de UI/accesibilidad** aplicada (foco, teclado, aria, contraste, reduced-motion, etc.).
- **Estado en la URL** (tab + mes + filtros), deep-links.
- **Virtualización** de listas largas (content-visibility).
- **Modo oscuro** con toggle (default claro) + gráficos tematizados.
- **Caché IndexedDB** (`bi_cache_v1`) para carga instantánea.
- Logo/título → vuelve al inicio.
- Nueva pestaña **"Altas de Clientes"** (clientes nuevos por período, respeta filtros).
- **Botón "Black Friday"** (filtra 27–30/11 sin Mayoristas; aparece al elegir noviembre). Flag `filtrosActivos.bfRetail`, respetado por `canalPasaFiltro`.
- **Documentación:** `MIGRACION-DASHBOARD.md` y este `HANDOFF-COMPLETO.md`.

---

## 10. Si lo vas a rehacer en Vercel + Supabase

Punto de partida sugerido (detalle en `MIGRACION-DASHBOARD.md` §9):
- **Backend sync:** una edge function / cron que lea Odoo por JSON-RPC y escriba Supabase, **reemplazando el Apps Script** — y arreglando la desalineación (5.1): cada fila desde un solo registro de Odoo.
- **Tablas:** `ventas` (hechos, 1 fila = 1 línea de factura, bien atada a su registro Odoo), `objetivos` (anio/mes/tipo/canal/vendedor/marca/monto — reemplaza CONFIG + blindado base64), `vendedores` (canónico, canal, activo, excluido_comision, alias), `marcas` (alias→canónica, es_arma, en_desglose), `feriados`, `promociones` (resuelve Black Friday exacto).
- **Reglas de negocio** (las del §4 y de `MIGRACION-DASHBOARD.md §3`): a vistas/funciones SQL o capa de servicio, **no repartidas en el front**.
- **Lo que NO hay que perder:** el esquema de bonos (§4), las exclusiones de personas (§6), el cálculo de días hábiles con feriados y sábados a 0,5, los alias de marcas, y el concepto "venta completa vs solo facturado".
- **Lo que SÍ hay que arreglar al migrar:** la desalineación de anticipos/NC (5.1), octubre faltante, la doble fuente de objetivos del ranking (5.3), y traer la etiqueta de promoción (5.4).
