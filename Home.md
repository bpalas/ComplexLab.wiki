# Complexity Labs — Laboratorio Didáctico de Sistemas Complejos

**Complexity Labs** es una SPA interactiva (React + TypeScript + HTML5 Canvas)
para la enseñanza visual de sistemas complejos, redes y fenómenos emergentes.
Cada módulo es un experimento ejecutable donde los parámetros son manipulables
en tiempo real: el usuario no lee sobre complejidad, la *opera*.

---

## ¿Qué es un sistema complejo?

Un sistema complejo es un conjunto de componentes que interactúan localmente
y cuyo comportamiento colectivo **no puede deducirse sumando los comportamientos
individuales**. Formalmente, el operador del sistema $\mathcal{F}$ es
**no lineal**:

$$\mathcal{F}(A + B) \;\neq\; \mathcal{F}(A) + \mathcal{F}(B)$$

Esta no-linealidad tiene consecuencias radicales:

### Sensibilidad a condiciones iniciales

Dos trayectorias que parten infinitesimalmente cerca divergen de forma
exponencial. El exponente de Lyapunov $\lambda$ cuantifica esa tasa:

$$\delta(t) \approx \delta_0 \, e^{\lambda t}$$

- Si $\lambda > 0$: el sistema es **caótico** — el futuro lejano es
  impredecible en principio, no solo en práctica.
- Si $\lambda \leq 0$: el sistema converge o es neutro.

### Entropía y orden emergente

La entropía de Shannon mide la incertidumbre del estado de un sistema:

$$H = -\sum_{i} p_i \log_2 p_i$$

Los sistemas complejos interesantes operan **lejos del equilibrio**: no en
máxima entropía (ruido puro) ni en mínima (cristal muerto), sino en la zona
donde pueden almacenar información, adaptarse y generar estructura.

---

## ¿Qué es la emergencia?

Un fenómeno es **emergente** cuando una propiedad macroscópica aparece de las
interacciones microscópicas pero **no está codificada en ninguna regla local**.
Nadie programó "la sinapsis aprende"; programó $\Delta w = \eta \cdot c \cdot (1-w)$
y el aprendizaje *surge*.

### Formalización: Partial Information Decomposition (PID)

Dado un sistema con variables $X_1, X_2$ que informan sobre un target $Y$,
la información mutua total se descompone en:

$$I(X_1, X_2 \,;\, Y) = \underbrace{R}_{\text{redundancia}} + \underbrace{U_1}_{\text{única } X_1} + \underbrace{U_2}_{\text{única } X_2} + \underbrace{S}_{\text{sinergia}}$$

La **sinergia** $S$ es la parte de la información sobre $Y$ que solo existe
en la *combinación* $(X_1, X_2)$ y que ninguna variable porta sola.
Es la medida cuantitativa de la emergencia informacional.

> En el Módulo 2 del lab, la sinergia se estima por Monte Carlo: se compara
> la coordinación observada contra la que produciría el azar estructurado
> de los marginales individuales. Lo que supera esa línea base es sinergia pura.

---

## Niveles donde se refleja la complejidad

### Nivel I — Físico: termodinámica de no-equilibrio

Ilya Prigogine demostró que los sistemas disipativos (abiertos, con flujo de
energía) pueden **auto-organizarse** espontáneamente. Las estructuras disipativas
mantienen orden local a costa de exportar entropía al entorno:

$$\frac{dS_{\text{sistema}}}{dt} = \sigma - \Phi$$

donde $\sigma \geq 0$ es la producción interna de entropía y $\Phi$ es el flujo
de entropía exportado. Si $\Phi > \sigma$, el sistema puede reducir su propia
entropía — es decir, *ordenarse* — sin violar el segundo principio.

**Ejemplos:** patrones de Turing en reacciones químicas, convección de Bénard,
turbulencia estructurada.

---

### Nivel II — Biológico: redes neuronales y evolución

#### Regla de Hebb y plasticidad sináptica

La sinapsis entre dos neuronas $A$ y $B$ se refuerza cuando disparan
correlacionadas en el tiempo. La versión continua (STDP) pondera por el
retardo temporal $\Delta t = t_B - t_A$:

$$\Delta w =
\begin{cases}
+\eta \cdot e^{-|\Delta t|/\tau} \cdot (1 - w) & \text{si } \Delta t > 0 \quad \text{(LTP)} \\
-\eta \cdot e^{-|\Delta t|/\tau} \cdot w & \text{si } \Delta t < 0 \quad \text{(LTD)}
\end{cases}$$

- **LTP** (Long-Term Potentiation): $A$ antes que $B$ → causalidad → la sinapsis
  se potencia.
- **LTD** (Long-Term Depression): orden invertido → la sinapsis se debilita.

El **orden temporal importa**: la dirección causal queda grabada en el peso.
Al repetir la coactivación, $w$ crece hasta superar el umbral en que $A$ sola
puede disparar a $B$ — el nodo ha aprendido una *asociación*.

