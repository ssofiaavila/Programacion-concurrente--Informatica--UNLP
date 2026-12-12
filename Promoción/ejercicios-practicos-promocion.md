# Programación Concurrente: ejercicios prácticos para la promoción

Todos los tipos de ejercicio que pueden aparecer en el examen teórico de promoción, con:
- **el método** para resolverlos,
- **los ejercicios reales** de las promos 2022, 2024 y 2025 **resueltos**,
- **ejercicios nuevos para que resuelvas vos**, con la respuesta escondida (tocá "Ver respuesta" recién después de intentarlo).

## Índice

1. [Analizar soluciones de sección crítica](#1-analizar-soluciones-de-sección-crítica) (≈30% del examen)
2. [Métricas: speedup, eficiencia y Amdahl](#2-métricas-speedup-eficiencia-y-amdahl) (25-30%)
3. [Heartbeat en grilla](#3-heartbeat-en-grilla)
4. [Códigos cortos para saber de memoria](#4-códigos-cortos-para-saber-de-memoria)
5. [Mini ejercicios de teoría](#5-mini-ejercicios-de-teoría)

---

## 1. Analizar soluciones de sección crítica

### Método

Para cada código, revisá las 4 propiedades **en este orden** y buscá una **intercalación concreta** que rompa alguna:

| Pregunta | Si la respuesta es "sí", falla… |
|---|---|
| ¿Pueden quedar **dos** procesos en la SC a la vez? | Exclusión mutua |
| ¿Pueden quedar **todos esperando para siempre**? | Ausencia de deadlock |
| ¿Alguien tiene que **esperar aunque la SC esté libre** y nadie más quiera entrar? | Ausencia de demora innecesaria |
| ¿Algún proceso puede **quedar afuera para siempre** mientras otros entran? | Eventual entrada |

**Cosas para mirar siempre:**
- Una **consulta y una asignación separadas** (`while (x) skip; x = true;`): otro proceso se puede meter en el medio.
- En soluciones con **Admin**: ¿espera a que el proceso **salga** antes de dar otro permiso? ¿Avanza al siguiente (`i = (i+1) mod n`) o espera siempre al mismo? ¿Empieza siempre desde 0?
- Índices que **no tienen `mod`** y se salen de rango.
- El **orden** de dos asignaciones: ¿puede el otro proceso actuar entre las dos?

**Cómo escribir la respuesta:** "No es correcto, viola X. Intercalación: P1 hace…, después P2 hace…, entonces…".

---

### Promo 2024: tres soluciones con proceso Admin

Las tres comparten estas variables y este código de Worker:

```
bool aviso[100] = ([100] false);
bool libre = true;

Process Worker[id: 0..99] {
  while (true) {
    SNC;
    aviso[id] = true;            -- pido entrar
    while (aviso[id]) skip;      -- espero que el Admin me dé permiso (lo pone en false)
    SC;
    libre = true;                -- aviso que salí
  }
}
```

Solo cambia el Admin.

#### Ejemplo 1

```
Process Admin {
  int i = 0;
  while (true) {
    while (not aviso[i]) i = (i+1) mod 100;
    aviso[i] = false;
    libre = false;
  }
}
```

**No es correcto: viola la exclusión mutua.**
El Admin da permiso y pone `libre = false`, pero **nunca espera** a que el proceso salga (no hay `while (not libre)`). Vuelve enseguida a buscar a otro.

**Intercalación:** W3 pide entrar. El Admin pone `aviso[3] = false` y W3 entra a la SC. El Admin sigue recorriendo, encuentra que W7 pidió entrar y pone `aviso[7] = false`. W7 entra mientras W3 sigue adentro: **dos en la SC**.

#### Ejemplo 2

```
Process Admin {
  int i = 0;
  while (true) {
    while (not aviso[i]) i = (i+1) mod 100;
    aviso[i] = false;
    libre = false;
    while (not libre) skip;      -- espero que salga
  }
}
```

**La idea es correcta, pero tiene una carrera que puede causar deadlock.** Conviene responder las dos cosas:

- **Lo que sí cumple:** exclusión mutua (el Admin espera `libre` antes de dar otro permiso), sin demora innecesaria (recorre buscando a quien pida) y eventual entrada (recorre en ronda con `mod 100`).
- **El problema:** el Admin pone `aviso[i] = false` (da permiso) **antes** de poner `libre = false`.

**Intercalación:** el Admin pone `aviso[3] = false`. W3, que es rápido, ve el permiso, ejecuta toda su SC y pone `libre = true`, **antes** de que el Admin ejecute `libre = false`. Recién ahí el Admin pone `libre = false` y queda esperando `while (not libre)` **para siempre**, porque W3 ya salió. Ningún otro proceso vuelve a recibir permiso: **deadlock** (y por lo tanto también falla la eventual entrada).

**Cómo se arregla:** invertir el orden en el Admin, primero `libre = false;` y después `aviso[i] = false;`.

> En algunas resoluciones este ejemplo figura como "correcto", porque no consideran esa carrera. Si en el examen escribís que la idea es correcta y agregás la intercalación de la carrera, cubrís las dos lecturas.

#### Ejemplo 3

```
Process Admin {
  int i = 0;
  while (true) {
    while (not aviso[i]) skip;   -- ¡espera al proceso i, no avanza!
    aviso[i] = false;
    libre = false;
    while (not libre) skip;
    i = (i+1) mod 100;
  }
}
```

**No es correcto: viola la ausencia de demora innecesaria.**
El Admin espera **a un proceso en particular** (el i actual) en lugar de buscar a cualquiera que pida. Los procesos tienen que entrar en orden estricto: 0, 1, 2…

**Intercalación:** el Admin está en `i = 0`. W0 está en su SNC y no quiere entrar; W5 pide entrar. Aunque la SC está libre y nadie más la quiere, W5 tiene que esperar a que W0 pida, entre y salga, y después a que pasen W1 a W4.

- **Exclusión mutua:** se cumple (espera `libre`).
- **Eventual entrada:** se cumple, porque cada proceso repite su ciclo infinitamente (las SNC terminan), así que todos terminan pidiendo y les llega su turno en la ronda.
- Además tiene la **misma carrera** de `aviso[i] = false` antes de `libre = false` que el ejemplo 2.

---

### Promo 2025: cinco soluciones

#### Ejemplo 1: flags para dos procesos

```
bool aviso[2] = ([2] false);
Process Worker[id: 0..1] {
  while (true) {
    SNC;
    aviso[id] = true;
    while (aviso[1-id]) skip;
    SC;
    aviso[id] = false;
  }
}
```

**No es correcto: puede haber deadlock.**
- **Exclusión mutua:** se cumple. Para entrar, el otro tiene que tener su aviso en false, y cada uno pone el suyo en true antes de mirar.
- **Intercalación del deadlock:** W0 pone `aviso[0] = true`. W1 pone `aviso[1] = true`. W0 mira `aviso[1]`: true, espera. W1 mira `aviso[0]`: true, espera. **Los dos esperan para siempre.**
- Como consecuencia, tampoco se cumple la eventual entrada. Es el "intento 1" del tie-breaker: le falta la variable `ultimo` para desempatar.

#### Ejemplo 2: cola

```
cola c;
Process Worker[id: 0..99] {
  int aux;
  while (true) {
    SNC;
    push(c, id);                  -- me pongo en la fila
    while (top(c) <> id) skip;    -- espero ser el primero
    SC;
    pop(c, aux);                  -- salgo de la fila
  }
}
```

**Es correcto, asumiendo que las operaciones de la cola (`push`, `pop`, `top`) son atómicas.**
- **Exclusión mutua:** solo el que está primero en la cola entra, y no sale de la cola hasta terminar la SC.
- **Sin deadlock:** si hay alguien en la cola, el primero puede entrar.
- **Sin demora innecesaria:** si estoy solo, al hacer `push` quedo primero y entro enseguida.
- **Eventual entrada:** la cola es FIFO, así que se atiende en orden de llegada (como el algoritmo Ticket). Alcanza con fairness débil, porque cuando quedo primero, sigo primero hasta entrar.

> Si las operaciones de la cola **no** fueran atómicas, dos `push` simultáneos podrían corromper la cola. Conviene aclarar el supuesto.

#### Ejemplo 3: con Admin y variable act

```
bool aviso[100] = ([100] false);
int act = -1;

Process Worker[id: 0..99] {
  while (true) {
    SNC;
    aviso[id] = true;
    while (aviso[id]) skip;
    SC;
    act = -1;                     -- aviso que salí
  }
}

Process Admin {
  while (true) {
    act = 0;                                   -- ¡siempre empieza desde 0!
    while (not aviso[act]) act = (act+1) mod 100;
    aviso[act] = false;
    while (act <> -1) skip;                    -- espero que salga
  }
}
```

**No es correcto: viola la eventual entrada.**
En cada vuelta el Admin **vuelve a empezar desde 0**, así que siempre favorece a los procesos de id más chico.

**Intercalación:** W99 pide entrar. Pero cada vez que el Admin empieza a recorrer desde 0, encuentra antes a algún proceso de id bajo que volvió a pedir (por ejemplo W2 y W5, que alternan constantemente) y le da el permiso. Si eso se repite siempre, **W99 no entra nunca** (inanición).

- **Exclusión mutua:** se cumple (espera `act == -1`).
- **Sin deadlock:** se cumple. Aunque el Worker termine antes de que el Admin llegue al `while (act <> -1)`, `act` queda en -1 y el Admin sigue.
- **Sin demora innecesaria:** se cumple (recorre buscando a quien pida).

#### Ejemplo 4: turno sin mod

```
int turno = 0;
Process Worker[id: 0..99] {
  while (true) {
    SNC;
    while (turno <> id) skip;
    SC;
    turno = (turno + 1);          -- ¡sin mod 100!
  }
}
```

**No es correcto: viola la ausencia de demora innecesaria y, además, termina en deadlock.**
- **Demora innecesaria:** los procesos entran en orden estricto 0, 1, 2… Si `turno = 5` y W5 está en su SNC, W8 tiene que esperar aunque la SC esté libre.
- **Deadlock:** después de que entra W99, `turno` pasa a valer **100**, y ningún proceso tiene id 100. **Todos quedan esperando para siempre.** El error es la falta de `mod 100`.
- **Eventual entrada:** también falla, por el deadlock.
- **Exclusión mutua:** se cumple, porque `turno` vale un solo id a la vez.

#### Ejemplo 5: variable ocupado

```
bool ocupado = false;
Process Worker[id: 0..99] {
  while (true) {
    SNC;
    while (ocupado) skip;
    ocupado = true;
    SC;
    ocupado = false;
  }
}
```

**No es correcto: viola la exclusión mutua.**
**Intercalación:** W0 evalúa `while (ocupado)` y ve false. Antes de que haga `ocupado = true`, W1 evalúa lo mismo y también ve false. Los dos ponen `ocupado = true` y **entran juntos**. La consulta y la asignación no son atómicas (habría que usar `<await (not ocupado) ocupado = true;>` o Test & Set).
Además, tampoco garantiza eventual entrada: no ordena a los que esperan.

---

### Promo 2022: escribir una solución con coordinador

**Enunciado:** desarrollar una solución de grano fino, solo con variables compartidas (sin await, TS, semáforos ni monitores), usando un coordinador: el proceso avisa que quiere entrar, espera permiso y, al terminar, avisa que salió.

```
bool quiero[1:n] = ([n] false), permiso[1:n] = ([n] false);

process SC[i = 1 to n] {
  while (true) {
    quiero[i] = true;               -- aviso que quiero entrar
    while (not permiso[i]) skip;    -- espero permiso
    SC;
    permiso[i] = false;             -- aviso que salí
    SNC;
  }
}

process Coordinador {
  int i = 1;
  while (true) {
    while (not quiero[i]) i = i mod n + 1;    -- busco en ronda quién quiere
    quiero[i] = false;                        -- tomé su pedido
    permiso[i] = true;                        -- le doy permiso
    while (permiso[i]) skip;                  -- espero que salga
    i = i mod n + 1;                          -- sigo por el próximo
  }
}
```

**Por qué funciona:**
- Cada variable la "baja" quien no la "subió" (el coordinador baja `quiero`, el proceso baja `permiso`). Así, si un proceso vuelve rápido a pedir, su pedido nuevo no se confunde con el viejo.
- El coordinador no da otro permiso hasta que el que está adentro sale → **exclusión mutua**.
- Recorre en ronda y, después de atender a uno, avanza → **eventual entrada**.
- No tiene la carrera del ejemplo 2 de 2024: la única señal de salida es `permiso[i] = false`, y el coordinador la espera después de haberla puesto en true.

---

### Para resolver vos: sección crítica

Para cada código, indicá si es correcto y, si no, qué propiedad viola y por qué.

**Ejercicio SC-1: turnos alternados para dos procesos**
```
int turno = 0;
Process P[i: 0..1] {
  while (true) {
    SNC;
    while (turno <> i) skip;
    SC;
    turno = 1 - i;
  }
}
```

<details><summary>Ver respuesta</summary>

**No es correcto: viola la ausencia de demora innecesaria.** Alternan en forma estricta: 0, 1, 0, 1… Si `turno = 0` y P0 está en su SNC (no quiere entrar), P1 tiene que esperar aunque la SC esté libre.
Cumple exclusión mutua (turno vale un solo valor) y no tiene deadlock. Como las SNC terminan, cada proceso eventualmente pide, así que la eventual entrada se cumple.
</details>

**Ejercicio SC-2: primero miro, después marco**
```
bool flag[2] = ([2] false);
Process P[i: 0..1] {
  while (true) {
    SNC;
    while (flag[1-i]) skip;
    flag[i] = true;
    SC;
    flag[i] = false;
  }
}
```

<details><summary>Ver respuesta</summary>

**No es correcto: viola la exclusión mutua.** P0 mira `flag[1]`: false. P1 mira `flag[0]`: false. P0 pone `flag[0] = true` y entra. P1 pone `flag[1] = true` y entra. **Los dos en la SC.** Mirar y marcar no es atómico.
</details>

**Ejercicio SC-3: tie-breaker con el orden cambiado**
```
bool in[2] = ([2] false);  int ultimo = 0;
Process P[i: 0..1] {
  while (true) {
    SNC;
    ultimo = i;                              -- primero ultimo...
    in[i] = true;                            -- ...después el flag
    while (in[1-i] and ultimo == i) skip;
    SC;
    in[i] = false;
  }
}
```

<details><summary>Ver respuesta</summary>

**No es correcto: viola la exclusión mutua.**
Intercalación: P0 pone `ultimo = 0`. P1 pone `ultimo = 1`, pone `in[1] = true`, mira `in[0]`: false, **entra**. P0 pone `in[0] = true`, mira: `in[1]` es true pero `ultimo == 0` es false (vale 1), así que **entra**. Los dos adentro.
En el tie-breaker correcto, el flag se pone **antes** que `ultimo`.
</details>

**Ejercicio SC-4: ticket sin Fetch & Add**
```
int numero = 1, proximo = 1, turno[1:n] = ([n] 0);
Process P[i = 1 to n] {
  while (true) {
    SNC;
    turno[i] = numero;            -- dos pasos separados
    numero = numero + 1;
    while (turno[i] <> proximo) skip;
    SC;
    proximo = proximo + 1;
  }
}
```

<details><summary>Ver respuesta</summary>

**No es correcto: viola la exclusión mutua.** P1 hace `turno[1] = numero` (1). P2 hace `turno[2] = numero` (1). Los dos sacaron el **mismo número**. Cuando `proximo` vale 1, **entran los dos**. Sacar número tiene que ser atómico: `turno[i] = FA(numero, 1)`.
</details>

**Ejercicio SC-5: Admin que recorre y espera la salida**
```
bool pide[100] = ([100] false), ok[100] = ([100] false);
Process Worker[id: 0..99] {
  while (true) {
    SNC;
    pide[id] = true;
    while (not ok[id]) skip;
    SC;
    ok[id] = false;
  }
}
Process Admin {
  int i = 0;
  while (true) {
    while (not pide[i]) i = (i+1) mod 100;
    pide[i] = false;
    ok[i] = true;
    while (ok[i]) skip;
    i = (i+1) mod 100;
  }
}
```

<details><summary>Ver respuesta</summary>

**Es correcto.** Es la misma estructura que la solución con coordinador de 2022.
- Exclusión mutua: el Admin espera que `ok[i]` vuelva a false (el proceso salió) antes de dar otro permiso.
- Sin deadlock: si alguien pide, el Admin lo encuentra recorriendo.
- Sin demora innecesaria: el Admin busca a cualquiera que pida, no a uno en particular.
- Eventual entrada: recorre en ronda y avanza después de atender a uno.
</details>

---

## 2. Métricas: speedup, eficiencia y Amdahl

### Fórmulas

| Qué | Fórmula | Rango |
|---|---|---|
| **Speedup** | S = Ts / Tp | 0 a p (p = procesadores) |
| **Eficiencia** (procesadores iguales) | E = S / p | 0 a 1 |
| **Eficiencia** (procesadores distintos) | E = S / S_óptimo | 0 a 1 |
| **Speedup óptimo** | S_óptimo = Σ (velocidad de cada uno / velocidad del más rápido) = Σ (costo del más rápido / costo de cada uno) | — |
| **Amdahl** | S(p) = 1 / (f + (1 − f) / p); límite = 1 / f | f = fracción **secuencial** |

### Receta del ejercicio completo

1. **Operaciones:** contá solo la instrucción indicada × las vueltas de los loops. Con P procesos, cada uno hace 1/P.
2. **Costo por iteración** de cada procesador: sumá los tiempos de las operaciones que tiene la instrucción.
3. **Ts** = todo el trabajo en el **más rápido**.
4. **Tp** = el **máximo** de los tiempos.
5. **S** = Ts / Tp, **S_óptimo**, **E** = S / S_óptimo.
6. **Mejorar:** repartir filas **proporcionales a la velocidad**. Filas de cada uno = n × (su velocidad relativa / S_óptimo). Recalcular: todos tardan lo mismo, S = S_óptimo y E = 1.

**Errores típicos:** Ts con un procesador cualquiera; Tp como suma o promedio; dividir por P con procesadores distintos; en Amdahl, tomar la parte paralelizable como f.

---

### Promo 2022 (resuelto)

Producto de matrices, contar solo `c[i,j] = c[i,j] + (a[i,Z] * b[Z,j])` (1 asignación, 1 suma, 1 producto), n = 640, P = 8.
P1-P2: 2/4/8 · P3-P6: 4/8/16 (la mitad de potentes) · P7-P8: 1/2/4 (el doble).

| Paso | Resultado |
|---|---|
| Operaciones con P=1 | n³ = 262.144.000 de cada una |
| Operaciones con P=8 | n³/8 = 32.768.000 de cada una, por procesador |
| Costo por iteración | P1-P2: 14 · P3-P6: 28 · P7-P8: 7 |
| Tiempos | P1-P2: 1,75 n³ · P3-P6: 3,5 n³ · P7-P8: 0,875 n³ |
| Ts (en P7) | 7 n³ = 1.835.008.000 |
| Tp (máximo) | 3,5 n³ = 917.504.000 |
| S | 7 / 3,5 = **2** |
| S_óptimo | 0,5·2 + 0,25·4 + 1·2 = **4** |
| E | 2 / 4 = **0,5** |
| Rebalanceo | P7-P8: 160 filas · P1-P2: 80 · P3-P6: 40 (total 640) |
| Nuevo Tp | 1,75 n³ (todos igual) |
| Nuevo S y E | S = 4 · E = **1** |

---

### Promo 2024 (resuelto)

```
int a[n,n], b[n,n];       -- datos cargados
int d[n,n], e[n,n];
process worker[w: 0..P-1] {
  int x, y;
  int primera = w * (n/P);
  int ultima = primera + (n/P) - 1;
  for (x = primera; x <= ultima; x++)
    for (y = 0; y < n; y++) {
      d[x,y] = a[x,y] + b[x,y];
      e[x,y] = a[x,y] * b[x,y];
    }
}
```
n = 1000. Solo cuentan las operaciones dentro del `for y`.
P1-P4: asignación 2, suma 4, producto 8 · P5-P8: la mitad de potentes (4, 8, 16) · P9-P10: el doble de potentes (1, 2, 4).

**a) Operaciones.** Por cada vuelta del `for y` hay **2 asignaciones** (d y e), **1 suma** y **1 producto**. Se ejecuta n · n = 1.000.000 veces.
- **P = 1:** 2.000.000 asignaciones, 1.000.000 sumas, 1.000.000 productos.
- **P = 10:** cada uno hace n/P = 100 filas × 1000 = 100.000 vueltas → **200.000 asignaciones, 100.000 sumas, 100.000 productos**.

**b) Tiempos.** Costo por vuelta = 2 × t_asig + t_suma + t_prod:

| Procesadores | Costo por vuelta | Tiempo con 100.000 vueltas |
|---|---|---|
| P1-P4 | 2·2 + 4 + 8 = 16 | 1.600.000 |
| P5-P8 | 2·4 + 8 + 16 = 32 | **3.200.000** |
| P9-P10 | 2·1 + 2 + 4 = 8 | 800.000 |

- **Ts** = todo en el más rápido (P9): 1.000.000 × 8 = **8.000.000**
- **Tp** = máximo = **3.200.000** (lo marcan P5-P8)

**c) Speedup y eficiencia.**
- S = 8.000.000 / 3.200.000 = **2,5**
- Velocidades relativas a P9 (costo 8): P1-P4 = 8/16 = 0,5 · P5-P8 = 8/32 = 0,25 · P9-P10 = 1
- S_óptimo = 4·0,5 + 4·0,25 + 2·1 = **5**
- E = 2,5 / 5 = **0,5**

**d) Mejora.** Filas proporcionales a la velocidad: n × (velocidad / 5).

| Procesadores | Filas cada uno | Tiempo |
|---|---|---|
| P1-P4 | 1000 × 0,5/5 = **100** | 100 × 1000 × 16 = 1.600.000 |
| P5-P8 | 1000 × 0,25/5 = **50** | 50 × 1000 × 32 = 1.600.000 |
| P9-P10 | 1000 × 1/5 = **200** | 200 × 1000 × 8 = 1.600.000 |

Comprobación: 4·100 + 4·50 + 2·200 = 1000. Nuevo Tp = 1.600.000 → **S = 5**, **E = 5 / 5 = 1**.

```
int filas[0:9] = (100, 100, 100, 100, 50, 50, 50, 50, 200, 200);
process worker[w: 0..P-1] {
  int primera = suma(filas[0 : w-1]);       -- filas de los anteriores
  int ultima = primera + filas[w] - 1;
  ... (mismo cuerpo) ...
}
```

> **Cuidado:** una resolución que circula calcula Ts con P1 (16.000.000) y la eficiencia dividiendo por 10. Ts va con el procesador **más rápido** y, con procesadores distintos, se divide por **S_óptimo**.

---

### Promo 2025 (resuelto)

```
int datos[n];
process worker[id: 0..P-1] {
  int desde = id * (n/P);
  int hasta = (id+1) * (n/P);
  for (int i = desde; i < hasta; i++)
    for (int j = 0; j < n; j++)
      ProcesarDato(i, j, datos[i]);
}
```
n = 1000, P = 5. Tiempo de cada `ProcesarDato`: P0 y P1: 2 minutos · P2: 1 minuto · P3 y P4: 4 minutos. Solo cuenta el tiempo de `ProcesarDato`.

**a) Tiempo secuencial y paralelo.**
- Llamadas totales: n · n = 1.000.000.
- Cada worker: n/P = 200 filas × 1000 = **200.000 llamadas**.

