

## 📌 Estructura Básica de Ramas

### 🏷️ **Ramas Principales**
| Rama       | Descripción                                                                 |
|------------|-----------------------------------------------------------------------------|
| `main`     | Versión estable en producción (solo recibe merges de releases/hotfixes)     |
| `develop`  | Integración continua para features (base del desarrollo diario)              |

### 🌱 **Ramas de Soporte**
| Tipo        | Origen    | Destino               | Cuando usar                              |
|-------------|-----------|-----------------------|------------------------------------------|
| `feature/`  | develop   | develop               | Nuevas funcionalidades                   |
| `release/` | develop   | main + develop        | Preparar nueva versión                   |
| `hotfix/`  | main      | main                  | Corregir errores críticos en producción  |

## 🔄 Flujo Visual
```mermaid
graph LR
    A[main] --> B[develop]
    B --> C[feature/]
    C --> B
    B --> D[release/]
    D --> A
    D --> B
    A --> E[hotfix/]
    E --> A