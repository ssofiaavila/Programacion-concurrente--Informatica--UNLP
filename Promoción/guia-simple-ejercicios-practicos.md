# Guía simple: cómo resolver los ejercicios prácticos

En el examen aparecen 3 tipos de ejercicio práctico. Acá tenés **los pasos** para cada uno, sin vueltas.

1. [Sección crítica: ¿este código está bien?](#1-sección-crítica-este-código-está-bien)
2. [Métricas: speedup y eficiencia](#2-métricas-speedup-y-eficiencia)
3. [Heartbeat en grilla](#3-heartbeat-en-grilla)
4. [Lo que hay que saber de memoria](#4-lo-que-hay-que-saber-de-memoria)

---

## 1. Sección crítica: ¿este código está bien?

Te dan un código y tenés que decir si funciona.

### Las 4 preguntas

Hacelas **en este orden**. Si alguna da "sí", el código está mal.

| # | Pregunta | Si es "sí", falla… |
|---|---|---|
| 1 | ¿Pueden entrar **dos a la vez**? | Exclusión mutua |
| 2 | ¿Pueden quedar **todos trabados** esperando? | Ausencia de deadlock |
| 3 | ¿Alguien **espera de gusto**, con la SC vacía y nadie más queriendo entrar? | Ausencia de demora innecesaria |
| 4 | ¿Alguien puede **no entrar nunca** mientras otros sí entran? | Eventual entrada |

### Las 5 trampas que más aparecen

1. **Miro y después marco** (`while (ocupado) skip; ocupado = true;`)
   → Dos miran al mismo tiempo, los dos ven "libre" y entran. **Falla 1.**

2. **Los dos levantan la mano y esperan al otro** (`aviso[yo] = true; while (aviso[otro]) skip;`)
   → Los dos levantan la mano y se quedan mirándose. **Falla 2.**

3. **Turnos fijos** (`while (turno <> yo) skip;`)
   → Si es el turno de otro y ese no quiere entrar, yo espero igual. **Falla 3.**
   Si encima falta el `mod`, el turno se pasa del último y nadie entra más. **Falla 2.**

4. **Admin que no espera a que el otro salga** (da permiso y sigue)
   → Da permiso a otro mientras el primero sigue adentro. **Falla 1.**

5. **Admin que siempre arranca desde 0**
   → Siempre atiende primero a los de número bajo; el último puede no entrar nunca. **Falla 4.**

### Cómo escribir la respuesta

Siempre igual, en 3 partes:

> **No es correcto.** Viola **[propiedad]**.
> **Ejemplo:** P1 hace…, después P2 hace…, entonces quedan los dos adentro / quedan trabados / P99 nunca entra.

Si está bien: **"Es correcto"** y una línea por cada propiedad diciendo por qué se cumple.

---

## 2. Métricas: speedup y eficiencia

### Las fórmulas (anotalas)

```
Speedup         S = Ts / Tp
S óptimo        = suma de lo que vale cada procesador (el más rápido vale 1)
Eficiencia      E = S / S óptimo
Amdahl          S = 1 / (f + (1 - f) / p)      f = parte que NO se puede paralelizar
Límite Amdahl   1 / f
```

### Los 6 pasos

**Paso 1: ¿cuántas veces se ejecuta la instrucción?**
Multiplicá las vueltas de los `for`.
- 2 `for` de n → **n²** veces. 3 `for` de n → **n³** veces.
- Con P procesadores, cada uno hace **1/P** de eso.

**Paso 2: ¿cuánto le cuesta una vuelta a cada procesador?**
Sumá los tiempos de lo que hay **adentro** de la instrucción.
- Ejemplo: `d = a + b; e = a * b;` → 2 asignaciones + 1 suma + 1 producto.
- Si la asignación cuesta 2, la suma 4 y el producto 8: 2+2+4+8 = **16**.

**Paso 3: Ts (tiempo secuencial)**
Todo el trabajo en el procesador **más rápido**.
`Ts = vueltas totales × costo del más rápido`

**Paso 4: Tp (tiempo paralelo)**
Calculá cuánto tarda cada uno con su parte y quedate con **el más lento** (el máximo).
`Tp = el mayor de todos`

**Paso 5: S, S óptimo y E**
- `S = Ts / Tp`
- Cuánto vale cada procesador: `costo del más rápido / su costo`
  (el doble de lento vale 0,5; el cuádruple de lento vale 0,25)
- `S óptimo` = la suma de todos esos valores
- `E = S / S óptimo`

**Paso 6: mejorar**
Darle **más filas al más rápido**, en proporción a lo que vale:
`filas de un procesador = n × (lo que vale / S óptimo)`
Verificá que las filas sumen n. Ahora todos tardan lo mismo → **S = S óptimo** y **E = 1**.
Y en el código, cambiás `desde` y `hasta` para que cada uno tome sus filas.

### Ejemplo completo (promo 2025)

n = 1000, P = 5, 2 `for` de n. `ProcesarDato` tarda: P0 y P1 → 2 min, P2 → 1 min, P3 y P4 → 4 min.

| Paso | Cuenta | Resultado |
|---|---|---|
| 1 | n² = 1.000.000 vueltas; cada uno 200.000 | |
| 2 | Costos: 2, 2, 1, 4, 4 | |
| 3 | Ts = 1.000.000 × 1 (P2) | **1.000.000** |
| 4 | Tiempos: 400.000 · 400.000 · 200.000 · 800.000 · 800.000 | Tp = **800.000** |
| 5 | S = 1.000.000 / 800.000 | **S = 1,25** |
| 5 | Valen: 0,5 + 0,5 + 1 + 0,25 + 0,25 | **S óptimo = 2,5** |
| 5 | E = 1,25 / 2,5 | **E = 0,5** |
| 6 | Filas: P0 y P1 → 200 · P2 → 400 · P3 y P4 → 100 | Todos tardan 400.000 → **S = 2,5, E = 1** |

### Los 3 errores que hay que evitar

- ❌ Calcular Ts con un procesador cualquiera → ✅ siempre con **el más rápido**.
- ❌ Tp como suma o promedio → ✅ Tp es **el máximo**.
- ❌ Con procesadores distintos, dividir E por P → ✅ dividir por **S óptimo**.

### Amdahl en 2 líneas

"El 80% es paralelizable" → **f = 0,2** (lo que NO se paraleliza).
Límite = 1 / 0,2 = **5**. Con 4 procesadores: 1 / (0,2 + 0,8/4) = 1 / 0,4 = **2,5**.

---

## 3. Heartbeat en grilla

### La idea, con un ejemplo de la vida real

Imaginá un aula con los bancos en una cuadrícula de 3×3. Cada alumno tiene una nota escrita en un papel y quieren saber **cuál es la nota más alta** del aula. La regla es que **solo pueden hablar con los compañeros de al lado**: adelante, atrás, izquierda y derecha. No pueden gritar ni levantarse.

Entonces hacen esto, todos al mismo tiempo:

1. Cada uno **le dice** a sus vecinos la nota más alta que conoce hasta ahora.
2. Cada uno **escucha** lo que le dicen sus vecinos.
3. Si escuchó una nota más alta que la suya, **la anota** y la toma como la más alta que conoce.

Eso es **una ronda**. Repiten las rondas hasta que la nota más alta llegó a todos.

**¿Por qué se llama heartbeat (latido)?** Porque cada ronda es como un latido del corazón: primero todos **envían hacia afuera** y después todos **reciben hacia adentro**, y vuelven a empezar.

### ¿Qué es un vecino?

**Un vecino es el proceso que está pegado al tuyo.** Con 4 vecinos solo cuentan los de **arriba, abajo, izquierda y derecha**, como el compañero de adelante, el de atrás y los de cada costado en el aula.

Marcamos con **X** al proceso que miramos y con **V** a sus vecinos.

**En el medio**, X tiene compañeros en las 4 direcciones: **4 vecinos**.
```
·  V  ·
V  X  V
·  V  ·
```

**En un borde**, arriba hay una pared y no tiene a nadie: **3 vecinos**.
```
V  X  V      ← pared arriba
·  V  ·
·  ·  ·
```

**En una esquina**, hay dos paredes (arriba y a la izquierda): **2 vecinos**.
```
X  V  ·      ← pared arriba y a la izquierda
V  ·  ·
·  ·  ·
```

Es como en el aula: el alumno del rincón tiene menos compañeros al lado que el del centro.

**Con 8 vecinos** también cuentan las diagonales. En el medio:
```
V  V  V
V  X  V      ← 8 vecinos
V  V  V
```
En un borde quedan 5 y en una esquina, 3.

### ¿Qué es una ronda?

Una **ronda** es un turno completo en el que **todos hacen lo mismo una vez**:

1. Cada uno **le manda** a sus vecinos el número más alto que conoce.
2. Cada uno **recibe** lo que le mandaron sus vecinos.
3. Cada uno **se queda con el más alto** entre el suyo y los que recibió.

Cuando todos terminaron esos 3 pasos, termina la ronda y empieza la siguiente. Es como un turno en un juego de mesa: todos juegan una vez y recién después arranca el turno siguiente.

**Ejemplo con 3 personas en fila:**

```
Ana — Beto — Caro
 5     2      9
```

Ana solo habla con Beto, y Caro también solo con Beto. Beto está en el medio, así que habla con las dos.

**Ronda 1:**
- Ana le dice "5" a Beto. Beto les dice "2" a Ana y a Caro. Caro le dice "9" a Beto.
- Ana recibió un 2 y se queda con su **5**. Beto recibió un 5 y un 9, y se queda con **9**. Caro recibió un 2 y se queda con su **9**.

```
Ana — Beto — Caro
 5     9      9
```

Ana todavía no sabe que el máximo es 9, porque Caro no le puede hablar directo.

**Ronda 2:**
- Todos vuelven a decir lo que saben. Beto le dice "9" a Ana.
- Ana se queda con **9**.

```
Ana — Beto — Caro
 9     9      9
```

Hicieron falta **2 rondas**, porque el 9 tenía que dar 2 pasos (de Caro a Beto y de Beto a Ana), y **en cada ronda avanza un solo paso**.

**En el código**, cada ronda es una vuelta del `for`:

```
for [k = 1 to 2*(n-1)] {     ← cada vuelta es una ronda
    mandar a los vecinos
    recibir de los vecinos
    quedarme con el mayor
}
```

En la grilla pasa lo mismo, con más gente: en cada ronda el máximo avanza un casillero, y la cantidad de rondas es cuántos pasos tiene que dar hasta el casillero más lejano.

### Cómo viaja el máximo, ronda por ronda

Grilla de 3×3. El máximo es **9** y está en una esquina, que es el peor caso porque es lo más lejos posible del otro lado. Un `9` indica que ese proceso ya conoce el máximo y un `·`, que todavía no.

```
Inicio      Ronda 1     Ronda 2     Ronda 3     Ronda 4
9 · ·       9 9 ·       9 9 9       9 9 9       9 9 9
· · ·       9 · ·       9 9 ·       9 9 9       9 9 9
· · ·       · · ·       9 · ·       9 9 ·       9 9 9
```

En cada ronda, el 9 **avanza un paso** hacia los costados. Para llegar a la esquina opuesta tiene que dar n−1 pasos a la derecha y n−1 pasos hacia abajo: **2(n−1) pasos**. Con n = 3, son **4 rondas**.

**¿Y con 8 vecinos (contando las diagonales)?** El 9 puede avanzar en diagonal, así que llega en la mitad de pasos:

```
Inicio      Ronda 1     Ronda 2
9 · ·       9 9 ·       9 9 9
· · ·       9 9 ·       9 9 9
· · ·       · · ·       9 9 9
```

Con 8 vecinos alcanza con **n−1 rondas**. Con n = 3, son **2 rondas**.

> **¿Por qué hacer siempre la cantidad de rondas del peor caso?** Porque ningún proceso sabe dónde está el máximo. Para estar seguros de que le llegó a todos, hay que hacer las rondas que necesita la esquina más lejana.

### ¿Por qué PMA y no PMS?

En cada ronda, **todos envían primero** y recién después reciben.

- Con **PMS** (envío sincrónico), el `send` se bloquea hasta que el otro hace `receive`. Como todos están enviando y nadie está recibiendo, **todos quedan trabados: deadlock**.
- Con **PMA** (envío asincrónico), el `send` deja el mensaje en el canal y sigue. Todos terminan de enviar, pasan a recibir y los mensajes ya los están esperando.

**Para el examen:** "Uso PMA porque todos los procesos envían a la vez antes de recibir. Con PMS el send bloquearía hasta que el vecino reciba, y como todos están enviando habría deadlock".

### ¿Cuántos mensajes se envían?

En cada ronda, cada proceso manda **un mensaje a cada vecino que tiene**.

**El truco:** dibujá la grilla, escribí en cada casilla cuántos vecinos tiene ese proceso y sumá todo.

Grilla de 3×3 con 4 vecinos:
```
2  3  2
3  4  3
2  3  2
```
2+3+2+3+4+3+2+3+2 = **24 mensajes por ronda**.

Grilla de 4×4 con 4 vecinos:
```
2  3  3  2
3  4  4  3
3  4  4  3
2  3  3  2
```
4 esquinas × 2 + 8 bordes × 3 + 4 del medio × 4 = 8 + 24 + 16 = **48 mensajes por ronda**.

Grilla de 3×3 con 8 vecinos:
```
3  5  3
5  8  5
3  5  3
```
3+5+3+5+8+5+3+5+3 = **40 mensajes por ronda**.

Siempre se repite el mismo patrón: **esquinas, bordes y medio**. En general:

| Tipo de proceso | Cuántos hay | Vecinos (4 direcciones) | Vecinos (8 direcciones) |
|---|---|---|---|
| Esquina | 4 | 2 | 3 |
| Borde (sin esquinas) | 4(n−2) | 3 | 5 |
| Interior | (n−2)² | 4 | 8 |

**Ejemplo con 3×3 y 4 vecinos:**
- 4 esquinas × 2 = 8
- 4 bordes × 3 = 12
- 1 interior × 4 = 4
- **Por ronda: 24 mensajes.** Total: 24 × 4 rondas = **96 mensajes**.

> Si no te acordás la fórmula, armá la tabla: esquinas, bordes e interiores. Siempre sale.

### Todas las fórmulas juntas (grilla de n×n)

| | 4 vecinos | 8 vecinos (con diagonales) |
|---|---|---|
| **Rondas** | 2(n−1) | n−1 |
| **Mensajes por ronda** | 4n(n−1) | 4(2n−1)(n−1) |
| **Mensajes en total** | 8n(n−1)² | 4(2n−1)(n−1)² |

#### De dónde sale cada una

**Rondas = los pasos de una esquina a la esquina opuesta.**
El máximo avanza un casillero por ronda, y en el peor caso tiene que cruzar toda la grilla.
- **4 vecinos:** no puede ir en diagonal, así que da n−1 pasos a la derecha y n−1 hacia abajo. En total, **2(n−1)**.
- **8 vecinos:** puede ir en diagonal y avanza en las dos direcciones a la vez. Le alcanza con **n−1** pasos.

**Mensajes por ronda = 2 × cantidad de "pares de vecinos".**
Pensá cada par de vecinos como dos personas conectadas por un hilo. En cada ronda, por cada hilo viajan **2 mensajes**, uno para cada lado.

Con 4 vecinos, los hilos se cuentan así:
- **Horizontales:** cada fila tiene n−1 hilos, y hay n filas: n(n−1).
- **Verticales:** pasa lo mismo, n(n−1).
- Total de hilos: 2n(n−1). Como por cada hilo viajan 2 mensajes, son **4n(n−1)** mensajes por ronda.

Con 8 vecinos, además están las diagonales. Cada cuadradito de 2×2 tiene 2 diagonales y hay (n−1)² cuadraditos, así que se suman 2(n−1)² hilos. Si sumás los dos tipos de hilos y multiplicás por 2, da **4(2n−1)(n−1)**.

**Total = mensajes por ronda × rondas.**

#### Ejemplo con n = 3

| | 4 vecinos | 8 vecinos |
|---|---|---|
| Rondas | 2·2 = **4** | **2** |
| Por ronda | 4·3·2 = **24** | 4·5·2 = **40** |
| Total | 24 × 4 = **96** | 40 × 2 = **80** |

Coinciden con lo que da sumar las casillas de las grillas de arriba (24 y 40).

#### Para memorizar

- **Rondas:** cuántos pasos hay de una esquina a la otra.
- **Mensajes por ronda:** cada par de vecinos se manda 2 mensajes.
- **Total:** una cosa por la otra.

### El código (siempre el mismo esqueleto)

```
chan valores[1:n, 1:n](int);

process P[i = 1 to n, j = 1 to n] {
  int v;                          -- mi valor
  int max = v, nuevo;
  for [k = 1 to 2*(n-1)] {        -- rondas
    for [cada vecino (x,y)]
      send valores[x,y](max);     -- 1) le mando a todos lo que sé
    for [cada vecino] {
      receive valores[i,j](nuevo);   -- 2) recibo de todos
      if (nuevo > max) max = nuevo;  -- 3) me quedo con el mayor
    }
  }
}
```

Para memorizar: **mandar, recibir, comparar**, repetido tantas veces como rondas.

**Línea por línea:**
- `chan valores[1:n, 1:n]`: cada proceso tiene **su propio buzón**. Los vecinos dejan ahí sus mensajes.
- `int max = v`: al principio, lo más alto que conozco es mi propio valor.
- `for [k = 1 to 2*(n-1)]`: hago todas las rondas del peor caso.
- `send valores[x,y](max)`: dejo lo que sé en el buzón de cada vecino.
- `receive valores[i,j](nuevo)`: leo mi buzón **una vez por cada vecino**, porque cada vecino me manda exactamente un mensaje por ronda.
- `if (nuevo > max) max = nuevo`: me quedo con el mayor.

**Si querés escribir "cada vecino" de forma concreta** (con 4 vecinos), mirás si existe cada uno:

```
if (i > 1) send valores[i-1, j](max);      -- arriba
if (i < n) send valores[i+1, j](max);      -- abajo
if (j > 1) send valores[i, j-1](max);      -- izquierda
if (j < n) send valores[i, j+1](max);      -- derecha
```

Y recibís tantas veces como vecinos tengas (2 si sos esquina, 3 si sos borde, 4 si sos interior).

### Variantes que pueden pedir

- **Mínimo en lugar de máximo:** cambiar `>` por `<`.
- **Mínimo y máximo juntos:** mandar los dos valores en el mismo mensaje: `send valores[x,y](min, max)`.
- **Saber también quién tiene el máximo:** mandar el valor y la posición: `send valores[x,y](max, fila, col)`. Cuando cambiás el máximo, también cambiás la posición.
- **8 vecinos:** el mismo código, pero con `n-1` rondas y los vecinos diagonales.

### Preguntas típicas y qué responder

| Te preguntan | Respondés |
|---|---|
| ¿Cuántas rondas? | 4 vecinos: 2(n−1). 8 vecinos: n−1. Es la distancia más larga de la grilla. |
| ¿PMA o PMS? | PMA. Con PMS, todos envían a la vez y queda deadlock. |
| ¿Cuántos mensajes? | Tabla de esquinas, bordes e interiores, o la fórmula, por la cantidad de rondas. |
| ¿Cómo se podría mejorar? | Con diagonales hacen falta menos rondas. También se puede cortar antes si en una ronda nadie cambió su máximo. |

---

## 4. Lo que hay que saber de memoria

**Semáforos con AWAIT**
```
General:  P(s): <await (s > 0) s = s - 1;>     V(s): <s = s + 1;>
Binario:  P(b): <await (b > 0) b = b - 1;>     V(b): <await (b < 1) b = b + 1;>
```

**Las 3 formas de AWAIT**
```
<S;>                solo exclusión mutua          <cant = cant + 1;>
<await (B);>        solo esperar una condición    <await (cant > 0);>
<await (B) S;>      las dos cosas                 <await (cant > 0) cant = cant - 1;>
```

**Sección crítica con coordinador**
```
bool quiero[1:n] = ([n] false), permiso[1:n] = ([n] false);

process SC[i = 1 to n] {
  while (true) {
    quiero[i] = true;               -- pido
    while (not permiso[i]) skip;    -- espero permiso
    SC;
    permiso[i] = false;             -- aviso que salí
    SNC;
  }
}

process Coordinador {
  int i = 1;
  while (true) {
    while (not quiero[i]) i = i mod n + 1;   -- busco quién pide
    quiero[i] = false;
    permiso[i] = true;                       -- le doy permiso
    while (permiso[i]) skip;                 -- espero que salga
    i = i mod n + 1;                         -- sigo con el próximo
  }
}
```

Para practicar con más ejercicios y sus respuestas: [ejercicios-practicos-promocion.md](ejercicios-practicos-promocion.md).
