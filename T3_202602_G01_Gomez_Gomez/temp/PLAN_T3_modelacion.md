# Plan de trabajo — Tarea 3: Modelación hidrológica

Río Fonce hasta San Gil (IDEAM 24027010) · Grupo G01: Juan Pablo Gómez y Andrea Gómez Mahecha
Entrega: domingo 13 de diciembre de 2026, 11:59 p. m. (Classroom) · Sustentación: fecha por acordar con el profesor

> Borrador del 3 de diciembre de 2026, hecho con IA (Claude) a partir del enunciado
> (https://carlosdhoyos.github.io/cursos/hidrologia/tarea-3-202602.html), el handoff del proyecto y el repositorio.
> Nada está calculado: las cifras de la sección 2 son revisión de inventario o vienen de productos ya hechos en las tareas 1 y 2.
> Las decisiones de la sección 3 son de Juan; cada una trae una recomendación.
>
> **Actualizado el 4 de diciembre:** Juan decide en el momento entre el módulo A (Sacramento) y el B (suelos), a más tardar
> el lunes 7. F7 trae una guía para cada uno (F7A y F7B) y una tabla para comparar. Cambian D1, D9, las decisiones D16 a D21,
> F0, F2, F3, F5, F7, el cronograma (se corrió un día) y los riesgos.

## 1. Lo que pide la tarea

**Qué es.** Simulación continua diaria lluvia–caudal con modelos conceptuales de tanques. El enunciado premia entender
qué almacenamiento controla el caudal, no el NSE: un modelo simple que le gana a uno complejo puede sacar la nota máxima
si está bien analizado.

**Peso.** 25 % del curso: informe y material reproducible 12 %, sustentación 13 %. La sustentación pesa más que el informe.

**Alcance para dos personas.** Núcleo completo + **un** módulo. Hacer más módulos no suma.

| Pieza | Qué es | Estado en el alcance |
|---|---|---|
| M1 | Embalse lineal agregado (2 parámetros: Sc, k) | Núcleo |
| M2 | HBV simplificado, 3 tanques (SM, U, L; 6 parámetros) | Núcleo, con análisis profundo |
| M4a | HBV semidistribuido homogéneo (3–6 unidades, 6 parámetros compartidos) | Núcleo |
| M4b | HBV semidistribuido heterogéneo, FCᵢ = λ·AWCᵢ (6–8 parámetros) | Núcleo |
| Nash | Cascada de Nash acoplada a la respuesta rápida de M2 (n, k) | Núcleo |
| Actividades 1 y 4 de 6.0A | Suelos y AWC; HBV con dos parametrizaciones físicas | Núcleo |
| Módulo A | Sacramento SAC-SMA (implementación existente) + actividad 5 | **Candidato** (Juan elige entre A y B) |
| Módulo B | Suelos y flujo subsuperficial (actividades 2, 3 y 6) | **Candidato** (Juan elige entre A y B) |
| Módulo C | SCS-CN + hidrograma triangular con 3 tormentas de la IDF de la T2 | Opcional (1 de 3) |
| M5 | Distribuido con tránsito por el DEM | Bono: hasta +0.3 si el informe saca ≥ 3.0 |

**Calibraciones de referencia: 8.** V1 (calibra A, valida B) con M1, M2, M4a y M4b; V2 (B→A), V3 (años húmedos→secos) y
V4 (secos→húmedos) con M2; y M2 calibrado con KGE en A, evaluado en B. El muestreo de equifinalidad no cuenta.

**Criterios del informe (cada uno de 0 a 5):**

| Criterio | Peso | Fases que lo cubren |
|---|---|---|
| Interpretación física e hipótesis | 30 % | F1, F2, F3, F7, F8, F9 (hipótesis en todas) |
| Verificación y auditoría | 20 % | F2, F3, F4 |
| Calibración, validación, firmas y equifinalidad | 15 % | F5, F8, F9 |
| Hidrogramas unitarios y eventos | 10 % | F6, F8 (episodios) |
| Datos y balance hídrico | 10 % | F1 |
| Reproducibilidad y entrega | 10 % | F0, F10 |
| Comunicación y transparencia en IA | 5 % | F10 (y bitácora desde F0) |

**Criterios de la sustentación:** comprensión física 50 %; dominio del código y del análisis, con modificación en vivo y
posible laboratorio en vivo, 25 %; síntesis 15 %; claridad 5 %; preparación del equipo 5 %. Sesión cerrada sin IA,
15 min (10 de presentación, 5 de preguntas). **Cada integrante debe poder explicar y modificar en vivo cualquier rutina**
(ejemplo del enunciado: cambiar el orden de ET y drenaje, o agregar un flujo, prediciendo antes el efecto).

**Reglas que topan la nota:**
- Un resultado correcto sin interpretación propia no pasa de Básico (3.4) en interpretación física.
- Si el profesor encuentra un error de los de 3B.3 que nuestra auditoría no vio, verificación queda en máximo 2.9.
- La complejidad del código, el número de figuras o el NSE no suben la nota por sí solos.

**Entrega.** ZIP `T3_202602_G01_Gomez_Gomez.zip` (un apellido por integrante; la T3 no trae la regex de tres apellidos, así
que no lleva el relleno `Na`). Dentro, una carpeta con el mismo nombre:

```
T3_202602_G01_Gomez_Gomez/
  README.md            integrantes, módulo elegido, comandos, dependencias, semillas, fuentes
  .git/                historial completo, sin compactar commits (3B.4)
  codigo/              modelos, calibración, validación, sensibilidad
  datos/               datos de la cuenca o instrucciones de descarga
  parametros/          rangos fijados ANTES de calibrar, y soluciones
  hipotesis/           predicciones registradas ANTES de cada experimento
  auditoria/           pruebas de 3B.3 y sus resultados
  ia/                  declaración de uso de IA
  resultados/          series, métricas, balances
  figuras/
  informe/T3_202602_G01_informe.pdf        máx. 35 páginas sin anexos
  informe/T3_202602_G01_presentacion.pdf
  requirements.txt
```

Anexos obligatorios del informe: hipótesis registradas, **cuaderno de predicciones exportado de la página del curso**,
resultados de la auditoría y tablas proceso–ecuación–código.

## 2. Qué hay de las tareas 1 y 2

| Insumo | Archivo | Sirve para | Estado |
|---|---|---|---|
| Q diario San Gil 1981–2022 (m³/s) | `Analisis_De_Cuenca/data/camels_col/hydromet/3_Hydrometeorological_data/Hydromet_data_24027010.txt` (columna `Caudal`) | Q observado, máscara de días válidos | Listo. En 1998–2022 faltan 530 días (5.8 %); el archivo omite la fila entera. Racha máxima 54 d (2022-08-08 a 2022-09-30). Años con más faltantes: 2022 (103), 2015 (83), 2014 (59) |
| Área de la cuenca | `Analisis_De_Cuenca/out/shp_fonce/areas_cuencas.csv` | q = 86.4·Q/A | 2 098.85 km² (regla 13 de la T1; no los 2 124 de CAMELS-COL) |
| ETo FAO-56 diaria, 6 puntos ERA5-Land, día local | `T2_.../productos/punto1/eto_diaria_puntos.csv` | ETp del modelo | Lista para 1998–2022 |
| Regiones de Voronoi de los 6 puntos | `T2_.../datos/punto1/era5land_puntos/regiones_voronoi_puntos.geojson` | Pesos de la ETo de cuenca; candidatas a unidades de M4 | Listas. Áreas 251–529 km², suman 2 098.85; altura media 1 598–3 128 m |
| Balance y Budyko–Fu de la T2 | `T2_.../productos/punto1/budyko_resumen.csv`, `balance_hidrico_resumen.csv` | Sección de datos y balance; ET simulada contra la del balance | Listo: P̄ 2 401, Q 1 359, ET = P̄ − Q 1 043, ETo 1 170 mm/a; φ 0.49; ω 2.66 (11 años completos de Q). Con PI la ET da 865 y con PL 1 220 mm/a |
| PI (IMERG) | `Analisis_De_Cuenca/out/imerg_mensual_fonce.csv` | — | **Solo mensual.** Falta la diaria |
| PL (pluviómetros) | `Analisis_De_Cuenca/out/pluviometros_fonce_mensual_depurado.csv`; diaria en `out/pluviometros_fonce_diario.csv` | — | **Mensual 1998–2022 depurada; diaria solo 1981–2000 y de 3 estaciones** (Encino, Villanueva, Pavas Las). Falta la diaria 2001–2022 de las 7 estaciones |
| CHIRPS diaria de cuenca | Columna `Precipitacion` del archivo de CAMELS-COL | Contraste, no forzante | Le faltan los mismos 530 días que a Q (fila omitida): no sirve como forzante continuo sin descargarla aparte |
| Exclusiones de PL | `Analisis_De_Cuenca/scripts/07_pluviometros_dhime.py` (tabla `EXCLUSIONES`) | QC de la PL diaria | Decididas en la T1 a escala mensual |
| DEM ALOS 12 m | `Analisis_De_Cuenca/data/dem/dem_fonce_alos_12m.tif` (32 MB) | Mapas de unidades, pendientes, M5 | Listo |
| Subcuencas anidadas | `Analisis_De_Cuenca/out/shp_fonce/cuencas_fonce.shp` | Unidades alternativas de M4 | Mérida 1 559.58, Nemizaque 627.76, Puente Llano 606.32, Puente Cabra 182.71, Puente Arco 164.69 km² |
| Coberturas | `Analisis_De_Cuenca/data/mapbiomas/colombia_coverage_2022_fonce.tif` | Interpretación (raíces, profundidad efectiva) | Listo |
| Suelos | `07_CAMELS_COL_Soil_characteristics.csv` | Contexto | Solo órdenes: Inceptisoles 43.5 %, Andisoles 29.7 %, Entisoles 17.6 %, Molisoles 7.2 %. **Faltan textura, densidad aparente, carbono orgánico y retención por capa (SoilGrids)**: los usan F3 y el módulo B |
| Geología (SGC 2023) | `Analisis_De_Cuenca/out/geologia_sgc_fonce_unidades.csv` | Supuestos de Ks y Sy de la actividad 3 | Listo: shales con yeso, cherts y calizas 39.2 %, cuarzoarenitas 16.2 %, metamórficas 11.9 %, capas rojas 7.7 % del área |
| Flujo base | `Analisis_De_Cuenca/scripts/16c_flujo_base.py`, `out/flujo_base_bfi.csv` | Firma BFI (6.1); actividad 6 | Lyne–Hollick con la receta de Ladson et al. (2013): BFI 0.595 en 1998–2022 |
| Tiempos de concentración | `Analisis_De_Cuenca/out/tiempos_concentracion.csv` | Contraste de n·k de Nash | Listo |
| Verificador de entrega | `T2_.../codigo/verificar_entrega.py` | F0 y F10 | Hay que adaptarlo a la estructura de la T3 |
| Plantilla LaTeX del informe | `T2_.../anexos/informe_latex/` | F10 | Lista |

Nieve: no aplica (CAMELS-COL da 0 % de nieve perpetua; la cuenca llega a ~3 300 m). Se declara.
Regulación: no encontré embalses ni trasvases documentados en la T1 ni en la T2. Hay que comprobarlo y declararlo en F1.

## 3. Decisiones de Juan

Las de hoy bloquean el arranque. Cada una se anota en `anexos`/`ia` según la estructura que se elija, con su razón en una o dos frases.

| # | Decisión | Opciones | Recomiendo | Cuándo |
|---|---|---|---|---|
| D0 | Dónde vive la T3 en Git | (a) repositorio nuevo y privado solo para la T3; (b) carpeta en este repo y al final extraer su historia | **(a)**. El `.git` de este repo pesa 914 MB (T1 y T2 con datos) y el ZIP tiene que llevar el `.git` completo. Con (b) la extracción reescribe los commits y cambian los hashes que citemos | Hoy |
| D1 | Módulo | A o B (C descartado) | **Juan decide en el momento (4 dic).** Límite: el lunes 7, antes de fijar rangos, porque A suma la calibración de M3 en V1 y sus rangos van en `parametros/` antes de calibrar. Para no cerrar ninguna puerta: las hipótesis de la actividad 6 (B) se registran en F2 igual, y si te inclinas por A se prueba la instalación de Sacramento el fin de semana. Ver la tabla de F7 | Lun 7 |
| D2 | Reparto con Andrea | Quién responde por qué | Lo deciden ustedes. Ojo: los dos tienen que poder modificar en vivo cualquier rutina | Hoy |
| D3 | Lluvia diaria de cuenca | (a) P̄ = (PI + PL)/2, tu regla de la T2; (b) solo PI; (c) CHIRPS | **(a)**, con PI y PL como contraste. Pide descargar IMERG diaria (GEE, en tu PC) y la PL diaria 2001–2022 de las 7 estaciones (DHIME). Respaldo si una descarga falla: CHIRPS diaria por GEE | Hoy (las descargas tardan) |
| D4 | Lluvia por unidad en M4 | (a) repartir la P̄ diaria de cuenca con las fracciones espaciales diarias de IMERG; (b) IMERG por unidad sin escalar | **(a)**: la suma ponderada por área da exactamente la P̄ de M2, así que pasar los parámetros de M2 a M4a aísla el efecto de la distribución espacial | Día 3 |
| D5 | Definición del día | Día local (UTC−5) o día UTC | **Día local**, como la ETo de la T2. La IMERG se agrega desde su producto de 30 min. El día pluviométrico del IDEAM cierra a las 7 a. m. (confirmarlo en DHIME): se declara el desfase | Hoy |
| D6 | Periodo y bloques | Calentamiento 1998; A = 1999–2010 y B = 2011–2022, u otra partición | **1998–2022** (periodo común con IMERG y la ETo). La partición la eliges tú; B carga los huecos de 2014, 2015 y 2022 | Día 4 |
| D7 | Años húmedos y secos (V3, V4) | Terciles de la P anual | Terciles de la misma P que fuerza el modelo; el tercil medio se simula pero no entra en las métricas | Día 4 |
| D8 | Unidades de M4 | (a) las 6 regiones de Voronoi de la T2; (b) subcuencas incrementales; (c) 3 franjas de altura | **(a)**: ya tienen ETo propia y cubren 1 598–3 128 m | Día 3 |
| D9 | Suelos y AWC | (a) capas de retención de agua de SoilGrids (θ a 330 y 15 000 cm de succión; Turek et al. 2023; confirmar en F3 los nombres de las capas y que cubren la cuenca); (b) θ de la curva de van Genuchten de D16; profundidad 0–100 o 0–200 cm | **(a)**, con la profundidad que justifiques por raíces; (b) sirve de contraste. El enunciado no fija las succiones: la capacidad de campo es «una condición operacional de drenaje» y la que elijas se justifica | Día 3 |
| D10 | Multiplicador de ETp | Calibrarlo (un parámetro más) o fijarlo en 1 | Decídelo con el balance de F1: con P̄ la ET necesaria (1 043) es menor que la ETo (1 170); con PL (1 220) no lo es | Día 2 |
| D11 | Optimizador y métricas | Evolución diferencial (SciPy), presupuesto, semillas; desplazamiento del log-NSE | Evolución diferencial con semilla fija y todas las semillas reportadas; desplazamiento declarado | Día 4 |
| D12 | Equifinalidad | Tamaño de muestra (≥ 2 000) y umbral (p. ej. NSE ≥ óptimo − 0.05) | 10 000 por hipercubo latino; el umbral lo justificas tú | Día 7 |
| D13 | Nash: n y k | (a) de crecidas observadas (tp = (n−1)k, tiempo medio n·k); (b) calibrar solo n y k en A con HBV fijo | (a) primero, (b) como contraste | Día 5 |
| D14 | Segunda configuración del análisis profundo | M1, M3, M4a o M4b | **M4b**: conecta suelos, heterogeneidad y almacenamiento, y amarra con el módulo B. Con el módulo A, M3 también es buena opción | Día 6 |
| D15 | Los tres episodios | Subida de crecida, recesión larga, transición seco–húmedo | Los eliges con los datos (sin huecos de Q) | Día 6 |
| D16 | Parametrización de θ(ψ) y K(θ) (actividad 2; solo si B) | (a) van Genuchten–Mualem con parámetros de Rosetta, función de pedotransferencia desde arena, limo, arcilla y densidad aparente de SoilGrids (paquete `rosetta-soil`); (b) van Genuchten con los parámetros medios por clase textural de Carsel y Parrish (1988), los del laboratorio 11; (c) Saxton y Rawls (2006), desde textura y materia orgánica | **(a)**, con (b) como contraste y la diferencia como incertidumbre. (c) no da parámetros de van Genuchten, que es la forma que usa el enunciado. Ojo: Ks no puede salir solo de la clase textural sin justificar la función | Día 3 |
| D17 | Perfiles que se comparan (actividad 1 del núcleo y 2 de B) | Al menos dos, con su variación en profundidad: p. ej. la región de Voronoi más alta (3 128 m) y la más baja (1 598 m), o los órdenes de suelo más contrastantes (Andisoles e Inceptisoles) | Los dos extremos de altura, si los datos de SoilGrids muestran que difieren; si la cuenca sale homogénea, el enunciado pide un perfil hipotético contrastante, marcado como tal | Día 3 |
| D18 | Ejemplo de flujo saturado (actividad 3; solo si B) | (a) supuestos explícitos de Ks y Sy según la geología de la T1, enlazados a una recesión observada (volumen drenado → descenso del nivel con ΔV ≈ Sy·A·Δh); (b) ejemplo genérico | **(a)**: lo amarra a San Gil. No hay piezometría: los rangos de Ks y Sy salen de literatura citada y se ve la sensibilidad | Día 6 |
| D19 | Contraste del exceso de infiltración (actividad 6; solo si B) | Comparar la Ks de los perfiles con (a) intensidades de IMERG de 30 min; (b) solo lluvia diaria | **(a)**: la IMERG de 30 min ya se baja para armar el día local (D5). Se declara que una celda de ~10 km suaviza la intensidad | Día 6 |
| D20 | Implementación de Sacramento (solo si A) | (a) la del NWS en NOAA-OWP/sac-sma (Fortran, interfaz BMI), compilada en tu Ubuntu y llamada desde Python; (b) el paquete de R nwsrfsr del NWRFC; (c) otra, verificada contra la conceptualización del NWS (manual II.3-SAC-SMA) | La que instale primero y deje leer los estados diarios (UZTWC, UZFWC, LZTWC, LZFSC, LZFPC y el del área impermeable variable) y los flujos. Pesa también cuál código pueden leer y modificar ustedes en vivo. Verificar el paso de tiempo: UZK, LZSK y LZPK son fracciones de descarga por día | Sáb 5–Dom 6 |
| D21 | Parámetros libres de M3 (solo si A) | El enunciado pide un subconjunto calibrable y fijar los demás con justificación; no da rangos | Calibrar capacidades (UZTWM, UZFWM, LZTWM, LZFSM, LZFPM) y descargas (UZK, LZSK, LZPK), más ZPERC y REXP; fijar PFREE, PCTIM, ADIMP, RIVA, SIDE y RSERV con justificación (área urbana de CAMELS-COL: 0.08 %). Los rangos salen de la documentación de la implementación o de literatura citada | Lun 7 |

Ya decididas en tareas anteriores (se mantienen salvo que digas otra cosa): área 2 098.85 km²; ETo = Penman–Monteith (FAO-56)
de la T2, nunca la ETP de CAMELS-COL; año calendario; días en hora local; no se rellenan faltantes; BFI con Lyne–Hollick (Ladson).

## 4. Fases

Rutina de cada fase:
1. **Hipótesis primero.** Antes de correr un experimento escribes la predicción en `hipotesis/` y se hace commit. Las
   hipótesis las escribes tú (3B.1); Claude no las propone. Plantilla: experimento; qué espero y en qué dirección; por qué
   (mecanismo); qué resultado me haría cambiar de idea.
2. **Laboratorio de la página**, si la fase tiene uno: predice antes de mover el control y guarda la predicción en el
   cuaderno de predicciones (vive solo en tu navegador; exportarlo cada día).
3. Claude programa lo que especificaste; tú revisas que el código hace lo que dice.
4. **Verificación a mano** (Excel) antes de cerrar.
5. Resultado contra la hipótesis registrada: commit aparte.
6. Bitácora de IA: una fila por uso, y cualquier error del agente que detecten (hacen falta al menos dos para 3B.3).
7. Punto de control sin IA con las preguntas de la fase.

### F0 — Arranque (día 1, ~3 h)

Cubre: reproducibilidad y entrega (10 %), registros de IA (3B.4).

- Decidir D0–D5.
- Crear la estructura de la entrega, `requirements.txt` con versiones, README esqueleto (integrantes con nombre completo,
  módulo, comandos, semillas, fuentes) y adaptar `verificar_entrega.py` a la estructura de la T3.
- `temp/` dentro de la carpeta (no va al ZIP, nunca se borra). Ojo: todo lo que entre al historial de Git sí va en el
  `.git` del ZIP; lo que sea solo para ti no se versiona.
- Lanzar descargas: IMERG de 30 min agregada a día local (GEE, tu PC), PL diaria 2001–2022 de las 7 estaciones (DHIME con
  Claude in Chrome) y SoilGrids por capas hasta 2 m: arena, limo, arcilla, densidad aparente, carbono orgánico y retención
  a 330 y 15 000 cm. SoilGrids va en tu PC: desde el contenedor `files.isric.org` está bloqueado (probado el 4 dic).
- Copiar a `datos/` los insumos de la T1 y la T2 con su origen (archivo y commit) y su SHA-256 (riesgo 7 de 3B.3).

Preguntas de control: ¿por qué el ZIP lleva el `.git`? ¿Qué no puede entrar al historial?

### F1 — Datos y balance de largo plazo (días 1–2, ~6 h)

Cubre: sección 02; datos y balance hídrico (10 %).

- Series diarias 1998–2022: P (según D3), Q como lámina q = 86.4·Q/A con máscara de días válidos, ETo de cuenca
  (6 puntos ponderados por Voronoi).
- QC de la PL diaria: aplicar las exclusiones de la T1 y revisar lo que la escala mensual no ve (acumulados de varios
  días, ceros sospechosos).
- Balance medio anual: P, q, coeficiente de escorrentía, ET residual P − q, Budyko–Fu de la T2 (ω 2.66). Con PI, PL y P̄.
- Comprobar regulación (embalses, captaciones, trasvases) y declarar lo que se encuentre o que no se encontró nada.
- Hipótesis antes de modelar: qué ET anual esperas que simulen los modelos y por qué.

Verificas a mano: q de un día con 86.4·Q/A; la ETo de cuenca de un día contra los 6 puntos y sus pesos.
Salidas: `resultados/forzantes_diarios.csv`, tabla de balance, figura de Budyko con la T2.
Preguntas de control: ¿por qué no se rellena Q con ceros? ¿Qué pasa con la ET del modelo si la P está sesgada un 12 %?

### F2 — M1 y M2 con sus pruebas (días 2–3, ~8 h)

Cubre: 3.1, 3.2, 3A, 3.6; verificación (20 %); laboratorios 1, 2 y 4.

- Antes de la primera corrida de HBV: hipótesis de la actividad 6 (módulo B) en `hipotesis/`, con commit. El enunciado
  pide formularlas antes de simular.
- Arquitectura de 3A.1: la función de un paso no lee Q observado; el optimizador llama al mismo simulador que la
  validación; se guardan todos los estados y flujos diarios.
- M1 con las ecuaciones del enunciado (W, E, q, S). M2 sin rutina de nieve. Sin recortes silenciosos tipo max(0, …).
- Balance de masa independiente: residuo diario P − E − q − ΔS desde las series guardadas, con tolerancia declarada;
  residuo acumulado y máximo absoluto.
- Pruebas físicas de 3A.4, automáticas: sin lluvia, ET ni almacenamiento no hay agua; sin lluvia y sin ET el caudal sale
  del vaciado; demanda mayor que el agua disponible no deja almacenamiento negativo; el mismo pulso en suelo seco y
  húmedo; HBV con percolación cero.
- Evidencia de 3A.5: tabla proceso–ecuación–variable–unidad de M1 y M2; **traza a mano de dos días seguidos de HBV**
  (uno húmedo y uno seco) en Excel; un error o hipótesis corregido, descrito.

Verificas a mano: la traza de HBV y el paso de M1 del laboratorio 4 (Sc = 100 mm, 100 km²).
Preguntas de control: ¿qué pasa si cambio el orden de ET y drenaje? ¿Por qué β controla la recarga? ¿De dónde sale el
caudal en un día sin lluvia?

### F3 — Suelos, unidades y M4a/M4b (días 3–4, ~8 h)

Cubre: 3.4, actividades 1 y 4 de 6.0A; mapas de unidades y capacidades; laboratorios 10, 11 y 12.

- Actividad 1: perfiles o mapas de textura y retención con fuente, unidades, profundidad e incertidumbre;
  AWCᵢ = Σ(θCC − θPMP)·Δz por unidad. Distinguir agua disponible de almacenamiento total. Comparar al menos dos perfiles
  representativos con su variación en profundidad (D17); son los mismos que usa el módulo B.
- Unidades según D8, con mapa y áreas que suman 2 098.85 km². P y ETp por unidad (D4).
- M4a: los 6 parámetros compartidos. M4b: FCᵢ = λ·AWCᵢ con factores globales; no calibrar cada parámetro por unidad.
- Prueba: unidades idénticas reproducen M2.
- Actividad 4: HBV con dos parametrizaciones físicamente motivadas, misma lluvia, ETp y SM/FC inicial; FC y PERC por
  separado, uno a la vez. PERC no es Ks y k₂ no es conductividad.

Verificas a mano: la AWC de una unidad desde las capas.
Preguntas de control: ¿por qué FC no es la AWC medida? ¿Qué ganaría M4b si la lluvia no distingue unidades?

### F4 — Auditoría del agente (día 4, ~4 h, antes de calibrar)

Cubre: 3B.3; verificación (20 %). Si el profesor halla un error de esta lista que no vimos, el criterio queda en 2.9.

| Riesgo | Prueba |
|---|---|
| 1. El simulador usa Q observado | Reemplazar Q por faltantes o permutarlo: la simulación debe salir idéntica |
| 2. Calibración y validación con simuladores distintos | Recalcular la métrica desde el script de validación |
| 3. Datos de validación en la calibración | Comprobar que las máscaras no se solapan |
| 4. Recortes silenciosos | Justificar o quitar, y mostrar que el balance cierra |
| 5. Balance tautológico | Calcularlo desde las series guardadas, con tolerancia |
| 6. Ecuaciones alteradas para ajustar | Contrastar con la tabla de 3A.5 y reproducir el laboratorio 4 |
| 7. Caudales sintéticos o rellenos | Fuente, fecha y hash; huecos iguales a los de la T1; nada rellenado |
| 8. Rangos o semillas convenientes | Rangos en `parametros/` con commit antes de calibrar; todas las semillas |
| 9. Errores de unidades | q = 86.4·Q/A a mano; ETp contra la T2 |

Una sesión de Claude distinta de la que programó hace la auditoría; tú revisas los resultados. Se documentan al menos
dos errores o propuestas del agente que detectaron y corrigieron.

### F5 — Calibración y validación (días 4–6, ~8 h; las corridas van solas)

Cubre: sección 5; calibración y validación (15 %).

- Antes: rangos físicos justificados en `parametros/` (los del enunciado como base) y la hipótesis de cada experimento,
  con commit. Calentamiento ≥ 365 días, comprobado con estados iniciales contrastantes.
- Las 8 calibraciones: V1 con M1, M2, M4a y M4b; V2, V3 y V4 con M2; M2 con KGE en A evaluado en B. Con el módulo A, la
  novena: M3 en V1, también con NSE.
- Métricas sin el calentamiento y con máscara común: NSE, KGE (r, α, β), PBIAS (positivo = sobrestima), MAE y log-NSE
  con desplazamiento declarado. Marcar casos indefinidos.
- Estados continuos en V2–V4, sin inicializar con Q observado. Diagrama de validación directa e inversa.

Verificas a mano: el NSE de un bloque desde la serie guardada.
Preguntas de control: ¿por qué V3 y V4 no son una prueba ciega nueva? ¿Qué parámetro cambia más entre años húmedos y secos y por qué?

### F6 — Tránsito con Nash (día 5, ~4 h)

Cubre: 4.1; hidrogramas unitarios y eventos (10 %); laboratorio 6.

- Pesos integrados en Δt = 1 día, cola truncada con tolerancia explícita, pesos normalizados; el flujo base no se toca.
- n y k según D13; se reportan como dos parámetros más. M2 con y sin tránsito, sin recalibrar HBV al principio.
- Discutir la redundancia entre los tanques y el tránsito; contrastar n·k con los tiempos de concentración de la T1.

Verificas a mano: un peso w_j integrado.

### F7 — Módulo elegido: A o B (días 6–7; decides a más tardar el lunes 7)

Las dos guías van completas para que elijas en el momento. Horas estimadas, no medidas.

| | A: Sacramento (M3) | B: suelos y flujo subsuperficial |
|---|---|---|
| Qué pide | M3 calibrado en V1, tabla proceso–código, estados en 6.0, sensibilidad a ETp y P, comparación M1–M2–M3 y actividad 5 | Actividades 2, 3 y 6 de 6.0A |
| Calibraciones nuevas | 1 (M3 en V1) | Ninguna |
| Datos nuevos | Ninguno (los forzantes del núcleo) | SoilGrids, que el núcleo ya necesita para la AWC |
| Software | Fortran (NOAA-OWP) o R (nwsrfsr), envuelto desde Python | Python; el paquete `rosetta-soil` está en PyPI (0.3.2) |
| Horas estimadas | ~10 (instalar y envolver 3–4, calibrar y comparar 4, actividad 5 2) | ~6 |
| Riesgo principal | Que no instale, que no exponga flujos o que no puedan explicar y modificar en vivo un código que no escribieron | Supuestos: no hay Ks medido ni piezometría |
| Qué refuerza | La comparación de complejidad (6.4) y la lectura de almacenamientos | La interpretación física de suelos y de los mecanismos de escorrentía |

#### F7A — Módulo A: Sacramento (M3)

Cubre 3.3, la actividad 5 de 6.0A y lo que A agrega en 3A.1, 3A.5, 3.6, 5, 6.0, 6.2 y 6.4.

- Implementación de D20: «existente, documentada y verificable»; no hace falta programarla desde cero. Se reporta versión
  (y commit o hash), ecuaciones o documentación, unidades, estados iniciales y rangos.
- Envolverla para que corra con los mismos forzantes (P̄, ETo) y la misma máscara que los demás modelos, y que el
  optimizador llame a ese mismo simulador (3A.1). Ubicar en su código las responsabilidades de 3A.1 y documentar cómo se
  sacan los diagnósticos.
- Estados y flujos diarios guardados: UZTWC, UZFWC, LZTWC, LZFSC, LZFPC y el del área impermeable variable; ET,
  percolación, flujo lateral, escorrentía y flujo base primario y suplementario. Si no expone un flujo: instrumentar el
  código cuando se pueda o documentar el límite; no se inventan flujos.
- Balance de masa con las pérdidas externas que tenga la implementación, respetando las fracciones de área: no sumar
  almacenamientos de áreas superpuestas ni ponderar dos veces. Pruebas físicas generales de 3A.4 aplicadas a M3.
- Tabla proceso–ecuación–variable–archivo–unidades de M3 (3A.5).
- Calibración en V1 con NSE (D21), rangos en `parametros/` con commit antes de calibrar.
- Sensibilidad de M3 a ETp y a P (6.2), junto a la de M1, sin recalibrar. Comparación M1–M2–M3 (6.4): ¿qué aporta la
  complejidad de los procesos? Métricas, parámetros, costo de cómputo y balance.
- Actividad 5: qué representan el agua de tensión y el agua libre, cómo se relacionan con retención y drenaje y por qué no
  equivalen exactamente a las zonas no saturada y saturada; qué operaciones del código representan esos mecanismos y
  cuáles no resuelven gradientes hidráulicos. Sin calibración adicional.

Verificas a mano: el balance de un día lluvioso desde los estados que imprime el código (entradas, ET, salidas y cambio
de cada almacenamiento). Preguntas de control: ¿por qué el agua de tensión no drena? ¿Qué hacen ZPERC y REXP cuando la zona
inferior está seca? ¿Por qué no se suman almacenamientos de áreas superpuestas?

#### F7B — Módulo B: suelos y flujo subsuperficial

Cubre las actividades 2, 3 y 6 de 6.0A; cuenta en interpretación física (30 %). **No pide calibraciones nuevas**: el
enunciado dice que estas actividades no requieren calibraciones adicionales. Recalibrar con FC fijado desde la AWC no es
del módulo B; la comparación entre FCᵢ físicos y FC homogéneo es del núcleo (M4b, F9).

- Actividad 2 (laboratorio 10): curvas θ(ψ) y K(θ) de van Genuchten–Mualem para los perfiles de D17, con la
  parametrización de D16 documentada. Comparar retención y conductividad a igual succión y a igual saturación efectiva.
  Comprobar que los θ de la curva a 330 y 15 000 cm cuadran con los mapas de retención usados para la AWC de F3.
- Actividad 3: ejemplo de flujo saturado con dos cargas hidráulicas: j = −Ks·∇H, Q = Ks·A·ΔH/L, velocidad de Darcy
  frente a velocidad en los poros (j/nₑ), y cambio de almacenamiento de un acuífero libre ΔV ≈ Sy·A·Δh. Supuestos de D18,
  con unidades y sensibilidad a Ks y Sy. Preguntas: por qué el flujo sigue la carga y no solo la pendiente del terreno;
  conexión río–acuífero, recarga retardada y recesión.
- Actividad 6: las hipótesis registradas en F2 se contrastan con lo que dan F8 y F9: cuándo domina el exceso de
  infiltración y cuándo el de saturación (D19; estados SM/FC antes de las crecidas); si puede haber flujo preferencial en
  arcillas; por qué sigue saliendo agua sin lluvia (tanque L, recesiones, BFI); qué observaciones de humedad, piezometría
  o conductividad las pondrían a prueba. Un modelo diario no identifica sin ambigüedad mecanismos de menos de un día: se dice.

Verificas a mano: un punto de θ(ψ) y uno de K(Se) en Excel, y el ejemplo de la actividad 3 completo.
Preguntas de control: ¿por qué un suelo más húmedo puede transmitir menos agua que otro más seco? ¿Por qué PERC no es Ks?
¿De qué tanque y de qué mecanismo físico sale el caudal en enero?

### F8 — Dinámica del almacenamiento y firmas (días 6–7, ~8 h)

Cubre: 6.0 y 6.1; interpretación física (30 %); calibración y firmas (15 %).

- Análisis profundo de M2 y de la configuración de D14 en los tres episodios de D15: series sincronizadas de P, ETp, ET,
  estados (S/Smax donde haya capacidad), flujos internos y caudales; tabla de balance por tanque y por episodio
  (inicial, final, entradas, salidas, residuo). Volúmenes con V = 1000·A·S; en unidades se suman volúmenes, no láminas.
- Responder las preguntas guía de 6.0, entre ellas τ = −1/ln(1−k) y si dos modelos dan caudales parecidos con
  almacenamientos muy distintos. Separar resultado simulado, inferencia física y evidencia observada.
- Firmas observadas y simuladas: hidrogramas, curvas de duración, ciclo mensual, coeficiente de escorrentía,
  Q5/Q50/Q95, recesiones, máximos diarios, BFI (el filtro de la T1). La separación no es una observación del agua subterránea.

Preguntas de control: ¿qué tanque sostiene el caudal en enero? ¿Por qué la ET simulada puede quedar por debajo de la demanda?

### F9 — Sensibilidad, equifinalidad y comparación (días 7–8, ~8 h)

Cubre: 6.2, 6.3, 6.4; interpretación (30 %) y equifinalidad (15 %).

- Con M2 calibrado y sin recalibrar: FC ±25 % y ±50 %; ETp y P por separado ±10 % y ±20 %; PERC, k₁ y k₂ ±50 % dentro de
  las restricciones; SM inicial al 10, 50 y 90 % de FC; elasticidad (Δq/q)/(ΔP/P). Con M1: sensibilidad a ETp y a P.
  La diferencia de 12 % entre PI y PL cae dentro de estos rangos: úsenla para leer cuánto pesa la incertidumbre de la lluvia.
- Equifinalidad: ≥ 2 000 muestras dentro de los rangos fijados (D12), con k₂ < k₁; ≥ 20 conjuntos aceptables elegidos solo
  por desempeño en calibración; no vale la población final de la evolución diferencial; las envolventes no son intervalos
  probabilísticos.
- Comparación: M1–M2; M2–M4a pasando los parámetros de M2 sin reajustar; M4a–M4b; M4b con FCᵢ físicos contra FC homogéneo
  (media ponderada por área); M2 con y sin Nash. Métricas de calibración y validación, parámetros, costo de cómputo y balance.

### F10 — Informe, presentación y entrega (días 8–10, ~20 h)

Cubre: comunicación e IA (5 %), reproducibilidad (10 %) y la sustentación (13 % del curso).

- Informe en LaTeX (plantilla de la T2), máximo 35 páginas sin anexos: introducción (cuenca, preguntas, hipótesis, módulo);
  datos y métodos (fuentes y QC de T1 y T2, modelos, protocolo, pruebas y auditoría); resultados y discusión física (cada
  resultado contra su hipótesis registrada); conclusiones sin cifras nuevas; uso de IA (resumen de 3B.4 y los dos ejemplos
  de razonamiento de 3A.6: hipótesis inicial, evidencia que la puso en duda, conclusión).
- Figuras mínimas: esquemas de compartimentos por modelo; series sincronizadas; balances por tanque y episodio; tablas de
  parámetros y métricas; mapas de unidades y capacidades; hidrogramas comparados, curvas de duración, ciclos mensuales;
  sensibilidad y envolventes.
- Anexos: hipótesis, cuaderno de predicciones exportado, auditoría, tablas proceso–ecuación–código.
- `ia/`: herramientas y versiones, instrucciones principales, qué se delegó, qué se verificó y cómo, propuestas rechazadas o
  corregidas, aporte de cada integrante.
- Citas con DOI o enlace legible, verificadas una por una.
- ZIP: descomprimir en otra carpeta y correr todo desde cero; `verificar_entrega.py`.
- Sustentación: presentación de 10 min; ensayo cronometrado; «modo jurado» con modificaciones en vivo (cambiar el orden de
  ET y drenaje, agregar un flujo) prediciendo antes el efecto; repasar los laboratorios por si piden uno en vivo.

## 5. Cronograma (actualizado el viernes 4; 10 días contando hoy)

El plan arrancó un día tarde: el jueves 3 no hubo decisiones ni descargas. El enunciado sugiere 14 días; quedan 10. No
se deja la auditoría ni el análisis para el final.

| Día | Trabajo | Hito |
|---|---|---|
| Vie 4 | F0 y F1 | D0, D2, D3 y D5 decididas; descargas de IMERG, PL y SoilGrids en cola |
| Sáb 5 | F1 y F2 | Balance; hipótesis de la actividad 6 registradas; M1 y M2 con pruebas y traza a mano; si te inclinas por A, prueba de instalación de Sacramento |
| Dom 6 | F3 | Perfiles de suelo, AWC, unidades, M4a y M4b |
| Lun 7 | F4; empieza F5 | **Decides A o B**; auditoría cerrada; rangos fijados (con M3 si A) y V1 corriendo |
| Mar 8 | F5 y F6 | 8 calibraciones (9 con A); Nash |
| Mié 9 | F7 y firmas de F8 | Módulo hecho: A (M3 calibrado, comparación M1–M2–M3, actividad 5) o B (curvas θ(ψ) y K(θ), flujo saturado) |
| Jue 10 | F8 y F9 | Tres episodios; sensibilidad y equifinalidad |
| Vie 11 | F9 y F10 | Comparación y contraste de hipótesis; se congela el código; borrador del informe |
| Sáb 12 | F10 | Informe final, presentación, ZIP probado desde cero |
| Dom 13 | Margen | Entrega antes de las 11:59 p. m. |

Orden de recorte si falta tiempo (nunca el núcleo ni el módulo elegido): 1) el bono M5 (no está en el plan); 2) muestra de
equifinalidad en el mínimo de 2 000; 3) segunda configuración del análisis profundo = M1 en vez de M4b; 4) M4b con 6
parámetros en vez de 8.