| Procesador | Minutos por llamada | Tiempo |
|---|---|---|
| P0, P1 | 2 | 400.000 |
| P2 | 1 | 200.000 |
| P3, P4 | 4 | **800.000** |

- **Ts** = todo en el más rápido (P2): 1.000.000 × 1 = **1.000.000 minutos**
- **Tp** = máximo = **800.000 minutos** (P3 y P4)

**b) Speedup y eficiencia.**
- S = 1.000.000 / 800.000 = **1,25**
- Velocidades relativas a P2: P0, P1 = 1/2 = 0,5 · P2 = 1 · P3, P4 = 1/4 = 0,25
- S_óptimo = 0,5 + 0,5 + 1 + 0,25 + 0,25 = **2,5**
- E = 1,25 / 2,5 = **0,5**

**c) Mejora.** Filas = 1000 × (velocidad / 2,5):

| Procesador | Filas | Tiempo |
|---|---|---|
| P0, P1 | 1000 × 0,5/2,5 = **200** | 200 × 1000 × 2 = 400.000 |
| P2 | 1000 × 1/2,5 = **400** | 400 × 1000 × 1 = 400.000 |
| P3, P4 | 1000 × 0,25/2,5 = **100** | 100 × 1000 × 4 = 400.000 |

Comprobación: 200 + 200 + 400 + 100 + 100 = 1000. Nuevo Tp = 400.000 → **S = 1.000.000 / 400.000 = 2,5**, **E = 2,5 / 2,5 = 1**.

