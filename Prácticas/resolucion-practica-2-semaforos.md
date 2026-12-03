# Práctica 2 – Semáforos

> Enunciados transcriptos de `Prácticas/Enunciados/enunciado-practica-2.pdf` (año 2026), para volver a resolverlos.

## 1.
Existen N personas que deben ser chequeadas por un detector de metales antes de poder ingresar al avión.
- a. Analice el problema y defina qué procesos, recursos y semáforos/sincronizaciones serán necesarios/convenientes para resolverlo.
- b. Implemente una solución que modele el acceso de las personas a un detector (es decir, si el detector está libre la persona lo puede utilizar; en caso contrario, debe esperar).
```
    sem mutexDetector= 1;
    process Persona [i=1..N]{
        P(mutexDetector);
        UsarDetector();
        V(mutexDetector);
    }
```
- c. Modifique su solución para el caso que haya tres detectores.
```
    sem detectores= 3;

    process Persona[i=1..N]{
        P(detectores);
        UsarDetector();
        V(detectores);
    }
```

- d. Modifique la solución anterior para el caso en que cada persona pueda pasar más de una vez, siendo aleatoria esa cantidad de veces.
```
    sem detectores= 3;

    process Persona[i=1..N]{
        int cantPaso= obtenerCantidad();

        for j=1.. cantPaso {
            P(detectores);
            UsarDetector();
            V(detectores);
        }
    }
```

## 2.
Un sistema de control cuenta con 4 procesos que realizan chequeos en forma colaborativa. Para ello, reciben el historial de fallos del día anterior (por simplicidad, de tamaño N). De cada fallo, se conoce su número de identificación (ID) y su nivel de gravedad (0=bajo, 1=intermedio, 2=alto, 3=crítico). Resuelva considerando las siguientes situaciones:
- a. Se debe imprimir en pantalla los ID de todos los errores críticos (no importa el orden).
```
    sem mutexCola= 1;
    queue historial;
    process Chequeo[i=1..4]{
        int ID, gravedad;

        P(mutexCola);
        while (not empty historial){
            pop(historial, (ID, gravedad));
            V(mutexCola);
            informar(ID, gravedad);
            P(mutexCola);
        }
        V(mutexCola);
    }
```
- b. Se debe calcular la cantidad de fallos por nivel de gravedad, debiendo quedar los resultados en un vector global.
```
    sem mutexCola= 1;
    queue historial= ([N]);
    sem mutexVector[4]= ([4] 1);
    vector [4]= ([4] 0);
    process Chequeo[i=1..4]{
        int ID, gravedad;
        
        P(mutexCola);
        while (not empty historial){
            pop(historial, (ID, gravedad));
            V(mutexCola);
            P(mutexVector[gravedad]);
            vector[gravedad]++;
            V(mutexVector[gravedad]);
            P(mutexCola);
        }
        V(mutexCola);
    }
    
```
- c. Ídem b. pero cada proceso debe ocuparse de contar los fallos de un nivel de gravedad determinado.
```
    historial[N]= ...;      // arreglo de (ID, gravedad), solo lectura
    int vector[0..3]= ([4] 0);

    process Chequeo[i=0..3]{
        int cant= 0;

        for j= 1..N {
            if (historial[j].gravedad == i)
                cant++;
        }
        vector[i]= cant;
    }
```
No hacen falta semáforos:
- Cada proceso tiene que mirar **todos** los fallos para encontrar los de su nivel. Por eso no se reparte una cola (si uno hiciera `pop`, los demás no verían ese fallo): todos recorren el mismo arreglo y solo lo leen. Las lecturas concurrentes no generan interferencia.
- Cada proceso escribe únicamente su posición `vector[i]`, así que no hay dos procesos escribiendo la misma variable.
- Cuenta en una variable local y escribe el resultado una sola vez al final, sin tocar la variable compartida en cada iteración.

