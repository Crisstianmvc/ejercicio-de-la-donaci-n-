Ejercicio: Distribución de Donación Anual

Este repositorio contiene la solución al problema de asignación de fondos para la institución benéfica.

Una institución recibe una donación anual de Europa y la reparte según el monto:
- **Menor a $10,000:** 35% Centro de Salud, 65% Comedor de niños.
- **$10,000 o más:** 30% Centro de Salud, 60% Comedor de niños, 10% Bolsa de valores.

## Diagrama de Flujo

```mermaid
graph TD
    A([Inicio]) --> B[/Leer monto_donacion/]
    B --> C{¿monto_donacion < 10000?}
    
    %% Camino Menor a 10000
    C -- Sí --> D[salud = monto * 0.35]
    D --> E[comedor = monto * 0.65]
    E --> F[bolsa = 0]
    
    %% Camino Mayor o igual a 10000
    C -- No --> G[salud = monto * 0.30]
    G --> H[comedor = monto * 0.60]
    H --> I[bolsa = monto * 0.10]
    
    %% Unión y Fin
    F --> J[/Mostrar resultados/]
    I --> J
    J --> K([Fin])
