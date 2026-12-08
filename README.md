# Analisis-Psicometrico-Big-Five
Laboratorio psicométrico en torno al archivo bfi del paquete psych de R, correspondiente a un modelo Bif Five de personalidad.
# PRUEBAS PSICOMÉTRICAS EN MODELO BIG FIVE DE LA PERSONALIDAD

Laboratorio psicométrico al conjunto de datos bfi del paquete psych de R, compuesto por 2.800 participantes, 25 ítems de personalidad y variables sociodemográficas.

El objetivo es explorar las relaciones entre variables, estudiar diferencias entre grupos y evaluar las propiedades psicométricas del instrumento a partir de sus cinco dimensiones: Amabilidad, Responsabilidad, Sociabilidad, Neuroticismo y Apertura.

## 1. Análisis realizados

-Exploración de datos (EDA)

-Covarianzas y correlaciones

-Regresión lineal

-ANOVA para comparación de grupos educativos

-Análisis Factorial Exploratorio (AFE)

-Funcionamiento Diferencial del Ítem (DIF) a partir del sexo

## 2. Principales KPIs e Insights

| Análisis | Resultados destacados |
|---|---|
| Correlaciones | r = 0,707 (N2-N1) / r = -0,514 (E4-E2) |
| Regresión simple | R² = 0,500 (ítems N2 → N1) |
| Regresión múltiple | R² = 0,231 (predicción de N4) |
| ANOVA de Welch | F(4; 775,62) = 4,457; p = 0,0014 |
| Tamaño del efecto ANOVA | η² = 0,0069 |
| Fiabilidad | α de Cronbach entre 0,674 y 0,840 |
| Adecuación factorial | KMO = 0,85 |
| Análisis paralelo | 5 factores sugeridos |
| Ajuste residual AFE | RMSR = 0,031 |
| DIF (Regresión Logística Ordinal) | 4/5 ítems identificados por χ²; 0/5 con DIF según R² de McFadden |
| Magnitud del DIF en N3 | ΔR² de McFadden = 0,0016–0,0019 (<< 0,02) |

### Insights relevantes:

-Los ítems relacionados con irritabilidad y enfado presentan una asociación positiva elevada (N2-N1).

-Se identifican diferencias en los niveles de tristeza según el nivel educativo, aunque con un tamaño del efecto reducido.

-El análisis paralelo respalda la estructura original de cinco factores del modelo Big Five.

-El análisis DIF identifica indicios estadísticos de funcionamiento diferencial en determinados ítems, pero no evidencia de un efecto de magnitud relevante en el ítem N3 tras aplicar el criterio de R² de McFadden.

## 3. Archivos del proyecto

Pruebas_psicométricas_bfi.Rmd: código fuente y desarrollo del análisis.

Pruebas_psicométricas_bfi.pdf: documento científico renderizado con procedimientos, resultados y conclusiones.

## 4. Fuente de datos

Conjunto de datos bfi, incluido en el paquete psych, procedente del proyecto Synthetic Aperture Personality Assessment (SAPA).
