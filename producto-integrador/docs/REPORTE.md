# PackOptima — Sistema Comparativo de Asignación de Recursos (Mochila 0/1)

## Producto Integrador Semestral · Análisis de Algoritmos · Semestre 2026-2

| Campo | Valor |
|---|---|
| **Materia** | Análisis de Algoritmos (Ingeniería en Sistemas Computacionales) |
| **Institución** | Universidad Autónoma de Tamaulipas |
| **Semestre** | Segundo semestre 2026 |
| **Profesor(es)** | Muñoz Quintero Dante Adolfo |
| **Integrantes** | Montoya Luna Victor Jonathan (Líder Modelado y Análisis) · De la Vega Francisco Alejandro (Implementación) · Del Angel Enriquez Oscar (Optimización y Agente) · Rodriguez Monroy Julio Armando (Experimentación y Sostenibilidad) |
| **Problemática Elegida** | Opción B — Asignación de recursos limitados a un conjunto de tareas o paquetes (Mochila 0/1) |
| **Repositorio** | [https://github.com/organizacion-o-equipo/producto-integrador] |
| **Fecha** | Noviembre 2026 |

---

## Tabla de Contenidos

1. [Introducción y Contexto del Problema](#sección-1--introducción-y-contexto-del-problema)
2. [Modelado Formal de la Problemática (Opción B)](#sección-2--modelado-formal-de-la-problemática-opción-b)
   - 2.1 Definición de entradas, salidas y restricciones
   - 2.2 Función objetivo
   - 2.3 Estructuras de datos seleccionadas
3. [Estrategias Algorítmicas y Análisis Teórico](#sección-3--estrategias-algorítmicas-y-análisis-teórico)
   - 3.1 Estrategia Base: Fuerza Bruta (Generación Exhaustiva por Máscara de Bits)
   - 3.2 Estrategia Unidad 2: Backtracking con Poda por Cota Superior (*Branch & Bound*)
   - 3.3 Estrategia Unidad 3: Programación Dinámica (Mochila 0/1) y Estrategia Extra Opcional: Voraz
   - 3.4 Tabla comparativa de complejidad teórica
4. [Implementación y Optimización](#sección-4--implementación-y-optimización)
   - 4.1 Estructura del proyecto y reproducibilidad
   - 4.2 Código fuente de las estrategias principales
   - 4.3 Optimización aplicada (Comparativa Antes vs. Después)
5. [Módulo de Agente Basado en Reglas (Obligatorio)](#sección-5--módulo-de-agente-basado-en-reglas-obligatorio)
   - 5.1 Arquitectura y base de reglas explícitas
   - 5.2 Pruebas de validación (Normal, Velocidad, Límite, Sin Candidatas e Inválidas)
6. [Evaluación Experimental y Escalabilidad](#sección-6--evaluación-experimental-y-escalabilidad)
   - 6.1 Diseño del experimento y entorno de pruebas
   - 6.2 Resultados de tiempo de ejecución, memoria y calidad de solución
   - 6.3 Gráficas de escalabilidad
7. [Sostenibilidad Computacional (Green Algorithms)](#sección-7--sostenibilidad-computacional-green-algorithms)
   - 7.1 Medición real de emisiones con CodeCarbon
   - 7.2 Estimación teórica simplificada (Proxy de operaciones)
   - 7.3 Reflexión crítica sobre eficiencia energética
8. [Módulo de IA Generativa (Opcional / Crédito Extra)](#sección-8--módulo-de-ia-generativa-opcional--crédito-extra)
9. [Limitaciones, Ética Algorítmica y Conclusiones](#sección-9--limitaciones-ética-algorítmica-y-conclusiones)
   - 9.1 Limitaciones encontradas y ética algorítmica
   - 9.2 Conclusiones individuales
10. [Referencias](#sección-10--referencias)
11. [Anexo — Orden de Exposición Oral](#anexo--guía-de-orden-para-la-exposición-oral-15-min)

---

## Sección 1 — Introducción y Contexto del Problema

La asignación óptima de recursos limitados es un problema clásico y ubicuo en ingeniería, logística y cómputo en la nube: desde decidir qué paquetes cargar en un vehículo con límite de peso, hasta seleccionar qué tareas o proyectos ejecutar bajo un presupuesto fijo. En su formulación discreta conocida como **problema de la mochila 0/1** (*0/1 Knapsack Problem*), cada elemento debe tomarse completo o descartarse. Dado que el espacio de combinaciones posibles crece exponencialmente como $2^n$, las soluciones ingenuas se vuelven computacionalmente intratables a partir de pocas decenas de elementos.

El presente proyecto implementa un sistema comparativo desarrollado en **Java 21** (núcleo algorítmico, instrumentación de tiempo/memoria y agente basado en reglas) complementado con **Python 3.13** (`matplotlib`, `pandas` y `codecarbon`) para el análisis de escalabilidad, estimación teórica de trabajo y evaluación de sostenibilidad computacional. El sistema permite medir y contrastar en condiciones reproducibles (semilla aleatoria fija `42`) el compromiso (*trade-off*) entre **tiempo de ejecución**, **consumo de memoria**, **calidad de solución** y **huella energética/emisiones de $\text{CO}_2\text{e}$**.

Para cubrir íntegramente las Unidades 2, 3 y 4 del curso, se implementan cuatro estrategias: un algoritmo base de **Fuerza Bruta**, **Backtracking con poda por cota superior** (junto con su versión inicial sin poda para documentar la optimización antes/después), **Programación Dinámica** (mochila 0/1 exacta con reconstrucción de solución) y, como mérito adicional opcional, una **Heurística Voraz por razón valor/peso** para contrastar velocidad contra pérdida de optimalidad. Sobre las métricas reales producidas por estas estrategias opera un **Agente Basado en Reglas** completamente determinista y sin dependencia de servicios externos.

El resto de este documento se organiza siguiendo el rigor metodológico de la asignatura: la Sección 2 formaliza matemáticamente el problema y justifica sus estructuras de datos; la Sección 3 presenta los pseudocódigos y demostraciones de complejidad; la Sección 4 detalla la arquitectura reproducible y la optimización aplicada; la Sección 5 documenta el agente basado en reglas y sus pruebas; las Secciones 6 y 7 analizan la escalabilidad experimental y la sostenibilidad bajo los principios de *Green Algorithms*; finalmente, las Secciones 8 a 10 cubren el módulo opcional de IA, limitaciones, ética algorítmica, conclusiones del equipo y referencias.

---

## Sección 2 — Modelado Formal de la Problemática [Opción B]

### 2.1 Definición de entradas, salidas y restricciones

El problema de asignación de recursos limitados (Mochila 0/1) se modela formalmente mediante una instancia $I = (n, w, v, W)$, donde:

- **Entradas:**
  - $n \in \mathbb{Z}^+$ ($n \ge 1$): número de paquetes o tareas candidatas, indexadas en $\{0, 1, \dots, n-1\}$.
  - $w = (w_0, w_1, \dots, w_{n-1}) \in (\mathbb{Z}^+)^n$: vector de pesos o consumos de recurso, con $w_i > 0$ para todo $i \in \{0, \dots, n-1\}$.
  - $v = (v_0, v_1, \dots, v_{n-1}) \in \mathbb{Z}_{\ge 0}^n$: vector de valores o utilidades asociadas a cada elemento, con $v_i \ge 0$.
  - $W \in \mathbb{Z}_{\ge 0}$: capacidad máxima disponible del recurso (vehículo o mochila).

- **Salidas:**
  - Un vector de decisión binario $x = (x_0, x_1, \dots, x_{n-1}) \in \{0, 1\}^n$ (representado como `boolean[] seleccion`), donde $x_i = 1$ indica que el paquete $i$ es seleccionado y $x_i = 0$ que es descartado.
  - El valor total acumulado $V(x) = \sum_{i=0}^{n-1} v_i x_i$ y el peso total consumido $P(x) = \sum_{i=0}^{n-1} w_i x_i$.

- **Restricciones:**
  1. **Restricción de capacidad:** $\sum_{i=0}^{n-1} w_i x_i \le W$.
  2. **Restricción de binariedad (0/1):** $x_i \in \{0, 1\}\;\forall i \in \{0, \dots, n-1\}$ (no se permite fraccionar paquetes ni seleccionar el mismo paquete más de una vez).
  3. **Integridad de entrada (validada en `Instancia`):** $w \neq \text{null}$, $v \neq \text{null}$, $|w| = |v| = n \ge 1$, $W \ge 0$, $w_i > 0$ y $v_i \ge 0$. Cualquier violación se rechaza con `IllegalArgumentException`.

### 2.2 Función objetivo

El objetivo del sistema es encontrar un vector factible $x^* \in \mathcal{F}$ que maximice el valor total asignado:

$$\max_{x \in \{0,1\}^n} V(x) = \sum_{i=0}^{n-1} v_i x_i \qquad \text{sujeto a} \qquad \sum_{i=0}^{n-1} w_i x_i \le W$$

donde $\mathcal{F} = \left\{ x \in \{0,1\}^n \;\middle|\; \sum_{i=0}^{n-1} w_i x_i \le W \right\}$ denota el conjunto de todas las asignaciones factibles.

### 2.3 Estructuras de datos seleccionadas

| Componente | Estructura Elegida | Justificación Técnica y Complejidad de Acceso |
|---|---|---|
| **Representación de la instancia** | Arreglos primitivos `int[] pesos`, `int[] valores` | Almacenamiento contiguo en memoria sin sobrecarga de *boxing* de objetos (`Integer`). Permite acceso indexado en $O(1)$ y aprovecha la localidad espacial de caché. |
| **Generación de subconjuntos (Fuerza Bruta)** | Entero de 64 bits `long mask` como máscara de bits | Representa cada uno de los $2^n$ subconjuntos en 8 bytes fijos ($O(1)$ espacio auxiliar), evitando crear $2^n$ arreglos o colecciones en el *heap* de la JVM. |
| **Estado de exploración (Backtracking)** | Arreglos `boolean[] actual` y `boolean[] mejorSel` | Permite marcar y desmarcar decisiones en el árbol recursivo en tiempo $O(1)$ (*in-place*) y copiar únicamente cuando se mejora el óptimo actual en $O(n)$. |
| **Ordenamiento por densidad (Backtracking con poda y Voraz)** | Arreglo de índices `Integer[] orden` + arreglos reordenados `int[] w, v, idx` | Ordena por razón $v_i / w_i$ descendente usando multiplicación cruzada entera `Long.compare((long) v[b]*w[a], (long) v[a]*w[b])` en $O(n \log n)$, eliminando errores de punto flotante. |
| **Tabla de subproblemas (Programación Dinámica)** | Matriz bidimensional `int[][] dp` de $(n+1) \times (W+1)$ | Almacena la solución óptima de cada subproblema `(i, c)` con lectura/escritura en $O(1)$ y permite reconstruir el vector binario exacto $x^*$ hacia atrás en $O(n)$. |

---

## Sección 3 — Estrategias Algorítmicas y Análisis Teórico

### 3.1 Estrategia Base: Fuerza Bruta (Generación Exhaustiva por Máscara de Bits)

Evalúa de manera exhaustiva todos los $2^n$ subconjuntos posibles mediante un contador binario `mask` desde $0$ hasta $2^n - 1$. Por cada máscara suma los pesos y valores de los bits encendidos; si el peso acumulado no excede $W$ y el valor supera el mejor conocido, actualiza la mejor máscara. Por seguridad computacional, se establece una cota operativa `LIMITE_N = 25` ($2^{25} = 33{,}554{,}432$ subconjuntos).

**Pseudocódigo — Fuerza Bruta:**

```text
ALGORITMO MochilaFuerzaBruta(pesos, valores, n, W)
ENTRADA: arreglos pesos[0..n-1], valores[0..n-1], entero n, capacidad W
SALIDA:  vector binario seleccion[0..n-1], mejorValor, pesoTotal

1.  mejorValor <- 0
2.  mejorMask  <- 0
3.  PARA mask <- 0 HASTA (2^n - 1) HACER
4.      pesoActual  <- 0
5.      valorActual <- 0
6.      PARA i <- 0 HASTA n - 1 HACER
7.          SI el bit i de mask es 1 ENTONCES
8.              pesoActual  <- pesoActual + pesos[i]
9.              valorActual <- valorActual + valores[i]
10.         FIN SI
11.     FIN PARA
12.     SI pesoActual <= W Y valorActual > mejorValor ENTONCES
13.         mejorValor <- valorActual
14.         mejorMask  <- mask
15.     FIN SI
16. FIN PARA
17. Reconstruir seleccion[0..n-1] a partir de los bits de mejorMask
18. RETORNAR (seleccion, mejorValor, pesoTotal)
```

- **Análisis Temporal:** El ciclo externo ejecuta exactamente $2^n$ iteraciones (línea 3). En cada iteración, el ciclo interno recorre los $n$ elementos (línea 6) realizando trabajo constante $O(1)$ por bit. La reconstrucción final toma $O(n)$. Por lo tanto, en mejor caso, caso promedio y peor caso:
  $$T(n) = \sum_{mask=0}^{2^n - 1} c \cdot n + O(n) = \Theta(n \cdot 2^n)$$
- **Análisis Espacial:** El ciclo principal solo mantiene variables escalares (`mask`, `mejorMask`, `pesoActual`, `valorActual`) en espacio auxiliar $O(1)$, más el vector de salida `seleccion` de tamaño $n$, dando espacio total $S(n) = O(n)$.

---

### 3.2 Estrategia Unidad 2: Backtracking con Poda por Cota Superior (*Branch & Bound*)

Explora el árbol binario de decisiones (tomar o no tomar cada objeto) aplicando dos mejoras decisivas respecto al backtracking ingenuo (`BacktrackingSimple`, que únicamente verifica factibilidad de peso):

1. **Ordenamiento previo por razón $v_i / w_i$ descendente:** garantiza que la primera rama completamente explorada (tomar primero los objetos más densos) produzca de inmediato una cota inferior de alta calidad (equivalente a la solución voraz).
2. **Poda por cota superior fraccionaria:** en cada nodo $(k, \text{peso}, \text{valor})$, se calcula cuánto valor máximo adicional podría obtenerse llenando la capacidad restante $W - \text{peso}$ con los objetos $k \dots n-1$ permitiendo fraccionar el último objeto (relajación lineal de la mochila). Como todos los valores son enteros, el óptimo entero alcanzable en ese subárbol no puede superar $\lfloor \text{valor} + \text{cota}(k, W - \text{peso}) \rfloor$. Si dicha cota es $\le \text{mejor}$, toda la rama se descarta de inmediato sin perder optimalidad.

**Pseudocódigo — Backtracking con Poda:**

```text
FUNCION CotaFraccionaria(k, restante, w, v, n)
1.  suma <- 0.0
2.  PARA j <- k HASTA n - 1 HACER
3.      SI w[j] <= restante ENTONCES
4.          restante <- restante - w[j]
5.          suma <- suma + v[j]
6.      SINO
7.          suma <- suma + (v[j] * restante) / w[j]
8.          ROMPER
9.      FIN SI
10. FIN PARA
11. RETORNAR PISO(suma)

ALGORITMO MochilaBacktrackingPoda(pesos, valores, n, W)
ENTRADA: arreglos pesos, valores, n, capacidad W
SALIDA:  vector binario seleccion, mejorValor

1.  Ordenar índices idx[0..n-1] por valores[i]/pesos[i] descendente
2.  Construir w[k] <- pesos[idx[k]], v[k] <- valores[idx[k]]
3.  mejor <- 0; actual[0..n-1] <- falso; mejorSel[0..n-1] <- falso
4.  LLAMAR BT(0, 0, 0)
5.  Mapear mejorSel a índices originales usando idx
6.  RETORNAR (seleccion, mejor)

PROCEDIMIENTO BT(k, peso, valor)
1.  SI tiempoExcedido ENTONCES RETORNAR
2.  SI valor > mejor ENTONCES
3.      mejor <- valor
4.      mejorSel <- copiar(actual)
5.  FIN SI
6.  SI k == n ENTONCES RETORNAR
7.  SI valor + CotaFraccionaria(k, W - peso, w, v, n) <= mejor ENTONCES
8.      RETORNAR                                     // PODA DE SUBÁRBOL
9.  FIN SI
10. SI peso + w[k] <= W ENTONCES                   // rama "tomar"
11.     actual[k] <- verdadero
12.     BT(k + 1, peso + w[k], valor + v[k])
13.     actual[k] <- falso
14. FIN SI
15. BT(k + 1, peso, valor)                         // rama "no tomar"
```

- **Análisis Temporal:**
  - *Preprocesamiento:* el ordenamiento toma $O(n \log n)$.
  - *Peor caso:* cuando la cota fraccionaria es muy holgada y no logra podar (como en instancias fuertemente correlacionadas), el árbol binario puede visitar hasta $O(2^n)$ nodos. Dado que `CotaFraccionaria` recorre hasta $O(n)$ objetos restantes por nodo, la cota estricta de la implementación es $O(n \cdot 2^n)$ (en la literatura de *Branch & Bound* se cita $O(2^n)$ en términos de nodos visitados).
  - *Mejor caso y comportamiento práctico:* si la primera rama ya alcanza el óptimo y todas las ramas alternativas se podan inmediatamente, se visitan $O(n)$ nodos; como `CotaFraccionaria` cuesta hasta $O(n)$ por nodo en esta implementación, el mejor caso real es $O(n^2)$ (en lugar de $O(n \log n)$ si se usaran sumas prefijas con búsqueda binaria). En instancias aleatorias el número de nodos visitados crece casi linealmente en la práctica (ver Sección 6).
- **Análisis Espacial:** La profundidad máxima de la pila de recursión es $n$, y los arreglos `orden`, `idx`, `w`, `v`, `actual` y `mejorSel` ocupan cada uno $O(n)$. Por tanto, $S(n) = O(n)$.

---

### 3.3 Estrategia Unidad 3: Programación Dinámica (Mochila 0/1) y Estrategia Extra Opcional: Voraz

#### A) Programación Dinámica (Estrategia Obligatoria Unidad 3)

Aprovecha la **subestructura óptima** y los **subproblemas superpuestos** de la mochila 0/1. Sea $dp[i][c]$ el máximo valor alcanzable considerando los primeros $i$ objetos con capacidad $c \in \{0, \dots, W\}$. La relación de recurrencia es:

$$dp[i][c] = \begin{cases} 0 & \text{si } i = 0 \text{ o } c = 0 \\ dp[i-1][c] & \text{si } w_{i-1} > c \\ \max\big(dp[i-1][c],\; dp[i-1][c - w_{i-1}] + v_{i-1}\big) & \text{si } w_{i-1} \le c \end{cases}$$

**Pseudocódigo — Programación Dinámica:**

```text
ALGORITMO MochilaProgramacionDinamica(pesos, valores, n, W)
ENTRADA: arreglos pesos[0..n-1], valores[0..n-1], n, capacidad W
SALIDA:  vector binario seleccion[0..n-1], valorOptimo

1.  Crear matriz dp[0..n][0..W] inicializada en 0
2.  PARA i <- 1 HASTA n HACER
3.      wi <- pesos[i - 1]
4.      vi <- valores[i - 1]
5.      PARA c <- 0 HASTA W HACER
6.          dp[i][c] <- dp[i - 1][c]
7.          SI c >= wi Y dp[i - 1][c - wi] + vi > dp[i][c] ENTONCES
8.              dp[i][c] <- dp[i - 1][c - wi] + vi
9.          FIN SI
10.     FIN PARA
11. FIN PARA
12. // Reconstrucción hacia atrás del vector binario óptimo
13. c <- W; seleccion[0..n-1] <- falso
14. PARA i <- n HASTA 1 PASO -1 HACER
15.     SI dp[i][c] != dp[i - 1][c] ENTONCES
16.         seleccion[i - 1] <- verdadero
17.         c <- c - pesos[i - 1]
18.     FIN SI
19. FIN PARA
20. RETORNAR (seleccion, dp[n][W])
```

- **Análisis Temporal:** Los dos ciclos anidados (líneas 2 y 5) evalúan exactamente $n \cdot (W + 1)$ celdas con costo $O(1)$ por celda, y la reconstrucción (línea 14) toma $\Theta(n)$. Por tanto, en todos los casos:
  $$T(n, W) = \Theta(n \cdot W)$$
  Esta complejidad es **pseudo-polinomial**, ya que es polinomial en el *valor numérico* de $W$, pero exponencial respecto al número de bits $\log_2 W$ necesarios para representar $W$.
- **Análisis Espacial:** La tabla completa `dp` requiere $(n+1)(W+1)$ enteros de 4 bytes, es decir, $S(n, W) = \Theta(n \cdot W)$ (más $O(n)$ para `seleccion`). Si solo se requiriera el valor escalar sin reconstruir los objetos elegidos, podría reducirse a $O(W)$ usando un arreglo unidimensional.

#### B) Heurística Voraz por Valor/Peso (Estrategia Extra Opcional)

Ordena los objetos de mayor a menor densidad $v_i / w_i$ y agrega cada objeto que quepa en la capacidad restante en una sola pasada.

**Pseudocódigo — Heurística Voraz:**

```text
ALGORITMO MochilaVoraz(pesos, valores, n, W)
ENTRADA: arreglos pesos[0..n-1], valores[0..n-1], n, capacidad W
SALIDA:  vector binario seleccion[0..n-1], valorTotal

1.  Ordenar índices orden[0..n-1] por valores[i]/pesos[i] descendente
2.  restante <- W; valorTotal <- 0; seleccion[0..n-1] <- falso
3.  PARA CADA i EN orden HACER
4.      SI pesos[i] <= restante ENTONCES
5.          seleccion[i] <- verdadero
6.          restante <- restante - pesos[i]
7.          valorTotal <- valorTotal + valores[i]
8.      FIN SI
9.  FIN PARA
10. RETORNAR (seleccion, valorTotal)
```

- **Análisis Temporal:** El ordenamiento `Arrays.sort` (TimSort) cuesta $O(n \log n)$ y el recorrido lineal cuesta $O(n)$, dando $T(n) = O(n \log n)$.
- **Análisis Espacial:** El arreglo `orden` y el vector `seleccion` ocupan $S(n) = O(n)$.
- **No garantía de óptimo (contraejemplo verificado en `Tests.java`):** con $w = [10, 20, 30]$, $v = [60, 100, 120]$ y $W = 50$, las razones son $[6.0, 5.0, 4.0]$. Voraz selecciona los objetos $0$ y $1$ ($P=30$, $V=160$), mientras que el óptimo global selecciona los objetos $1$ y $2$ ($P=50$, $V=220$, calidad voraz $= 72.7\%$).

---

### 3.4 Tabla comparativa de complejidad teórica

| Estrategia | Paradigma | Mejor caso | Caso promedio | Peor caso | Espacio auxiliar | Espacio total | ¿Garantiza Óptimo Global? |
|---|---|---|---|---|---|---|---|
| **Fuerza Bruta** | Búsqueda exhaustiva (Base) | $\Theta(n \cdot 2^n)$ | $\Theta(n \cdot 2^n)$ | $\Theta(n \cdot 2^n)$ | $O(1)$ | $O(n)$ | Sí *(solo viable para $n \le 25$)* |
| **Backtracking sin poda** | Exploración DFS *(v1.0)* | $O(2^n)$ | $O(2^n)$ | $O(2^n)$ | $O(n)$ | $O(n)$ | Sí *(si no excede timeout)* |
| **Backtracking con poda** | Branch & Bound (Unidad 2) | $O(n^2)$ *(por costo de `cota`)* | Empíricamente subcuadrático en aleatorios | $O(n \cdot 2^n)$ *(nodos: $O(2^n)$)* | $O(n)$ | $O(n)$ | Sí *(si termina completo)* |
| **Programación Dinámica** | Programación Dinámica (Unidad 3) | $\Theta(n \cdot W)$ | $\Theta(n \cdot W)$ | $\Theta(n \cdot W)$ | $\Theta(n \cdot W)$ | $\Theta(n \cdot W) + O(n)$ | Sí *(exacto pseudo-polinomial)* |
| **Voraz (Valor/Peso)** | Heurística Voraz *(Extra opcional)* | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | $O(n)$ | No *(aproximación rápida)* |

> Unidad natural de operación registrada en las mediciones experimentales: subconjuntos evaluados (Fuerza Bruta), nodos visitados (Backtracking), celdas calculadas en `dp` (Programación Dinámica) e ítems evaluados tras el ordenamiento (Voraz).

---

## Sección 4 — Implementación y Optimización

### 4.1 Estructura del proyecto y reproducibilidad

```text
producto-integrador/
├── docs/
│   ├── MODELADO.md               # Modelado formal resumido
│   └── REPORTE.md                # Presente reporte integral
├── src/
│   ├── Instancia.java            # Modelo, validación y generadores (aleatorio / correlacionado)
│   ├── Resultado.java            # Estructura de salida y métricas medidas
│   ├── Estrategia.java           # Contrato común de estrategias
│   ├── FuerzaBruta.java          # Algoritmo base O(n * 2^n)
│   ├── BacktrackingSimple.java   # v1.0 sin poda por cota (línea base de optimización)
│   ├── BacktrackingPoda.java     # v2.0 optimizada con orden v/w y cota fraccionaria
│   ├── ProgramacionDinamica.java # Estrategia Unidad 3 O(n * W)
│   ├── Voraz.java                # Estrategia extra opcional O(n log n)
│   ├── Medidor.java              # Instrumentación (System.nanoTime + ThreadMXBean) y verificación
│   ├── AgenteReglas.java         # Agente determinista basado en reglas (R0-R5)
│   ├── Experimento.java          # Protocolo experimental, calentamiento JIT y CSV
│   ├── Main.java                 # CLI (demo, experimento, correlacionado, optimizacion, agente, single, batch)
│   └── Tests.java                # 37 verificaciones unitarias (casos conocidos, oráculo y agente)
├── scripts/
│   ├── codecarbon_runner.py      # Medición de energía y CO2e por lotes con CodeCarbon
│   ├── proxy_teorico.py          # Cálculo del proxy teórico independiente de hardware
│   └── graficas.py               # Generación de gráficas PNG en escala logarítmica
├── resultados/                   # CSVs experimentales, CodeCarbon y salidas del agente
├── graficas/                     # Figuras PNG del reporte
├── requirements.txt              # matplotlib, pandas, codecarbon
├── run_all.sh                    # Reproducción completa automatizada
└── run_tests.sh                  # Compilación y ejecución de pruebas unitarias
```

**Instrucciones exactas de reproducción:**

```bash
# 1. Instalar dependencias de Python
python -m pip install -r requirements.txt

# 2. Compilar el núcleo Java (en Windows PowerShell usar comillas en "-Dstdout.encoding=UTF-8")
mkdir -p out resultados graficas
javac -encoding UTF-8 -d out src/*.java

# 3. Ejecutar las 37 pruebas unitarias (corrección, oráculo, contraejemplo voraz y agente)
java -Dstdout.encoding=UTF-8 -cp out Tests

# 4. Ejecutar comparativo, caso correlacionado, optimización y escenarios del agente
java -Dstdout.encoding=UTF-8 -cp out Main experimento
java -Dstdout.encoding=UTF-8 -cp out Main correlacionado
java -Dstdout.encoding=UTF-8 -cp out Main optimizacion
java -Dstdout.encoding=UTF-8 -cp out Main agente

# 5. Ejecutar sostenibilidad (CodeCarbon por lotes), proxy teórico y generación de gráficas
python scripts/codecarbon_runner.py
python scripts/proxy_teorico.py
python scripts/graficas.py
```

---

### 4.2 Código fuente de las estrategias principales

**`src/BacktrackingPoda.java` — Poda por cota superior fraccionaria y exploración:**

```java
/** Cota superior: llena lo que queda de mochila permitiendo fraccionar el último objeto. */
private long cota(int k, int restante) {
    double suma = 0;
    for (int j = k; j < n; j++) {
        if (w[j] <= restante) { restante -= w[j]; suma += v[j]; }
        else { suma += (double) v[j] * restante / w[j]; break; }
    }
    return (long) Math.floor(suma); // valores enteros -> el óptimo no puede superar el piso de la cota
}

private void bt(int k, int peso, int valor) {
    if (abortado) return;
    nodos++;
    if ((nodos & 4095) == 0 && System.nanoTime() > deadlineNs) { abortado = true; return; }
    if (valor > mejor) { mejor = valor; System.arraycopy(actual, 0, mejorSel, 0, n); }
    if (k == n) return;
    if (valor + cota(k, cap - peso) <= mejor) return; // PODA
    if (peso + w[k] <= cap) {
        actual[k] = true;
        bt(k + 1, peso + w[k], valor + v[k]);
        actual[k] = false;
    }
    bt(k + 1, peso, valor);
}
```

**`src/ProgramacionDinamica.java` — Llenado de tabla y reconstrucción óptima:**

```java
int[][] dp = new int[n + 1][W + 1];
for (int i = 1; i <= n; i++) {
    int wi = ins.pesos[i - 1], vi = ins.valores[i - 1];
    for (int c = 0; c <= W; c++) {
        dp[i][c] = dp[i - 1][c];
        if (c >= wi && dp[i - 1][c - wi] + vi > dp[i][c])
            dp[i][c] = dp[i - 1][c - wi] + vi;
        ops++;
    }
}
int c = W;
for (int i = n; i >= 1; i--) {
    if (dp[i][c] != dp[i - 1][c]) {
        r.seleccion[i - 1] = true;
        c -= ins.pesos[i - 1];
        r.peso += ins.pesos[i - 1];
    }
}
```

---

### 4.3 Optimización aplicada (Comparativa Antes vs. Después)

- **Problema detectado en Versión 1 (`BacktrackingSimple`):** la primera versión únicamente descartaba ramas cuando el peso acumulado ya superaba $W$ (`peso + pesos[i] <= capacidad`). Al explorar los objetos en el orden arbitrario de entrada y no estimar el potencial restante de cada rama, visitaba prácticamente todo el árbol factible: para $n = 30$ evaluó **1,241,692,647 nodos** en **7.80 segundos**.
- **Optimización aplicada en Versión 2 (`BacktrackingPoda`):**
  1. Reordenamiento previo por razón $v_i / w_i$ descendente con aritmética entera exacta (`Long.compare`), logrando que la primera hoja alcanzada ya sea una cota inferior muy cercana al óptimo.
  2. Poda inmediata mediante cota superior fraccionaria (`valor + cota(k, cap - peso) <= mejor`), descartando subárboles enteros incapaces de superar el mejor valor conocido.
  3. Verificación automática de equivalencia: en todos los tamaños de prueba (`n = 10, 15, 20, 25, 30`), el sistema verifica `simple.valor == poda.valor` confirmando que la optimización preserva el 100% de la corrección.

**Tabla Comparativa de Impacto (datos reales de `resultados/optimizacion.csv`):**

| Tamaño ($n$) | Tiempo v1.0 Sin Poda (ms) | Tiempo v2.0 Con Poda (ms) | Speedup / Mejora Tiempo | Nodos v1.0 Sin Poda | Nodos v2.0 Con Poda | Reducción de Nodos | Memoria v1.0 (KB) | Memoria v2.0 (KB) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **10** | 0.0070 | 0.0051 | **1.4×** (-27.14%) | 1,238 | 18 | -98.55% | 0.13 | 0.39 |
| **15** | 0.1764 | 0.0069 | **25.6×** (-96.09%) | 37,746 | 45 | -99.88% | 0.13 | 0.48 |
| **20** | 6.7071 | 0.0093 | **721.2×** (-99.86%) | 1,205,496 | 39 | -99.997% | 0.14 | 0.57 |
| **25** | 184.8887 | 0.0089 | **20,774×** (-99.995%) | 36,485,954 | 50 | -99.9999% | 0.16 | 0.69 |
| **30** | **7,799.9577** | **0.0169** | **461,536×** (-99.9998%) | **1,241,692,647** | **81** | **-99.999993%** | 0.16 | 0.75 |

El pequeño costo adicional de memoria en v2.0 (+0.59 KB en $n = 30$, debido al arreglo de índices ordenados) es despreciable frente a una reducción superior a cinco órdenes de magnitud en tiempo y siete órdenes de magnitud en nodos visitados.

![Optimización: tiempo antes vs después](../graficas/optimizacion_tiempo.png)
*Figura 4.1 — Comparación de tiempo de ejecución (escala logarítmica) entre `BacktrackingSimple` (antes) y `BacktrackingPoda` (después).*

![Optimización: nodos visitados antes vs después](../graficas/optimizacion_nodos.png)
*Figura 4.2 — Reducción exponencial en nodos visitados gracias al ordenamiento $v_i / w_i$ y la poda por cota superior.*

---

## Sección 5 — Módulo de Agente Basado en Reglas [Obligatorio]

### 5.1 Arquitectura y base de reglas explícitas

El componente `src/AgenteReglas.java` es 100% determinista, no utiliza modelos de lenguaje ni conexión a internet, y decide exclusivamente a partir de las métricas reales medidas por `Medidor` (`tiempoNs`, `memoriaBytes`, `valor`, `calidad`, `completo` y `garantizaOptimo`). Aplica seis reglas explícitas en orden estricto:

1. **Regla R0 (Validación de integridad):** si la instancia incumple el dominio matemático ($n < 1$, arreglos nulos o de distinta longitud, $w_i \le 0$, $v_i < 0$, $W < 0$) o si `memoriaMaxBytes <= 0`, rechaza la solicitud sin inventar recomendación y explica el motivo exacto.
2. **Regla R1 (Completitud):** descarta cualquier estrategia cuya ejecución se haya cortado por límite de tiempo (`completo == false`), pues no ofrece garantía sobre el resultado.
3. **Regla R2 (Restricción de memoria):** descarta las estrategias cuya memoria asignada medida excede `memoriaMaxBytes` e informa explícitamente el exceso en KB.
4. **Regla R3 (Optimalidad garantizada):** si `requiereOptimo == true`, descarta estrategias heurísticas (`!garantizaOptimo`) o con `calidad < 1.0`, y selecciona la candidata exacta de menor tiempo real medido.
5. **Regla R4 (Prioridad velocidad sobre precisión):** si `requiereOptimo == false`, acepta estrategias con `calidad >= UMBRAL_CALIDAD` ($0.95$) —incluyendo `Voraz`— y selecciona la más rápida medida.
6. **Regla R5 (Sin candidatas factibles):** si ninguna estrategia satisface las restricciones simultáneas, lo informa transparentemente devolviendo `estrategia = null`.

Además, cuando $n > 25$, Fuerza Bruta no se ejecuta (por crecimiento $2^n$) y el agente lo documenta en la explicación generada.

**Fragmento de implementación — `src/AgenteReglas.java`:**

```java
Resultado elegida = null;
for (Resultado r : metricas) {
    if (!r.completo) {                                                   // R1
        sb.append("  * Descartada por tiempo (incompleta): " + r.estrategia + "\n");
        continue;
    }
    if (r.memoriaBytes > memoriaMaxBytes) {                              // R2
        sb.append(String.format(Locale.US, "  * Descartada por memoria: %s (%.1f KB > %s)%n",
                r.estrategia, r.memoriaKb(), formatearMemoria(memoriaMaxBytes)));
        continue;
    }
    if (requiereOptimo) {                                                // R3
        if (!r.garantizaOptimo || r.calidad < 1.0) {
            sb.append(String.format(Locale.US,
                    "  * Descartada por optimalidad (R3): %s (calidad %s, garantía óptima=%s)%n",
                    r.estrategia, formatearCalidad(r.calidad), r.garantizaOptimo ? "sí" : "no"));
            continue;
        }
    } else {                                                             // R4
        if (r.calidad < UMBRAL_CALIDAD) {
            sb.append(String.format(Locale.US,
                    "  * Descartada por calidad (R4): %s (calidad %s < %.2f)%n",
                    r.estrategia, formatearCalidad(r.calidad), UMBRAL_CALIDAD));
            continue;
        }
    }
    if (elegida == null || r.tiempoNs < elegida.tiempoNs) elegida = r;
}
```

### 5.2 Pruebas de validación (Normal, Velocidad, Límite, Sin Candidatas e Inválidas)

Salida real generada por `java -Dstdout.encoding=UTF-8 -cp out Main agente` y almacenada en `resultados/agente_escenarios.txt`:

```text
=== ESCENARIO 1: NORMAL (n=50, se requiere óptimo garantizado, 256 MB) ===
Entrada: n=50, capacidad=361, requiere óptimo=sí, memoria máx=262144 KB.
Métricas medidas:
  - Backtracking con poda: 0.132 ms, 1.4 KB, valor 2104, calidad 1.0000
  - Programacion dinamica: 0.344 ms, 73.3 KB, valor 2104, calidad 1.0000
  - Voraz: 0.080 ms, 0.6 KB, valor 2095, calidad 0.9957 (heurística)
  - Fuerza bruta no se ejecutó: n > 25 (crecimiento 2^n).
  * Descartada por optimalidad (R3): Voraz (calidad 0.9957, garantía óptima=no)
RECOMENDACIÓN: Backtracking con poda. Cumple optimalidad garantizada (calidad 1.0000) y es la más rápida entre las candidatas (0.132 ms, 1.4 KB).

=== ESCENARIO 2: PRIORIDAD VELOCIDAD (regla R4, n=1000, requiere óptimo=no, 256 MB) ===
Entrada: n=1000, capacidad=7489, requiere óptimo=no, memoria máx=262144 KB.
Métricas medidas:
  - Backtracking con poda: 1.630 ms, 35.5 KB, valor 40888, calidad 1.0000
  - Programacion dinamica: 42.433 ms, 29307.7 KB, valor 40888, calidad 1.0000
  - Voraz: 0.909 ms, 21.8 KB, valor 40887, calidad 0.999976 (heurística)
  - Fuerza bruta no se ejecutó: n > 25 (crecimiento 2^n).
RECOMENDACIÓN: Voraz. Prioriza velocidad cumpliendo calidad >= 0.95 (calidad 0.999976) y es la más rápida entre las candidatas (0.909 ms, 21.8 KB).

=== ESCENARIO 3: LIMITE DE MEMORIA (n=1000, requiere óptimo=sí, memoria disponible 8 MB) ===
Entrada: n=1000, capacidad=7489, requiere óptimo=sí, memoria máx=8192 KB.
Métricas medidas:
  - Backtracking con poda: 1.998 ms, 35.5 KB, valor 40888, calidad 1.0000
  - Programacion dinamica: 38.010 ms, 29307.7 KB, valor 40888, calidad 1.0000
  - Voraz: 0.832 ms, 22.5 KB, valor 40887, calidad 0.999976 (heurística)
  - Fuerza bruta no se ejecutó: n > 25 (crecimiento 2^n).
  * Descartada por memoria: Programacion dinamica (29307.7 KB > 8192 KB)
  * Descartada por optimalidad (R3): Voraz (calidad 0.999976, garantía óptima=no)
RECOMENDACIÓN: Backtracking con poda. Cumple optimalidad garantizada (calidad 1.0000) y es la más rápida entre las candidatas (1.998 ms, 35.5 KB).

=== ESCENARIO 4: SIN CANDIDATAS (regla R5, n=1000, memoria disponible 64 bytes) ===
Entrada: n=1000, capacidad=7489, requiere óptimo=sí, memoria máx=64 bytes.
Métricas medidas:
  - Backtracking con poda: 1.514 ms, 35.5 KB, valor 40888, calidad 1.0000
  - Programacion dinamica: 43.588 ms, 29307.7 KB, valor 40888, calidad 1.0000
  - Voraz: 1.035 ms, 21.8 KB, valor 40887, calidad 0.999976 (heurística)
  - Fuerza bruta no se ejecutó: n > 25 (crecimiento 2^n).
  * Descartada por memoria: Backtracking con poda (35.5 KB > 64 bytes)
  * Descartada por memoria: Programacion dinamica (29307.7 KB > 64 bytes)
  * Descartada por memoria: Voraz (21.8 KB > 64 bytes)
RESULTADO: ninguna estrategia cumple las restricciones con los datos medidos.

=== ESCENARIO 5: INVALIDO (peso negativo) ===
ENTRADA INVALIDA: El peso del objeto 1 debe ser > 0.

=== ESCENARIO 6: INVALIDO (pesos nulos) ===
ENTRADA INVALIDA: Los arreglos de pesos y valores no pueden ser nulos.

=== ESCENARIO 7: INVALIDO (longitudes distintas) ===
ENTRADA INVALIDA: pesos y valores deben tener la misma longitud.

=== ESCENARIO 8: INVALIDO (memoria disponible <= 0) ===
ENTRADA INVALIDA: la memoria disponible debe ser > 0.
```

---

## Sección 6 — Evaluación Experimental y Escalabilidad

### 6.1 Diseño del experimento y entorno de pruebas

- **Hardware y entorno de pruebas:**
  - **Procesador:** 11th Gen Intel(R) Core(TM) i5-11320H @ 3.20GHz (4 núcleos físicos / 8 hilos lógicos).
  - **Memoria RAM:** 32 GB instalados (31.74 GB utilizables reportados por el sistema operativo).
  - **Sistema operativo:** Microsoft Windows 11 Pro (versión 10.0.26300).
  - **Runtime y librerías:** OpenJDK 21.0.13.1 (Temurin LTS), Python 3.13.15, `matplotlib 3.11.2`, `pandas 3.1.1`, `codecarbon 3.3.3`.
- **Metodología:**
  - **Reproducibilidad:** generador pseudoaleatorio con semilla fija `42`. Capacidad $W = \lfloor 0.5 \sum w_i \rfloor$, pesos $w_i \in [1, 30]$.
  - **Dos familias de instancias:**
    1. *Aleatorias no correlacionadas:* $v_i \in [1, 100]$, evaluadas en **6 tamaños crecientes** $n \in \{10, 20, 50, 100, 500, 1000\}$.
    2. *Fuertemente correlacionadas:* $v_i = 3w_i + 10$ (caso adverso clásico para la poda de *Branch & Bound*), evaluadas en **6 tamaños crecientes** $n \in \{10, 20, 25, 30, 40, 50\}$.
  - **Instrumentación:** calentamiento previo del compilador JIT de la JVM (`Experimento.calentar()`), mediana de **15 repeticiones** para estrategias rápidas y **3 repeticiones** para corridas exponenciales lentas; tiempo medido con `System.nanoTime()`, memoria determinista asignada por hilo vía `com.sun.management.ThreadMXBean.getThreadAllocatedBytes()`, y verificación de factibilidad en cada ejecución (`Medidor.verificar()`). Timeout de seguridad de 5,000 ms para estrategias exponenciales y tope `n <= 25` para Fuerza Bruta.

### 6.2 Resultados de tiempo de ejecución, memoria y calidad de solución

**Tabla 6.1 — Resultados en instancias aleatorias (`resultados/experimento.csv`):**

| Tamaño ($n$) | Capacidad ($W$) | Estrategia | Tiempo Mediano (ms) | Memoria Asignada (KB) | Operaciones | Valor Hallado | Calidad (% Óptimo) |
|---:|---:|---|---:|---:|---:|---:|---:|
| **10** | 62 | Fuerza bruta | 0.0243 | 0.09 | 1,024 | 388 | 100.00% |
| **10** | 62 | Backtracking con poda | 0.0047 | 0.39 | 18 | 388 | 100.00% |
| **10** | 62 | Programación dinámica | 0.0051 | 3.08 | 630 | 388 | 100.00% |
| **10** | 62 | Voraz | 0.0035 | 0.16 | 10 | 388 | 100.00% |
| **20** | 146 | Fuerza bruta | 89.3900 | 0.10 | 1,048,576 | 799 | 100.00% |
| **20** | 146 | Backtracking con poda | 0.0086 | 0.57 | 39 | 799 | 100.00% |
| **20** | 146 | Programación dinámica | 0.0972 | 12.67 | 2,940 | 799 | 100.00% |
| **20** | 146 | Voraz | 0.0061 | 0.21 | 20 | 799 | 100.00% |
| **50** | 361 | Backtracking con poda | 0.0431 | 1.38 | 93 | 2,104 | 100.00% |
| **50** | 361 | Programación dinámica | 0.1548 | 73.27 | 18,100 | 2,104 | 100.00% |
| **50** | 361 | Voraz | 0.0308 | 0.60 | 50 | 2,095 | 99.57% |
| **100** | 780 | Backtracking con poda | 0.0655 | 2.39 | 148 | 4,159 | 100.00% |
| **100** | 780 | Programación dinámica | 0.4225 | 310.70 | 78,100 | 4,159 | 100.00% |
| **100** | 780 | Voraz | 0.0523 | 0.94 | 100 | 4,159 | 100.00% |
| **500** | 3,692 | Backtracking con poda | 0.5270 | 16.44 | 839 | 20,673 | 100.00% |
| **500** | 3,692 | Programación dinámica | 3.1381 | 7,239.65 | 1,846,500 | 20,673 | 100.00% |
| **500** | 3,692 | Voraz | 0.1755 | 9.52 | 500 | 20,672 | 99.995% |
| **1,000** | 7,489 | Backtracking con poda | 1.2878 | 35.51 | 1,347 | 40,888 | 100.00% |
| **1,000** | 7,489 | Programación dinámica | 16.5278 | 29,307.70 | 7,490,000 | 40,888 | 100.00% |
| **1,000** | 7,489 | Voraz | 0.5851 | 21.76 | 1,000 | 40,887 | 99.998% |

**Tabla 6.2 — Resultados en instancias fuertemente correlacionadas $v_i = 3w_i + 10$ (`resultados/correlacionado.csv`):**

| Tamaño ($n$) | Capacidad ($W$) | Estrategia | Tiempo Mediano (ms) | Memoria (KB) | Operaciones | Valor Hallado | Calidad (% Óptimo) |
|---:|---:|---|---:|---:|---:|---:|---:|
| **10** | 72 | Fuerza bruta | 0.0220 | 0.09 | 1,024 | 276 | 100.00% |
| **10** | 72 | Backtracking con poda | 0.0173 | 0.39 | 113 | 276 | 100.00% |
| **10** | 72 | Programación dinámica | 0.0060 | 3.51 | 730 | 276 | 100.00% |
| **10** | 72 | Voraz | 0.0035 | 0.16 | 10 | 222 | **80.43%** |
| **25** | 171 | Fuerza bruta | 2,857.5897 | 0.11 | 33,554,432 | 693 | 100.00% |
| **25** | 171 | Backtracking con poda | 0.0239 | 0.69 | 135 | 693 | 100.00% |
| **25** | 171 | Programación dinámica | 0.1235 | 18.10 | 4,300 | 693 | 100.00% |
| **25** | 171 | Voraz | 0.0105 | 0.24 | 25 | 672 | 96.97% |
| **30** | 210 | Backtracking con poda | 0.2806 | 0.75 | 4,918 | 840 | 100.00% |
| **30** | 210 | Programación dinámica | 0.1539 | 26.41 | 6,330 | 840 | 100.00% |
| **30** | 210 | Voraz | 0.0076 | 0.26 | 30 | 780 | **92.86%** |
| **50** | 361 | Backtracking con poda | **4.8619** | 1.38 | **103,358** | 1,433 | 100.00% |
| **50** | 361 | Programación dinámica | **0.0554** | 73.27 | **18,100** | 1,433 | 100.00% |
| **50** | 361 | Voraz | 0.0342 | 0.60 | 50 | 1,373 | 95.81% |

**Hallazgo clave:** En datos aleatorios (`Tabla 6.1`), `Backtracking con poda` supera a `Programación dinámica` tanto en tiempo (`1.29 ms` vs `16.53 ms` en $n=1000$) como en memoria (`35.5 KB` vs `29.3 MB`, una reducción de **825×**). Sin embargo, en instancias fuertemente correlacionadas (`Tabla 6.2`), las razones $v_i / w_i$ se vuelven casi idénticas, la cota fraccionaria pierde poder de poda y `Backtracking con poda` se dispara a `103,358` nodos (`4.86 ms`) ya en $n=50$, donde `Programación dinámica` resuelve exactamente en apenas `0.055 ms` (**88× más rápido**) porque su costo $\Theta(n \cdot W)$ es insensible a la correlación de valores. Además, `Voraz` cae hasta `80.43%` de calidad en $n=10$ y `92.86%` en $n=30$, demostrando por qué no debe usarse cuando se requiere optimalidad garantizada.

### 6.3 Gráficas de escalabilidad

![Tiempo vs n — datos aleatorios](../graficas/tiempo_aleatorio.png)
*Figura 6.1 — Tiempo de ejecución (ms, escala logarítmica) vs. tamaño de entrada $n$ en instancias aleatorias. Se aprecia la explosión exponencial de Fuerza Bruta frente al crecimiento controlado de PD, Backtracking con poda y Voraz.*

![Memoria vs n — datos aleatorios](../graficas/memoria_aleatorio.png)
*Figura 6.2 — Memoria asignada (KB, escala logarítmica) vs. $n$. La tabla $O(n \cdot W)$ de Programación Dinámica alcanza ~29.3 MB en $n = 1{,}000$, mientras que Backtracking y Voraz permanecen en decenas de KB ($O(n)$).*

![Tiempo vs n — datos correlacionados](../graficas/tiempo_correlacionado.png)
*Figura 6.3 — Tiempo de ejecución en instancias fuertemente correlacionadas ($v_i = 3w_i + 10$), donde Backtracking con poda supera el tiempo de Programación Dinámica a partir de $n = 30$.*

![Operaciones vs n — datos correlacionados](../graficas/ops_correlacionado.png)
*Figura 6.4 — Crecimiento de nodos visitados en Backtracking con poda frente a celdas calculadas en PD bajo datos correlacionados.*

---

## Sección 7 — Sostenibilidad Computacional (Green Algorithms)

### 7.1 Medición real de emisiones con CodeCarbon

Se instrumentó la ejecución mediante `OfflineEmissionsTracker` de **CodeCarbon v3.3.3** configurado para la matriz eléctrica de **México (`MEX`)** sobre el equipo descrito en la Sección 6.1 (`Intel Core i5-11320H`, 31.74 GB RAM, Windows 11). Para obtener lecturas estables por encima del ruido del sistema operativo y amortizar el arranque de la JVM, cada configuración se ejecutó en un **lote continuo dentro del mismo proceso** (`java -cp out Main batch <estrategia> <n> <iteraciones>`), normalizando posteriormente energía y emisiones por cada **1,000 ejecuciones** para permitir una comparación directa.

**Tabla 7.1 — Medición empírica con CodeCarbon (`resultados/codecarbon_por_estrategia.csv`):**

| Estrategia | $n$ | Iteraciones del lote | Duración Lote (s) | Energía / 1,000 ejec. (kWh) | Emisiones / 1,000 ejec. ($\text{g CO}_2\text{e}$) |
|---|---:|---:|---:|---:|---:|
| **Fuerza bruta** | 10 | 10,000 | 1.277 | $8.67 \times 10^{-7}$ | $4.11 \times 10^{-4}$ |
| **Fuerza bruta** | 20 | 40 | 11.398 | $2.59 \times 10^{-3}$ | **$1.2277$** |
| **Backtracking con poda** | 10 | 20,000 | 0.357 | $1.70 \times 10^{-7}$ | $8.07 \times 10^{-5}$ |
| **Backtracking con poda** | 20 | 15,000 | 0.562 | $3.45 \times 10^{-7}$ | $1.64 \times 10^{-4}$ |
| **Backtracking con poda** | 50 | 8,000 | 0.352 | $4.00 \times 10^{-7}$ | $1.90 \times 10^{-4}$ |
| **Backtracking con poda** | 100 | 6,000 | 0.514 | $8.43 \times 10^{-7}$ | $3.99 \times 10^{-4}$ |
| **Backtracking con poda** | 500 | 1,500 | 0.714 | $4.44 \times 10^{-6}$ | $2.10 \times 10^{-3}$ |
| **Backtracking con poda** | 1,000 | 1,000 | 1.237 | $1.13 \times 10^{-5}$ | **$5.36 \times 10^{-3}$** |
| **Programación dinámica** | 10 | 15,000 | 0.218 | $1.33 \times 10^{-7}$ | $6.28 \times 10^{-5}$ |
| **Programación dinámica** | 20 | 8,000 | 0.293 | $3.17 \times 10^{-7}$ | $1.50 \times 10^{-4}$ |
| **Programación dinámica** | 50 | 2,000 | 0.258 | $1.10 \times 10^{-6}$ | $5.24 \times 10^{-4}$ |
| **Programación dinámica** | 100 | 1,000 | 0.356 | $2.98 \times 10^{-6}$ | $1.41 \times 10^{-3}$ |
| **Programación dinámica** | 500 | 200 | 0.950 | $4.36 \times 10^{-5}$ | $2.06 \times 10^{-2}$ |
| **Programación dinámica** | 1,000 | 100 | 1.631 | $1.41 \times 10^{-4}$ | **$6.68 \times 10^{-2}$** |
| **Voraz** | 10 | 30,000 | 0.220 | $6.56 \times 10^{-8}$ | $3.11 \times 10^{-5}$ |
| **Voraz** | 20 | 20,000 | 0.181 | $7.97 \times 10^{-8}$ | $3.78 \times 10^{-5}$ |
| **Voraz** | 50 | 15,000 | 0.363 | $2.24 \times 10^{-7}$ | $1.06 \times 10^{-4}$ |
| **Voraz** | 100 | 10,000 | 0.440 | $4.16 \times 10^{-7}$ | $1.97 \times 10^{-4}$ |
| **Voraz** | 500 | 3,000 | 0.693 | $2.28 \times 10^{-6}$ | $1.08 \times 10^{-3}$ |
| **Voraz** | 1,000 | 1,500 | 0.637 | $3.93 \times 10^{-6}$ | **$1.86 \times 10^{-3}$** |

![Emisiones estimadas vs n (CodeCarbon)](../graficas/sostenibilidad_emisiones.png)
*Figura 7.1 — Emisiones estimadas por cada 1,000 ejecuciones ($\text{g CO}_2\text{e}$, escala log-log) medidas con CodeCarbon por estrategia y tamaño.*

### 7.2 Estimación teórica simplificada (Proxy de operaciones)

De manera independiente del hardware, el script `scripts/proxy_teorico.py` calcula el orden de operaciones elementales teórico $N_{\text{op}}$: $n \cdot 2^n$ (Fuerza Bruta), $2^n$ (peor caso Backtracking), $n \cdot W$ (Programación Dinámica) y $n \log_2 n$ (Voraz), y lo compara con las operaciones medidas en `resultados/proxy_teorico.csv`:

| $n$ | Estrategia | $\log_{10}(N_{\text{op, teórico}})$ | Operaciones Medidas | $\log_{10}(\text{Ratio vs PD})$ |
|---:|---|---:|---:|---:|
| **20** | Fuerza bruta | 7.32 | 1,048,576 | +3.86 |
| **20** | Backtracking con poda *(peor caso $2^n$)* | 6.02 | 39 | +2.56 |
| **20** | Programación dinámica | 3.47 | 2,940 | 0.00 |
| **20** | Voraz | 1.94 | 20 | -1.53 |
| **100** | Backtracking con poda *(peor caso $2^n$)* | 30.10 | 148 | +25.21 |
| **100** | Programación dinámica | 4.89 | 78,100 | 0.00 |
| **100** | Voraz | 2.82 | 100 | -2.07 |
| **1,000** | Backtracking con poda *(peor caso $2^n$)* | 301.03 | 1,347 | +294.16 |
| **1,000** | Programación dinámica | 6.87 | 7,490,000 | 0.00 |
| **1,000** | Voraz | 4.00 | 1,000 | -2.88 |

**Razones de eficiencia teórica destacadas:**
- En $n = 20$ ($W = 146$): Fuerza Bruta requiere $N_{\text{op}} = 20 \cdot 2^{20} \approx 2.10 \times 10^7$ operaciones frente a $2{,}920$ de Programación Dinámica (**factor $7{,}182\times$**), lo que se refleja directamente en CodeCarbon: Fuerza Bruta emitió **$8{,}158\times$ más $\text{CO}_2\text{e}$** que PD (`1.2277 g` vs `1.50e-4 g` por 1,000 ejecuciones).
- En $n = 1{,}000$ ($W = 7{,}489$): PD requiere $7.49 \times 10^6$ operaciones frente a $1{,}000 \cdot \log_2(1{,}000) \approx 9.97 \times 10^3$ de Voraz (**factor $751\times$**), traduciéndose en un ahorro energético real de **35.9×** en CodeCarbon (`6.68e-2 g` en PD vs `1.86e-3 g` en Voraz).

### 7.3 Reflexión crítica sobre eficiencia energética

Los resultados de la medición doble confirman los principios fundamentales de *Green Algorithms* (Lannelongue et al., 2021):

1. **La eficiencia algorítmica domina sobre el hardware:** pasar de Fuerza Bruta a Programación Dinámica o Backtracking con poda en $n = 20$ reduce las emisiones en **casi cuatro órdenes de magnitud** sin cambiar de procesador. Ninguna mejora de eficiencia energética en hardware compensa una complejidad exponencial $O(n \cdot 2^n)$.
2. **Memoria y energía están acopladas:** en $n = 1{,}000$, Programación Dinámica asigna `29.3 MB` por ejecución y emite **12.5× más $\text{CO}_2\text{e}$** que Backtracking con poda (`35.5 KB`) y **35.9× más** que Voraz (`21.8 KB`), reflejando el costo energético del tráfico de memoria RAM y recolecciones de basura (GC).
3. **Complementariedad entre proxy teórico y medición empírica:** el proxy de peor caso predice con exactitud la brecha entre Fuerza Bruta, PD y Voraz, pero sobreestima enormemente a Backtracking con poda en instancias aleatorias ($2^{1000}$ teórico vs `1,347` nodos medidos). Por ello, la **medición doble** (análisis asintótico + CodeCarbon real) es indispensable para tomar decisiones sostenibles: usar *Backtracking con poda* en datos aleatorios cuando se requiere exactitud, *Programación Dinámica* cuando hay correlación fuerte y $W$ moderado, y *Voraz* cuando se tolera $< 5\%$ de margen subóptimo y se busca minimizar la huella de carbono.

---

## Sección 8 — Módulo de IA Generativa [Opcional / Crédito Extra]

**Estado:** No aplica — el equipo implementó únicamente el **Agente Basado en Reglas obligatorio** documentado en la Sección 5, manteniendo el 100% de la toma de decisiones determinista y reproducible sin dependencia de modelos de lenguaje ni servicios externos.

---

## Sección 9 — Limitaciones, Ética Algorítmica y Conclusiones

### 9.1 Limitaciones encontradas y ética algorítmica

- **Limitaciones técnicas:**
  1. **Restricción de pesos enteros en Programación Dinámica:** la matriz `dp[n+1][W+1]` exige capacidades y pesos enteros positivos; si $W$ crece a millones (p. ej. gramos o centavos sin escalar), la memoria $O(n \cdot W)$ agota la RAM disponible aunque $n$ sea pequeño.
  2. **Degradación de la poda en instancias correlacionadas:** como se demostró en la Tabla 6.2, cuando $v_i \approx a \cdot w_i + b$, la cota fraccionaria deja de podar eficazmente y Backtracking tiende a su peor caso exponencial, requiriendo el límite de tiempo de seguridad (`5000 ms`).
  3. **Costo de `cota()` en Backtracking:** la función de cota recorre linealmente los elementos restantes ($O(n)$ por nodo); podría acelerarse en futuras versiones con arreglos de sumas prefijas y búsqueda binaria ($O(\log n)$ por nodo).
  4. **Granularidad de CodeCarbon en algoritmos de microsegundos:** las corridas individuales en Java están dominadas por el arranque de la JVM; fue necesario instrumentar lotes continuos (`Main batch`) para aislar el consumo algorítmico real.
- **Consideraciones de ética algorítmica:**
  - En escenarios reales de asignación de recursos limitados (distribución de suministros médicos, paquetes de emergencia, becas o presupuestos públicos), **maximizar únicamente la función de utilidad agregada $\sum v_i x_i$ puede introducir sesgos sistemáticos**. Por ejemplo, tanto el óptimo exacto como la heurística voraz tienden a favorecer elementos pequeños con alta razón valor/peso y pueden excluir de forma recurrente solicitudes "pesadas" pero socialmente críticas (p. ej., equipamiento hospitalario voluminoso o atención a comunidades remotas con mayor costo logístico).
  - Para un despliegue responsable en producción, el modelo debe incorporar **restricciones de equidad y prioridad mínima** (elementos obligatorios con $x_i = 1$ o cuotas mínimas por región/grupo vulnerable) y mantener **trazabilidad transparente** de las reglas de decisión —precisamente una ventaja ética del Agente Basado en Reglas de la Sección 5, cuyas decisiones son 100% auditables frente a cajas negras opacas.

### 9.2 Conclusiones individuales

- **Montoya Luna Victor Jonathan — Líder de Modelado y Análisis:** [Pendiente de redactar].
- **De la Vega Francisco Alejandro — Implementación:** [Pendiente de redactar].
- **Del Angel Enriquez Oscar — Optimización y Agente:** [Pendiente de redactar].
- **Rodriguez Monroy Julio Armando — Experimentación y Sostenibilidad:** [Pendiente de redactar].

---

## Sección 10 — Referencias

1. Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2022). *Introduction to Algorithms* (4th ed.). MIT Press.
2. Kellerer, H., Pferschy, U., & Pisinger, D. (2004). *Knapsack Problems*. Springer-Verlag Berlin Heidelberg. https://doi.org/10.1007/978-3-540-24777-7
3. Lannelongue, L., Grealey, J., & Inouye, M. (2021). Green Algorithms: Quantifying the Carbon Footprint of Computation. *Advanced Science*, 8(12), 2100707. https://doi.org/10.1002/advs.202100707
4. Courty, B., Schmidt, V., Luccioni, S., Goyal-Kamal, MarionCoutarel, Feld, B., Lecourt, J., LiamConnell, SabAmine, Inimaz, supatomic, Léval, M., Blanche, L., Cruveiller, A., ouminasara, Zhao, F., Joshi, A., Bogroff, A., de Lavoreille, H., … & Laskaris, N. (2024). *CodeCarbon: Track emissions from Compute and recommend ways to reduce their impact on the environment* (v3.3.3). https://github.com/mlco2/codecarbon
5. Oracle / OpenJDK. (2024). *Java Platform, Standard Edition 21 API Specification — `System.nanoTime()` and `com.sun.management.ThreadMXBean`*. https://docs.oracle.com/en/java/javase/21/docs/api/

---

## Anexo — Guía de Orden para la Exposición Oral (~15 min)

Cumpliendo la **regla de orden obligatoria** de la Sección 11 de la Especificación (cubrir modelado y análisis de complejidad antes de presentar el módulo de reglas):

1. **Minutos 0–3 — Modelado formal (Opción B):** entradas, salidas, restricciones, función objetivo y estructuras de datos.
2. **Minutos 3–7 — Estrategias y análisis de complejidad:** Fuerza Bruta $\Theta(n \cdot 2^n)$, Backtracking con poda, Programación Dinámica $\Theta(n \cdot W)$ y Voraz $O(n \log n)$ con su contraejemplo de sub-optimalidad.
3. **Minutos 7–11 — Evaluación experimental, optimización y sostenibilidad:** gráficas aleatorias vs. correlacionadas, mejora de $461{,}536\times$ en $n = 30$, medición doble (CodeCarbon por lotes + proxy teórico) y *Green Algorithms*.
4. **Minutos 11–14 — Demostración del Agente Basado en Reglas:** reglas R0–R5, escenarios en vivo (`Main agente`) y por qué se descarta PD por memoria (R2) o Voraz cuando se exige óptimo (R3) vs. recomendación de Voraz priorizando velocidad (R4).
5. **Minutos 14–15 — Limitaciones, ética algorítmica y cierre.**