```
int filas[0:4] = (200, 200, 400, 100, 100);
process worker[id: 0..P-1] {
  int desde = suma(filas[0 : id-1]);
  int hasta = desde + filas[id];
  ... (mismo cuerpo) ...
}
```

---

### Para resolver vos: métricas

#### Rápidos

**M-1.** Un programa tarda 120 segundos con un procesador y 40 segundos con 4 procesadores iguales. ¿Speedup? ¿Eficiencia?

<details><summary>Ver respuesta</summary>

S = 120 / 40 = **3**. E = 3 / 4 = **0,75**: los procesadores hacen trabajo útil el 75% del tiempo.
</details>

**M-2.** Con 8 procesadores iguales se logra un speedup de 6. ¿Cuál es la eficiencia? ¿Es lineal, sublineal o superlineal?

<details><summary>Ver respuesta</summary>

E = 6 / 8 = **0,75**. Es **sublineal** (S < p).
</details>

**M-3.** Hay 3 procesadores rápidos y 2 que tardan el triple. ¿Cuál es el S_óptimo?

<details><summary>Ver respuesta</summary>

Cada rápido vale 1 y cada lento vale 1/3. S_óptimo = 1 + 1 + 1 + 1/3 + 1/3 = **3,67** (11/3).
</details>

**M-4.** Ley de Amdahl: un algoritmo tarda 2000 unidades de tiempo y el 75% es paralelizable. ¿Cuál es el límite de mejora? ¿Y el speedup con 3 procesadores?

