## Fórmulas

```text
Promedio de unidad  = Σ (nota × % evaluación / 100)
Promedio del curso  = Σ (promedio de unidad × % unidad / 100)
Peso efectivo       = % unidad × % evaluación / 10 000
Nota necesaria      = (aprobatoria − aporte real − aporte supuesto) / peso efectivo
Promedio del ciclo  = promedio simple de los cursos con notas
```

Las evaluaciones pendientes cuentan como el mínimo de la escala: 0 en 0–20, 1 en 1–7.

## Precisión

- Las notas y porcentajes se guardan como enteros en milésimas y se operan con `BigDecimal`. No se usan decimales de coma flotante.
- El promedio se muestra con 2 decimales **sin redondear**: `10.499…` se ve como `10.49` y no aprueba con 10.5.
- La nota necesaria se redondea **hacia arriba**, para que sacarla te asegure aprobar.

## Ejemplo

Escala 0–20, aprobatoria 10.5.

| Unidad | Evaluación | Peso | Nota |
|---|---|---:|---:|
| Unidad 1 (40%) | Práctica | 40% | 14 |
| | Parcial | 60% | 11.5 |
| Unidad 2 (60%) | Proyecto | 50% | 16 |
| | Final | 50% | pendiente |

```text
Unidad 1 = 14 × 0.40 + 11.5 × 0.60 = 12.50
Unidad 2 = 16 × 0.50 + 0 × 0.50    =  8.00
Curso    = 12.50 × 0.40 + 8.00 × 0.60 = 9.80

Peso efectivo del Final = 0.60 × 0.50 = 0.30
Nota necesaria = (10.5 − 9.80) / 0.30 = 2.333… → 2.34
```

## Cómo se decide el estado

Se evalúa en este orden:

1. **Sin datos:** no hay ninguna nota.
2. **Aprobado:** con el mínimo en todo lo pendiente, llegas a la aprobatoria.
3. **Perdido:** con el máximo en todo lo pendiente, no llegas.
4. **En camino:** repitiendo en lo pendiente el promedio de lo ya calificado, llegas.
5. **En riesgo:** cualquier otro caso.

En el ejemplo, lo calificado promedia 14, así que el curso está *En camino*.

> [!NOTE]
> Solo cuentan las unidades registradas. Si sus porcentajes suman menos de 100%, un curso puede salir *Perdido* antes de tiempo. La app avisa cuando la suma no es 100%.

## Nota acumulada

En **Evolución**, el gráfico de un curso usa solo lo que ya tiene nota. Por eso puede ser mayor que el promedio del curso.