## 3.
Un sistema operativo mantiene 5 instancias de un recurso almacenadas en una cola. Además, existen P procesos que necesitan usar una instancia del recurso. Para eso, deben sacar la instancia de la cola antes de usarla. Una vez usada, la instancia debe ser encolada nuevamente para su reúso.
```
    sem disponibles= 5;     // cuántas instancias hay en la cola
    sem mutexCola= 1;       // exclusión mutua sobre la cola
    queue recursos= (1, 2, 3, 4, 5);

    process Proceso[i=1..P]{
        int r;
        P(disponibles);
        P(mutexCola);
        pop(recursos, r);
        V(mutexCola);
        UsarRecurso(r);
        P(mutexCola);
        push(recursos, r);
        V(mutexCola);
        V(disponibles);
    }
```
- `disponibles` (contador en 5) limita a 5 los procesos que pueden tener una instancia a la vez y asegura que nadie haga `pop` con la cola vacía.
- `mutexCola` (binario en 1) evita que dos procesos hagan `pop`/`push` sobre la cola al mismo tiempo.

## 4.
Suponga que existe una BD que puede ser accedida por 6 usuarios como máximo al mismo tiempo. Además, los usuarios se clasifican como usuarios de prioridad alta y usuarios de prioridad baja. Por último, la BD tiene la siguiente restricción:
- no puede haber más de 4 usuarios con prioridad alta al mismo tiempo usando la BD.
- no puede haber más de 5 usuarios con prioridad baja al mismo tiempo usando la BD.

Indique si la solución presentada es la más adecuada. Justifique la respuesta.

```
Var
    total: sem := 6;
    alta: sem := 4;
    baja: sem := 5;

Process Usuario-Alta [I:1..L]::         Process Usuario-Baja [I:1..K]::
{   P(total);                           {   P(total);
    P(alta);                                P(baja);
    //usa la BD                             //usa la BD
    V(total);                               V(total);
    V(alta);                                V(baja);
}                                       }
```

**Respuesta:** la solución es **correcta** (respeta los tres límites y no tiene deadlock), pero **no es la más adecuada**, por el orden de los `P`.

Cada usuario toma primero un lugar de `total` y después espera su semáforo de prioridad. Si su prioridad está llena, se bloquea **ocupando un lugar de `total` sin usar la BD**.

Ejemplo: hay 4 usuarios de alta usando la BD (`alta` = 0, `total` = 2). Llegan 2 usuarios de alta más: hacen `P(total)` (`total` = 0) y se bloquean en `P(alta)`. Ahora llega un usuario de baja y se bloquea en `P(total)`, aunque en la BD hay solo 4 usuarios y podría haber 6. Se desperdician lugares y se reduce la concurrencia.

**Solución mejorada:** pedir primero el semáforo de la prioridad y después el total. Así, solo compite por `total` quien ya tiene permitido entrar según su prioridad:

```
Var
    total: sem := 6;
    alta: sem := 4;
    baja: sem := 5;

Process Usuario-Alta [I:1..L]::         Process Usuario-Baja [I:1..K]::
{   P(alta);                            {   P(baja);
    P(total);                               P(total);
    //usa la BD                             //usa la BD
    V(total);                               V(total);
    V(alta);                                V(baja);
}                                       }
```
Como todos los procesos piden los semáforos en el mismo orden (primero el de su prioridad, después `total`), sigue sin haber deadlock.


