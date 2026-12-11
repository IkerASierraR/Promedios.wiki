SQLite con Room, en `promedio.db`. Versión actual del esquema: **2**.

```mermaid
erDiagram
    ciclo ||--o{ curso : tiene
    curso ||--o{ unidad : tiene
    unidad ||--o{ evaluacion : tiene
    ciclo {
        long id PK
        string nombre
        boolean activo
        long creadoEn
    }
    curso {
        long id PK
        long cicloId FK
        string nombre
        int orden
    }
    unidad {
        long id PK
        long cursoId FK
        string nombre
        long porcentajeMil
        int orden
        long eliminadoEn
    }
    evaluacion {
        long id PK
        long unidadId FK
        string nombre
        long porcentajeMil
        long notaMil
        int orden
        long eliminadoEn
    }
```

- Los campos terminados en `Mil` están en milésimas: `14.5` se guarda como `14500`.
- `notaMil` vacío significa pendiente.
- `eliminadoEn` con fecha significa que está en la papelera.

La escala, la nota aprobatoria y el tema se guardan aparte, en DataStore.

## Migraciones

| De | A | Cambio |
|---:|---:|---|
| 1 | 2 | Agrega `eliminadoEn` a `unidad` y `evaluacion` para la papelera |

Para cambiar el esquema:

1. Sube `VERSION` en `AppDatabase`.
2. Escribe la `Migration` en `Migraciones.kt` y agrégala a la lista.
3. Compila para generar el JSON en [`schemas/`](https://github.com/IkerASierraR/Promedios/tree/main/schemas) y súbelo con el cambio.
4. Agrega su prueba.

No se usa `fallbackToDestructiveMigration`: borraría las notas.
