# Sobre la simulación

La implementación descrita aquí está en [`src/test2.py`](../src/test2.py). Su propósito es simular la redistribución aleatoria de energía entre agentes y observar cómo evoluciona la distribución de energías cuando cada interacción conserva la energía total de la pareja.

## Relación con el artículo

El modelo toma como referencia la regla de *reshuffling* (redistribución aleatoria) presentada en la sección II.A de «Kinetic exchange models: From molecular physics to social science», de Marco Patriarca y Anirban Chakraborti ([arXiv:1305.0768](https://doi.org/10.48550/arXiv.1305.0768)). En esa regla, dos moléculas comparten su energía total en una proporción aleatoria.

El código implementa una versión sencilla de esa regla: representa cada unidad como un agente con una sola variable, su energía; elige parejas al azar y redistribuye la energía de cada pareja. Aunque el artículo también discute aplicaciones a las ciencias sociales, esta implementación no modela explícitamente ingresos, riqueza, opiniones ni interacciones sociales. Tampoco implementa los demás modelos del artículo.

Para la regla de *reshuffling* homogénea, el artículo describe una distribución de equilibrio de Boltzmann-Gibbs, exponencial, cuya media es la energía media del sistema. El código no ajusta una distribución teórica ni comprueba estadísticamente ese resultado: solo permite observar las energías y aplica un criterio numérico de estabilidad basado en histogramas.

## Cómo funciona el código

Se simulan intercambios aleatorios de energía entre agentes. Cada interacción conserva la energía total de la pareja, pero la reparte al azar entre sus dos integrantes. La simulación termina al alcanzar el máximo de rondas o cuando la distancia entre histogramas consecutivos queda por debajo de un umbral durante varios controles consecutivos.

### 1. `reshuffling_step(energies, rng)`

Esta función realiza una interacción:

1. `rng.choice(..., size=2, replace=False)` escoge dos agentes distintos.
2. `rng.random()` genera `epsilon`, un número aleatorio uniforme entre 0 y 1.
3. Suma las energías de ambos: `pair_energy = energies[i] + energies[j]`.
4. Reparte esa suma así:
   ```python
   energies[i] = epsilon * pair_energy
   energies[j] = (1 - epsilon) * pair_energy
   ```
   En forma matemática:
   $$
   E_i' = \varepsilon(E_i + E_j), \qquad
   E_j' = (1 - \varepsilon)(E_i + E_j).
   $$

La suma no cambia:
`epsilon * pair_energy + (1 - epsilon) * pair_energy = pair_energy`.
Por ejemplo, si la pareja tiene 2 unidades de energía y `epsilon` vale 0.3, después de la interacción sus energías son 0.6 y 1.4.

### 2. `run_simulation(...)`

Esta función configura y ejecuta la simulación. Sus parámetros predeterminados son:

- `n_agents=1000`: cantidad de agentes.
- `max_sweeps=2000`: máximo de rondas.
- `check_every_sweeps=20`: frecuencia con que se revisa el histograma.
- `tolerance=0.05`: umbral estricto para la distancia entre dos histogramas consecutivos; la distancia debe ser menor que este valor.
- `required_stable_checks=3`: cantidad de comparaciones consecutivas bajo el umbral que se exigen para declarar la convergencia.
- `seed=42`: semilla del generador de números aleatorios, útil para reproducir la secuencia en el mismo entorno de software.

La función verifica primero que haya al menos dos agentes, pues cada interacción requiere elegir una pareja. Luego crea el generador aleatorio y asigna una unidad de energía a cada agente:

```python
energies = np.ones(n_agents, dtype=float)
```

Con los valores predeterminados, la energía total inicial es 1000 y la energía media inicial es 1. El código calcula esa media una vez y la usa para expresar las energías en unidades de la media. Como las interacciones conservan la energía total, la media también permanece constante, salvo pequeñas diferencias de redondeo numérico.

La semilla fija el estado inicial del generador, pero no garantiza por sí sola resultados idénticos entre todas las versiones posibles de las bibliotecas o entornos de ejecución.

### 3. Qué es una ronda (*sweep*)

En cada ronda se realizan `n_agents` intercambios:

```python
for _ in range(n_agents):
    reshuffling_step(energies, rng)
```

Esto no significa que cada agente participe exactamente una vez: las parejas se vuelven a elegir al azar y un agente puede participar varias veces, o ninguna, durante una ronda. Por tanto, una ronda representa `n_agents` interacciones, no una actualización ordenada de todos los agentes.

### 4. Criterio de estacionariedad 

Cada `check_every_sweeps` rondas, el código construye un histograma de las energías actuales:

- Divide cada energía por `mean_energy`, que es la energía media inicial y permanece fija durante la simulación.
- Usa 20 intervalos entre 0 y 10, con ancho 0.5.
- Cuenta por separado los valores mayores que 10 en una categoría de desbordamiento.
- Divide los conteos por el número de agentes, de modo que cada categoría represente una proporción.

En el primer control solo guarda un histograma de referencia; todavía no calcula una distancia. En los controles siguientes calcula:

```python
0.5 * np.abs(current_histogram - previous_histogram).sum()
```

Esta es la distancia de variación total entre las distribuciones discretizadas en las categorías del histograma. Vale 0 si las proporciones de todas las categorías coinciden; cuanto mayor es, más difieren. Como se comparan proporciones, su valor está entre 0 y 1.

Si la distancia es estrictamente menor que `tolerance`, se incrementa `stable_checks`; si no, el contador vuelve a cero. Cuando el contador alcanza `required_stable_checks`, el código asigna `converged = True` y termina. Con los parámetros predeterminados, el primer histograma se guarda en la ronda 20 y las comparaciones comienzan en la ronda 40; hacen falta tres comparaciones consecutivas bajo el umbral para detenerse por convergencia.

Este es un criterio práctico de estabilidad del histograma, no una prueba matemática de que el sistema haya alcanzado un equilibrio definitivo. Además, al agrupar las energías en intervalos, el histograma puede no reflejar cambios pequeños dentro de una misma categoría. Si se alcanza `max_sweeps` antes de cumplir el criterio, la simulación termina igualmente y `converged` permanece en `False`.

Los límites de los intervalos se definen una sola vez mediante histogram_edges = np.linspace(0, 10, 21) y se reutilizan en cada control de la simulación. Así, los 20 bins regulares conservan los mismos límites y el mismo ancho de 0.5 unidades de energía media en todos los sweeps. Las energías mayores que 10 se cuentan por separado en una categoría de desbordamiento; esta categoría no es un bin regular de ancho 0.5.

### 5. Conservación de la energía y resultados

Al finalizar, el código vuelve a sumar las energías y calcula la diferencia respecto de la suma inicial. La instrucción `assert np.isclose(...)` verifica que ambas sumas coincidan dentro de las tolerancias numéricas indicadas (`rtol=1e-12` y `atol=1e-10`). Si la comprobación falla, se lanza un error indicando que no se conservó la energía.

La función devuelve una tupla con:

1. `energies`: energía final de cada agente.
2. `sweeps_completed`: rondas realizadas.
3. `converged`: indica si se cumplió el criterio de estabilidad.
4. `initial_total_energy`: energía total inicial.
5. `final_total_energy`: energía total final.
6. `last_distance`: última distancia calculada, o `None` si no hubo ninguna comparación.

### 6. Ejecución directa

El bloque `if __name__ == "__main__":` se ejecuta cuando el archivo se corre directamente, pero no cuando se importa desde otro módulo. Al ejecutar `test2.py`, se llama a `run_simulation()` con los valores predeterminados y se imprimen:

- las rondas realizadas;
- si se alcanzó el criterio de estabilidad;
- la energía total inicial y final;
- la diferencia entre ambas;
- la distancia del último control, si se llegó a calcular.

En conjunto, se trata de un modelo estocástico simplificado de redistribución de energía. Permite estudiar la evolución de una distribución bajo interacciones que conservan la energía total, sin que el criterio de parada implique por sí solo una verificación del equilibrio teórico.

## Parámetros usados

`tolerance=0.05` es el **umbral que decide cuánto pueden diferir dos histogramas consecutivos** para considerar que la distribución cambió poco.

El código calcula la distancia:

$$
D=\frac{1}{2}\sum_k |p_k^{(actual)}-p_k^{(anterior)}|
$$

donde cada $p_k$ es la proporción de agentes en una categoría del histograma. Si $D < 0.2$, cuenta ese control como estable. Necesita **tres controles consecutivos** que cumplan esa condición para detener la simulación.

Es un umbral para el cambio entre distribuciones agrupadas en bins. La distancia tiene un máximo de 1; intuitivamente, una distancia de 0.2 indica una diferencia apreciable entre las proporciones de los histogramas.

Usando una toleracia de 0.05 se puede cumplir el criterio de estacionariedad con 10 diferentes seeds. 