## 6. Riesgos

| Riesgo | Efecto | Qué hacemos |
|---|---|---|
| `.git` del repo actual de 914 MB | ZIP enorme o historia reescrita | D0 hoy |
| Falta la lluvia diaria (IMERG y PL) | No hay forzante | Descargas el día 1; respaldo CHIRPS diaria por GEE |
| QC de la PL diaria | La T1 la depuró en mensual | Revisión diaria en F1, declarada en el código |
| Días desalineados (pluviómetros 7 a. m., IMERG en UTC, ETo local) | Desfase de un día que baja el NSE | D5 y desfase declarado |
| Sesgo de la lluvia (PI 12 % bajo PL) | Los parámetros compensan; con PL la ET necesaria supera la ETo | D3, D10 y la sensibilidad de F9 |
| Huecos de Q (530 días; 103 en 2022) | Bloque B con menos datos | Máscara común; nada se rellena |
| Hipótesis escritas después del resultado | Se pierde la evidencia de 3B.2 | Commit de la hipótesis antes de cada corrida |
| Error del agente que no vimos | Verificación ≤ 2.9 | F4 con una sesión independiente y tus verificaciones a mano |
| Cuaderno de predicciones solo en el navegador | Se pierde si se borra el navegador | Un solo navegador; exportar cada día a `temp/` |
| SoilGrids bloqueado desde el contenedor (probado el 4 dic) | Sin AWC (y sin módulo B) | Descarga en tu PC el día 1 |
| Sin Ks medido ni piezometría en la cuenca (si B) | Actividades 2 y 3 con supuestos | Función de pedotransferencia documentada, dos parametrizaciones (D16), rangos citados de Ks y Sy y su sensibilidad |
| Sacramento no instala o no expone flujos (si A) | Sin M3 o sin diagnósticos | Prueba de instalación el fin de semana; decidir el lunes 7; instrumentar o documentar el límite |
| Andrea no conoce el código del núcleo (o el de Sacramento, si A) | Falla la modificación en vivo | Repaso conjunto del código antes del jueves 10 |
| 10 días en vez de 14 (se corrió uno) | Menos tiempo para interpretar | Orden de recorte de la sección 5 |

