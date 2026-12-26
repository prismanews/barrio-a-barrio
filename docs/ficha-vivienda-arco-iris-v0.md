# Barrio a Barrio — Cerro-El Molino / Arco Iris v0

**Piloto elegido por Óscar (26-12-2026):** su distrito, **Cerro-El Molino**, y su barrio, **Arco Iris** (Fuenlabrada).
**Junta Municipal de Distrito:** Holanda 2 · 916079084 · jmdcerromolino@ayto-fuenlabrada.es (directorio municipal).

> Tecnología para entender, recordar y proteger. Pregunta central: ¿qué está pasando en nuestros barrios, qué sabemos realmente y cómo afecta a la vida de la gente?

## Correspondencia distrito / barrio → secciones censales

Fuente: **Dato** — Padrón municipal, Portal de Datos Abiertos del Ayuntamiento de Fuenlabrada, recurso «Distrito, Sección, Barrio, Edad, Sexo, Españoles y Extranjeros 01-01-2022» (actualizado 28-06-2022). Descargado y agregado el 26-12-2026. Sirve como mapa de correspondencia; la población es de 2022, no actual.

El distrito municipal **El Cerro-El Molino** no coincide con un único distrito censal del INE: sus 29 secciones se reparten entre los distritos censales 05, 07 y 08. Por eso la correspondencia se hace sección a sección, nunca por nombre.

| Barrio (padrón 2022) | Secciones censales | Población 01-01-2022 |
|---|---|---:|
| **Arco Iris** | **07-005, 07-006** (INE 2805807005, 2805807006) | **3.001** (1.148 + 1.853) |
| El Cerro | 05-005, 07-001, 08-001, 08-002, 08-015 | 7.324 |
| El Molino | 07-002, 07-004, 07-008 a 07-013, 08-003 a 08-014 | 27.315 |
| Las Villas | 07-003, 07-007 | 3.403 |
| **Distrito Cerro-El Molino** | **29 secciones** | **41.043** |

## Ficha vivienda v0 — Arco Iris (2024)

### Renta — Dato (INE, Atlas de Distribución de Renta de los Hogares, tabla 31097 Madrid, año 2024)

| Sección | Renta neta media por persona | Renta neta media por hogar | Mediana por unidad de consumo |
|---|---:|---:|---:|
| 07-005 | 13.955 € | 39.908 € | 19.950 € |
| 07-006 | 14.772 € | 40.375 € | 21.350 € |
| Fuenlabrada (municipio) | 14.321 € | 40.350 € | 20.650 € |

**Interpretación (cálculo visible):** la renta neta media por persona estimada para Arco Iris, ponderada con la población del padrón de 2022, se sitúa en torno a **14.459 €**, aproximadamente un **1 % por encima** de la media municipal de 2024 (14.321 €), con la sección 07-005 algo por debajo y la 07-006 algo por encima. Por hogar, la estimación ponderada es ≈ **40.196 €**. La comparación es orientativa, ya que combina población de 2022 con datos de renta de 2024; la ponderación usa población 2022 porque el INE no da en esta tabla hogares por sección en el extracto usado. Es aproximación declarada, no dato oficial de barrio.

### Alquiler declarado — Dato con cautela (SERPAVI/MIVAU 2024, vía elaboración secundaria)

Valores de vivienda colectiva por sección, extraídos de la tabla larga de *De renta en renta* (fuente declarada: MIVAU SERPAVI, explotación tributaria 2024), **pendientes de verificación directa contra la base oficial SERPAVI descargable** antes de publicar:

| Sección | Contratos/testigos VC | Alquiler mediano €/mes | €/m² mediano | P25–P75 €/mes |
|---|---:|---:|---:|---:|
| 07-005 | 48 | 665 € | 8,21 € | 588–763 € |
| 07-006 | 49 | ≈724 € | 9,21 € | 615–795 € |
| Fuenlabrada VC | 8.651 | ≈683 € | 9,04 € | 600–780 € |

Las medianas no se promedian: Arco Iris se presenta como **horquilla entre sus dos secciones, 665–724 €/mes** en alquiler declarado 2024. Muestra pequeña (48–49 testigos por sección): incertidumbre alta, declarada. Es alquiler declarado en IRPF, no precio de anuncio ni de contrato nuevo.

**Interpretación (cálculo visible):** 665 € × 12 = **7.980 €/año**, aproximadamente el **20,0 %** de la renta neta media por hogar de 07-005 (39.908 €); 724 € × 12 = **8.688 €/año**, aproximadamente el **21,5 %** de la de 07-006 (40.375 €). Es esfuerzo orientativo sobre renta media por hogar, no el esfuerzo de un hogar inquilino típico: lectura orientativa, etiquetada.

> ⚠️ **Cautela SERPAVI visible:** el alquiler procede de una elaboración secundaria y está **pendiente de contraste con la descarga oficial SERPAVI**; no es todavía un dato plenamente verificado.

### Etiquetas y huecos exactos

- **Hecho documentado:** junta de distrito en Holanda 2 con teléfono/correo del directorio municipal; piloto elegido por Óscar.
- **Dato:** correspondencia y población padrón 2022; renta INE 2024 por sección; alquiler SERPAVI 2024 con cautela de verificación.
- **Declaración:** ninguna en esta v0.
- **Interpretación:** ponderación Arco Iris y esfuerzo alquiler/renta, con cálculo visible.
- **Huecos:** población actual por barrio (padrón abierto parado en 2022); verificación directa SERPAVI oficial; hogares por sección para ponderar renta por hogar sin aproximación; precio de compra por barrio sin scraping; incidencias urbanismo y esperas servicios por barrio.

## Fuentes

- Ayuntamiento de Fuenlabrada, datos abiertos, padrón: https://datosabiertos.ayto-fuenlabrada.es/dataset/padron-municipal-poblacion
- INE, Atlas de Distribución de Renta de los Hogares, tabla 31097 (Madrid): https://www.ine.es/jaxiT3/Tabla.htm?t=31097
- MIVAU, SERPAVI: https://www.mivau.gob.es/vivienda/alquila-bien-es-tu-derecho/serpavi
- Elaboración secundaria usada para alquiler por sección: https://gastiaso.github.io/de-renta-en-renta/datos.html
- Directorio de juntas: https://www.ayto-fuenlabrada.es/directorio-juntas-municipales-de-distrito

## Plantilla editorial para futuras fichas de Barrio a Barrio

Toda ficha sigue esta estructura, en este orden:

1. **Dato** — la cifra o hecho, con su etiqueta: hecho documentado, dato, declaración o interpretación.
2. **Fuente y fecha** — organismo, tabla/recurso, año del dato y fecha de consulta/descarga.
3. **Granularidad** — sección censal, barrio, distrito o municipio; nunca presentar un dato municipal como de barrio.
4. **Interpretación con cálculo visible** — fórmula y operaciones a la vista; las medianas no se promedian.
5. **Limitaciones** — muestra pequeña, años mezclados, elaboración secundaria pendiente de verificación, etc., visibles en la propia ficha, no escondidas en metodología.
6. **Huecos de información** — lo que no sabemos y qué haría falta para saberlo.
