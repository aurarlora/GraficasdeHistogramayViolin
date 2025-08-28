# Análisis exploratorio de niveles piezométricos

Este repositorio contiene scripts en **Python** para la exploración y visualización de datos piezométricos históricos de pozos en el acuífero de estudio.

---

## 📂 Contenido
- **Histograma global** → Visualiza la distribución de todos los valores de nivel piezométrico disponibles en la serie histórica.
- **Diagrama de violín por año** → Compara la distribución de los valores entre los distintos años con información válida.

---

## 📊 Histogramas
El script genera un **histograma único** a partir de todas las mediciones válidas:
- Se concatenan los valores de cada año disponible.
- Se eliminan los **NaN** y los **ceros** (tratados como ausencia de datos).
- El histograma muestra la **frecuencia de profundidades** piezométricas registradas.

## 🎻 Diagramas de violín
El script construye diagramas de violín para cada año con al menos un registro:
- Cada violín muestra la **densidad y variabilidad** de los valores piezométricos en ese año.
- Se incluyen **mediana** y **cuartiles**.
- Útil para comparar la **heterogeneidad interanual**.