<details><summary>Ver respuesta</summary>

f = 0,25 (la parte **secuencial**). Límite = 1 / 0,25 = **4**: nunca bajará de 500 u.t.
Con 3 procesadores: S = 1 / (0,25 + 0,75/3) = 1 / (0,25 + 0,25) = 1 / 0,5 = **2**. En tiempos: 500 + 1500/3 = 1000 u.t. → 2000 / 1000 = 2.
</details>

**M-5.** Ley de Amdahl: el 95% de un programa es paralelizable. ¿Límite de speedup?

<details><summary>Ver respuesta</summary>

f = 0,05 → límite = 1 / 0,05 = **20**.
</details>

**M-6.** Una solución tiene S = p − 4 y otra S = p / 3. ¿Cuál es más eficiente al crecer p? ¿Desde qué p conviene la primera?

<details><summary>Ver respuesta</summary>

E₁ = (p − 4)/p = 1 − 4/p, que tiende a 1. E₂ = 1/3, constante. La primera es más eficiente cuando 1 − 4/p > 1/3 ⇔ 4/p < 2/3 ⇔ **p > 6**. Para p grande, gana claramente la primera.
</details>

**M-7.** Una solución tiene S = 1/p y otra S = 1/p². ¿Cuál se comporta mejor al crecer p?

