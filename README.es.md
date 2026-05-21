# Variables Aleatorias y Distribuciones de Probabilidad

> Implementación de las funciones de distribución estilo R (FMP/FDP, FDA, cuantil, muestreo aleatorio) para tres distribuciones de probabilidad en Python usando scipy.stats — con visualizaciones de la forma de cada función.

---

## Problema

La inferencia estadística, las pruebas de hipótesis y el aprendizaje automático dependen de entender las distribuciones de probabilidad. Este proyecto construye la intuición para tres distribuciones fundamentales — Binomial, Normal y Uniforme — implementando las cuatro funciones de distribución centrales como envoltorios Python sobre `scipy.stats`, y luego graficándolas para hacer concretas sus formas y relaciones.

## Distribuciones Cubiertas

### Distribución Binomial

Modela el número de éxitos en `n` ensayos independientes, cada uno con probabilidad `p` de éxito.

| Función | Qué calcula | Ejemplo: Binomial(10, 0.2) |
|---|---|---|
| `dbinom(x, size, prob)` | FMP — P(X = x) | P(X = 2) = **30,2%** |
| `pbinom(q, size, prob)` | FDA — P(X ≤ q) | P(X ≤ 2) = **67,8%** |
| `qbinom(p, size, prob)` | Cuantil — menor x tal que P(X ≤ x) ≥ p | Percentil 90 = **4** |
| `rbinom(n, size, prob)` | Muestras aleatorias | 2.000 extracciones de Binomial(10, 0.2) |

### Distribución Normal

La campana de Gauss — la distribución más importante en estadística.

| Función | Qué calcula |
|---|---|
| `dnormal(x)` | FDP — densidad de probabilidad en x |
| `pnormal(q)` | FDA — área bajo la curva hasta q |
| `qnormal(p)` | Cuantil — el valor en el percentil p |

Graficada sobre `x ∈ [−5, 5]` para mostrar la forma de campana simétrica (FMP), la FDA en forma de S y la S inversa de la función cuantil.

### Distribución Uniforme

Todos los valores en `[0, 1]` igualmente probables — una FDP plana y una FDA lineal.

| Función | Qué calcula |
|---|---|
| `dunif(x)` | FDP — densidad constante (= 1) en [0, 1] |
| `punif(q)` | FDA — lineal de 0 a 1 |
| `qunif(p)` | Cuantil — función identidad en [0, 1] |

## Conclusiones Clave

- **Los cuatro tipos de función son consistentes** entre distribuciones: d (densidad/masa) → p (acumulada) → q (FDA inversa) → r (aleatoria). Una vez que conoces una distribución, la misma interfaz aplica a todas las demás.
- **P(X=2) ≠ P(X≤2):** Para Binomial(10, 0.2), la probabilidad de *exactamente* 2 éxitos es del 30,2%, pero la probabilidad de *como máximo* 2 éxitos es del 67,8% — una distinción fundamental entre FMP y FDA.
- **La uniforme es la referencia base:** Su FDP plana y su FDA lineal ofrecen la referencia visual más clara para entender cómo otras distribuciones se desvían de la aleatoriedad uniforme.

## Stack Tecnológico

`Python` · `scipy.stats` · `NumPy` · `Matplotlib`

## Ejecutar Localmente

```bash
git clone https://github.com/matthewkane-ml/RandomVariables_MTK.git
cd RandomVariables_MTK
pip install -r requirements.txt
jupyter notebook notebook/problems.ipynb
```

Las soluciones están en `notebook/solutions.ipynb`.

## Próximos Pasos

- Añadir la **distribución de Poisson** (modela eventos raros — número de llegadas por unidad de tiempo) para completar las distribuciones discretas comunes
- Añadir la **distribución exponencial** como complemento de Poisson (el tiempo *entre* eventos sigue una exponencial)
- Construir un widget interactivo con `ipywidgets` para deslizar parámetros (`n`, `p`, `μ`, `σ`) en tiempo real y ver cómo cambian las formas de las distribuciones

---

**Autor:** Matthew Kane — [LinkedIn](https://www.linkedin.com/in/thomas-k-392094410/) · [Portafolio GitHub](https://github.com/matthewkane-ml)
