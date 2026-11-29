# Apunte de patrones — Semáforos (Práctica 2)

Mini-catálogo para repasar rápido antes del parcial. No repite la resolución completa de cada ejercicio (eso está en `apuntes-practica-2.md`) — acá la idea es: mirar un enunciado nuevo, reconocer qué patrón(es) aplican, y recién ahí escribir código.

## Cómo usarla

Ante cualquier ejercicio nuevo: leé el enunciado, identificá las palabras clave de la tabla de abajo, y preguntate cuáles de estos patrones se combinan (casi siempre son 2 o 3 a la vez, no uno solo). Recién después escribís.

## Índice rápido: señal en el enunciado → patrón

- "solo uno a la vez", "sección crítica", "no pueden estar dos al mismo tiempo" → **Mutex simple**
- "hay N recursos/lugares/instancias", "hasta N a la vez" → **Contador de recursos**
- "avisarle a UN proceso puntual", "llamar por id", "despertar al que corresponde" → **Semáforo privado por proceso**
- "todos deben esperar a que lleguen todos", "recién cuando estén todos" → **Barrera**
- "atender en orden de llegada" (sin más vueltas) → **Cliente/servidor** (cola + mutex + contador + privados)
- "atender en orden de llegada" pero varios procesos podrían competir y el orden importa de verdad (un semáforo simple no alcanza) → **Coordinador centralizador**
- "elegir el que tiene menos/más", "el mínimo/máximo entre varios" → **Reducción protegida**
- "hasta K en total, pero máximo X de un subtipo" → **Orden de adquisición: específico antes que general**
- "un recurso con estado propio (libre/ocupado) + gente en fila" → **Pasar la posta** (sin volver a "libre" si hay alguien esperando)
- "todos los procesos deben terminar" → señal de que hay que poner un corte explícito (contador fijo de iteraciones, o barrera de finalización) — no un `while(true)` eterno

Agregados a partir de los parciales viejos (`resolucion-enunciados-viejos-memoria-compartida.md`):

- "atender según el turno que tiene cada uno", "no puede atender al i+1 si no atendió al i" → **10. Turno conocido**
- "nunca más de uno en el consultorio/sala", "espera a que termine de atenderlo para retirarse" → **11. Llamar, entrar, atender, salir (handshake)**
- "N workers procesan una cola/estructura", "el último en terminar informa" → **12. Bolsa de tareas + el último informa**
- "deben hacer X unidades entre todos", "mientras haya muebles por armar" → **13. Reservar antes de trabajar**
- "cuando se queda sin stock avisa al repositor", "carga la máquina en forma completa" → **14. Recarga por un repositor**
- "hay T terminales/cajas, una única fila, usa la primera que se libera" → **15. Varias instancias + orden de llegada**
- "la bandeja puede almacenar hasta P" → **16. Buffer limitado**
- "las ambulancias / ancianos / embarazadas tienen prioridad" (por tipo, no por valor) → **17. Prioridad por tipo: dos colas**
- "los 10 primeros forman el grupo 1, los 10 siguientes el 2..." → **18. Grupos por orden de llegada**
- "espera a que lleguen sus 20 alumnos y les da el enunciado" → **19. Servidor que espera a N y reparte**
- "uno a la vez al cuarto oscuro y cuando todos votaron determina el ganador" → **20. Admin que deja pasar de a uno y espera la salida**

## Patrones (esqueleto mínimo)

### 1. Mutex simple
```
sem mutex = 1;
P(mutex);
  -- SC: solo lo estrictamente necesario
V(mutex);
```
Regla: adentro va lo mínimo indispensable; lo que no necesita exclusión mutua se saca afuera (ej. 1).

### 2. Contador de recursos (evita busy waiting)
```
sem recurso = N;   // o el contador que ya existía en el enunciado, convertido en semáforo
P(recurso);
  -- usar el recurso
V(recurso);
```
Si el enunciado ya tiene un contador compartido tipo `cant > 0`, ESE contador se convierte directamente en el semáforo (ej. 4: `pedidos`).