<details><summary>Ver respuesta</summary>

E₁ = 1/p², E₂ = 1/p³. Las dos son malas (el paralelo es **más lento** que el secuencial, S < 1), pero **1/p** empeora más despacio, así que es "menos mala".
</details>

#### Ejercicio completo M-8 (estilo promo con matrices)

```
process worker[w = 1 to P] {
  int primera = (w-1)*(n/P) + 1;  int ultima = primera + (n/P) - 1;
  for [i = primera to ultima]
    for [j = 1 to n]
      for [k = 1 to n]
        c[i,j] = c[i,j] + a[i,k] * b[k,j];     -- contar solo esta
}
```
n = 660, P = 6.
P1 y P2: asignación 1, suma 2, producto 3 · P3 y P4: el doble de lentos (2, 4, 6) · P5 y P6: el triple de lentos (3, 6, 9).

a) Operaciones con P = 1 y por procesador con P = 6. b) Ts y Tp. c) Speedup y eficiencia. d) Rebalanceo y recálculo.

<details><summary>Ver respuesta</summary>

**a)** La instrucción tiene 1 asignación, 1 suma y 1 producto, y se ejecuta n³ = 660³ = **287.496.000** veces. Con P = 6, cada procesador: n³/6 = **47.916.000** de cada una.

