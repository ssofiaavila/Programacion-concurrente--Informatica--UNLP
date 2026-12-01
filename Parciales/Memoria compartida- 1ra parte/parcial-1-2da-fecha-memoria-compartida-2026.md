# Parcial 1 - 2da fecha (recuperatorio) - Memoria compartida (30/11/2026)

> Nota: enunciado oficial, transcripto directamente de la hoja del recuperatorio. Foto original: `parciales-2da-fecha-2026-enunciados.png` (en la misma carpeta; incluye también la 2da fecha de memoria distribuida).

## 1) Semáforos

Resolver con **SEMÁFOROS** el siguiente problema. Existen *3 servidores* idénticos que resuelven pedidos de análisis de similitud de secuencias de ADN de *C clientes* diferentes. Cada cliente realiza UN ÚNICO pedido enviando las 2 secuencias a comparar para ser atendido por cualquiera de los servidores. Los servidores atienden los pedidos de acuerdo con el orden en que se hicieron, y luego devuelven el resultado (un número que indica el grado de similitud de las 2 secuencias). **Nota:** suponga que existe una función `Analizar(sec1, sec2)` que retorna un entero con el resultado del análisis y su tiempo de ejecución es diferente para los distintos análisis; maximizar la concurrencia; todos los procesos deben terminar.

## 2) Monitores

Resolver con **MONITORES** el siguiente problema. En un sitio web para edición de archivos PDF hay un servidor encargado de resolver los pedidos de los C Clientes. Cada cliente hace UN único pedido: envía el archivo PDF original y un texto explicando qué quiere editar, y luego espera a que le envíen el PDF editado. El servidor resuelve los pedidos de acuerdo con el orden en que fueron realizados. **Nota:** suponga que existe una función `Editar(PDF, texto)` que retorne el PDF editado de acuerdo a lo indicado por *texto*.