## 5.
En una empresa de logística de paquetes existe una sala de contenedores donde se preparan las entregas. Cada contenedor puede almacenar un paquete y la sala cuenta con capacidad para N contenedores. Resuelva considerando las siguientes situaciones:
- a) La empresa cuenta con 2 empleados: un empleado Preparador que se ocupa de preparar los paquetes y dejarlos en los contenedores; un empleado Entregador que se ocupa de tomar los paquetes de los contenedores y realizar las entregas. Tanto el Preparador como el Entregador trabajan de a un paquete por vez.
```
    queue paquetes;
    sem capacidadContenedor= N;
    sem mutexPaquetes= 1;
    sem avisoEntrega= 0;
    process Preparador {
        text paquete;

        while (true){
            paquete= prepararPaquete();
            P(capacidadContenedor);
            P(mutexPaquetes);
            push(paquetes, paquete);
            V(mutexPaquetes);
            V(avisoEntrega);
        }
    }

    process Entregador{
        text paquete;

        while(true){
            P(avisoEntrega);
            P(mutexPaquetes);
            pop(paquetes, paquete);
            V(mutexPaquetes);
            V(capacidadContenedor);
            entregarPaquete(paquete);
        }
    }
```
- b) Modifique la solución a) para el caso en que haya P empleados Preparadores.
```
    queue paquetes;
    sem capacidadContenedor= N;
    sem mutexPaquetes= 1;
    sem avisoEntrega= 0;
    process Preparador [i=1..P] {
        text paquete;

        while (true){
            paquete= prepararPaquete();
            P(capacidadContenedor);
            P(mutexPaquetes);
            push(paquetes, paquete);
            V(mutexPaquetes);
            V(avisoEntrega);
        }
    }

    process Entregador{
        text paquete;

        while(true){
            P(avisoEntrega);
            P(mutexPaquetes);
            pop(paquetes, paquete);
            V(mutexPaquetes);
            V(capacidadContenedor);
            entregarPaquete(paquete);
        }
    }
```
- c) Modifique la solución a) para el caso en que haya E empleados Entregadores.
```
    queue paquetes;
    sem capacidadContenedor= N;
    sem mutexPaquetes= 1;
    sem avisoEntrega= 0;
    process Preparador {
        text paquete;

        while (true){
            paquete= prepararPaquete();
            P(capacidadContenedor);
            P(mutexPaquetes);
            push(paquetes, paquete);
            V(mutexPaquetes);
            V(avisoEntrega);
        }
    }

    process Entregador [i=1..E] {
        text paquete;

        while(true){
            P(avisoEntrega);
            P(mutexPaquetes);
            pop(paquetes, paquete);
            V(mutexPaquetes);
            V(capacidadContenedor);
            entregarPaquete(paquete);
        }
    }
```
- d) Modifique la solución a) para el caso en que haya P empleados Preparadores y E empleados Entregadores.
```
    queue paquetes;
    sem capacidadContenedor= N;
    sem mutexPaquetes= 1;
    sem avisoEntrega= 0;
    process Preparador [i=1..P] {
        text paquete;

        while (true){
            paquete= prepararPaquete();
            P(capacidadContenedor);
            P(mutexPaquetes);
            push(paquetes, paquete);
            V(mutexPaquetes);
            V(avisoEntrega);
        }
    }

    process Entregador [i=1..E] {
        text paquete;

        while(true){
            P(avisoEntrega);
            P(mutexPaquetes);
            pop(paquetes, paquete);
            V(mutexPaquetes);
            V(capacidadContenedor);
            entregarPaquete(paquete);
        }
    }
```