> Esto es exactamente lo que ocurre en el **Módulo 0** del lab. El usuario
> controla manualmente la coincidencia temporal y observa cómo la curva de
> peso cruza la línea de umbral.

#### Evolución como búsqueda en paisaje adaptativo

La aptitud $f(g)$ de un genotipo $g$ define un paisaje de alta dimensión.
La evolución es una búsqueda estocástica de máximos locales mediante
selección + mutación + deriva. La complejidad surge porque el paisaje es
*rugoso*: abundan los óptimos locales y las crestas de neutralidad.

---

### Nivel III — Cognitivo: aprendizaje y representación

A escala de red neuronal (Módulo 1), la misma regla hebbiana que opera
en dos nodos genera, en **420 nodos** interconectados, fenómenos cualitativamente
nuevos:

- **Rutas preferentes**: caminos que se consolidan por uso repetido mientras
  los demás decaen (`w ← w · (1 − λ·dt)`).
- **Resiliencia**: tras destruir el 30 % de enlaces al azar (*pruning*),
  las rutas consolidadas sobreviven porque tienen redundancia estructural.
- **Memoria distribuida**: la información no está en un nodo sino en el
  patrón de pesos de la red — no hay un lugar donde "vive" el recuerdo.

Esto refleja las propiedades de la memoria humana: robustez ante daño parcial,
degradación gradual, reconsolidación por uso.

---

### Nivel IV — Social: coordinación sin árbitro

El **Módulo 2** modela el problema de coordinación pura: cuatro agentes deben
converger en una elección idéntica sin comunicación directa, solo observando
el historial público de aciertos y fallos del grupo.

La arquitectura cognitiva de los agentes determina radicalmente el resultado:

| Arquitectura | Mecanismo | Comportamiento colectivo |
|---|---|---|
| **Homogénea** | Regla idéntica para todos | Alta redundancia, convergencia inestable |
| **Especialización** | Roles fijos (Analítico, Explorador, Conservador, Sintetizador) | Diferenciación estable, sinergia media |
| **Teoría de la Mente** | Cada agente modela probabilísticamente a sus pares | Re-convergencia casi instantánea, sinergia alta |

La **Teoría de la Mente** (ToM) produce sinergia máxima porque genera
*información conjunta irreducible*: el consenso emerge de modelar modelos,
no de seguir reglas. Ningún agente individual explica el resultado — es
genuinamente colectivo.

Este mecanismo aparece en mercados financieros, normas sociales espontáneas
y convenciones lingüísticas: el equilibrio focal de Schelling.

---

### Nivel V — Computacional: autómatas celulares y universalidad

Un autómata celular es una grilla de celdas con estado discreto
$s_i \in \{0,1\}$ que se actualiza sincrónicamente según una regla local:

$$s_i^{(t+1)} = f\!\left(s_{i-r}^{(t)}, \ldots, s_i^{(t)}, \ldots, s_{i+r}^{(t)}\right)$$

Con vecindad de radio $r=1$ y estados binarios existen $2^{2^3} = 256$ reglas
posibles. Wolfram las clasifica en cuatro clases:

| Clase | Comportamiento | Ejemplo |
|---|---|---|
| I | Orden absoluto — todo muere | Regla 0 |
| II | Estructuras periódicas estables | Regla 4 |
| III | Caos aparente, sin estructura | Regla 30 |
| **IV** | **Complejidad: estructuras locales que interactúan** | **Regla 110** |

La **Regla 110** es Turing-completa: puede simular cualquier cómputo.
El resultado más profundo es que la **complejidad computacional universal
emerge de una regla de tres bits**.

Stephen Wolfram propone que el universo físico podría ser, en el fondo,
un autómata celular de dimensión superior — su dinámica local generando
la física emergente que observamos.

---

## Conexión entre niveles

Los cinco niveles no son analogías superficiales. Comparten la misma
estructura matemática profunda:
Reglas locales simples
↓
Interacciones no lineales
↓
Acoplamiento fuera del equilibrio
↓
Patrones macroscópicos no programados ← EMERGENCIA
↓
Comportamiento colectivo irreducible ← COMPLEJIDAD

La plasticidad sináptica, la auto-organización disipativa, la coordinación
social y la computación universal son instancias del mismo fenómeno visto
a distintas escalas. Complexity Labs hace cada nivel *observable y
manipulable* en tiempo real.
---
## Módulos del laboratorio
| Módulo | Experimento | Concepto central |
|---|---|---|
| **0 — Sinapsis** | Dos neuronas, STDP, control manual de coincidencia temporal | Causalidad, aprendizaje asociativo, umbral |
| **1 — Red** | 420 nodos, aprendizaje hebbiano, pruning masivo | Memoria distribuida, resiliencia, decaimiento |
| **2 — Agentes** | 4 agentes, coordinación sin comunicación, PID | Emergencia social, sinergia, Teoría de la Mente |
| **3 — Autómata** | Reglas de Wolfram, espacio de parámetros | Universalidad, clases de complejidad |
---
*Complexity Labs — Laboratorio de Sistemas Complejos*