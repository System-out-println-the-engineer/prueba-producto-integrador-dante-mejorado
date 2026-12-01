# Producto Integrador — Análisis de Algoritmos (Mochila 0/1, Opción B)

Sistema comparativo de algoritmos para el problema de **asignación de recursos limitados (Mochila 0/1)** desarrollado en **Java 21** (núcleo algorítmico, medición y agente basado en reglas) y **Python 3** (gráficas de escalabilidad, estimación teórica y medición de emisiones con CodeCarbon).

## Requisitos
- **JDK 19+** (probado con OpenJDK 21 LTS).
- **Python 3.10+** con dependencias listadas en `requirements.txt` (`matplotlib`, `pandas`, `codecarbon`).

Instalación de dependencias Python:
```bash
python -m pip install -r requirements.txt
```

## Compilar
Linux / macOS / Git Bash:
```bash
mkdir -p out && javac -encoding UTF-8 -d out src/*.java
```
Windows (PowerShell):
```powershell
New-Item -ItemType Directory -Force out | Out-Null
javac -encoding UTF-8 -d out src\*.java
```

## Ejecutar
> Nota para Windows PowerShell: envuelve la bandera de codificación entre comillas (`"-Dstdout.encoding=UTF-8"`).

```bash
java -Dstdout.encoding=UTF-8 -cp out Tests                      # pruebas unitarias (algoritmos + agente)
java -Dstdout.encoding=UTF-8 -cp out Main demo                  # instancia pequeña, 4 estrategias
java -Dstdout.encoding=UTF-8 -cp out Main experimento           # 6 tamaños aleatorios -> resultados/experimento.csv
java -Dstdout.encoding=UTF-8 -cp out Main correlacionado        # caso difícil para la poda -> resultados/correlacionado.csv
java -Dstdout.encoding=UTF-8 -cp out Main optimizacion          # antes/después -> resultados/optimizacion.csv
java -Dstdout.encoding=UTF-8 -cp out Main agente                # 8 escenarios del agente -> resultados/agente_escenarios.txt
java -cp out Main single bt 500                                 # una medición CSV: estrategia,n,tiempo_ms,memoria_kb,ops
java -cp out Main batch pd 100 1000                             # lote continuo para medición estable en CodeCarbon
```

## Sostenibilidad, proxy teórico y gráficas
```bash
python scripts/codecarbon_runner.py   # lotes continuos con CodeCarbon -> resultados/codecarbon_por_estrategia.csv
python scripts/proxy_teorico.py       # estimación teórica por orden de complejidad -> resultados/proxy_teorico.csv
python scripts/graficas.py            # genera gráficas PNG en graficas/
```

Para repetir todo el flujo de una sola vez (en Git Bash / Linux / macOS):
```bash
bash run_all.sh
```
Para compilar y correr únicamente las pruebas unitarias:
```bash
bash run_tests.sh
```

Semilla fija (`42`): las instancias son 100% reproducibles; los tiempos y el consumo energético dependen del equipo de cómputo (CPU, RAM y SO quedan registrados automáticamente en `resultados/codecarbon_por_estrategia.csv`).

## Estructura del repositorio
```text
producto-integrador/
├── docs/
│   ├── MODELADO.md              # modelado formal resumido y complejidad
│   └── REPORTE.md               # reporte integral siguiendo la Guía Modelo (10 secciones)
├── src/
│   ├── Instancia.java           # modelo, validaciones y generadores (aleatorio / correlacionado)
│   ├── Resultado.java           # contenedor de solución y métricas medidas
│   ├── Estrategia.java          # interfaz común de estrategias
│   ├── FuerzaBruta.java         # algoritmo base: O(n * 2^n)
│   ├── BacktrackingSimple.java  # versión inicial sin poda (antes de optimizar)
│   ├── BacktrackingPoda.java    # estrategia Unidad 2 + optimización (cota fraccionaria + orden v/w)
│   ├── ProgramacionDinamica.java# estrategia Unidad 3: O(n * W)
│   ├── Voraz.java               # estrategia extra opcional (heurística por razón v/w): O(n log n)
│   ├── Medidor.java             # medición de tiempo (nanoTime), memoria (ThreadMXBean) y calidad
│   ├── AgenteReglas.java        # módulo obligatorio de agente determinista basado en reglas (R0-R5)
│   ├── Experimento.java         # diseño experimental, calentamiento JIT y exportación CSV
│   ├── Main.java                # punto de entrada CLI (demo, experimentos, agente, single, batch)
│   └── Tests.java               # suite de pruebas unitarias (oráculo + contraejemplo + agente)
├── scripts/
│   ├── codecarbon_runner.py     # medición empírica de energía/CO2e por lotes con CodeCarbon
│   ├── proxy_teorico.py         # estimación teórica de operaciones elementales
│   └── graficas.py              # generación de gráficas de escalabilidad y sostenibilidad
├── resultados/                  # CSVs generados y evidencia de escenarios del agente
├── graficas/                    # gráficas PNG en escala logarítmica
├── requirements.txt
├── run_all.sh
└── run_tests.sh
```
