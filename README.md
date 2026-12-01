# Visitas y conversiones · Bootcamp Data Analyst · 2026

Proyecto de prácticas de **Git y GitHub**. Los datos son **100 % sintéticos**.

## Pregunta de negocio

¿Qué proporción de visitas termina en inscripción?

- **Grano del dato:** una fila por visita.
- **Numerador:** visitas que se convierten (`conversion = 1`).
- **Denominador:** todas las visitas observadas.
- **Indicador inicial:** tasa de conversión (3 de 8 = 37,5 %).

## Ejecutar

Desde esta carpeta, abre la terminal y ejecuta:

```bash
python analisis.py
```

No se requieren paquetes externos. El código utiliza la librería estándar de Python.

## Archivo de trabajo

- `analisis.py`: lee el CSV y calcula visitas, conversiones y tasa.
- `datos/visitas.csv`: registros **ficticios** de ejemplo.
- `.gitignore`: evita incluir ficheros locales/sensibles por accidente.

## Lista de participantes

Añade aquí tu nombre mediante una rama y una pull request.

## Preguntas para la revisión

1. ¿Es correcto el numerador y el denominador?
2. ¿Los datos permiten medir conversiones por persona o solo por visita?
3. ¿Qué archivos han cambiado en la pull request?

## Definición de KPI
Un KPI (Key Performance Indicator, o indicador clave de rendimiento / desempeño) es una métrica cuantificable que mide el progreso hacia un objetivo específico. Sirve para evaluar el rendimiento de una empresa, proyecto, equipo o estrategia y tomar decisiones basadas en datos.

## KPI: tasa de conversión
Tenemos que calcular la tasa de conversión de la siguiente manera:
Fórmula: tasa de conversión = visitas con conversión / total de visitas × 100

Revisión del proyecto: Ala Sushko
