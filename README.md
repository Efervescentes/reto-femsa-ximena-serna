# Reto Auditoría FEMSA · Analítico de descarga de agua

Repositorio individual de **Ximena Yamile Serna Angulo (A00842088)**, equipo 1 (Efervescentes), TI2006B Soporte analítico para la toma de decisiones, grupo 303. Profesores: Dr. Servio Palacios Interiano y Mtra. Claudia Aja Leyva.

**Reporte final (EVIDENCIA 2):** https://efervescentes.github.io/reto-femsa-ximena-serna/ (archivo `index.html`)

## El reto

Auditoría Interna de FEMSA revisa el control "Monitoreo de descargas permitidas" de las plantas de tratamiento de aguas residuales (PTAR) de Coca-Cola FEMSA en México. Hoy la revisión es manual y por muestra. El reto es construir un analítico reproducible que concilie la bitácora diaria de cada planta (formato CONAGUA, en m³) contra Reporting Factory (Power BI corporativo, en litros) y detecte lecturas anómalas, para generar un semáforo y una matriz de prioridad por planta y periodo.

- Alcance: plantas de México, enero a octubre de 2026.
- Solo cantidad de agua descargada, no calidad química.
- El resultado orienta la revisión de Auditoría; no declara cumplimiento ni incumplimiento.

## Preguntas de análisis

1. ¿Qué plantas y periodos conviene revisar primero cuando el medidor y la bitácora presentan discrepancias?
2. ¿En qué plantas y meses la bitácora no coincide con Reporting Factory, y por cuánto?
3. ¿Qué plantas tienen lecturas fuera de lo normal: picos, ceros, duplicados o valores constantes?
4. ¿En qué plantas se rompe la continuidad de las lecturas?

## Contenido

| Archivo o carpeta | Etapa | Qué contiene |
|---|---|---|
| `avances/` | Etapas 1 a 3 | Documentos de avance: justificación y planeación, análisis y exploración de los datos, y diseño del modelo dimensional. |
| `notebooks/02-reto-femsa-etapa2-exploracion.ipynb` | Etapa 2 | Inspección de los Excel con openpyxl, importación a SQLite como tablas largas, exploración con pandas y SQL, y reglas de negocio (R1 a R13) que generan las tablas acondicionadas `bit_dia_acond` (planta-día) y `conciliacion_mes` (planta-mes). |
| `sql/etapa3_modelo_dimensional.sql` | Etapa 3 | Creación y carga en PostgreSQL del modelo dimensional: `dim_fecha`, `dim_planta`, `fact_registros_diarios` y `fact_conciliacion_mensual` (constelación de hechos, todo en litros). |
| `notebooks/04-reto-femsa-semaforo-metodo-E.ipynb` | Etapa 4 | Semáforo por planta y mes (método E: validaciones de FEMSA con diferencia mínima en litros), puntaje de prioridad, motivo de cada alerta, matriz de prioridad por planta y las 5 tablas que alimentan el tablero de Power BI. Entrada: `ConciliacionMensual.csv` y `RegistrosDiarios.csv` exportados del modelo dimensional. |
| `powerbi/FEMSA_Efervescentes.pbix` | Etapa 5 | Tablero de Power BI de 5 páginas: resumen, semáforo, conciliación, calidad y detalle. Se abre con Power BI Desktop. |
| `powerbi/FEMSA_Efervescentes.pdf` | Etapa 5 | El mismo tablero exportado a PDF, para verlo sin instalar nada. |
| `presentacion/TratamientoDeAgua_Equipo1_AuditoriaFEMSA.pdf` | Cierre | Presentación final a Auditoría FEMSA. |
| `index.html` | Cierre | Reporte final de la solución analítica (EVIDENCIA 2): fases de CRISP-DM, análisis, propuestas, conclusión individual y anexos. |

## Cómo reproducirlo

1. Abre el cuaderno de la etapa 2 en Google Colab (botón "Open in Colab" o Archivo → Abrir cuaderno → GitHub).
2. Sube a la sesión los 2 archivos del reto con estos nombres exactos: `Bitacora descargas 2026.xlsx` y `ReportingFactory Ene26 - Oct26.xlsx`.
3. Ejecuta todas las celdas en orden (Entorno de ejecución → Ejecutar todas). Se generan las tablas acondicionadas.
4. Carga esas tablas en PostgreSQL y ejecuta `sql/etapa3_modelo_dimensional.sql` (por ejemplo, desde DBeaver).
5. Exporta `ConciliacionMensual.csv` y `RegistrosDiarios.csv` y corre el cuaderno de la etapa 4. Genera las tablas que usa el tablero de Power BI.

Integridad de la bitácora (SHA256 publicado por los profesores):
`66979994cacb55107c946b818f0e512fd744e5d7341d42be177727f1e1f6471d`

Los Excel originales de FEMSA no se suben a este repositorio por confidencialidad.

## Principio del tratamiento

Ningún dato se elimina ni se imputa. Las anomalías se marcan con banderas y el valor original se conserva junto al corregido, porque el resultado se usa para auditoría.

## Repositorio del equipo

https://github.com/Efervescentes/descarga-de-agua
