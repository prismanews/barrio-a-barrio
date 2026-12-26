# Barrio a Barrio — MVP (primera versión funcional)

**Laboratorio de tecnología cívica** · *Tecnología para entender, recordar y proteger*
Proyecto activo: **Barrio a Barrio** (entender). En la recámara: Contrastador de Barrio (proteger). Aparcado: Archivo de Voces (recordar).

**Pregunta central:** ¿Qué está pasando en nuestros barrios, qué sabemos realmente y cómo afecta a la vida de la gente?

No es un agregador de noticias locales. Es un observatorio hiperlocal de Fuenlabrada: evolución del método Prisma hacia la información que afecta directamente a la vida cotidiana.

## Regla de oro (heredada de Prisma)

Cada pieza se etiqueta y se presenta según su naturaleza, sin mezclar:

| Etiqueta | Qué es | Ejemplo | Cómo se muestra |
|---|---|---|---|
| **Hecho documentado** | Ocurrió y consta en documento oficial o fuente primaria fechada | «El Pleno aprobó el presupuesto 2026 el 19-12-2025» (BOCM) | Fecha, documento y enlace |
| **Dato** | Cifra de estadística oficial con metodología | Renta mediana INE 2024 por sección censal | Fuente, año, granularidad y huecos |
| **Declaración** | Lo que dice un actor: Ayuntamiento, oposición, asociación, medio | «El concejal afirma que ocho de cada diez euros van a gasto social» | Atribuido siempre, nunca como hecho |
| **Interpretación** | Lectura de Barrio a Barrio cruzando lo anterior | «El alquiler mediano equivale a X meses de renta mediana» | Marcada como lectura, con cálculo visible |

Sin etiqueta no se publica. La interpretación nunca se disfraza de dato, y la declaración nunca se disfraza de hecho.

## Alcance del MVP

**Un distrito piloto + cinco áreas en versión mínima.** Piloto fijado por Óscar el 26-12-2026: **Cerro-El Molino + Arco Iris**, su distrito y su barrio, para contrastar el dato con la acera. El MVP se construye de forma que cambiar de distrito sea cambiar un CSV de secciones, no reescribir.

### Entra en el MVP

1. **Ficha del distrito** con las cinco áreas, cada una con 2-4 indicadores o piezas, etiquetados.
2. **Titulares y notas** del distrito agrupados estilo Prisma (doble condición), con hora, medio y «sin publicaciones detectadas en los feeds analizados» matizado.
3. **Metodología visible**: fuentes, años, granularidad y huecos en cada ficha.
4. **CSV y cita automática** por ficha, como Prisma.
5. **Ficha compartible PNG** por área para redes.
6. **Explora simplificado**: buscador por área/fecha sobre el histórico propio.

### No entra en el MVP

- Los seis distritos (solo piloto; ampliar tras medir).
- Mapa interactivo complejo (basta mapa sencillo de secciones o lista).
- Alertas, cuentas de usuario, comentarios, app móvil.
- Scraping de portales inmobiliarios ni de redes sociales.
- Denuncias vecinales geolocalizadas (eso sería otro proyecto; riesgo legal y de moderación).
- Archivo de Voces y Contrastador: ni una línea de código mezclada.

## Las cinco áreas: fuentes y disponibilidad real (verificado 26-12-2026)

### 1. Vivienda y coste de vida
- **INE Atlas de Renta** (2015-2024, sección censal): renta, Gini, edad. ✅ Dato sólido.
- **SERPAVI** alquiler declarado IRPF (2011-2024, sección censal): mediana €/mes y €/m². ✅ Dato sólido, mejor que anuncios.
- **CIFE/SEPE paro** y **Seguridad Social pensiones**: solo municipal. ⚠️ Contexto etiquetado, no barrio.
- Hueco: precio de compra por barrio sin scraping no hay fuente oficial fina; se dice, no se inventa.

### 2. Urbanismo, limpieza, aceras y mantenimiento
- **Portal de Gobierno Abierto / Obras**: mapa de obras municipal. ✅ Hechos documentados de obras.
- **Datos abiertos**: puntos limpios por distrito, calidad del aire, plazas diversidad funcional, desfibriladores, instalaciones deportivas. ✅ Inventario útil.
- **Notas del Ayuntamiento** filtradas por distrito. ⚠️ Declaración oficial, etiquetada.
- Hueco: incidencias de limpieza/aceras por calle no constan en datos abiertos; sin esa fuente, no se promete «estado de tu acera». Se registra como demanda de datos.

