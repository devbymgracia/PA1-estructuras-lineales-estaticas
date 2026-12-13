# README — Evaluación Integral

> **Curso:** ALGORITMO Y ESTRUCTURA DE DATOS BASADOS EN INTELIGENCIA ARTIFICIAL  
> **Código:** 4682 
> **Evaluación:** [EI]  
> **Equipo:** [Grupo 6]  

## 1. Integrantes

| Integrante | Rol | Aporte principal |
|---|---|---|
| [Nombre 1] | [Rol] | [Aporte] |
| [Cristian Correa] | [Participante] | [Actividad 1 y 2] |
| Mauricio Del Carpio | Participante | Actividad 2 y 3 |
| [Nombre 4] | [Rol] | [Aporte] |
| [Nombre 5] | [Rol] | [Aporte] |

 Descripción y objetivo

Actividad 1. Planteamiento del problema y modelado inicial Definan el problema real que resolverán y describan el contexto, los datos de entrada, las restricciones, los procesos principales y la salida esperada. Expliquen qué información se gestionará con arreglos o matrices y por qué estas estructuras resultan pertinentes en una parte de la solución. 


Actividad 2. Estructuras lineales estáticas Incorporen al proyecto al menos un uso claro de vector y un uso claro de matriz. Deben mostrar operaciones significativas, por ejemplo: almacenamiento, recorrido, búsqueda, ordenamiento, conteo, consolidación o análisis de datos. Expliquen de forma breve la eficiencia básica de lo implementado. 


Actividad 3. Estructuras lineales dinámicas Incorporen listas enlazadas en una parte del sistema donde se justifique el manejo dinámico de datos. Deben evidenciar al menos recorrido, inserción, búsqueda o eliminación. Si la propuesta lo requiere, pueden usar lista simple, doble o circular, pero deben justificar la elección 

Guarda el registro de solicitudes vigentes.
Por qué una lista enlazada: la cantidad de solicitudes cambia todo el tiempo, y al insertar o quitar un nodo no hay que desplazar los demás, como sí pasa en un arreglo.
Por qué simple y no doble o circular: solo se recorre hacia adelante y no hay un ciclo de turnos. Una doble gastaría un puntero más por nodo sin necesidad.
Eficiencia: recorrer, buscar y eliminar son O(n). Insertar al final también es O(n), porque no se guarda un puntero al último nodo.

Actividad 4. Estructuras LIFO y FIFO Incorporen una pila y una cola en una situación coherente del caso. Por ejemplo: pila para historial de acciones, retroceso o deshacer; cola para atención de solicitudes o procesamiento en orden de llegada. Deben explicar por qué se usa una estructura y no la otra en cada escenario. 

El sistema de atención de solicitudes usa una **cola** para los turnos y una **pila** para el historial de acciones. Ambas están implementadas con nodos enlazados en `actividad_3_4.py`.

### Cola (FIFO): turnos de atención

- **Uso:** cada solicitud registrada entra al final de la cola y se atiende desde el frente.
- **Operaciones:** `encolar` y `desencolar`.
- **Por qué una cola:** respeta el orden de llegada; quien llegó primero es atendido primero.
- **Por qué no una pila:** atendería primero al último en llegar y los primeros podrían quedarse esperando.
- **Eficiencia:** O(1) en ambas operaciones.

### Pila (LIFO): historial y deshacer

- **Uso:** cada registro, cancelación o atención se guarda en la pila.
- **Operaciones:** `apilar` y `desapilar`.
- **Por qué una pila:** al deshacer, se revierte primero la acción más reciente.
- **Por qué no una cola:** desharía primero la acción más antigua.
- **Eficiencia:** O(1) en ambas operaciones.

### Consideraciones de diseño

- Una solicitud cancelada se elimina de la lista de registro; en la cola queda marcada y se omite cuando le toca.
- Al deshacer una atención, la solicitud vuelve al frente de la cola para recuperar su turno. Es la única operación que se aparta del FIFO puro.

Actividad 5. Recursividad y ordenamiento recursivo Desarrollen una operación recursiva vinculada al problema y expliquen su funcionamiento. Además, incorporen un algoritmo recursivo de ordenamiento o recorrido, mostrando claramente el caso base y la llamada recursiva. 


Actividad 6. Grafos y búsqueda Modelen una parte del problema mediante un grafo y apliquen al menos uno de los recorridos o búsquedas trabajados en el curso: DFS, BFS o A*. Deben explicar la representación elegida, la lógica del algoritmo y la utilidad del resultado obtenido. 


Actividad 7. Árbol o decisión basada en IA básica Integren un árbol o una estructura de decisión que permita clasificar, recomendar o apoyar la toma de decisiones. Deben explicar cómo se relaciona esta parte con la IA básica abordada en el sílabo y qué decisión produce dentro del sistema. 


Actividad 8. Integración final y sustentación Presenten el sistema de manera articulada. La solución debe incluir GitHub, README, explicación técnica, video en YouTube con cámaras prendidas y exposición final del equipo




 Matriz de participación

| Integrante | Desarrollo | Pruebas | Documentación | Exposición | Evidencia de participación |
|---|---|---|---|---|---|
| [Nombre 1] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Sí/No] | [Commits, avances, etc.] |
| [Nombre 2] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Sí/No] | [Commits, avances, etc.] |
| [Nombre 3] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Sí/No] | [Commits, avances, etc.] |
| [Nombre 4] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Sí/No] | [Commits, avances, etc.] |
| [Nombre 5] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Sí/No] | [Commits, avances, etc.] |

## 6. Video de exposición

**Video público de YouTube:** [PEGAR AQUÍ EL ENLACE]

Todos los integrantes deben participar en la exposición con sus cámaras prendidas y explicar el procedimiento, la solución desarrollada y las decisiones tomadas.

## 7. Conclusiones

- [Conclusión 1]
- [Conclusión 2]
- [Conclusión 3]

---

**Última actualización:** [DD/MM/AAAA]