## 6.
Existen N personas que deben imprimir un trabajo cada una. Resolver cada ítem usando semáforos:
- a) Implemente una solución suponiendo que existe una única impresora compartida por todas las personas, y las mismas la deben usar de a una persona a la vez, sin importar el orden. Existe una función *Imprimir(documento)* llamada por la persona que simula el uso de la impresora. Sólo se deben usar los procesos que representan a las Personas.
```
    sem mutexImpresora= 1;
    process Persona[i=1..N]{
        text documento;
        
        documento= generarDocumento();
        P(mutexImpresora);
        Imprimir(documento);
        V(mutexImpresora);
    }
```
- b) Modifique la solución de (a) para el caso en que se deba respetar el orden de llegada.
```
    sem mutexImpresora= 1;
    queue fila;
    sem esperaTurno[N]= ([N] 0);
    boolean libre= true;
    
    process Persona[i=1..N]{
        text documento;
        int aux;

        documento= generarDocumento();
        P(mutexImpresora);
        if (not libre){
            push(fila, i);
            V(mutexImpresora);
            P(esperaTurno[i]);
        } else{
            libre= false;
            V(mutexImpresora);
        }
        Imprimir(documento);
        P(mutexImpresora);
        if (not empty fila){
            pop(fila, aux);
            V(esperaTurno[aux]);
        } else {
            libre= true;
        }
        V(mutexImpresora);
    }

```
- c) Modifique la solución de (a) para el caso en que se deba respetar estrictamente el orden dado por el identificador del proceso (la persona X no puede usar la impresora hasta que no haya terminado de usarla la persona X-1).
```
    sem turno[N]= ([N] 0);

    process Persona[i=1..N]{
        text documento;

        documento= generarDocumento();
        if (i > 1)
            P(turno[i]);        // espera a que termine la persona i-1
        Imprimir(documento);
        if (i < N)
            V(turno[i+1]);      // habilita a la persona i+1
    }
```
- d) Modifique la solución de (b) para el caso en que además hay un proceso Coordinador que le indica a cada persona que es su turno de usar la impresora.
```
    sem mutexCola= 1;
    queue turnos;
    sem avisoTurno= 0;
    sem esperaTurno[N]= ([N] 0);
    sem avisoFin= 0;
    
    process Persona[i=1..N]{
        text documento;

        documento= generarDocumento();
        P(mutexCola);
        push(turnos, i);
        V(mutexCola);
        V(avisoTurno);
        P(esperaTurno[i]);
        Imprimir(documento);
        V(avisoFin);
    }

    process Coordinador{
        int aux;

        for j=1..N{
            P(avisoTurno);
            P(mutexCola);
            pop(turnos, aux);
            V(mutexCola);
            V(esperaTurno[aux]);
            P(avisoFin);
        }
    }
```
- e) Modificar la solución (d) para el caso en que sean 5 impresoras. El coordinador le indica a la persona cuando puede usar una impresora, y cual debe usar.
```
    sem mutexCola= 1;
    queue turnos;
    sem avisoTurno= 0;
    sem esperaTurno[N]= ([N] 0);
    int asignacion[N];
    sem mutexImpresoras= 1;
    queue impresoras= (1,2,3,4,5);
    sem avisoDisponibles= 5;

    process Persona[i=1..N]{
        text documento;
        int asignada;

        documento= generarDocumento();
        P(mutexCola);
        push(turnos, i);
        V(mutexCola);
        V(avisoTurno);
        P(esperaTurno[i]);
        asignada= asignacion[i];
        Imprimir(asignada, documento);
        P(mutexImpresoras);
        push(impresoras, asignada);
        V(mutexImpresoras);
        V(avisoDisponibles);
    }

    process Coordinador{
        int aux, nro;
        for j=1..N{
            P(avisoDisponibles);
            P(avisoTurno);
            P(mutexCola);
            pop(turnos, aux);
            V(mutexCola);
            P(mutexImpresoras);
            pop(impresoras, nro);
            V(mutexImpresoras);
            asignacion[aux]= nro;
            V(esperaTurno[aux]);
        }
    }
```

## 7.
Suponga que se tiene un curso con 50 alumnos. Cada alumno debe realizar una tarea y existen 10 enunciados posibles. Una vez que todos los alumnos eligieron su tarea, comienzan a realizarla. Cada vez que un alumno termina su tarea, le avisa al profesor y se queda esperando el puntaje del grupo (depende de todos aquellos que comparten el mismo enunciado). Cuando un grupo terminó, el profesor les otorga un puntaje que representa el orden en que se terminó esa tarea de las 10 posibles.

**Nota:** Para elegir la tarea suponga que existe una función *elegir* que le asigna una tarea a un alumno (esta función asignará 10 tareas diferentes entre 50 alumnos, es decir, que 5 alumnos tendrán la tarea 1, otros 5 la tarea 2 y así sucesivamente para las 10 tareas).