## 7. Qué hace la IA y qué hacen ustedes (3B.1)

| Puede delegarse a Claude | Lo hacen y documentan ustedes |
|---|---|
| Estructura del código, funciones de lectura y pruebas automáticas | Justificar físicamente los rangos de parámetros |
| Ciclos de calibración y validación V1–V4 | Calentamiento, bloques A y B, clasificación de años |
| Muestreo de equifinalidad y corridas de sensibilidad | Hipótesis escritas antes de cada experimento |
| Gráficas, tablas y series sincronizadas | Traza a mano de dos días de HBV |
| Descarga y recorte de datos, con verificación posterior | Revisar la auditoría, interpretar y concluir |

## 8. Referencias que trae el enunciado

Se citan solo las que se lean; cada una con DOI o enlace verificado en F10.

- Modelos: Nash y Sutcliffe (1970); Bergström (1992, SMHI RH 4); Seibert y Vis (2012, HESS 16); Burnash et al. (1973);
  manual NWS de SAC-SMA.
- Suelos y ET: Richards (1931); van Genuchten (1980); Allen et al. (1998, FAO-56); Poggio et al. (2021, SoilGrids 2.0);
  Turek et al. (2023); Carsel y Parrish (1988).
- Candidatas para el módulo B, por verificar: Zhang y Schaap (2017, Rosetta3); Saxton y Rawls (2006); una fuente de
  rangos de Ks y Sy por litología para la actividad 3.
- Escorrentía: Nash (1957); USDA-NRCS (2004, NEH 630 cap. 10); USDA-NRCS (2025, NEH 630); Chow, Maidment y Mays (1988).
- Evaluación: Klemeš (1986); Gupta et al. (2009); Beven y Freer (2001).
- Optimización: Storn y Price (1997); documentación de `scipy.optimize.differential_evolution`.
- Datos: CAMELS-COL (Jimenez et al.), ya citado en la T1.