**b)** Costo por vuelta: P1-P2 = 6 · P3-P4 = 12 · P5-P6 = 18.
- Tiempos: P1-P2 = 6 · n³/6 = n³ · P3-P4 = 2n³ · P5-P6 = 3n³.
- **Ts** = 6 n³ = **1.724.976.000** (en P1).
- **Tp** = 3 n³ = **862.488.000** (P5-P6).

**c)** S = 6n³ / 3n³ = **2**. Velocidades: P1-P2 = 1 · P3-P4 = 6/12 = 0,5 · P5-P6 = 6/18 = 1/3. S_óptimo = 2 + 1 + 2/3 = **11/3 ≈ 3,67**. E = 2 / (11/3) = **6/11 ≈ 0,545**.

**d)** Filas = 660 × velocidad / (11/3):
- P1-P2: 660 × 1 × 3/11 = **180** cada uno
- P3-P4: 660 × 0,5 × 3/11 = **90** cada uno
- P5-P6: 660 × (1/3) × 3/11 = **60** cada uno
- Comprobación: 2·180 + 2·90 + 2·60 = 660.

Tiempos: P1 = 180 × 660² × 6 = 470.448.000 · P3 = 90 × 660² × 12 = 470.448.000 · P5 = 60 × 660² × 18 = 470.448.000.
Nuevo Tp = 470.448.000 → S = 1.724.976.000 / 470.448.000 = **11/3 ≈ 3,67** → E = **1**.
</details>

#### Ejercicio completo M-9 (estilo promo con ProcesarDato)

```
process worker[id: 0..P-1] {
  int desde = id * (n/P);  int hasta = (id+1) * (n/P);
  for (int i = desde; i < hasta; i++)
    for (int j = 0; j < n; j++)
      ProcesarDato(i, j);
}
```
n = 1100, P = 4. Tiempo de `ProcesarDato`: P0 y P1: 1 minuto · P2: 2 minutos · P3: 4 minutos.

a) Ts y Tp. b) Speedup y eficiencia. c) Rebalanceo y recálculo.

<details><summary>Ver respuesta</summary>

**a)** Llamadas totales: 1100² = 1.210.000. Cada worker: 275 filas × 1100 = 302.500 llamadas.
- Tiempos: P0, P1 = 302.500 · P2 = 605.000 · P3 = **1.210.000**.
- **Ts** = 1.210.000 × 1 = **1.210.000** (en P0).
- **Tp** = **1.210.000** (P3).

**b)** S = 1.210.000 / 1.210.000 = **1**: ¡no se ganó nada! P3 tarda lo mismo que un procesador rápido haciendo todo. Velocidades: 1, 1, 0,5, 0,25 → S_óptimo = **2,75**. E = 1 / 2,75 ≈ **0,36**.

**c)** Filas = 1100 × velocidad / 2,75: P0 y P1 = **400** · P2 = **200** · P3 = **100** (total 1100).
Tiempos: P0 = 400 × 1100 × 1 = 440.000 · P2 = 200 × 1100 × 2 = 440.000 · P3 = 100 × 1100 × 4 = 440.000.
Nuevo Tp = 440.000 → S = 1.210.000 / 440.000 = **2,75** → E = **1**.
</details>

---

## 3. Heartbeat en grilla

### Qué hay que saber

- **Rondas = diámetro:** **2(n−1)** con 4 vecinos; **n−1** con 8 vecinos (diagonales).
- **PMA**, justificando: con PMS, si todos envían a la vez, deadlock.
- **Mensajes por ronda** = suma de la cantidad de vecinos de cada proceso.

### Promo 2025 (resuelto): máximo con 4 vecinos

**Enunciado:** n² procesos en grilla cuadrada; cada uno se comunica con izquierdo, derecho, arriba y abajo (esquinas: 2 vecinos; bordes: 3). Cada uno tiene un valor v. Escribir un heartbeat que calcule el máximo; al terminar, todos deben conocerlo.

```
chan valores[1:n, 1:n](int);                 -- un canal de entrada por proceso (PMA)

process P[i = 1 to n, j = 1 to n] {
  int v;                                      -- valor local
  int max = v, nuevo;
  int rondas = 2*(n-1);                       -- diámetro con 4 vecinos
  for [k = 1 to rondas] {
    for [cada vecino (x,y) de (i,j)]
      send valores[x,y](max);                 -- envío lo que sé
    for [cada vecino de (i,j)] {
      receive valores[i,j](nuevo);            -- recibo de cada vecino
      if (nuevo > max) max = nuevo;
    }
  }
}
```

**Justificación de PMA:** el send no bloquea, así que todos pueden enviar primero y después recibir. Con PMS, todos quedarían bloqueados en el envío esperando que el vecino reciba.

**Mensajes (si lo piden):** por ronda, 4 esquinas × 2 + 4(n−2) bordes × 3 + (n−2)² interiores × 4 = **4n(n−1)**. En total: 2(n−1) × 4n(n−1) = **8n(n−1)²**.

### Variante autos y motos (1er semestre 2024 y finales)

Cada esquina tiene autos y motos; 8 vecinos (esquinas: 3; bordes: 5). Todos deben conocer la esquina con más autos y la esquina con menos motos.

```
chan datos[1:n, 1:n](int, int, int, int, int, int);   -- maxA, xA, yA, minM, xM, yM

process P[i = 1 to n, j = 1 to n] {
  int autos, motos;
  int mA = autos, xA = i, yA = j;
  int mM = motos, xM = i, yM = j;
  int a, ax, ay, m, mx, my;
  for [k = 1 to n-1] {                                  -- diámetro con diagonales
    for [cada vecino (x,y)]  send datos[x,y](mA, xA, yA, mM, xM, yM);
    for [cada vecino] {
      receive datos[i,j](a, ax, ay, m, mx, my);
      if (a > mA) { mA = a; xA = ax; yA = ay; }
      if (m < mM) { mM = m; xM = mx; yM = my; }
    }
  }
}
```

