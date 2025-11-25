# diagramas-
```mermaid
flowchart TD
    A[Inicio] --> B[Pedir cantidad de procesos]
    B --> C[Para cada proceso]
    C --> D[Solicitar tiempo de llegada]
    D --> E[Solicitar tiempo de ejecucion]
    E --> F[Pedir valor del quantum]
    F --> G[Colocar procesos en cola segun llegada]

    G --> H{Existen procesos sin terminar?}
    H -->|Si| I[Tomar primer proceso de la cola]

    I --> J{Rafaga restante > quantum?}

    J -->|Si| K[Ejecutar proceso por quantum]
    K --> L[Restante = restante - quantum]
    L --> M[Enviar proceso al final de la cola]
    M --> H

    J -->|No| N[Ejecutar proceso por lo que falta]
    N --> O[Restante = 0]
    O --> P[Calcular tiempos: espera y retorno]
    P --> H

    H -->|No| Q[Calcular promedios]
    Q --> R[Mostrar resultados]
    R --> S[Fin]

```