``` 
    sem mutexGrupo[10]=([10] 1);
    cantAlumnos[10]=([10] 0);
    sem avisoLlegada= 0;
    sem mutexCola= 1;
    queue terminados;
    sem esperaNro[10]=([10] 0);
    puestos[10];

    process Alumno[i=1..50]{
        int nroE, text tarea;

        nroE= elegirEnunciado();
        tarea= resolver(nroE);
        P(mutexGrupo[nroE]);
        cantAlumnos[nroE]++;
        if (cantAlumnos[nroE] == 5){
            V(mutexGrupo[nroE]);
            P(mutexCola);
            push(terminados, nroE);
            V(mutexCola);
            V(avisoLlegada);
        } else {
            V(mutexGrupo[nroE]);
        }
        P(esperaNro[nroE]);
        nroPuesto= puestos[nroE];
    }

    process Profesor{
        int puesto= 10, nroE;

        for i=1..10{
            P(avisoLlegada);
            P(mutexCola);
            pop(terminados, nroE);
            V(mutexCola);
            puestos[nroE]= puesto;
            for j=1..5 { V(esperaNro[nroE])}
            puesto--;
        }
    }
```
## 8.
Una fábrica de piezas metálicas debe producir T piezas por día. Para eso, cuenta con E empleados que se ocupan de producir las piezas de a una por vez. La fábrica empieza a producir una vez que todos los empleados llegaron. Mientras haya piezas por fabricar, los empleados tomarán una y la realizarán. Cada empleado puede tardar distinto tiempo en fabricar una pieza. Al finalizar el día, se debe conocer cual es el empleado que más piezas fabricó.
- a) Implemente una solución asumiendo que T > E.
- b) Implemente una solución que contemple cualquier valor de T y E.

```
    sem mutexPiezas= 1;
    int total= 0;
    int producidos[E]= ([E] 0);

    int totalLlegados= 0;       // barrera de inicio
    sem mutexLlegados= 1;
    sem barrera= 0;

    int totalTerminados= 0;     // detectar al último en terminar
    sem mutexTerminados= 1;

    process Empleado[i=1..E]{
        int cantProducidos= 0;

        // barrera: nadie produce hasta que llegaron los E empleados
        P(mutexLlegados);
        totalLlegados++;
        if (totalLlegados == E){
            for k=1..E { V(barrera) }
        }
        V(mutexLlegados);
        P(barrera);

        P(mutexPiezas);
        while (total < T){
            total++;
            V(mutexPiezas);
            cantProducidos++;
            Producir();
            P(mutexPiezas);
        }
        V(mutexPiezas);

        producidos[i]= cantProducidos;
        P(mutexTerminados);
        totalTerminados++;
        if (totalTerminados == E){
            informarGanador(producidos);    // recorre producidos y busca el máximo
        }
        V(mutexTerminados);
    }
```
Esta solución sirve para los dos ítems: como cada empleado reserva una pieza (`total++`) antes de producirla, nunca se fabrican más de T. Si T < E, algunos empleados no llegan a tomar ninguna pieza y terminan con 0 producidas, pero igual pasan por la barrera y por el conteo final, así que no queda nadie bloqueado.

## 9.
Resolver el funcionamiento en una fábrica de ventanas con 7 empleados (4 carpinteros, 1 vidriero y 2 armadores) que trabajan de la siguiente manera:
- Los carpinteros continuamente hacen marcos (cada marco es armado por un único carpintero) y los deja en un depósito con capacidad de almacenar 30 marcos.
- El vidriero continuamente hace vidrios y los deja en otro depósito con capacidad para 50 vidrios.
- Los armadores continuamente toman un marco y un vidrio (en ese orden) de los depósitos correspondientes y arman la ventana (cada ventana es armada por un único armador).

