# Parcial 2 - 2da fecha (recuperatorio) - Memoria distribuida (30/11/2026)

> Nota: enunciado oficial, transcripto directamente de la hoja del recuperatorio. Foto original: `Parciales/Memoria compartida- 1ra parte/parciales-2da-fecha-2026-enunciados.png`.

## 1) Pasaje de Mensajes Sincrónicos (PMS)

Resolver con **PASAJE DE MENSAJES SINCRÓNICOS (PMS)** el siguiente problema. Existe *un servidor* que resuelve pedidos de análisis de similitud de secuencias de ADN de *C clientes* diferentes. Cada cliente realiza UN único pedido enviando las 2 secuencias a comparar. El servidor atiende los pedidos de acuerdo con el orden en que se hicieron, devolviendo el resultado (un número que indica el grado de similitud de las 2 secuencias). **Nota:** suponga que existe una función `Analizar(sec1, sec2)` que retorna un entero con el resultado del análisis; todos los procesos deben terminar.

## 2) ADA

Resolver con **ADA** el siguiente problema. En una universidad con 10 facultades hay un sistema donde el presidente puede realizar un relevamiento de la cantidad total de egresados de la universidad en un año particular. Cada Facultad tiene su propia BD donde se encuentra su información. Cuando se elige en el sistema el año a analizar se pide a cada Facultad su cantidad de egresados en ese año (suponga que este análisis lleva mucho tiempo); al terminar imprime en pantalla el total de egresados de la universidad. **Nota:** maximizar la concurrencia; suponga que existe la función `ContarEgresados(año)` que retorna la cantidad de egresados en ese año para la Facultad que la llama.
