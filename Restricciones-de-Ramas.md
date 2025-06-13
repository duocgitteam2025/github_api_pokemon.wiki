

Este documento explica las reglas básicas para trabajar con ramas en nuestro proyecto, siguiendo el modelo GitFlow.

## 🌿 **Rama Principal (`main`)**
- ✅ **Merge permitido solo desde**: `release`, `hotfix`  
- 🚫 **Prohibido**: Trabajar directamente en esta rama  
- 🔒 **Protecciones**:  
  - Merge solo mediante Pull Request  
  - Requiere 1+ revisiones de colaboradores  
  - Todos los tests CI deben pasar  

## 🔄 **Rama de Desarrollo (`develop`)**  
- ✅ **Merge permitido desde**: `feature`, `release`  
- 🚫 **Prohibido**: Merge desde `hotfix`  
- 📌 **Se crea desde**: `main`  

## 🛠️ **Ramas de Feature (`feature/`)**
- ✅ **Se crean desde**: `develop`  
- ✅ **Merge a**: `develop`  
- 🚫 **Prohibido**: Merge directo a `main`, `release` o `hotfix`  

## 🚀 **Ramas de Release (`release/`)**
- ✅ **Se crean desde**: `develop`  
- ✅ **Merge a**: `main` y `develop`  
- 🚫 **Prohibido**: Merge desde `feature` o `hotfix`  

## 🚑 **Ramas de Hotfix (`hotfix/`)**
- ✅ **Se crean desde**: `main`  
- ✅ **Merge a**: `main`  
- 🚫 **Prohibido**: Crear desde `develop` o `release`  

---

### 📝 **Reglas Generales**  
1. Nunca hagas commit directamente en `main` o `develop`  
2. Usa nombres descriptivos para ramas:  
   - `feature/nueva-pantalla-login`  
   - `hotfix/correccion-api-pokemon`  
3. Siempre sincroniza tu rama local antes de crear PRs  

### 🔍 **Diagrama de Flujo**  
```mermaid
graph LR
  main --> develop
  develop --> feature
  feature --> develop
  develop --> release
  release --> main
  release --> develop
  main --> hotfix
  hotfix --> main