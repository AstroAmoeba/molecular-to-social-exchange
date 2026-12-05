# QInformacion de analisis


### A. Para el producto 2 — Verificación de $E_{tot}$ constante
| Dato | Para qué | Formato |
|---|---|---|
| `total_energy_history` | Graficar $E_{tot}(t)$ plana | Lista/array de un valor por check (o por sweep) |
| `sweep_history` | Eje $x$ de esa gráfica | Lista de sweeps correspondientes |

**Figura esperada:** $E_{tot}$ vs. sweep, línea horizontal en 1000.

### B. Para el producto 3 — Histograma estacionario
| Dato | Para qué | Formato |
|---|---|---|
| `hist_final` | Histograma normalizado en el estado estacionario | Array de probabilidades |
| `hist_edges` | Bordes de los bins (para el eje $x$) | Array de bordes |
| `energies_final` | Energías crudas para rehistogramar con otros bins si hace falta | Array de $N$ valores |
| `mean_energy` | Para calcular $\beta=1/\langle E\rangle$ | Escalar |

**Figura esperada:** histograma normalizado + curva $\beta e^{-\beta E}$ superpuesta (lineal y log-lineal).

### C. Para el producto 5 — Histogramas antes/después
| Dato | Para qué | Formato |
|---|---|---|
| `hist_initial` | El "antes" ($E_i=1$ → pico en 1) | Array de probabilidades |
| `hist_final` | El "después" (ya lo tienes de B) | Array |
| `hist_edges` | Compartidos | Array |

**Figura esperada:** dos histogramas superpuestos o lado a lado.

### D. Para la observación del profesor — Curva de relajación
| Dato | Para qué | Formato |
|---|---|---|
| `distance_history` | Graficar distancia vs. sweep y ver el decaimiento | Lista de distancias |
| `distance_sweeps` | Eje $x$ | Lista de sweeps |
| `distance_metric` | Saber qué métrica usaste (Hellinger/variación total) | String o función |

**Figura esperada:** distancia vs. sweep en escala log-lineal; meseta visible; línea horizontal en `tolerance`.

### E. Metadatos para el reporte
| Dato | Para qué |
|---|---|
| `n_agents`, `max_sweeps`, `check_every_sweeps`, `tolerance`, `required_stable_checks`, `seed` | Reproducibilidad y tabla de parámetros |
| `sweeps_completed` | Tiempo de relajación reportado |
| `converged` | Bandera de éxito |
| `initial_total_energy`, `final_total_energy` | Verificación |

### F. (Opcional) Serie de histogramas intermedios
| Dato | Para qué |
|---|---|
| `hist_history` | Animación o figura múltiple mostrando la evolución (bonus para el video) |

---

## Parte 2: Cómo modificar tu código

### Problema actual
Tu `return` devuelve 6 valores sueltos y **no guarda series**. Además, la distancia se calcula solo entre checks consecutivos y se descarta. Necesitas **acumular** y **devolver todo empaquetado**.

### Recomendación: devolver un `dataclass` o `dict`
Con 10+ valores, una tupla es inmanejable y frágil. Usa un `dataclass` (o un `dict` si prefieres no importar nada).

### Cambios concretos

1. **Añadir función de Hellinger** (el profesor la sugiere):
```python
def hellinger_distance(p, q):
    """Distancia de Hellinger entre dos distribuciones de probabilidad."""
    return np.sqrt(0.5 * np.sum((np.sqrt(p) - np.sqrt(q))**2))
```

2. **Guardar `hist_initial`** antes del bucle:
```python
counts0, _ = np.histogram(energies / mean_energy, bins=histogram_edges)
overflow0 = np.count_nonzero(energies / mean_energy > histogram_edges[-1])
hist_initial = np.append(counts0, overflow0) / n_agents
```

3. **Inicializar listas de historia**:
```python
total_energy_history = []
distance_history = []
sweep_history = []
```

4. **Dentro del check, acumular**:
```python
total_energy_history.append(energies.sum())
sweep_history.append(sweep)

if previous_histogram is not None:
    last_distance = hellinger_distance(current_histogram, previous_histogram)
    distance_history.append(last_distance)
    print(f"Sweep {sweep}: Hellinger = {last_distance:.4f}")
    # ... criterio de parada ...
```

5. **Guardar `hist_final`** al salir del bucle:
```python
scaled_final = energies / mean_energy
counts_f, _ = np.histogram(scaled_final, bins=histogram_edges)
overflow_f = np.count_nonzero(scaled_final > histogram_edges[-1])
hist_final = np.append(counts_f, overflow_f) / n_agents
```

6. **Devolver todo empaquetado**:
```python
from dataclasses import dataclass, field

@dataclass
class SimulationResult:
    energies: np.ndarray
    sweeps_completed: int
    converged: bool
    initial_total_energy: float
    final_total_energy: float
    mean_energy: float
    hist_edges: np.ndarray
    hist_initial: np.ndarray
    hist_final: np.ndarray
    total_energy_history: list
    sweep_history: list
    distance_history: list
    params: dict
```

7. **Documentar los bins** (observación 2 del profesor):
```python
# Los bordes se fijan UNA VEZ y se reutilizan en todos los checks.
# mean_energy se calcula al inicio y es constante por conservación de energía,
# por lo que scaled_energies son estables y los bins son comparables entre sweeps.
histogram_edges = np.linspace(0, 10, 21)
```