### 3. Semáforo privado por proceso
```
sem privado[N] = ([N] 0);
// quien espera:
P(privado[id]);
// quien avisa a ESE puntual:
V(privado[id]);
```
Nunca uses un semáforo compartido si necesitás despertar a alguien específico — un `V` sobre uno compartido puede despertar a cualquiera (ej. 3, 4, 5, 6, 10, 11, 12).

### 4. Barrera
```
int contador = 0;
sem mutex = 1, barrera = 0;

P(mutex);
  contador++;
  if (contador == N) for (k=1; k<=N; k++) V(barrera);
V(mutex);
P(barrera);
```
Clave: siempre `V(mutex)` **antes** de demorarte en `P(barrera)` — nunca al revés (ej. 3, 7, 8).

### 5. Cliente/servidor (cola de pedidos)
```
sem mutex = 1, pedidos = 0, respuesta[N] = ([N] 0);
cola C;

// cliente
P(mutex); C.push(id); V(mutex);
V(pedidos);
P(respuesta[id]);

// servidor
P(pedidos);
P(mutex); id = C.pop(); V(mutex);
-- procesar
V(respuesta[id]);
```
El esqueleto más reusable de toda la práctica (ej. 4, 6, 12-Recepcionista).

### 6. Coordinador centralizador (orden estricto)
Cuando hace falta preservar el orden de llegada de verdad (un semáforo no garantiza FIFO entre los que esperan), un único proceso Coordinador es quien pide los recursos, uno por uno, en el orden de la cola:
```
process Coordinador
{ for (k=1; k<=TOTAL; k++)
  { P(pedidos);
    P(mutex); id = cola.pop(); V(mutex);
    P(recursoEspecífico); P(recursoGeneral);
    V(privado[id]);   // recién ahí le da el pase a ESE proceso
  }
}
```
El orden queda garantizado gratis porque el Coordinador es secuencial: no puede pasar al siguiente sin resolver al anterior (ej. 10-a).

### 7. Reducción protegida (mínimo/máximo)
```
sem mutex = 1;
int valores[K];

P(mutex);
  mejor = 0;
  for (k=1; k<K; k++) if (valores[k] MEJOR_QUE valores[mejor]) mejor = k;
  -- actualizar valores[mejor] ACÁ MISMO, sin soltar el mutex
V(mutex);
```
Punto crítico: elegir + reservar tienen que ser un solo bloque atómico. Si soltás el mutex entre "elegir" y "reservar", dos procesos pueden elegir lo mismo (ej. 8, 12-b).

### 8. Orden de adquisición: específico antes que general
```
sem tipoA = X, tipoB = Y, total = X+Y;

P(tipoA);   // o P(tipoB) según corresponda — SIEMPRE primero
P(total);
-- usar
V(total);
V(tipoA);
```
Si pedís primero el general, un proceso puede quedarse bloqueado sosteniendo un permiso general que otro tipo podría estar necesitando (ej. 4, 10-b).

### 9. Pasar la posta (recurso con dueño)
```
boolean libre = true;
cola C;
sem mutex = 1, espera[N] = ([N] 0);

// tomar
P(mutex);
if (libre) { libre = false; V(mutex); }
else { C.push(id); V(mutex); P(espera[id]); }

// soltar
P(mutex);
if (C.empty()) libre = true;
else { aux = C.pop(); V(espera[aux]); }   // OJO: no vuelve a poner libre=true
V(mutex);
```
El recurso sigue "ocupado", solo cambia de dueño directamente — nunca generás un reintento (ej. 6).

Es **el patrón más pedido en los parciales** cuando dice "usando únicamente procesos Persona" (SUBE con una terminal, microondas, paso de montaña). Con prioridad, solo cambia el `push` por una inserción ordenada o por dos colas (ver 17).

## Patrones que aparecieron en los parciales viejos

