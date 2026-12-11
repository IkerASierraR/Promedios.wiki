## Reportar un error

Abre un [issue](https://github.com/IkerASierraR/Promedios/issues/new/choose) con:

- versión de la app (está en **Ajustes → Acerca de**) y de Android;
- los pasos para repetirlo;
- qué esperabas y qué pasó.

Usa notas inventadas en las capturas.

## Proponer un cambio

1. Crea una rama desde `main`.
2. Haz cambios pequeños, con un commit por idea.
3. Ejecuta `./gradlew check`.
4. Abre un pull request y explica qué cambia y cómo lo probaste.

## Estilo de commits

```text
feat(curso): agregar papelera
fix(widget): mostrar el promedio sin ciclo activo
docs: actualizar la guía de instalación
```

## Reglas del proyecto

- `:domain` no depende de Android.
- Los cálculos de notas usan `BigDecimal`, nunca `Double`.
- Todo cambio del esquema lleva su migración y su prueba.
- La app no pide permiso de internet.
- El estado se muestra con ícono y texto, no solo con color.
