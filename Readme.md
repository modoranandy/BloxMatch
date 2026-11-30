# 🎮 BloxMatch AI — Descubre juegos de Roblox que de verdad encajan contigo

## ¿De qué va este proyecto?
Si juegas a Roblox, seguro que te ha pasado: entras a la página principal y siempre te salen los mismos 15 juegos súper masivos llenos de anuncios y pases de pago, mientras que joyas indie con mecánicas brutales pasan totalmente desapercibidas.

**BloxMatch AI** nace justo para arreglar eso. Es una aplicación web donde tú eliges entre **3 y 8 juegos de Roblox que ya te gustan** (por ejemplo, mezclas *DOORS* con algún juego de exploración o supervivencia), y nuestra IA analiza sus mecánicas reales por debajo del capó para recomendarte un **Top-10 de experiencias nuevas** que comparten esa misma esencia, explicándote además *por qué* te las recomienda.

## ¿Cómo lo vamos a construir? (La magia por detrás)
Como Roblox no tiene un sistema de etiquetas limpias como Steam y las descripciones de los juegos suelen estar llenas de spam para engañar al buscador, hemos planteado el proyecto paso a paso:

1. **Caza y limpieza de datos (`etl/`):** En lugar de saturar la API de Roblox en tiempo real (que bloquea rápido con errores 429), nos montamos nuestro propio catálogo limpio offline. Resolvemos los IDs reales (`PlaceId` -> `UniverseId`), limpiamos el spam de las descripciones con expresiones regulares y sacamos **etiquetas latentes** leyendo los logros (*Badges*) y pases de cada juego.
2. **Laboratorio de Modelos ML (`ml_lab/`):** Tenemos una carpeta totalmente aparte para cacharrear y poner a prueba los algoritmos que estamos viendo en clase (**K-NN**, **Árboles de Decisión** y **Regresión Logística**). Aquí entrenamos, medimos métricas (`Accuracy`, `Precision`, `Recall`, `F1`) y comparamos qué tal clasifican los juegos antes de tocar nada de la web.
3. **Motor de Recomendación y Web (`backend/` + `frontend/`):** Vectorizamos los juegos limpios para que, cuando armes tu cesta de favoritos en la web, el sistema calcule tu perfil de gustos al instante (en milisegundos) y te devuelva recomendaciones reales sin sesgos comerciales.

## Estructura del repositorio
- `data/` -> Datasets en crudo y catálogo ya limpio y vectorizado.
- `etl/` -> Scripts de extracción de metadatos de Roblox y limpieza NLP.
- `ml_lab/` -> **Zona de pruebas independiente** para entrenar y comparar K-NN, Árboles de Decisión y Regresión Logística.
- `backend/` -> API en Python (FastAPI) que sirve las búsquedas y calcula las recomendaciones.
- `frontend/` -> Interfaz web con buscador instantáneo y cesta de selección múltiple.
- `docs/` -> Documentación técnica, diagramas y memoria del proyecto.