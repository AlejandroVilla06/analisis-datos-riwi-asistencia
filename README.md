# Análisis de datos, Trayecto 2: Riwi Asistencia

Proyecto *Riwi Asistencia* (Semanas 1 y 2). Célula Odin, clan Tesla. Todos los datos son ficticios.

## Enlaces

| Pieza | Enlace |
|-------|--------|
| Semana 1: base de datos en Google Sheets | https://docs.google.com/spreadsheets/d/1LIjx48bV589vD06kZIFpbeC8FMGCDRiSgPhMlRBurI4/edit |
| Semana 2: dashboard en Looker Studio | https://datastudio.google.com/reporting/e8a7652f-e5bc-491f-b3c6-5d6051823a93 |
| Formulario de captura de registros | https://docs.google.com/forms/d/e/1FAIpQLSeOrAiccCRpX1TV3lzoJ2OZAzdXsBCnp4nt1jpKYKw0tTMuig/viewform |

## Semana 1: base de datos en Google Sheets

Base de asistencia de 30 coders, 3 clanes (Loki, Thor y Odin) y 12 sesiones, con **360 registros**.

| Hoja | Qué contiene |
|------|--------------|
| `Coders`, `Clanes`, `Sesiones`, `Catalogos` | Datos maestros y listas de valores |
| `Asistencias` | Un registro por coder y sesión, con `Estado` y `CoderID` en listas desplegables |
| `Respuestas de formulario 1` y `Control_Formulario` | Captura de nuevos registros por formulario y su validación |
| `KPIs` | Indicadores calculados con fórmulas, con formato condicional |
| `Documentacion` | Diccionario de datos: hoja, columna, tipo, descripción y ejemplo |
| `Pivot_Clan_Dia` | Resumen por clan y día |

### Indicadores (calculados con fórmulas)

| Indicador | Valor |
|-----------|-------|
| % de asistencia (presente + tarde) | 75,83 % |
| % de puntualidad (presentes entre quienes asistieron) | 73,63 % |
| Total de presentes / tardes / ausentes / excusas | 201 / 72 / 66 / 21 |
| KPI propio 1: % de ausencias + excusas | 24,2 % |
| KPI propio 2: excusas por cada ausencia | 31,82 % |
| Coders en seguimiento (tres o más ausencias) | 11 |

## Semana 2: dashboard en Looker Studio

Dos páginas:

1. **Dashboard General:** filtros por clan, día de la semana y período; tarjetas con los indicadores; asistencia por clan, asistencia por día de la semana, tendencia en el tiempo y tabla de detalle.
2. **Coders en Seguimiento:** los coders con tres o más ausencias.

### Hallazgo

La asistencia general es de 75,8 %, pero cae a 63,3 % los jueves, frente a 87,8 % los martes. En el tiempo, la asistencia tuvo su pico el 3 de noviembre (93,3 %) y su punto más bajo el 12 de noviembre (56,7 %, con 10 ausencias). Por clan, Loki tiene la mejor asistencia (77,5 %) pero la menor puntualidad (68,8 %), y Thor acumula más ausencias (27).

### Recomendación

Los jueves, enviar un recordatorio el día anterior y revisar si la sesión choca con otra actividad. Dar seguimiento prioritario a los 11 coders con tres o más ausencias, empezando por Thor, y trabajar la puntualidad con Loki. Medir de nuevo en dos semanas para ver si el jueves mejora.

Hay solo dos jueves en los datos, así que el 63,3 % depende mucho de la sesión del 12 de noviembre.

## Contenido del repositorio

```text
├── README.md
└── datos/
    ├── Riwi_Asistencia_BD_Loki.xlsx   # copia de la hoja de cálculo
    ├── Asistencias.csv                # 360 registros
    ├── Coders.csv                     # 30 coders
    └── Sesiones.csv                   # 12 sesiones
```

La hoja de cálculo y el dashboard viven en Google. Los archivos de `datos/` son una copia de respaldo y las fórmulas de la hoja se conservan en el `.xlsx`.