### 3. Servicios públicos y atención ciudadana
- **Guía de Recursos Educativos municipal** por distrito (escuelas, colegios, institutos). ✅ Inventario por distrito.
- **Datos abiertos**: instalaciones deportivas, puntos limpios, desfibriladores. ✅
- **Directorio de Juntas Municipales de Distrito** y centros de mayores/servicios sociales. ✅
- Hueco: tiempos de espera sanitarios o de atención ciudadana por barrio no están en datos abiertos; solo caben como declaración atribuida si un actor los publica.

### 4. Presupuestos, gasto y contratación pública
- **Portal de Transparencia**: presupuesto pormenorizado, modificaciones, ejecuciones trimestrales, cuentas anuales. ✅
- **Datos abiertos**: Presupuestos Municipales CSV, contratos mayores/menores, estadísticas de contratación, subvenciones, deuda, periodo medio de pago. ✅ Municipal; por distrito solo si la partida/contrato lo nombra.
- **BOCM**: aprobación definitiva presupuesto 2026 (253,2 M€ según nota municipal; consolidado en BOCM). ✅ Hecho documentado.
- Regla: gasto «en el distrito» solo cuando el documento lo localice; nunca repartir gasto municipal por población y presentarlo como gasto del barrio. Si se hace estimación, etiqueta Interpretación con cálculo.

### 5. Información local y comparación de enfoques
- **Fuenlabrada Noticias** y **En Fuenlabrada** con RSS; **notas del Ayuntamiento**; prensa regional cuando mencione el distrito. ✅/⚠️ Cobertura fina e irregular: se muestra tal cual.
- Agrupación Prisma con doble condición, hora por titular, «lo que no cuentan» solo como «sin publicaciones detectadas en los feeds y periodo analizados».

**Puente barrio↔sección censal:** padrón municipal en datos abiertos (distrito/sección/barrio), actualizado en 2022: sirve como correspondencia, no como población actual. Se declara en la página.

## Pantallas del MVP

1. **Portada del distrito**: pregunta central, cinco tarjetas de área con titular-dato y etiqueta, fecha de actualización por bloque (sin fingir tiempo real).
2. **Ficha de área** (×5): indicadores, gráfico simple, tabla, metodología, huecos, CSV/cita, ficha PNG.
3. **Qué se cuenta**: titulares agrupados por historia, medio/hora/enfoque, sin publicaciones detectadas.
4. **Explora**: buscar en histórico por área/fecha/medio.
5. **Sobre Barrio a Barrio**: método, etiquetas, fuentes, laboratorio y lema, cómo corregirnos.

Identidad propia: papel cálido, acento verde barrio, letra grande legible para mayores, pie común del laboratorio.

## Datos y técnica (sin tocar prismanews/prisma)

Repo nuevo independiente en GitHub Pages + Actions, patrón Prisma copiado: ingesta RSS programada, datos anuales INE/SERPAVI/presupuesto con actualización manual documentada, histórico propio deduplicado, pruebas sobre salida generada (lección «copiar enlace»: verificar HTML servido, no solo fuente). Cada dato guarda: valor, etiqueta, fuente, URL, fecha del dato, fecha de captura, granularidad.

## Criterios de éxito (medir antes de ampliar)

- Una asociación o junta del distrito lo usa, lo cita o lo corrige.
- Fichas compartidas y llegadas desde redes de Óscar con retorno (no solo visitas puntuales).
- Descargas CSV / citas usadas.
- Vecinos que vuelven en 30 días.
- Cero errores de etiqueta: ningún dato municipal presentado como de barrio.

## Criterios de archivo

Si en 3 meses no hay uso ni correcciones, o las fuentes RSS caen sin sustituto, o el mantenimiento supera una tarde al mes: se archiva con fecha y nota «prototipo cerrado», no se deja zombi. Archivar también es resultado.

## Pasos en vacaciones (orden, cada uno demostrable)

1. Decisión distrito piloto (Loranca recomendado) y nombre/repo.
2. CSV correspondencia distrito→secciones desde padrón.
3. Ficha vivienda/coste de vida v0: renta + alquiler 2024, metodología y huecos. **Ya demostrable.**
4. Fichas presupuestos y servicios con inventario/transparencia municipal etiquetado.
5. Urbanismo: obras + inventario datos abiertos del distrito.
6. Titulares del distrito agrupados + Explora simplificado.
7. Portada, Sobre, CSV/cita, ficha PNG, publicación y medición.

## Decisiones de Óscar