```
    queue depMarcos;
    sem mutexMarcos= 1;
    sem lugarMarcos= 30;     // lugares libres en el depósito de marcos
    sem hayMarcos= 0;        // marcos disponibles

    queue depVidrios;
    sem mutexVidrios= 1;
    sem lugarVidrios= 50;    // lugares libres en el depósito de vidrios
    sem hayVidrios= 0;       // vidrios disponibles

    process Carpintero[i=1..4]{
        text marco;

        while (true){
            marco= hacerMarco();
            P(lugarMarcos);
            P(mutexMarcos);
            push(depMarcos, marco);
            V(mutexMarcos);
            V(hayMarcos);
        }
    }

    process Vidriero{
        text vidrio;

        while (true){
            vidrio= hacerVidrio();
            P(lugarVidrios);
            P(mutexVidrios);
            push(depVidrios, vidrio);
            V(mutexVidrios);
            V(hayVidrios);
        }
    }

    process Armador[i=1..2]{
        text marco, vidrio;

        while (true){
            P(hayMarcos);
            P(mutexMarcos);
            pop(depMarcos, marco);
            V(mutexMarcos);
            V(lugarMarcos);

            P(hayVidrios);
            P(mutexVidrios);
            pop(depVidrios, vidrio);
            V(mutexVidrios);
            V(lugarVidrios);

            armarVentana(marco, vidrio);
        }
    }
```
Son dos productor-consumidor independientes, uno por depósito, con el mismo esquema del ejercicio 5:
- `lugar...` bloquea al productor si el depósito está lleno, y `hay...` bloquea al armador si está vacío.
- Cada depósito tiene su propio mutex, así que se puede dejar un vidrio mientras otro saca un marco. El de marcos hace falta porque hay 4 carpinteros y 2 armadores usando la misma cola. El de vidrios también, porque los 2 armadores pueden sacar a la vez y el vidriero deja mientras sacan.
- El armador libera el lugar del marco (`V(lugarMarcos)`) apenas lo saca, antes de esperar el vidrio, para no frenar a los carpinteros.
- El armador nunca tiene un mutex tomado mientras espera, así que no hay deadlock.

## 10.
A una cerealera van T camiones a descargarse trigo y M camiones a descargar maíz. Sólo hay lugar para que 7 camiones a la vez descarguen, pero no pueden ser más de 5 del mismo tipo de cereal.
- a) Implemente una solución que use un proceso extra que actúe como coordinador entre los camiones. El coordinador debe atender a los camiones según el orden de llegada. Además, debe retirarse cuando todos los camiones han descargado.
- b) Implemente una solución que no use procesos adicionales (sólo camiones). No importa el orden de llegada para descargar. Nota: maximice la concurrencia.

**a)**
```
    queue llegadas;              // (tipo, id) en orden de llegada
    sem mutexLlegadas= 1;
    sem hayLlegada= 0;

    sem lugarTotal= 7;
    sem lugarTrigo= 5;
    sem lugarMaiz= 5;

    sem esperaTrigo[T]= ([T] 0);
    sem esperaMaiz[M]= ([M] 0);
    sem finDescarga= 0;

    process CamionTrigo[i=1..T]{
        P(mutexLlegadas);
        push(llegadas, ("trigo", i));
        V(mutexLlegadas);
        V(hayLlegada);

        P(esperaTrigo[i]);          // espera que el coordinador lo habilite
        Descargar();
        V(lugarTrigo);
        V(lugarTotal);
        V(finDescarga);
    }

    process CamionMaiz[i=1..M]{
        P(mutexLlegadas);
        push(llegadas, ("maiz", i));
        V(mutexLlegadas);
        V(hayLlegada);

        P(esperaMaiz[i]);
        Descargar();
        V(lugarMaiz);
        V(lugarTotal);
        V(finDescarga);
    }

    process Coordinador{
        text tipo;
        int id;

        for k=1..T+M {
            P(hayLlegada);
            P(mutexLlegadas);
            pop(llegadas, (tipo, id));
            V(mutexLlegadas);

            if (tipo == "trigo"){
                P(lugarTrigo);
                P(lugarTotal);
                V(esperaTrigo[id]);
            } else {
                P(lugarMaiz);
                P(lugarTotal);
                V(esperaMaiz[id]);
            }
        }

        for k=1..T+M { P(finDescarga) }   // espera que todos terminen de descargar
    }
```
- **Orden de llegada:** el coordinador atiende los camiones según el orden de la cola. Si el primero no puede entrar (por ejemplo, ya hay 5 de trigo), el coordinador lo espera y no deja pasar a los que vienen detrás. Eso es lo que significa respetar el orden de llegada.
- **Quién reserva los lugares:** el coordinador hace los `P` de los lugares en nombre del camión, y el camión los devuelve con `V` al terminar. Así, cuando un camión sale, el coordinador puede seguir habilitando.
- **Cuándo termina el coordinador:** después de habilitar a los T+M camiones, espera T+M avisos de `finDescarga`. Así se retira recién cuando todos descargaron, como pide el enunciado.