8. **Nota sobre el overflow:** el bin extra no tiene ancho uniforme. Documéntalo:
```python
# El último elemento de cada histograma es una categoría de overflow
# (energías > 10), no un bin de ancho uniforme. Se trata por separado.
```

---

## Esqueleto de la versión refactorizada

```python
import numpy as np
from dataclasses import dataclass


def reshuffling_step(energies, rng):
    i, j = rng.choice(len(energies), size=2, replace=False)
    epsilon = rng.random()
    pair_energy = energies[i] + energies[j]
    energies[i] = epsilon * pair_energy
    energies[j] = (1 - epsilon) * pair_energy


def hellinger_distance(p, q):
    return np.sqrt(0.5 * np.sum((np.sqrt(p) - np.sqrt(q))**2))


def _histogram(energies, mean_energy, edges, n_agents):
    scaled = energies / mean_energy
    counts, _ = np.histogram(scaled, bins=edges)
    overflow = np.count_nonzero(scaled > edges[-1])
    return np.append(counts, overflow) / n_agents


@dataclass
class SimulationResult:
    energies: np.ndarray
    sweeps_completed: int
    converged: bool
    initial_total_energy: float
    final_total_energy: float
    mean_energy: float
    hist_edges: np.ndarray
    hist_initial: np.ndarray
    hist_final: np.ndarray
    total_energy_history: list
    sweep_history: list
    distance_history: list
    params: dict


def run_simulation(n_agents=1000, max_sweeps=2000, check_every_sweeps=20,
                   tolerance=0.05, required_stable_checks=3, seed=42):
    if n_agents < 2:
        raise ValueError("Se necesitan al menos dos agentes.")

    rng = np.random.default_rng(seed)
    energies = np.ones(n_agents, dtype=float)
    initial_total_energy = energies.sum()
    mean_energy = energies.mean()  # constante por conservación

    # Bordes FIJOS, reutilizados en todos los checks.
    hist_edges = np.linspace(0, 10, 21)

    hist_initial = _histogram(energies, mean_energy, hist_edges, n_agents)
    previous_histogram = None
    stable_checks = 0
    converged = False
    sweeps_completed = 0

    total_energy_history = []
    sweep_history = []
    distance_history = []

    for sweep in range(1, max_sweeps + 1):
        for _ in range(n_agents):
            reshuffling_step(energies, rng)
        sweeps_completed = sweep

        if sweep % check_every_sweeps == 0:
            current_histogram = _histogram(energies, mean_energy, hist_edges, n_agents)
            total_energy_history.append(energies.sum())
            sweep_history.append(sweep)

            if previous_histogram is not None:
                d = hellinger_distance(current_histogram, previous_histogram)
                distance_history.append(d)
                if d < tolerance:
                    stable_checks += 1
                else:
                    stable_checks = 0
                if stable_checks >= required_stable_checks:
                    converged = True
                    break

            previous_histogram = current_histogram

    final_total_energy = energies.sum()
    assert np.isclose(final_total_energy, initial_total_energy,
                      rtol=1e-12, atol=1e-10), "La energía total no se conservó."

    hist_final = _histogram(energies, mean_energy, hist_edges, n_agents)

    return SimulationResult(
        energies=energies,
        sweeps_completed=sweeps_completed,
        converged=converged,
        initial_total_energy=initial_total_energy,
        final_total_energy=final_total_energy,
        mean_energy=mean_energy,
        hist_edges=hist_edges,
        hist_initial=hist_initial,
        hist_final=hist_final,
        total_energy_history=total_energy_history,
        sweep_history=sweep_history,
        distance_history=distance_history,
        params=dict(n_agents=n_agents, max_sweeps=max_sweeps,
                    check_every_sweeps=check_every_sweeps,
                    tolerance=tolerance,
                    required_stable_checks=required_stable_checks,
                    seed=seed),
    )
```

---

## Qué ganas con esto

| Producto / observación | Antes | Después |
|---|---|---|
| 2. $E_{tot}(t)$ | ❌ solo final | ✅ `total_energy_history` + `sweep_history` |
| 3. Histograma estacionario | ⚠️ descartado | ✅ `hist_final` + `hist_edges` |
| 5. Antes/después | ❌ falta el antes | ✅ `hist_initial` + `hist_final` |
| Hellinger (profesor) | ❌ variación total | ✅ `hellinger_distance` + `distance_history` |
| Curva de relajación (profesor) | ❌ | ✅ `distance_history` vs. `sweep_history` |
| Bins consistentes (profesor) | ⚠️ implícito | ✅ comentarios + `_histogram` reutilizable |
| Reproducibilidad | ✅ semilla | ✅ `params` en el resultado |

**Nota sobre `tolerance`:** con Hellinger el umbral cambia de escala respecto a variación total. Hellinger es más pequeño típicamente. Empieza con `tolerance=0.05` y **ajústalo mirando la meseta** de `distance_history` (como pidió el profesor). No lo fijes a priori.

¿Quieres que te ayude a escribir el **script de análisis B3** que consume este `SimulationResult` y produce las figuras (histograma + exponencial, $E_{tot}(t)$, distancia vs. sweep, antes/después)?