### 10. Turno conocido (no orden de llegada)
Cada proceso ya sabe su turno (1..N). No hace falta cola: un semáforo privado **indexado por turno**, y el servidor los recorre en orden.
```
sem esperarLlamado[N] = ([N] 0);

// paciente
turno = obtenerTurno();          // NO usar el id del proceso si el enunciado lo prohíbe
P(esperarLlamado[turno]);

// médico
for t = 1..N { V(esperarLlamado[t]); ... }
```
Como `V` queda "guardado", no importa si el paciente con turno t todavía no llegó: cuando llegue, pasa directo (parciales viejos, ej. 22 y 25).

### 11. Llamar, entrar, atender, salir (handshake)
Cuando hay que asegurar que **nunca haya dos en el consultorio** y que el paciente espere a que terminen de atenderlo:
```
// paciente                      // médico (por cada paciente)
P(llamado[turno]);               V(llamado[t]);
V(entro);                        P(entro);         // espera que esté sentado
P(fin);                          atender();
V(salio);                        V(fin);
                                 P(salio);         // recién ahí llama al siguiente
```
`entro`, `fin` y `salio` pueden ser semáforos simples (no arreglos) porque hay un solo paciente a la vez adentro (ej. 22, 25).

### 12. Bolsa de tareas + el último informa
```
sem mutexCola = 1, mutexRes[10] = ([10] 1), mutexFin = 1;
int res[10] = ([10] 0), terminaron = 0;

process Worker[i=1..W] {
  boolean seguir = true;
  while (seguir) {
    P(mutexCola);
    if (empty(cola)) seguir = false;
    else pop(cola, t);
    V(mutexCola);
    if (seguir) {                    // solo procesa si sacó algo
      r = procesar(t);               // AFUERA de cualquier mutex
      P(mutexRes[r]); res[r]++; V(mutexRes[r]);
    }
  }
  P(mutexFin);
  terminaron++;
  if (terminaron == W) informar(res);
  V(mutexFin);
}
```
- **Un mutex por resultado** (no uno global) maximiza la concurrencia. Todavía mejor: contar en un arreglo local y sumarlo al global una sola vez al final.
- El índice es **el resultado** (`res[r]`), no la tarea (ej. 13 y 31).

### 13. Reservar antes de trabajar
"Hay que hacer M unidades entre todos": primero se reserva bajo mutex, y **después** se trabaja.
```
while (seguir) {
  P(mutex);
  if (hechas < M) hechas++; else seguir = false;
  V(mutex);
  if (seguir) fabricar();
}
```
Si fabricás antes de chequear, cada proceso hace una unidad de más al final (ej. 16 y 18).

### 14. Recarga por un repositor
Combinado con "pasar la posta": quien tiene el turno es el único que toca el stock, así que **el stock no necesita mutex**.
```
// usuario, ya con el turno
if (stock == 0) { V(avisarRepositor); P(recargaLista); }
stock--;
// ... después pasa la posta

process Repositor {
  while (true) { P(avisarRepositor); delay(...); stock = CAPACIDAD; V(recargaLista); }
}
```
La reposición no frena la fila, porque los que llegan siguen encolándose con `mutexFila` (ej. 14 y 17).

### 15. Varias instancias + orden de llegada
Es pasar la posta con un contador en vez de un booleano. La clave es **reservar en el mismo momento en que se chequea**:
```
P(mutexFila);
if (libres == 0) { push(fila, i); V(mutexFila); P(espera[i]); }
else { libres--; V(mutexFila); }
P(mutexT); pop(terminales, t); V(mutexT);   // cuál terminal concreta
usar(t);
P(mutexT); push(terminales, t); V(mutexT);
P(mutexFila);
if (not empty(fila)) { pop(fila, sig); V(espera[sig]); }   // le pasa la reserva
else libres++;
V(mutexFila);
```
Si chequeás `libres` con un mutex y lo decrementás con otro, dos procesos pueden ver "hay una libre" a la vez (ej. 30).

