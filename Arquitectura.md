Clean Architecture en cuatro módulos. Las dependencias apuntan hacia `:domain`.

```mermaid
flowchart TD
    app[":app<br/>Compose, ViewModels, navegación"] --> domain[":domain<br/>cálculos y casos de uso"]
    data[":data<br/>Room, DataStore, ML Kit"] --> domain
    widget[":widget<br/>Glance"] --> domain
    app -. arma el APK .-> data
    app -. arma el APK .-> widget
```

| Módulo | Contiene |
|---|---|
| `:domain` | Cálculos, escala, estados y casos de uso. Kotlin puro, sin Android |
| `:data` | Base de datos, ajustes y lectura de fotos. Implementa las interfaces de `:domain` |
| `:app` | Pantallas, ViewModels y navegación. Arma el APK y el grafo de Hilt |
| `:widget` | Widgets de la pantalla de inicio |

## Flujo de datos

```mermaid
sequenceDiagram
    participant P as Pantalla
    participant V as ViewModel
    participant C as Caso de uso
    participant R as Repositorio
    R-->>C: Flow con ciclos y cursos
    C-->>V: promedios y estado
    V-->>P: StateFlow
    P->>V: guardar una nota
    V->>R: escribe en Room
    Note over R,P: Room emite el cambio y todo se actualiza
```

Los promedios no se guardan: se calculan al mostrarlos.

## Tecnología

| Tema | Uso |
|---|---|
| UI | Jetpack Compose y Material 3, fuente Nunito |
| Widgets | Glance |
| Datos | Room y DataStore Preferences |
| Lectura de fotos | ML Kit con el modelo incluido en el APK |
| Inyección | Hilt |
| Pruebas | JUnit 4, Robolectric y `MigrationTestHelper` |

Decisiones de diseño en [PLAN.md](https://github.com/IkerASierraR/Promedios/blob/main/PLAN.md).
