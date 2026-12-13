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

Cada proceso de una grilla tiene un valor y todos tienen que terminar sabiendo el máximo (o el mínimo).

### Lo que hay que decir

- **Rondas:** con 4 vecinos → **2(n−1)**. Con 8 vecinos (diagonales) → **n−1**.
- **Usar PMA**, porque con PMS todos se bloquean al mandar al mismo tiempo.
- **Mensajes por ronda** (si lo piden): 4 vecinos → **4n(n−1)**. 8 vecinos → **4(2n−1)(n−1)**.
  Total = mensajes por ronda × rondas.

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
