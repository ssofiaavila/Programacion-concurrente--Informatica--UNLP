# Programación Concurrente: dudas explicadas

Complemento del apunte general para el examen de promoción. Reúne, tema por tema, las explicaciones más simples, con analogías y ejemplos, de los puntos que costaron más al leer el apunte. Cada tema cierra con una respuesta lista para escribir en el examen.

## Índice

1. [Concurrencia, paralelismo y procesamiento distribuido](#1-concurrencia-paralelismo-y-procesamiento-distribuido)
2. [Paradigmas de resolución](#2-paradigmas-de-resolución)
3. [Exclusión mutua selectiva](#3-exclusión-mutua-selectiva)
4. [Estado e historia](#4-estado-e-historia)
5. [Acciones atómicas condicionales e incondicionales](#5-acciones-atómicas-condicionales-e-incondicionales)
6. [Fairness: incondicional, débil y fuerte](#6-fairness-incondicional-débil-y-fuerte)
7. [Deadlock y sus 4 condiciones](#7-deadlock-y-sus-4-condiciones)
8. [Propiedad ASV ("a lo sumo una vez")](#8-propiedad-asv-a-lo-sumo-una-vez)
9. [AWAIT: notación, no instrucción](#9-await-notación-no-instrucción)
10. [Busy waiting](#10-busy-waiting)
11. [Test & Set y Fetch & Add](#11-test--set-y-fetch--add)
12. [El problema de la sección crítica y sus 4 propiedades](#12-el-problema-de-la-sección-crítica-y-sus-4-propiedades)
13. [Algoritmos de sección crítica: spin lock, tie-breaker, ticket y bakery](#13-algoritmos-de-sección-crítica)
14. [Barreras: combining tree y simétrica](#14-barreras-combining-tree-y-simétrica)
15. [Filósofos y lectores/escritores](#15-filósofos-y-lectoresescritores)
16. [Criba de Eratóstenes](#16-criba-de-eratóstenes)
17. [RPC y Rendezvous](#17-rpc-y-rendezvous)
18. [Paradigmas de interacción: manager/workers, heartbeat y probe/echo](#18-paradigmas-de-interacción)
19. [Pthreads y los 4 tipos de send](#19-pthreads-y-los-4-tipos-de-send)
20. [Overhead de comunicación](#20-overhead-de-comunicación)
21. [Speedup, eficiencia y ley de Amdahl](#21-speedup-eficiencia-y-ley-de-amdahl)
22. [El ejercicio de métricas](#22-el-ejercicio-de-métricas)
23. [Qué se repite en la promo y qué es lo práctico](#23-qué-se-repite-en-la-promo-y-qué-es-lo-práctico)

---

## 1. Concurrencia, paralelismo y procesamiento distribuido

Son tres preguntas distintas, por eso un mismo programa puede ser las tres cosas a la vez:

| Concepto | Responde a… | Idea |
|---|---|---|
| **Concurrencia** | ¿Cómo está organizado el programa? | Varios procesos en curso que cooperan. Puede haber un solo procesador: se intercalan. |
| **Paralelismo** | ¿Cómo se ejecuta? | Los procesos corren **al mismo tiempo** en procesadores distintos. |
| **Distribuido** | ¿Cómo se comunican? | Procesadores **sin memoria compartida**, conectados por red, que se comunican **por mensajes**. |

**Analogía de la cocina:**
- **Concurrente:** una sola persona cocina dos platos: revuelve la salsa, corta verdura, vuelve a la salsa. Dos tareas en curso, un solo par de manos.
- **Paralelo:** dos personas, cada una con su plato, en la misma cocina. Comparten la heladera (la memoria compartida), así que tienen que coordinarse.
- **Distribuido:** dos cocineros en casas distintas preparando el mismo menú. No hay heladera común: si uno necesita algo del otro, se lo pide por mensaje.

**Relación:** concurrente es la categoría general; paralelo y distribuido son casos particulares.
- Concurrente pero no paralelo: un navegador en un procesador de un núcleo que descarga un archivo mientras scrolleás.
- Paralelo: una multiplicación de matrices repartida entre los 8 núcleos de una compu (comparten la RAM).
- Distribuido: un cluster de PCs que se manda resultados por la red.

> **Para el examen:** Un programa concurrente tiene dos o más procesos que se ejecutan en forma simultánea, real o intercalada, y cooperan para resolver un problema; es un concepto de software que no depende de la cantidad de procesadores. Un programa paralelo es un programa concurrente cuyos procesos se ejecutan al mismo tiempo en procesadores distintos, para reducir el tiempo de ejecución. Un programa distribuido es un programa concurrente cuyos procesos se ejecutan en procesadores que no comparten memoria y se comunican por pasaje de mensajes.

---

## 2. Paradigmas de resolución

Un **paradigma de resolución** es un patrón para organizar los procesos de una solución concurrente: cuántos hay, qué hace cada uno y cómo se relacionan. Es el "molde" del programa.

| Paradigma | Idea | Ejemplo | Lo reconocés porque… |
|---|---|---|---|
| **Paralelismo iterativo** | Procesos (casi siempre idénticos) con loops, cada uno con su parte de los datos | Matrices: 4 procesos, 250 filas cada uno | Hay datos grandes que se parten en pedazos iguales |
| **Paralelismo recursivo** | Dividir en subproblemas del mismo tipo, resolverlos en paralelo y combinar | Mergesort paralelo | La solución secuencial ya sería recursiva |
| **Productor/consumidor** | Cadena de filtros (pipeline); los datos van en un sentido | Filtros sobre imágenes, criba | Hay etapas en orden y la información no vuelve |
| **Cliente/servidor** | Un servidor espera pedidos; los clientes piden y esperan respuesta | Base de datos con un servidor | Un proceso "atiende" a otros |
| **Pares que interactúan** | Procesos iguales que se pasan información | N procesos que buscan el máximo | Nadie atiende a nadie: todos hacen lo mismo |

**No confundir** con los paradigmas de interacción de la Teoría 8 (heartbeat, pipeline, token passing…). Los de la Teoría 1 son los moldes básicos; los de la Teoría 8 son patrones más concretos para programas distribuidos, que salen de combinarlos. Ejemplo: el heartbeat es un caso de pares que interactúan.

> **Para el examen:** Son los esquemas generales con los que se estructura una solución concurrente. Paralelismo iterativo: procesos, normalmente idénticos, con loops, que trabajan sobre partes de los datos. Paralelismo recursivo: el problema se divide recursivamente en subproblemas que se resuelven en paralelo y se combinan. Productores/consumidores: procesos organizados como filtros en un pipeline, con flujo de datos en un sentido. Cliente/servidor: los clientes piden un servicio y esperan la respuesta del servidor; comunicación bidireccional. Pares que interactúan: procesos iguales que resuelven partes del problema e intercambian información.

---

## 3. Exclusión mutua selectiva

- **Exclusión mutua común:** todos compiten por **el mismo** recurso, entonces cada uno compite contra todos. Ejemplo: una sola impresora.
- **Exclusión mutua selectiva:** cada proceso compite solo con **algunos** de los demás.

**El truco: dibujar quién excluye a quién.** Un círculo por proceso y una línea entre dos procesos si **no pueden estar a la vez** en su sección crítica.
- Si están **todos unidos con todos** → exclusión mutua común.
- Si **falta alguna línea** → selectiva.

La selectividad puede ser:
- **Por proximidad (filósofos):** cada filósofo compite solo con sus 2 vecinos (comparten tenedor). F1 y F3 pueden comer a la vez.
- **Por clase (lectores/escritores):** los lectores no se molestan entre sí; compiten lectores contra escritores.

**Variantes que toman:**

| Caso | ¿Selectiva? | Por qué |
|---|---|---|
| Filósofos con 5 | Sí | Cada uno compite solo con sus vecinos |
| Filósofos con 3 | **No** | Cada uno es vecino de los otros dos: todos contra todos |
| Filósofos centralizado y sin posiciones fijas | **No** | El mozo da dos tenedores cualesquiera: todos compiten por el mismo grupo |
| Lectores/escritores | Sí | Entre clases |
| Lectores/escritores con 1 solo proceso en la BD | **No** | Dos lectores tampoco pueden estar juntos: todos contra todos |
| Baño varones o mujeres, sin límite | Sí | Los del mismo sexo pueden estar juntos |
| Baño con cupo máximo | **No** | Al llenarse, también se excluyen los del mismo sexo |

> **Para el examen:** Un problema es de exclusión mutua selectiva cuando cada proceso compite por los recursos no con todos los demás procesos, sino con un subconjunto de ellos, por proximidad (filósofos: cada uno compite solo con sus dos vecinos) o por clase de proceso (lectores/escritores: los lectores no se excluyen entre sí y solo compiten con los escritores).

---

## 4. Estado e historia

- **Estado:** los valores de todas las variables del programa en un momento dado. Una "foto" del programa.
- **Acción atómica:** algo que se ejecuta de una sola vez, sin que otro proceso se meta en el medio. `x = x + 1` **no** es atómica: son tres pasos (leer, sumar, escribir).
- **Historia (o trace):** la secuencia de estados que se produce al ejecutar el programa con **un intercalado concreto** de sus acciones atómicas.

**Ejemplo:** `x = 0; co x = x + 1 // x = x + 2 oc`

| Historia | Orden | Final |
|---|---|---|
| 1 | P1 lee 0, escribe 1 → P2 lee 1, escribe 3 | x = 3 |
| 2 | P1 lee 0 → P2 lee 0 → P1 escribe 1 → P2 escribe 2 | x = 2 |
| 3 | P1 lee 0 → P2 lee 0 → P2 escribe 2 → P1 escribe 1 | x = 1 |

Mismo programa, mismos datos, distintos resultados. Hay 20 historias posibles: C(6,3), las formas de mezclar 3 acciones de cada proceso respetando su orden interno.

**Por qué importa:**
- **No determinismo:** un programa concurrente tiene muchas historias posibles.
- **Sincronización:** su rol es **restringir las historias** a las deseables.
- **Propiedad:** algo verdadero en **todas** las historias. Para mostrar que algo **falla**, alcanza con **una** historia que lo rompa (es lo que se hace al analizar códigos de sección crítica).

> **Para el examen:** El estado de un programa concurrente son los valores de sus variables en un momento dado. Una historia es una secuencia de estados producida por un intercalado particular de las acciones atómicas de los procesos. Un programa concurrente tiene muchas historias posibles (no determinismo), y el rol de la sincronización es restringirlas a las deseables.

---

## 5. Acciones atómicas condicionales e incondicionales

- **Incondicional:** no tiene condición; se ejecuta apenas le toca. Ejemplos: `x = 5`, `<cont = cont + 1;>`.
- **Condicional:** tiene un `await(B)`; el proceso tiene que **esperar** a que B sea verdadera. Ejemplos: `<await (s > 0) s = s - 1;>`, `<await (turno == mi_numero);>`.

**Analogía:** "anotá tu nombre en la lista" (incondicional) frente a "anotá tu nombre cuando la lista esté libre" (condicional).

De las 3 formas de AWAIT, `<S;>` es incondicional; `<await(B);>` y `<await(B) S;>` son condicionales.

---

## 6. Fairness: incondicional, débil y fuerte

El **scheduler** decide qué proceso ejecuta. **Fairness** es la garantía de que no deje a nadie esperando para siempre.

| Tipo | Garantiza que avance… |
|---|---|
| **Incondicional** | Todo proceso **listo**, que no espera ninguna condición. |
| **Débil** | Además, el que espera una condición que **se vuelve verdadera y se queda verdadera**. |
| **Fuerte** | Además, el que espera una condición que es verdadera **infinitas veces**, aunque se apague entre medio. **No se puede implementar en la práctica.** |

**Para memorizar:**
- **Incondicional:** si estás listo, tarde o temprano te toca.
- **Débil = verde fijo:** la puerta se abre y queda abierta; tarde o temprano el portero mira y entrás.
- **Fuerte = verde que titila:** la puerta se abre y se cierra todo el tiempo; aun así, alguna vez el portero mira justo cuando está abierta.

La clave: el scheduler mira al proceso **de vez en cuando**. Si la condición queda fija en verdadera, cualquier momento sirve (débil). Si titila, podría mirar siempre en el momento malo, y solo la fuerte lo impide.

Cada tipo incluye al anterior: la fuerte también es débil e incondicional.

**Ejemplo de incondicional:** `co while (continuar) skip; // continuar = false; oc`. Sin fairness, el scheduler podría elegir siempre al loop y el programa no termina. Con fairness incondicional, la asignación termina ejecutándose y el programa termina.

**En los algoritmos:**
- **Ticket, bakery y tie-breaker** necesitan solo **débil**: cuando te toca, tu turno queda fijo hasta que entrás.
- **Spin lock** necesita **fuerte**: el lock se libera y otro lo toma enseguida, así que "lock libre" titila.

> **Para el examen:** Una política de scheduling es incondicionalmente fair si toda acción atómica incondicional elegible eventualmente se ejecuta. Es débilmente fair si además toda acción atómica condicional elegible eventualmente se ejecuta, asumiendo que su condición se vuelve verdadera y permanece verdadera hasta que el proceso la ve. Es fuertemente fair si además toda acción condicional elegible eventualmente se ejecuta, asumiendo que su condición es verdadera con infinita frecuencia; no es implementable en la práctica.

---

## 7. Deadlock y sus 4 condiciones

**Deadlock:** dos o más procesos bloqueados para siempre, cada uno esperando algo que solo otro del grupo puede liberar.

**Ejemplo base:**
```
sem impresora = 1, escaner = 1;
process P1 { P(impresora); P(escaner);   usar; V(escaner);   V(impresora); }
process P2 { P(escaner);   P(impresora); usar; V(impresora); V(escaner);   }
```
P1 toma la impresora, P2 toma el escáner, y cada uno espera lo que tiene el otro.

**Las 4 condiciones (tienen que darse las cuatro a la vez):**

| Condición | Qué significa | En el ejemplo | Cómo se rompe |
|---|---|---|---|
| **Recursos reusables serialmente** | Se usan de a un proceso por vez | Semáforos en 1 | Hacer el recurso compartible (no siempre se puede) |
| **Adquisición incremental** | Se piden de a uno y se retienen mientras se espera el siguiente | P1 tiene la impresora y espera el escáner | Pedir **todos juntos** o ninguno |
| **No preemption** | No se le puede quitar el recurso a quien lo tiene | Nadie le saca la impresora a P1 | Permitir quitarlo o que suelte si no consigue el otro |
| **Espera cíclica** | Cadena circular de procesos esperándose | P1 espera a P2 y P2 a P1 | Pedir los recursos **siempre en el mismo orden** |

**Filósofos:** se dan las cuatro. La solución de la Teoría 3 rompe la **espera cíclica**: un filósofo toma los tenedores en el orden inverso.

**Deadlock no es inanición:** en el deadlock **nadie** del grupo avanza; en la inanición el sistema avanza pero **uno** nunca consigue el recurso.

**Cuidado:** una recopilación dice "3 de las 4 condiciones". Está mal: son **las cuatro**, y por eso alcanza con romper una.

> **Para el examen:** Deadlock es la situación en la que dos o más procesos quedan esperando indefinidamente un recurso que tiene otro proceso del grupo. Deben darse las cuatro condiciones a la vez: (1) recursos reusables serialmente; (2) adquisición incremental; (3) no preemption; (4) espera cíclica. Para evitarlo alcanza con romper una, por ejemplo pidiendo todos los recursos en el mismo orden.

---

## 8. Propiedad ASV ("a lo sumo una vez")

**Para qué existe:** casi ninguna sentencia es atómica (`x = y + 1` es leer, sumar y escribir). ASV dice **cuándo podés tratar una sentencia como atómica** sin protegerla.

**La idea en una frase:** una sentencia es segura si **toca a lo sumo una vez** algo que otro proceso está cambiando. Si lo tocás una sola vez, es como sacarle una foto en un instante. El problema aparece si lo tocás dos veces, porque podés mezclar valores de momentos distintos.

**Referencia crítica:** una variable que **otro** proceso **modifica**. Si los otros solo la leen, no es crítica. Se cuentan **referencias**, no variables: `y + y` son dos.

**Las dos formas de cumplir ASV** (para `x = e`):
1. `e` tiene **a lo sumo una** referencia crítica **y** ningún otro proceso lee `x`.
2. `e` **no tiene** referencias críticas (entonces otros sí pueden leer `x`).

Una expresión que no es asignación (la condición de un `if` o `while`) cumple si tiene a lo sumo una referencia crítica.

**Método de 3 preguntas:**
1. Del lado derecho, ¿cuántas veces aparecen variables que cambia otro proceso? 0 → cumple. 2 o más → no cumple. 1 → pregunta 2.
2. ¿Algún otro proceso lee mi `x`? No → cumple. Sí → no cumple.

**Ejemplos:**

| Programa | Sentencia | ¿Cumple? | Por qué |
|---|---|---|---|
| `co x = y + 1 // y = 5 oc` | `x = y + 1` | Sí | 1 referencia crítica y nadie lee `x` |
| `co x = x + 1 // y = y + 1 oc` | `x = x + 1` | Sí | Nadie más toca `x` |
| `co x = y + 1 // y = x + 1 oc` | `x = y + 1` | No | 1 referencia crítica, pero el otro lee `x` |
| `co x = y + y // y = 5 oc` | `x = y + y` | No | 2 referencias a `y` |
| `co x = y + z // y = 1 // z = 2 oc` | `x = y + z` | No | 2 referencias críticas |
| `co if (x > 0 and x < 10) // x = 20 oc` | condición | No | 2 referencias a `x` |

**Ejercicio de finales:** `x = 4; y = 2; z = 3; co x = x - z // z = z * 2 // y = z + 4 oc`.
- `x = x - z`: 1 referencia crítica (z) y nadie lee x → cumple.
- `z = z * 2`: sin referencias críticas → cumple.
- `y = z + 4`: 1 referencia crítica y nadie lee y → cumple.

Como las tres se comportan como atómicas, los resultados dependen solo de si x e y leen z antes (3) o después (6): z = 6 siempre, x ∈ {1, −2}, y ∈ {7, 10}, y las 4 combinaciones son posibles.

> **Para el examen:** Una referencia crítica es una referencia a una variable modificada por otro proceso. Una asignación x = e cumple ASV si (1) e contiene a lo sumo una referencia crítica y x no es leída por otro proceso, o (2) e no contiene referencias críticas. Si una sentencia cumple ASV, su ejecución parece atómica, porque la variable compartida se lee o escribe una sola vez. Cumple: co x = y + 1 // y = y + 1 oc. No cumple: co x = y + 1 // y = x + 1 oc.

---

## 9. AWAIT: notación, no instrucción

- **`await` es una notación** para escribir en papel "esperá hasta que B sea verdadera y hacé S, todo de una vez". **No existe en la máquina.**
- **TS y FA sí son instrucciones reales** del procesador, pero hacen algo muy concreto.
- Primero se escribe la idea con `await` (grano grueso) y después se traduce a algo implementable (grano fino):

| Con await (en papel) | En la máquina |
|---|---|
| `<await (not lock) lock = true;>` | `while (TS(lock)) skip;` |
| `<turno[i] = numero; numero++;>` | `turno[i] = FA(numero, 1);` |
| `<await (B);>` (B cumple ASV) | `while (not B) skip;` |

**Las 3 formas de AWAIT:**
- `<S;>`: solo exclusión mutua.
- `<await (B);>`: solo sincronización por condición.
- `<await (B) S;>`: las dos.

**¿Un `<await(B)>` es una barrera?** No: la barrera es un **caso particular** de await, donde B es "llegaron todos" y cada proceso, al llegar, ayuda a que B se haga verdadera.

| | `<await(B)>` | Barrera |
|---|---|---|
| Qué espera | Cualquier condición | Que **todos** hayan llegado |
| Quién espera | Uno o varios, cada uno con su condición | Todos, entre sí |
| Quién habilita | Cualquiera (incluso alguien que nunca espera) | Los mismos que esperan: el último libera a todos |

```
int cant = 0;
process Worker[i = 1 to n] {
  ... trabajo ...
  <cant = cant + 1;>
  <await (cant == n);>     -- barrera de un solo uso (no se resetea)
}
```

---

## 10. Busy waiting

**Busy waiting** (espera activa, spinning): el proceso espera una condición **consultándola una y otra vez en un loop**, sin hacer nada útil, en lugar de dormirse:
```
while (not B) skip;
```
**Analogía:** desbloquear el celular cada dos segundos para ver si llegó un mensaje, en lugar de esperar la notificación.

**Dónde aparece:** en todas las soluciones de la Teoría 2 (spin lock, ticket, tie-breaker, barreras con flags).

**Defectos:**
1. Desperdicia CPU; con más procesos que procesadores es muy ineficiente.
2. Protocolos complejos y difíciles de verificar, que mezclan variables de sincronización y de cálculo.
3. Contención de memoria e invalidación de cachés en multiprocesadores.

**Cuándo sí conviene:** cada proceso con su propio procesador y espera **muy corta** (por eso los sistemas operativos usan spin locks para secciones críticas breves).

**¿Hay busy waiting en semáforos?** **No.** Con `P(s)` y s = 0, el proceso **se bloquea** en una cola y no usa CPU hasta que otro hace `V(s)`. La definición `P(s): <await (s > 0) s = s - 1;>` dice **qué** hace P, no **cómo** se implementa. Solo el sistema operativo usa un spin lock brevísimo internamente para actualizar el semáforo; el proceso que espera nunca gira.

> **Para el examen:** Busy waiting es una forma de sincronización en la que un proceso chequea repetidamente una condición en un loop (while (not B) skip), ocupando el procesador sin hacer trabajo útil. Defectos: desperdicia CPU, los protocolos son complejos y difíciles de verificar, y genera contención de memoria. Los semáforos lo resuelven bloqueando al proceso en P hasta que otro hace V.

---

## 11. Test & Set y Fetch & Add

Instrucciones del procesador que **miran y cambian** una variable **en una sola acción atómica**. Hacen falta porque mirar y cambiar en dos pasos permite que otro se meta en el medio.

**Test & Set: "mirar y cerrar".** Devuelve el valor viejo del lock y lo deja en true.
- Devuelve **false**: estaba abierto y ahora es tuyo.
- Devuelve **true**: ya estaba cerrado; volvés a intentar.
- **Analogía:** dar vuelta el cartel del baño a "ocupado" y, en el mismo movimiento, ver qué decía antes.
- Se usa para el **spin lock**.

**Fetch & Add: "sacar número".** Devuelve el valor actual y le suma un incremento.
- **Analogía:** el dispensador de la carnicería: te llevás el 5 y la máquina queda en 6.
- Se usa para el **algoritmo Ticket**.

```
bool TS(bool lock)      { < bool v = lock; lock = true; return v; > }
int  FA(int var, int k) { < int v = var; var = var + k; return v; > }
```

> **Para el examen:** Test & Set y Fetch & Add son instrucciones atómicas del hardware que leen y modifican una variable en una sola acción indivisible. TS devuelve el valor original de un lock y lo deja en true (spin lock). FA devuelve el valor original de una variable y le suma un incremento (algoritmo Ticket). Sirven para implementar sentencias await de grano grueso.

---

## 12. El problema de la sección crítica y sus 4 propiedades

**Sección crítica:** un pedazo de código que usa algo compartido y que **no puede ejecutar más de un proceso a la vez**.

**Ejemplo:** cuenta con $100; P1 deposita 50 y P2 deposita 30 con `saldo = saldo + monto`. Si los dos leen 100 antes de escribir, el saldo queda en 130 o 150, en lugar de 180.

**El problema:** inventar el **protocolo de entrada** y el **de salida** para que solo un proceso a la vez ejecute la sección crítica:
```
while (true) {
  protocolo de entrada     ← "¿puedo pasar?"
  SECCIÓN CRÍTICA
  protocolo de salida      ← "ya salí"
  sección no crítica
}
```

**Las 4 propiedades son las reglas que debe cumplir esa solución** (analogía: un baño con una sola llave):

| Propiedad | Qué pide | Si falla | Ejemplo de solución que falla |
|---|---|---|---|
| **Exclusión mutua** (seguridad) | Como máximo uno adentro | Dos adentro, datos corruptos | Mirar "libre" y marcar "ocupado" en dos pasos |
| **Ausencia de deadlock** (seguridad) | Si varios quieren entrar, al menos uno entra | Todos trabados | Cada uno espera a que el otro no quiera |
| **Ausencia de demora innecesaria** (seguridad) | Si nadie más quiere, entro enseguida | Espero con el baño vacío | Turnos alternados fijos |
| **Eventual entrada** (vida) | Todo el que quiere entrar, en algún momento entra | Inanición | Pasa siempre el de menor número |

- **Seguridad:** "nunca pasa algo malo". **Vida:** "en algún momento pasa algo bueno".
- **No confundir:** deadlock = **nadie** entra; falla de eventual entrada = **uno** queda afuera mientras otros entran.

**Para analizar códigos en el examen:**
- ¿Pueden quedar dos adentro? → falla la 1.
- ¿Pueden quedar todos esperando? → falla la 2.
- ¿Alguien espera aunque esté libre? → falla la 3.
- ¿Alguien puede quedar afuera para siempre? → falla la 4.

Justificar **siempre** con una intercalación concreta: "P1 hace…, después P2 hace…".

> **Para el examen:** El problema de la sección crítica consiste en diseñar protocolos de entrada y salida para una porción de código que accede a recursos compartidos, de modo que a lo sumo un proceso la ejecute a la vez. La solución debe cumplir exclusión mutua, ausencia de deadlock, ausencia de demora innecesaria y eventual entrada.

---

## 13. Algoritmos de sección crítica

### Spin lock

Un candado (`lock`) y un proceso que **gira** intentando cerrarlo:
```
bool lock = false;
while (TS(lock)) skip;   -- intento hasta que TS me diga "estaba abierto"
SC;
lock = false;            -- abro al salir
```
- Cumple exclusión mutua, sin deadlock y sin demora innecesaria.
- **Eventual entrada solo con fairness fuerte**: no respeta orden de llegada; entra el primero que justo intente.
- Desventajas: busy waiting y contención de memoria (se mejora con test-and-test-and-set: primero solo leer el lock).

### Tie-breaker

**Idea:** si los dos quieren entrar a la vez, **el último en llegar espera**.

Por qué hace falta la variable `ultimo`:
- **Solo flags** (`in1 = true; while (in2) skip;`): si los dos marcan a la vez, **deadlock**.
- **Mirar y después marcar**: los dos ven libre y entran, **viola la exclusión mutua**.

```
bool in1 = false, in2 = false;  int ultimo = 1;
P1: in1 = true; ultimo = 1; while (in2 and ultimo == 1) skip; SC; in1 = false;
P2: in2 = true; ultimo = 2; while (in1 and ultimo == 2) skip; SC; in2 = false;
```
- Espero solo si **el otro quiere** y **yo fui el último**.
- `ultimo` se escribe **después** del flag.
- Cumple las 4 con fairness **débil**, sin instrucciones especiales.
- Para N procesos son N−1 etapas: correcto pero complejo y costoso.

### Ticket

**Idea:** la carnicería. Saco número y espero a que el cartel muestre el mío.
```
int numero = 1, proximo = 1, turno[1:n] = ([n] 0);
turno[i] = FA(numero, 1);            -- saco número (atómico)
while (turno[i] != proximo) skip;    -- espero
SC;
proximo = proximo + 1;               -- llamo al siguiente
```
- Atiende **en orden de llegada**; nadie se cuela.
- Cumple las 4 con fairness **débil**: cuando `proximo` llega a mi número, se queda ahí.
- Desventajas: necesita **FA** (sin ella, sacar número es otra sección crítica y puede perder fairness) y los contadores crecen sin límite (overflow).

### Bakery

**Idea:** la panadería **sin dispensador**: miro los números de los demás y tomo uno más que el mayor.
```
int turno[1:n] = ([n] 0);
turno[i] = 1;                                  -- "estoy eligiendo, no me ignoren"
turno[i] = max(turno[1:n]) + 1;
for [j = 1 to n st j != i]
  while (turno[j] != 0 and (turno[i], i) > (turno[j], j)) skip;
SC;
turno[i] = 0;
```
- Calcular el máximo no es atómico, así que **puede haber empates**: se desempata con el par (número, id).
- `turno[i] = 1` antes de elegir evita que otro me ignore mientras elijo (si no, se rompe la exclusión mutua).
- Fair, con fairness **débil**, y **sin instrucciones especiales**. Más complejo que ticket y recorre todo el arreglo.

### Comparación

| | Spin lock | Tie-breaker | Ticket | Bakery |
|---|---|---|---|---|
| Instrucción especial | TS | ninguna | FA | ninguna |
| Orden de entrada | ninguno | desempate | llegada | llegada |
| Fairness para eventual entrada | **fuerte** | débil | débil | débil |
| Para N procesos | simple | muy complejo | simple | medio |

La ventaja de tie-breaker, ticket y bakery sobre el spin lock: **ordenan** a los procesos que esperan, y entonces les alcanza con fairness débil.

---

## 14. Barreras: combining tree y simétrica

Una **barrera** es un punto al que todos los procesos tienen que llegar antes de que cualquiera pueda seguir.

### Combining tree barrier

**Problema que resuelve:** con un coordinador central, ese proceso hace todo el trabajo y el tiempo crece linealmente con n.

**Idea:** organizar a los workers en un **árbol**; cada nodo coordina solo a sus hijos.
- **Fase 1, los avisos suben:** cada nodo espera a sus hijos y avisa a su padre "llegó mi subárbol". La raíz, al recibir los avisos de sus hijos, sabe que llegaron todos.
- **Fase 2, la orden baja:** la raíz libera a sus hijos, y cada uno a los suyos.

**Analogía: la excursión.** Los alumnos avisan a su preceptora; cuando llegaron sus dos alumnos, la preceptora avisa a la directora; cuando avisaron las dos preceptoras, la directora sabe que están todos y da la orden de subir, que baja por la misma cadena. La directora habla con 2 personas, no con todos.

**"Combining"** porque cada nodo combina los avisos de sus hijos en uno solo.

- **Ventaja:** tiempo logarítmico (≈ 2·log₂ n) y sin proceso extra.
- **Desventaja:** los procesos **no son simétricos**: roles distintos (hoja, interno, raíz) y los internos trabajan más.

### Barrera simétrica (butterfly)

**Idea:** sin jefes; **todos ejecutan el mismo código**. Se arma con barreras entre **pares** de procesos, cambiando de compañero en cada etapa.

**Analogía:** 8 amigos sin nadie que cuente hacen 3 rondas, chocando los cinco con un compañero distinto en cada una.

| Etapa (distancia) | Parejas con 8 procesos |
|---|---|
| 1 (1) | 1-2, 3-4, 5-6, 7-8 |
| 2 (2) | 1-3, 2-4, 5-7, 6-8 |
| 3 (4) | 1-5, 2-6, 3-7, 4-8 |

**Por qué funciona:** lo que cada uno sabe se **duplica** en cada etapa. El 1 sabe de 2 procesos tras la etapa 1, de 4 tras la 2 y de 8 tras la 3.

- log₂ n etapas; en la etapa s, cada uno se sincroniza con el que está a distancia **2^(s−1)**.
- Si n no es potencia de 2, se usa la **dissemination barrier**.

**Barrera entre dos procesos:**
```
while (arribo[i] == 1) skip;   -- mi flag anterior ya está limpio
arribo[i] = 1;                 -- llegué
while (arribo[j] == 0) skip;   -- espero al otro
arribo[j] = 0;                 -- limpio el suyo
```

| | Combining tree | Simétrica |
|---|---|---|
| Jefes | Sí, cada nodo coordina a sus hijos | No |
| Código | Distinto según el rol | El mismo para todos |
| Ventaja | Más fácil de programar | Trabajo parejo |
| Desventaja | Roles desparejos | Más compleja; dissemination si n no es potencia de 2 |

> **Para el examen (combining tree):** Los procesos se organizan en un árbol y cada uno coordina a sus hijos. En la fase de llegada, cada nodo espera los avisos de sus hijos, los combina y avisa a su padre; cuando la raíz recibe los avisos de sus hijos, sabe que llegaron todos y envía la señal de continuar, que baja hasta las hojas. Ventaja: tiempo logarítmico, sin coordinador extra. Desventaja: los procesos no son simétricos.
>
> **Para el examen (simétrica):** Se construye con barreras entre pares de procesos y todos ejecutan el mismo código. En la butterfly hay log₂ n etapas; en la etapa s cada proceso se sincroniza con el que está a distancia 2^(s−1). Al final, cada uno quedó sincronizado, directa o indirectamente, con todos.

---

## 15. Filósofos y lectores/escritores

Son **problemas clásicos**: ejemplos inventados para mostrar dificultades típicas.

**Filósofos:** 5 en una mesa redonda, un tenedor entre cada par; para comer necesitan los dos de al lado.
- Muestra **deadlock por espera circular**: si todos toman el izquierdo a la vez, nadie come.
- Es **exclusión mutua selectiva**: cada uno compite con sus vecinos.
- Solución: uno toma los tenedores al revés.

**Lectores y escritores:** una base de datos; los lectores pueden leer juntos, el escritor necesita exclusividad.
- Es **exclusión mutua selectiva por clase**.
- La solución simple (el primer lector cierra, el último abre) **favorece a los lectores**: los escritores pueden no entrar nunca.
- Se arregla con **passing the baton** o con monitores.

---

## 16. Criba de Eratóstenes

**Qué es:** un algoritmo antiguo para encontrar los primos ("criba" = colador): se tachan los múltiplos de 2, después de 3, después de 5…; los que quedan son primos.

**En la materia:** ejemplo de pipeline con PMS. Una fila de procesos: cada uno se queda con el primer número que recibe (es primo) y le pasa al siguiente solo los que no son múltiplos del suyo.

Ejemplo hasta 15: el primero manda 3, 5, 7, 9, 11, 13, 15. El segundo se queda el 3 y tira 9 y 15. El tercero se queda el 5, y así siguiendo. Cada proceso termina con un primo: 3, 5, 7, 11, 13.

- **Problema:** cuando se terminan los números, todos quedan esperando para siempre → **deadlock**.
- **Solución:** mandar al final un **centinela** (por ejemplo, −1) que cada proceso reenvía antes de terminar.

**Importancia para la promo:** baja (solo salió en finales).

> **Para el examen:** La criba se resuelve con un pipeline de procesos filtro: el primero envía los impares desde 3; cada proceso toma como su primo el primer número que recibe y reenvía solo los que no son múltiplos de él. Así escrito termina en deadlock, porque todos quedan esperando más números; se corrige agregando un centinela al final, que cada proceso reenvía antes de terminar.

---

## 17. RPC y Rendezvous

**Lo que tienen en común:** un proceso **pide algo y se queda esperando la respuesta**, todo en una sola operación (`call`). La comunicación es **bidireccional**, a diferencia del pasaje de mensajes, que va en un solo sentido. Por eso son ideales para **cliente/servidor**.

| | RPC | Rendezvous |
|---|---|---|
| Quién atiende | Un proceso **nuevo** por cada llamada | Un proceso **que ya existe** (`accept` en Ada) |
| Cuántos a la vez | Varios | **De a uno** |
| Sincronización | Hay que **agregarla aparte** (semáforos, monitores) | **Ya incluida** |
| Analogía | Call center con un empleado nuevo por llamada | Mostrador con una sola persona |

**Ada** no tiene del rendezvous conceptual: (1) guardas que usen los **parámetros** del entry y (2) **expresiones de scheduling** (`by`).

> **Para el examen:** En RPC y Rendezvous un cliente invoca una operación con un call y queda bloqueado hasta recibir el resultado; la comunicación es bidireccional, lo que los hace ideales para cliente/servidor. En RPC, cada llamada la atiende un proceso nuevo, puede haber varias a la vez y la sincronización dentro del módulo se programa aparte. En Rendezvous, la atiende un proceso servidor existente con una sentencia de entrada, de a una por vez, y el mecanismo provee comunicación y sincronización.

---

## 18. Paradigmas de interacción

Un **paradigma de interacción** es una "receta" de cómo se comunican los procesos en un programa distribuido: quién le habla a quién, cuándo y para qué. Se arman combinando los esquemas básicos (productor/consumidor, cliente/servidor y pares que interactúan).

### Manager/Workers

Un **jefe** con una **bolsa de tareas** y varios **trabajadores** que piden una tarea, la resuelven, devuelven el resultado y piden otra.
- **Analogía:** una pila de exámenes y varios ayudantes que agarran de a uno.
- **Ventaja:** balance de carga automático (el más rápido hace más).
- **Desventaja:** el jefe puede ser cuello de botella.

### Heartbeat

Procesos en una **grilla** que solo hablan con sus **vecinos**. En cada **ronda**: **envían** a todos sus vecinos, **reciben** de todos y **actualizan**. Funciona como una barrera entre rondas.

**Ejemplo de la promo:** que todos conozcan el **máximo** de la grilla. Cada uno pasa "el mayor que conozco" y se queda con el más grande que recibe; el máximo se esparce un vecino por ronda.

- **Rondas = diámetro de la grilla:** **2(n−1)** con 4 vecinos; **n−1** con 8 vecinos (diagonales).
- **PMA**, porque con PMS, si todos envían a la vez, hay deadlock.
- **Mensajes con 4 vecinos:** 4n(n−1) por ronda; 8n(n−1)² en total.
- **Variante autos/motos:** se propagan "la esquina con más autos" y "la esquina con menos motos", guardando también la ubicación.

```
process P[i = 1 to n, j = 1 to n] {
  int max = mi_valor, nuevo;
  for [ronda = 1 to 2*(n-1)] {
    for [cada vecino]  send valores[vecino](max);
    for [cada vecino] {
      receive valores[i,j](nuevo);
      if (nuevo > max) max = nuevo;
    }
  }
}
```

### Probe/Echo

Para recorrer una red **cuya forma no se conoce**. El **probe** baja ("pasale esto a los tuyos") y el **echo** sube ("listo, acá está lo mío y lo de los míos").
1. El inicial manda probes a sus vecinos.
2. Cada uno los reenvía a sus vecinos (menos al que se lo mandó) y espera.
3. Quien no tiene a quién mandar, contesta con echo.
4. Cada uno, cuando recibió todos los echos, junta todo y manda un echo hacia arriba.
5. Cuando el inicial recibió todos los echos, recorrió toda la red.

Si un nodo recibe un probe por segunda vez (hay ciclos), contesta enseguida con un echo vacío.

- **Analogía:** cadena de llamadas para avisar que se suspende el partido, con confirmaciones que vuelven.
- Es el análogo concurrente de un recorrido DFS. Se usa para broadcast y topología.
- **PMA:** los probes salen en paralelo; con PMS se mandan de a uno y hay riesgo de deadlock.

> **Para el examen (heartbeat):** Los procesos, organizados en una grilla y comunicados solo con sus vecinos, ejecutan rondas en las que primero envían su información a todos sus vecinos y después reciben la de ellos y actualizan su estado; la interacción funciona como una barrera entre rondas. Se usa para algoritmos iterativos sobre grillas (máximo y mínimo, juego de la vida, imágenes, topología). Conviene PMA, porque con PMS el envío simultáneo provoca deadlock.
>
> **Para el examen (probe/echo):** Un nodo envía un probe a todos sus sucesores, que lo reenvían; cuando un nodo recibió los echos de todos sus sucesores, envía un echo a quien le mandó el probe, combinando la información. Sirve para recorrer estructuras dinámicas o desconocidas y es el análogo concurrente de un DFS.

---

## 19. Pthreads y los 4 tipos de send

### Thread

Una "línea de ejecución" **dentro** de un proceso. **Analogía:** el proceso es una oficina y los threads son sus empleados: cada uno con su tarea (su contador de programa y su pila), pero todos comparten la oficina (memoria y archivos). Crear threads es más barato que crear procesos. Como comparten memoria, tienen los mismos problemas de sincronización de las teorías 2 a 4.

### Las dos herramientas de Pthreads

| Para… | Herramienta | Funciona como |
|---|---|---|
| Exclusión mutua | `pthread_mutex_lock` / `unlock` | Un candado (el que espera se duerme, no gira) |
| Sincronización por condición | `pthread_cond_wait` / `signal` / `broadcast` | El wait/signal de los monitores |

### Por qué la condición necesita el mutex

1. La condición depende de **variables compartidas** (por ejemplo, `cant`), que hay que usar con exclusión mutua.
2. Si "mirar la condición" y "dormirse" fueran dos pasos separados, el **aviso se podría perder**:

| | Consumidor | Productor | cant |
|---|---|---|---|
| 1 | Mira: cant = 0, "me voy a dormir" | | 0 |
| 2 | *(todavía no se durmió)* | Agrega y hace cant = 1 | 1 |
| 3 | | Hace signal: nadie escucha, **se pierde** | 1 |
| 4 | Se duerme… **para siempre** | | 1 |

**Analogía:** te fijás si llegó el delivery, no llegó, y mientras te acostás a dormir la siesta toca el timbre. No lo escuchaste y dormís esperando algo que ya vino.

3. **Solución:** `pthread_cond_wait(&c, &m)` se llama con el mutex tomado y **suelta el mutex y duerme en una sola acción atómica**. Al despertar, vuelve a tomar el mutex.
4. Semántica **signal and continue**: la condición se vuelve a chequear con **`while`**.

### Simular un monitor con Pthreads

C no tiene monitores; se arman así:
- **Un mutex por monitor:** cada procedimiento empieza con `lock` y termina con `unlock`. Es la "llave" de la habitación.
- Variables del monitor = variables globales protegidas por ese mutex.
- `wait(cv)` → `pthread_cond_wait(&cv, &mutex)`; `signal` → `pthread_cond_signal`; `signal_all` → `pthread_cond_broadcast`.

```
pthread_mutex_t mon;  pthread_cond_t noVacio;  int cant = 0;

void depositar(...) {
  pthread_mutex_lock(&mon);
  ...; cant++;
  pthread_cond_signal(&noVacio);
  pthread_mutex_unlock(&mon);
}
void retirar(...) {
  pthread_mutex_lock(&mon);
  while (cant == 0) pthread_cond_wait(&noVacio, &mon);
  ...; cant--;
  pthread_mutex_unlock(&mon);
}
```

Pthreads también trae **semáforos** (`sem_wait` = P, `sem_post` = V). Los **attribute objects** son "fichas de configuración" que se pasan al crear threads, mutex o condiciones.

### Los 4 tipos de send

Dos preguntas:
- **¿El que envía espera?** Bloqueante (sí) o no bloqueante (no: lo larga y sigue; después verifica).
- **¿Hay buzón en el medio?** Con buffering (sí) o sin buffering (entrega en mano: el otro tiene que estar).

- **PMS = bloqueante sin buffering** (entregar el paquete en mano).
- **PMA = bloqueante con buffering** (dejarlo en el buzón y seguir).

> **Para el examen (Pthreads):** La exclusión mutua se maneja con mutex y la sincronización por condición con variables condición. La condición necesita la exclusión mutua porque depende de variables compartidas; por eso cada variable condición se usa con un mutex: el thread toma el mutex, chequea la condición y, si no se cumple, llama a pthread_cond_wait, que libera el mutex y duerme al thread en una sola acción atómica. Si no fuera atómico, otro thread podría hacer signal entre medio y el aviso se perdería. La semántica es signal and continue: se chequea con while.
>
> **Para el examen (monitor):** Se simula con un mutex por monitor, tomado al empezar cada procedimiento y liberado al terminar (exclusión mutua implícita), variables compartidas protegidas por ese mutex, y una pthread_cond_t por cada variable condición, usada con el mutex del monitor.

---

## 20. Overhead de comunicación

**Overhead** = costo extra. El **overhead de comunicación** es el tiempo que los procesos pierden **comunicándose** (enviando, recibiendo, esperando, coordinándose) en lugar de **calcular**.

**Analogía:** cuatro personas arman un rompecabezas y cada tanto paran a hablar ("¿quién tiene una pieza azul?"). Ese tiempo no arma el rompecabezas, pero hace falta. Si hablan demasiado, tardan casi lo mismo que una persona sola.

**Dónde aparece:**
- Es una razón por la que el speedup casi nunca es perfecto.
- **Granularidad:** un programa que manda un mensaje por cada número (grano fino) tiene mucho más overhead que uno que suma una fila y manda un mensaje por fila (grano grueso). En un cluster conviene el segundo.
- Contar mensajes (centralizada, simétrica, anillo, heartbeat) es medir el overhead de comunicación.

> **Para el examen:** El overhead de comunicación es el tiempo que los procesos dedican a intercambiar mensajes y sincronizarse en lugar de hacer cómputo útil. Reduce el speedup y la eficiencia, por eso conviene que la granularidad del programa sea acorde a la arquitectura.

---

## 21. Speedup, eficiencia y ley de Amdahl

### Speedup (S)

Cuántas veces más rápido es el paralelo que el secuencial.

> **S = Ts / Tp**

- **Ts:** el mejor algoritmo secuencial, en el procesador **más rápido**.
- **Tp:** el tiempo del procesador que **más tarda** (el máximo).
- Ejemplo: 100 s con uno, 25 s con cuatro → S = 4.

**Rango:** de 0 a p. S = p lineal o perfecto; S < p sublineal (lo normal); S > p superlineal (raro, por la caché).

### Eficiencia (E)

Qué tan bien se aprovechan los procesadores: la fracción del tiempo en que hacen trabajo útil.

> **E = S / p** (procesadores iguales)
>
> **E = S / S_óptimo** (procesadores distintos)

**Rango:** de 0 a 1. Ejemplo: S = 3 con 4 procesadores → E = 0,75.

### Speedup óptimo

Cuánto valen todos los procesadores juntos, en "procesadores como el más rápido".

> **S_óptimo = Σ (potencia de cada uno / potencia del más rápido)**

Si te dan costos (tiempos por operación): costo del más rápido / costo de cada uno.

Ejemplo: 2 rápidos y 2 que tardan el doble → 1 + 1 + 0,5 + 0,5 = **3**.

### Comparar dos soluciones por su función de speedup

| p | S = p − 1 | E | S = p / 2 | E |
|---|---|---|---|---|
| 10 | 9 | 0,9 | 5 | 0,5 |
| 100 | 99 | 0,99 | 50 | 0,5 |

S = p − 1 tiende a eficiencia 1; S = p / 2 se queda en 0,5. Una resta de constante pierde peso al crecer p; dividir por una constante deja la eficiencia fija.

### Ley de Amdahl

Todo programa tiene una parte que no se puede repartir, y esa parte pone un techo al speedup.

> **S(p) = 1 / (f + (1 − f) / p)**
>
> **Límite = 1 / f**

- **f** = fracción **secuencial** (la que NO se paraleliza).
- **Analogía:** en un asado, la carne tarda 2 horas vengan 2 amigos o 50.

**Ejemplo:** 1000 u.t., 80% paralelizable → 200 secuencial + 800 repartible. Tiempo = 200 + 800/p.

| p | Tiempo | Speedup |
|---|---|---|
| 1 | 1000 | 1 |
| 2 | 600 | 1,67 |
| 4 | 400 | 2,5 |
| 8 | 300 | 3,33 |
| 100 | 208 | 4,8 |
| ∞ | 200 | **5** |

Límite = 1 / 0,2 = **5**. Variante: 90% paralelizable → f = 0,1 → límite **10**.

> **Para el examen:** El speedup es S = Ts / Tp: mide cuántas veces más rápido es el paralelo; va de 0 a p (lineal si S = p, sublineal si es menor, superlineal en casos raros). La eficiencia es E = S / S_óptimo (= S / p con procesadores iguales): mide la fracción de tiempo en que los procesadores hacen trabajo útil; va de 0 a 1. La ley de Amdahl establece que existe un speedup máximo que no depende de la cantidad de procesadores: con fracción secuencial f, S(p) = 1 / (f + (1−f)/p), que nunca supera 1/f.

---

## 22. El ejercicio de métricas

**Analogía:** 640 exámenes y 8 ayudantes de distinta velocidad. Al repartir en partes iguales, el grupo termina cuando termina el más lento, y los rápidos quedan esperando. Hay que medir cuánto se ganó y repartir mejor.

### Receta

1. **Operaciones:** contá solo la instrucción indicada; con 3 loops de n, se ejecuta n³ veces. Con P procesos, cada uno hace n³ / P.
2. **Costo por iteración** de cada procesador = t_asig + t_suma + t_prod (según cuántas de cada una tenga la instrucción).
3. **Ts** = todo el trabajo en el **más rápido**.
4. **Tp** = el **máximo** de los tiempos.
5. **S** = Ts / Tp; **S_óptimo** = Σ potencias relativas; **E** = S / S_óptimo.
6. **Mejorar:** filas **proporcionales a la potencia** → todos terminan juntos → E ≈ 1. Modificar el código para que cada worker tome su cantidad de filas.

### Ejemplo resuelto (promo 2022)

```
for [i = primera to ultima]
  for [j = 1 to n] {
    c[i,j] = 0;
    for [Z = 1 to n]  c[i,j] = c[i,j] + (a[i,Z] * b[Z,j]);   -- contar esta
  }
```
n = 640, P = 8.

| Procesadores | Asig | Suma | Prod | Costo por iteración | Rinde (vs el más rápido) |
|---|---|---|---|---|---|
| P1, P2 | 2 | 4 | 8 | 14 | 7/14 = 0,5 |
| P3 a P6 | 4 | 8 | 16 | 28 | 7/28 = 0,25 |
| P7, P8 | 1 | 2 | 4 | 7 | 1 |

- **a) Operaciones:** la línea tiene 1 asignación, 1 suma y 1 producto, y se ejecuta n³ = **262.144.000** veces. Con P = 8, cada procesador: n³/8 = **32.768.000**.
- **b) Tiempos:** P1-P2 = 14·n³/8 = 1,75 n³; P3-P6 = 28·n³/8 = **3,5 n³**; P7-P8 = 7·n³/8 = 0,875 n³.
  - **Ts** = 7 n³ = **1.835.008.000** (en P7).
  - **Tp** = máximo = 3,5 n³ = **917.504.000** (lo marcan P3-P6).
- **c) S** = 7 / 3,5 = **2**. **S_óptimo** = 0,5·2 + 0,25·4 + 1·2 = **4**. **E** = 2 / 4 = **0,5**.
- **d) Rebalanceo** (filas proporcionales a 1 / 0,5 / 0,25, que suman 4):

| Procesadores | Fracción | Filas |
|---|---|---|
| P7, P8 | 1/4 cada uno | 160 |
| P1, P2 | 1/8 cada uno | 80 |
| P3 a P6 | 1/16 cada uno | 40 |

Comprobación: 160·2 + 80·2 + 40·4 = 640. Ahora todos tardan 1,75 n³ → **S = 7 / 1,75 = 4** y **E = 4 / 4 = 1**.

```
int filas[1:8] = (80, 80, 40, 40, 40, 40, 160, 160);
process worker[w = 1 to P] {
  int primera = 1 + suma(filas[1 : w-1]);
  int ultima  = primera + filas[w] - 1;
  ... (mismo cuerpo) ...
}
```

### Errores típicos

- Ts con un procesador cualquiera, en lugar del más rápido.
- Tp sumando o promediando, en lugar del máximo.
- Dividir por p con procesadores distintos, en lugar de por S_óptimo.
- Contar operaciones de líneas que el enunciado no pide.
- En Amdahl, usar la parte paralelizable como f (f es la secuencial).

---

## 23. Qué se repite en la promo y qué es lo práctico

### Lo que se repite (2022, 2024 y 2025)

| Pregunta | 2022 | 2024 | 2025 | ¿Cambia? |
|---|---|---|---|---|
| Las 4 propiedades de la sección crítica | ✓ | ✓ | ✓ | Igual |
| Analizar códigos de sección crítica | (escribir uno) | ✓ | ✓ | Cambian los códigos, no el formato |
| Ejercicio de métricas | ✓ | ✓ | ✓ | Cambian los números, no la receta |
| Signal and wait vs signal and continue | ✓ | ✓ | ✓ | Igual |
| Semáforo general vs binario con AWAIT | | ✓ | ✓ | Igual |
| Característica común de RPC y Rendezvous | | ✓ | ✓ | Igual |
| Qué no tiene Ada del rendezvous conceptual | ✓ | | ✓ | Igual |
| Heartbeat en grilla | ✓ | | ✓ | Cambia el detalle |
| Concurrencia vs paralelismo, sincronización | ✓ | | ✓ | Igual |
| Las 3 formas de AWAIT | | ✓ | | — |
| PMA vs PMS | | ✓ | | — |
| Pthreads, tipos de send, MPI | ✓ | (1er sem 2024) | | A veces |

**Conclusión:** las preguntas teóricas conviene tenerlas listas casi de memoria; los ejercicios no se repiten, pero se resuelven siempre con el mismo método, así que hay que **practicarlos**.

### Lo práctico que hay que saber hacer

1. **Analizar códigos de sección crítica (≈30%):** decir qué propiedad viola cada código, con la intercalación que lo demuestra.
2. **Ejercicio de métricas (25-30%):** operaciones, Ts, Tp, S, S_óptimo, E, rebalanceo y recálculo.
3. **Heartbeat en grilla:** escribir el algoritmo con las rondas correctas, justificar PMA y, a veces, contar mensajes.
4. **Códigos cortos de memoria:** semáforo general y binario con AWAIT; sección crítica con coordinador; monitor simulado con Pthreads.

Los problemas largos de los parciales prácticos (resolver un enunciado completo con semáforos, monitores, PMA/PMS o Ada) **no se toman en la promo**.