**b)**
```
    sem lugarTotal= 7;
    sem lugarTrigo= 5;
    sem lugarMaiz= 5;

    process CamionTrigo[i=1..T]{
        P(lugarTrigo);
        P(lugarTotal);
        Descargar();
        V(lugarTotal);
        V(lugarTrigo);
    }

    process CamionMaiz[i=1..M]{
        P(lugarMaiz);
        P(lugarTotal);
        Descargar();
        V(lugarTotal);
        V(lugarMaiz);
    }
```
Para maximizar la concurrencia, cada camión pide **primero el semáforo de su tipo y después el total**, como en la versión mejorada del ejercicio 4. Si lo hiciera al revés, un sexto camión de trigo podría quedarse con un lugar de `lugarTotal` mientras espera en `lugarTrigo`. Ese lugar quedaría bloqueado y un camión de maíz que sí podría entrar no podría usarlo.

## 11.
En un vacunatorio hay **un empleado** de salud para vacunar a **50 personas**. El empleado de salud atiende a las personas de acuerdo con el orden de llegada y de a 5 personas a la vez. Es decir, que cuando está libre debe esperar a que haya al menos 5 personas esperando, luego vacuna a las 5 primeras personas, y al terminar las deja ir para esperar por otras 5. Cuando ha atendido a las 50 personas el empleado de salud se retira. **Nota:** todos los procesos deben terminar su ejecución; suponga que el empleado tiene una función *VacunarPersona()* que simula que el empleado está vacunando a UNA persona.
```
    sem mutexCola= 1;
    queue fila;
    int cant= 0;
    sem avisoGrupo= 0;
    sem esperaTurno[50]= ([50] 0);
    sem avisoSalida= 0;

    process Persona[i=1..50]{
        P(mutexCola);
        push(fila, i);
        cant++;
        if (cant >= 5){
            V(avisoGrupo);
            cant= cant - 5;
        }
        V(mutexCola);
        P(esperaTurno[i]);
        V(avisoSalida);
    }

    process Empleado{
        int id;
        
        for i=1..10{
            P(avisoGrupo);
            for j=1..5{
                P(mutexCola);
                pop(fila, id);
                V(mutexCola);
                VacunarPersona(id);
                V(esperaTurno[id]);
            }
            for j=1..5{
                P(avisoSalida);
            }
        }
    }
```