- **Mensajes por ronda con 8 vecinos:** 4 × 3 + 4(n−2) × 5 + (n−2)² × 8 = **4(2n−1)(n−1)**. En total: 4(2n−1)(n−1)².
- **Cómo mejorar:** que cada proceso solo reenvíe cuando su información cambió (cuidando que los vecinos sepan cuántos mensajes esperar), o terminar cuando una ronda completa no cambió nada.
- **Sin diagonales:** hacen falta 2(n−1) rondas (el doble); hay menos mensajes por ronda, pero el total es del mismo orden y la información tarda el doble en propagarse.

### Para resolver vos: heartbeat

**H-1.** En una grilla de 5×5 con 4 vecinos: ¿cuántas rondas hacen falta? ¿Cuántos mensajes por ronda y en total?

<details><summary>Ver respuesta</summary>

Rondas = 2(n−1) = **8**. Mensajes por ronda = 4n(n−1) = 4·5·4 = **80**. Total = 8 × 80 = **640**.
Comprobación por tipo: 4 esquinas × 2 = 8; 12 bordes × 3 = 36; 9 interiores × 4 = 36; 8 + 36 + 36 = 80.
</details>

**H-2.** La misma grilla de 5×5, pero con 8 vecinos: ¿rondas, mensajes por ronda y total?

<details><summary>Ver respuesta</summary>

Rondas = n−1 = **4**. Mensajes por ronda = 4(2n−1)(n−1) = 4·9·4 = **144**. Total = 4 × 144 = **576**.
Comprobación: 4 esquinas × 3 = 12; 12 bordes × 5 = 60; 9 interiores × 8 = 72; 12 + 60 + 72 = 144.
</details>

**H-3.** Escribí (sin mirar) un heartbeat con 4 vecinos que calcule el **mínimo y el máximo** de la grilla.

<details><summary>Ver respuesta</summary>

```
chan valores[1:n, 1:n](int, int);
process P[i = 1 to n, j = 1 to n] {
  int v;
  int min = v, max = v, nmin, nmax;
  for [k = 1 to 2*(n-1)] {
    for [cada vecino (x,y)]  send valores[x,y](min, max);
    for [cada vecino] {
      receive valores[i,j](nmin, nmax);
      if (nmin < min) min = nmin;
      if (nmax > max) max = nmax;
    }
  }
}
```
</details>

---

## 4. Códigos cortos para saber de memoria

Intentá escribirlos sin mirar y después comparalos.

**C-1. Semáforo general y binario con AWAIT** (promo 2024 y 2025)

<details><summary>Ver respuesta</summary>

```
General:  P(s): <await (s > 0) s = s - 1;>      V(s): <s = s + 1;>
Binario:  P(b): <await (b > 0) b = b - 1;>      V(b): <await (b < 1) b = b + 1;>
```
El general puede valer cualquier entero ≥ 0 (sirve para contar recursos) y su V nunca espera. El binario solo vale 0 o 1, por eso su V también espera.
</details>

**C-2. Las 3 formas de AWAIT, con ejemplo** (promo 2024)

<details><summary>Ver respuesta</summary>

- `<S;>`: solo exclusión mutua. Ej.: `<cant = cant + 1;>`
- `<await (B);>`: solo sincronización por condición. Ej.: `<await (cant > 0);>`
- `<await (B) S;>`: las dos. Ej.: `<await (cant > 0) cant = cant - 1;>`
</details>

**C-3. Monitor simulado con Pthreads** (promo 1er semestre 2024)

<details><summary>Ver respuesta</summary>

```
pthread_mutex_t mon;  pthread_cond_t noVacio;  int cant = 0;

void depositar(...) {
  pthread_mutex_lock(&mon);                          -- entro al "monitor"
  ...; cant++;
  pthread_cond_signal(&noVacio);
  pthread_mutex_unlock(&mon);                        -- salgo
}
void retirar(...) {
  pthread_mutex_lock(&mon);
  while (cant == 0) pthread_cond_wait(&noVacio, &mon);
  ...; cant--;
  pthread_mutex_unlock(&mon);
}
```
Un mutex por monitor; una `pthread_cond_t` por cada variable condición; `while` porque es signal and continue.
</details>

**C-4. MPI_Bcast de un número a 8 procesos** (promo 1er semestre 2024)

<details><summary>Ver respuesta</summary>

```
MPI_Bcast(&num, 1, MPI_INT, 0, MPI_COMM_WORLD);
```
El root (0) tiene el número; después de la llamada, los 8 procesos lo tienen. Es colectiva: **todos** los procesos del comunicador deben llamarla con el mismo root y comunicador; si uno no la llama, los demás quedan bloqueados. Suele implementarse en árbol: con 8 procesos, 3 pasos (0→4; 0→2, 4→6; 0→1, 2→3, 4→5, 6→7).
</details>

**C-5. Exclusión mutua distribuida con token passing y PMA** (finales)

<details><summary>Ver respuesta</summary>

```
chan token[1:n](), pedir[1:n](), permiso[1:n](), liberar[1:n]();

process Helper[i = 1 to n] {
  while (true) {
    receive token[i]();
    if (not empty(pedir[i])) {
      receive pedir[i]();
      send permiso[i]();
      receive liberar[i]();
    }
    send token[i mod n + 1]();
  }
}
process Usuario[i = 1 to n] {
  while (true) { send pedir[i](); receive permiso[i](); SC; send liberar[i](); SNC; }
}
-- al inicio: send token[1]();
```
</details>

---

## 5. Mini ejercicios de teoría