### 16. Buffer limitado (productor/consumidor)
```
sem lugares = P, llenos = 0, mutex = 1;
// productor: P(lugares); P(mutex); push; V(mutex); V(llenos);
// consumidor: P(llenos); P(mutex); pop; V(mutex); V(lugares); usar(...)
```
`V(lugares)` va apenas sacás el elemento, no después de usarlo (ej. 29).

### 17. Prioridad por tipo: dos colas
"Las ambulancias tienen prioridad" ≠ "ordenar por un valor". Dos colas, cada una FIFO, y un único contador de avisos:
```
// cliente: P(mutex); push(filaPrio o filaResto, id); V(mutex); V(aviso); P(espera[id]);
// servidor:
P(aviso);
P(mutex);
if (not empty(filaPrio)) pop(filaPrio, id); else pop(filaResto, id);
V(mutex);
```
Si en cambio el enunciado dice "el de **mayor edad**", sí va una sola cola ordenada por edad (ej. 23).

### 18. Grupos por orden de llegada
Sin coordinador: un contador con mutex, y el número de grupo sale de la cuenta.
```
P(mutexLlegada);
grupo = llegados / K + 1;        // 0..K-1 → grupo 1, K..2K-1 → grupo 2...
llegados++;
V(mutexLlegada);
// después: barrera por grupo (patrón 4 con arreglos [cantGrupos])
```
Con coordinador (cuando el enunciado lo pide): cliente/servidor, y el coordinador asigna `grupos[id] = g` en un `for g / for j` (ej. 16 y 18).

### 19. Servidor que espera a N y reparte
```
// alumno: P(mutex); llegados++; push(fila, i); if (llegados == N) V(llegaronTodos); V(mutex); P(enunciado[i]);
// docente:
P(llegaronTodos);
e = generarEnunciado();          // si es el mismo para todos, una sola vez
for j = 1..N { pop(fila, id); enunciados[id] = e; V(enunciado[id]); }
```
El `pop` no necesita mutex: cuando el docente lo hace, ya llegaron todos y nadie más toca esa cola. Después, la corrección "en el orden en que entregan" es otro cliente/servidor (patrón 5) con su propia cola (ej. 19, 21 y 24).

### 20. Admin que deja pasar de a uno y espera la salida
```
for j = 1..N {
  P(avisoLlegada); P(mutex); pop(fila, id); V(mutex);
  V(pasar[id]);
  P(salio);                      // no deja pasar al siguiente hasta que salga
}
// acá ya sabe que pasaron todos → no hace falta otro contador
```
Como hay uno solo adentro, lo que se toque ahí (por ejemplo `votos[]`) no necesita mutex (ej. 20).

## Checklist de las 4 preguntas (repaso rápido)

1. ¿Qué es realmente compartido, y qué operaciones sobre eso necesitan exclusión mutua (ni de más ni de menos)?
2. ¿Hay una espera que se pueda resolver con semáforo en vez de busy waiting?
3. ¿Hay que despertar a uno en particular, a cualquiera, o a todos?
4. ¿Toda salida del código deja los semáforos consistentes? (todo `P` tiene su `V` en algún camino; nunca esperás en un semáforo con un mutex todavía tomado)

## Errores que ya cometiste y vale la pena repasar antes del parcial

Estos son los bugs reales que fueron apareciendo en tus intentos — son los más típicos de encontrar en un parcial:

- Confundir `P` con `V` al liberar recursos al final de un proceso (ej. 9, 10).
- Proteger el `push` de una cola compartida pero olvidarse de proteger el `pop` del otro lado (ej. 11).
- Usar `if (contador == K)` para detectar "cada K", cuando el contador nunca se resetea — se dispara una sola vez en toda la ejecución. Mejor `% K == 0`, o si reseteás, restar K (no fijar en 0), para no perder a los que llegaron de más mientras tanto (ej. 11).
- Reutilizar el mismo nombre de variable para el índice de un `for` y para un valor que se lee dentro del propio loop (ej. 11).
- Colas o semáforos privados que se pisan entre dos tipos de proceso porque ambos usan el mismo rango de índices sin distinguir el tipo (ej. 10).
- Nombres de semáforo/variable duplicados por descuido (`sem total` y otra variable también llamada `total`) (ej. 10).
- Llamar a la función de "acción" (`VacunarPersona()`, `Hisopar()`, etc.) desde el proceso equivocado, cuando el enunciado dice explícitamente de quién es esa función (ej. 11, 12).