## 12.
Simular la atención en una Terminal de Micros que posee 3 puestos para hisopar a **150 pasajeros**. En cada puesto hay **una Enfermera** que atiende a los pasajeros de acuerdo con el orden de llegada al mismo. Cuando llega un pasajero se dirige al **Recepcionista**, quien le indica qué puesto es el que tiene menos gente esperando. Luego se dirige al puesto y espera a que la enfermera correspondiente lo llame para hisoparlo. Finalmente, se retira.
- a) Implemente una solución considerando los procesos Pasajeros, Enfermera y Recepcionista.
```
    // recepción
    queue colaRecepcion;
    sem mutexRecepcion= 1;
    sem hayPasajero= 0;
    sem esperaPuesto[150]= ([150] 0);
    int asignado[150];

    // cantidad de gente esperando en cada puesto
    int cantEsperando[3]= ([3] 0);
    sem mutexCant= 1;

    // puestos
    queue colaPuesto[3];
    sem mutexPuesto[3]= ([3] 1);
    sem hayEnPuesto[3]= ([3] 0);
    sem esperaAtencion[150]= ([150] 0);

    // terminación de las enfermeras
    int atendidos= 0;
    sem mutexAtendidos= 1;

    process Pasajero[i=1..150]{
        int p;

        // va al recepcionista
        P(mutexRecepcion);
        push(colaRecepcion, i);
        V(mutexRecepcion);
        V(hayPasajero);
        P(esperaPuesto[i]);
        p= asignado[i];

        // va al puesto que le indicaron
        P(mutexPuesto[p]);
        push(colaPuesto[p], i);
        V(mutexPuesto[p]);
        V(hayEnPuesto[p]);
        P(esperaAtencion[i]);       // espera a que la enfermera termine de hisoparlo
    }

    process Recepcionista{
        int id, min;

        for k=1..150 {
            P(hayPasajero);
            P(mutexRecepcion);
            pop(colaRecepcion, id);
            V(mutexRecepcion);

            P(mutexCant);
            min= 1;
            for p=2..3 {
                if (cantEsperando[p] < cantEsperando[min])
                    min= p;
            }
            cantEsperando[min]++;
            V(mutexCant);

            asignado[id]= min;
            V(esperaPuesto[id]);
        }
    }

    process Enfermera[p=1..3]{
        int id;
        boolean fin= false;

        while (not fin){
            P(hayEnPuesto[p]);
            P(mutexAtendidos);
            if (atendidos == 150){
                fin= true;              // despertada para terminar, no hay pasajero
                V(mutexAtendidos);
            } else {
                V(mutexAtendidos);

                P(mutexPuesto[p]);
                pop(colaPuesto[p], id);
                V(mutexPuesto[p]);

                P(mutexCant);
                cantEsperando[p]--;
                V(mutexCant);

                Hisopar();
                V(esperaAtencion[id]);

                P(mutexAtendidos);
                atendidos++;
                if (atendidos == 150){
                    for k=1..3 { V(hayEnPuesto[k]) }   // despierta a las 3 para terminar
                }
                V(mutexAtendidos);
            }
        }
    }
```
- **Por qué el recepcionista cuenta al asignar:** suma 1 a `cantEsperando` del puesto en el momento de asignarlo, no cuando el pasajero llega. Así, si dos pasajeros salen de recepción casi juntos, el segundo ya ve al primero contado y no los manda a los dos al mismo puesto.
- **Cuándo descuenta la enfermera:** resta 1 a `cantEsperando` cuando llama al pasajero, porque desde ese momento ya no está esperando.
- **Orden de llegada en cada puesto:** cada puesto tiene su cola con su mutex, así que la enfermera atiende en el orden en que los pasajeros llegaron a **ese** puesto.
- **Terminación:** la enfermera que atiende al pasajero número 150 despierta a las 3 con un `V(hayEnPuesto[k])` extra. Al despertar, cada una ve `atendidos == 150` y sabe que no hay un pasajero sino que tiene que terminar. Esto hace falta porque ninguna enfermera sabe de antemano cuántos pasajeros le van a tocar. Pasajeros y recepcionista ya terminan solos.
- **Ningún mutex tomado al esperar:** nadie se bloquea con un mutex tomado, así que no hay deadlock.
- b) Modifique la solución anterior para que sólo haya procesos Pasajeros y Enfermera, siendo los pasajeros quienes determinan por su cuenta qué puesto tiene menos personas esperando.

**Nota:** suponga que existe una función *Hisopar()* que simula la atención del pasajero por parte de la enfermera correspondiente.

```
    int cant[3]= ([3] 0);       // gente esperando en cada puesto
    sem mutexEspera= 1;
    sem avisoLlegada[3]=([3] 0);
    sem esperaTurno[150]= ([150] 0);
    sem ingresoConsultorio[3]= ([3] 0);
    sem finAtencion[150]= ([150] 0);
    sem mutexFila[3]= ([3] 1);
    queue fila[3];

    process Pasajero[i=1..150]{
        int puesto;

        P(mutexEspera);
        puesto= obtenerMenor(cant);
        cant[puesto]++;
        V(mutexEspera);
        P(mutexFila[puesto]);
        push(fila[puesto], i);
        V(mutexFila[puesto]);
        V(avisoLlegada[puesto]);
        P(esperaTurno[i]);              // espera que la enfermera lo llame
        V(ingresoConsultorio[puesto]);  // avisa que entró
        P(finAtencion[i]);              // espera que termine de hisoparlo
    }

    process Enfermera[i=1..3]{
        int aux;
        while (true){
            P(avisoLlegada[i]);
            P(mutexFila[i]);
            pop(fila[i], aux);
            V(mutexFila[i]);
            P(mutexEspera);
            cant[i]--;                  // deja de estar esperando: lo llaman
            V(mutexEspera);
            V(esperaTurno[aux]);
            P(ingresoConsultorio[i]);
            Hisopar();
            V(finAtencion[aux]);
        }
    }
```