**T-1. ASV.** En `co a = b + 1 // b = c * 2 // c = 5 oc`, ¿qué sentencias cumplen ASV?

<details><summary>Ver respuesta</summary>

- `a = b + 1`: b la modifica otro proceso (1 referencia crítica) y nadie lee a → **cumple** (caso 1).
- `b = c * 2`: c la modifica otro (1 referencia crítica), pero el primer proceso lee b → **no cumple** el caso 1, y tampoco el 2 (tiene una referencia crítica).
- `c = 5`: no tiene referencias críticas → **cumple** (caso 2).
</details>

**T-2. ASV con resultados.** `x = 4; y = 2; z = 3; co x = x - z // z = z * 2 // y = z + 4 oc`. ¿Qué sentencias cumplen ASV? ¿Qué resultados son posibles?

<details><summary>Ver respuesta</summary>

Las tres cumplen: `x = x - z` (1 referencia crítica, nadie lee x), `z = z * 2` (sin referencias críticas), `y = z + 4` (1 referencia crítica, nadie lee y). Entonces se comportan como atómicas y solo importa si x e y leen z antes (3) o después (6) de duplicarse:
z = 6 siempre; x ∈ {1, −2}; y ∈ {7, 10}. Las 4 combinaciones son posibles: (1, 7), (−2, 10), (1, 10), (−2, 7).
</details>

**T-3. Comunicación guardada.** Con `aux = 1`:
```
if (A == 0); P2 ? (aux) → aux = aux + 2;
[] (A == 1); P3 ? (aux) → aux = aux + 5;
[] (B == 0); P3 ? (aux) → aux = aux + 7;
fi
```
¿Qué pasa si (a) A = 0, B = 2 y solo P2 envía 8; (b) A = 2, B = 1 y solo P3 envía 9; (c) A = 1, B = 2 y solo P2 envía 6; (d) A = 1, B = 0 y solo P3 envía 14?

<details><summary>Ver respuesta</summary>

- (a) Solo la guarda 1 tiene éxito → aux = 8 + 2 = **10**.
- (b) Las tres guardas **fallan** (condiciones falsas) → el if **termina sin efecto**, aux = 1.
- (c) La guarda 1 falla (A ≠ 0), la 3 falla (B ≠ 0) y la 2 queda **bloqueada** esperando a P3, que nunca envía → el if **queda bloqueado**.
- (d) Las guardas 2 y 3 tienen éxito → se elige una **no determinísticamente**: aux = 19 o aux = 21.
</details>

**T-4. Butterfly barrier.** Con 16 procesos, ¿cuántas etapas hay y con quién se sincroniza el proceso 6 en cada una?

<details><summary>Ver respuesta</summary>

log₂ 16 = **4 etapas**, a distancias 1, 2, 4 y 8. El proceso 6 se sincroniza con: **5** (etapa 1), **8** (etapa 2), **2** (etapa 3) y **14** (etapa 4).
(Numerando de 0, el proceso 6 es el 5, y su compañero en la etapa s es 5 XOR 2^(s−1): 4, 7, 1, 13 → procesos 5, 8, 2, 14.)

| Etapa | Pares (procesos 1 a 16) |
|---|---|
| 1 | 1-2, 3-4, 5-6, 7-8, 9-10, 11-12, 13-14, 15-16 |
| 2 | 1-3, 2-4, 5-7, 6-8, 9-11, 10-12, 13-15, 14-16 |
| 3 | 1-5, 2-6, 3-7, 4-8, 9-13, 10-14, 11-15, 12-16 |
| 4 | 1-9, 2-10, 3-11, 4-12, 5-13, 6-14, 7-15, 8-16 |
</details>

**T-5. Deadlock.** Dos procesos piden impresora y escáner en orden opuesto. ¿Qué condición de deadlock rompés si (a) los dos piden primero la impresora, y (b) cada uno pide los dos recursos dentro de un solo `<await>`?

<details><summary>Ver respuesta</summary>

- (a) Rompe la **espera cíclica**: si todos piden en el mismo orden, no se puede formar el círculo.
- (b) Rompe la **adquisición incremental**: cada proceso consigue los dos juntos o ninguno, así que nunca retiene uno mientras espera el otro.
</details>

**T-6. Exclusión mutua selectiva.** ¿Es selectivo (a) un estacionamiento con 10 lugares, y (b) un puente angosto por el que pasan varios autos a la vez, pero solo en un sentido?

<details><summary>Ver respuesta</summary>

- (a) **No**: todos los autos compiten por los mismos lugares, sin importar quién sea (es como un buffer limitado con un semáforo contador).
- (b) **Sí**: los autos del mismo sentido no se excluyen entre sí, solo con los del sentido contrario (es como lectores y escritores, pero con dos clases simétricas).
</details>

**T-7. Paradigmas de resolución.** ¿Qué paradigma usarías para (a) un sistema de reservas de un cine donde muchas personas consultan y reservan butacas, y (b) aplicar un filtro de desenfoque a una foto enorme con 8 procesadores?

<details><summary>Ver respuesta</summary>

- (a) **Cliente/servidor**: las personas (clientes) piden consultar o reservar y esperan respuesta del servidor que administra las butacas.
- (b) **Paralelismo iterativo**: 8 procesos iguales, cada uno con su franja de la foto (si el filtro necesita a los vecinos, cada iteración intercambia los bordes, como un heartbeat).
</details>

**T-8. Concurrente, paralelo o distribuido.** Un juego en el celular tiene un hilo que dibuja la pantalla y otro que reproduce el sonido. (a) Con un procesador de un núcleo, ¿qué es? (b) ¿Y con 4 núcleos?

<details><summary>Ver respuesta</summary>

- (a) **Concurrente pero no paralelo**: dos tareas en curso que se intercalan en un solo núcleo.
- (b) **Concurrente y paralelo**: los hilos pueden correr al mismo tiempo en núcleos distintos. No es distribuido, porque comparten la memoria del celular.
</details>