### Los que aparecieron en los parciales viejos

**Los que traban todo (deadlock):**
- Inicializar un mutex en 0 (`sem mutexFila[4] = ([4] 0)`): el primero que hace `P` queda bloqueado para siempre. **Mutex → 1, avisos → 0** (ej. 19).
- Inicializar en 1 un semáforo de aviso o contador: el servidor pasa el primer `P` sin que haya nada y hace `pop` de una cola vacía (ej. 19).
- `P(espera[aux])` donde tenía que ir `V(espera[aux])` al despertar al siguiente (ej. 15).
- Olvidarse el `V` que despierta al que espera: cada `P(espera[x])` tiene que tener su `V(espera[x])` en algún lado (ej. 12: la caja nunca avisaba al comprador).
- Un `V` que quedó afuera del `for` y despierta solo al último (ej. 19).
- Un `if/else` en el que una sola rama hace `V(mutex)` (ej. 21: el `else` no liberaba el mutex).
- Tomar un mutex y liberar otro distinto (`P(mutexTerminales)` … `V(mutexFila)`) (ej. 30).
- Un proceso necesario que no está (ej. 17: nadie atendía al repositor).

**Los que dan un resultado incorrecto:**
- Procesar "basura" cuando la cola estaba vacía: hay que procesar solo `if (seguir)` (ej. 13 y 31).
- Trabajar antes de reservar: se hacen unidades de más (ej. 16 y 18).
- Chequear un contador con un mutex y modificarlo con otro (o sin ninguno), y sumar dos veces el mismo contador (ej. 30).
- Indexar por lo que no es: `rtdos[aux]` (la transacción) en vez de `rtdos[rtdo]` (el resultado) (ej. 31); `enunciados[i]` (el docente) en vez de `enunciados[id]` (el alumno) (ej. 19).
- Pisar la `i` del proceso con la del `for` (`for i=1..10` adentro de `Empleado[i]`), o cambiar también la `i` que no había que cambiar (`fila[j]` en vez de `fila[i]`) (ej. 16, 24). **Regla:** el `for` interno siempre usa `j`.
- Usar el id del proceso como turno cuando el enunciado lo prohíbe (ej. 22).
- Ordenar por edad cuando la prioridad es por grupo ("mayores de 60 primero") o al revés.
- La condición del "último" con el número equivocado (`== 10` con 7 workers) o con un valor imposible (`llegada == 0` después de `llegada++`) (ej. 21 y 31).
- Leer un resultado antes de que exista (`comprobante = comprobantes[i]` antes del `P`) (ej. 23).
- Que el coordinador calcule el máximo pero no lo imprima, o imprima solo uno cuando puede haber empates (ej. 16).

**Los de forma (restan puntos aunque la lógica esté bien):**
- Nombres que no coinciden entre la declaración y el uso (`esperaRtdo` / `esperaRdto`, `colaNRos` / `colaNros`). Antes de entregar, repasá las declaraciones de arriba contra los usos.
- Arreglos mal dimensionados: `esperaRtdo[C]` cuando es uno por comprador (`[N]`), `cantEmpleado[3]` cuando son 30.
- Variables sin declarar (`libre`, `colaE`, `mutexEntradas`).
- Tiempos que no coinciden con el enunciado: usá `delay(10 min)` en vez de inventar números.
- Usar otro nombre para una función que el enunciado ya nombra (`usarTerminal()`, `Votar()`, `obtenerDV()`): copiala tal cual.