1. Distrito piloto: ¿Loranca-Nuevo Versalles-Parque Miraflores o Centro-Arroyo-La Fuente?
2. ¿Las cinco áreas en mínimo, o empezar solo vivienda + presupuestos + información y añadir urbanismo/servicios en v1.1?
3. Repo/identidad: ¿bajo prismanews o laboratorio con nombre propio?
4. ¿Publicar en abierto desde el piloto o primero enseñar a una asociación del distrito y corregir con ellos?

## Actualización 26-12-2026: piloto y aportaciones de Óscar

- **Piloto fijado por Óscar: Cerro-El Molino + Arco Iris**, ámbito Fuenlabrada. Sustituye la recomendación anterior de Loranca/Centro. Barrio a Barrio nace en el territorio cercano, donde Óscar conoce el entorno de primera mano y puede contrastar la información con la realidad cotidiana: **contrastar el dato con la acera**, no hablar sobre los barrios desde lejos, sino entenderlos desde la información y la experiencia local.
- **Cinco áreas en versión mínima** (sustituye los tres temas del prototipo inicial): vivienda y coste de vida; urbanismo, limpieza, aceras y mantenimiento; servicios públicos y atención ciudadana; presupuestos, gasto y contratación pública; información local y comparación de enfoques mediáticos.
- **Primera ficha demostrable: vivienda y coste de vida.**
- **Directorio de Juntas Municipales de Distrito** aportado por Óscar: https://www.ayto-fuenlabrada.es/directorio-juntas-municipales-de-distrito — seis juntas con dirección, teléfono, correo y seguimiento en plenos: Avanzada-La Cueva (Habana, 35), Centro-El Arroyo-La Fuente (Ilustración, 4), **Cerro-El Molino (Holanda, 2; 916079084; jmdcerromolino@ayto-fuenlabrada.es)**, El Naranjo-La Serna (Gijón, 2), Vivero-Hospital-Universidad (Avda. Hospital, 2) y Loranca-Nuevo Versalles-Parque Miraflores (Plaza de las Artes, 1). Uso: mapa oficial de distritos, canal de atención ciudadana por distrito y, si los plenos dejan actas/acuerdos, fuente para servicios y presupuestos etiquetada.
- **Experiencia vecinal** como capa de contraste, etiquetada como tal: nunca sustituye al dato ni se presenta como hecho general; sirve para detectar huecos entre dato y acera y formular demanda de datos.
- Decisiones ya cerradas: distrito piloto Cerro-El Molino/Arco Iris; cinco áreas en mínimo; Archivo de Voces aparcado y Contrastador en recámara, sin mezclar.

## Paso 1 ejecutado 26-12-2026: correspondencia y ficha vivienda v0

- Correspondencia desde padrón datos abiertos (01-01-2022): **Arco Iris = secciones 07-005 y 07-006** (3.001 habitantes en 2022); distrito Cerro-El Molino = 29 secciones entre distritos censales 05/07/08, 41.043 habitantes en 2022.
- Renta INE 2024 (tabla 31097): 07-005, 13.955 €/persona y 39.908 €/hogar; 07-006, 14.772 € y 40.375 €; Fuenlabrada 14.321 € y 40.350 €.
- Alquiler SERPAVI 2024 vivienda colectiva vía elaboración secundaria, pendiente verificación oficial directa: 665 €/mes (07-005, 48 testigos) y ≈724 €/mes (07-006, 49 testigos).
- Detalle, metodología, etiquetas y huecos: `cerro-molino-arco-iris-v0.md`. HTML local de prueba sin publicar: `piloto/index.html`.

## Crítica profesional y niveles (26-12-2026)

Prioridad 1 aplicada en piloto v0: etiqueta «Piloto v0 · Datos en revisión», fecha de actualización visible, portada con 4 datos, navegación a cinco áreas (vivienda activa; resto en investigación), definición precisa de sección censal, tabla móvil en tarjetas sin desplazamiento horizontal y accesibilidad básica. Pendiente prioritario antes de difundir: verificar alquiler SERPAVI en descarga oficial y probar con 5-10 vecinos sin ayuda.

- **Nivel 1 · Entender el barrio:** población, vivienda/coste de vida, datos económicos, fuentes/fechas/limitaciones, descargas y citas.
- **Nivel 2 · Investigar el barrio:** obras/mantenimiento, limpieza/accesibilidad, equipamientos/servicios, presupuesto/inversión, noticias y decisiones. Sin inventar: fuente y fecha por pieza.
- **Nivel 3 · Seguimiento ciudadano:** anunciado, aprobado, en ejecución, terminado, pendiente y fuente para comprobarlo.

No ampliar a otros barrios hasta que Arco Iris sea herramienta útil y probada con vecinos.
