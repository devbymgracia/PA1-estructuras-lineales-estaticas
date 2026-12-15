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
| Mauricio Del Carpio | Participante | Actividad 3 y 4 |
| Diana Romero Pariona | Participante | Actividad 6 y 8 |
| [Nombre 5] | [Rol] | [Aporte] |

 Descripción y objetivo

Actividad 1. Planteamiento del problema y modelado inicial Definan el problema real que resolverán y describan el contexto, los datos de entrada, las restricciones, los procesos principales y la salida esperada. Expliquen qué información se gestionará con arreglos o matrices y por qué estas estructuras resultan pertinentes en una parte de la solución. 

1.1 Descripción del problema

En el campus universitario existen diferentes edificios, aulas, laboratorios, bibliotecas y área administrativas. Los estudiantes y visitantes necesitan encontrar rutas para llegar a sus destinos de manera rápida y eficiente. Sin embargo, cuando no conocen la distribución del campus, pueden perder tiempo buscando los lugares o elegir caminos con mayor congestión. por eso se propone desarrollar un sistema inteligente de rutas que permita:

- Registrar las ubicaciones del campus.
- Consultar las conexiones entre diferentes edificios.
- Encontrar rutas mediante algoritmos de búsqueda.
- Registrar solicitudes de orientación
- Mantener un historial de acciones.
- Recomendar rutas según las condiciones del campus.

1.2 Objetivo general

Desarrollar un sistema de recomendación de rutas que utilice estructuras de datos y algoritmos para mejorar la orientación y desplazamiento de los estudiantes dentro de un campus universitario.

1.3 Datos de entrada

- Nombre de las ubicaciones.
- Conexiones entre edificios.
- Nivel de congestión
- Condiciones Climáticas
- Solicitudes de los estudiantes.

1.4 Procesos principales

1. Registrar ubicaciones.
2. Buscar edificios
3. Calcular rutas.
4. Procesar solicitudes
5. Registrar acciones realizadas
6. Recomendar rutas mediante decisiones basadas en condiciones.

1.5 Salida esperada

El sistema mostrará la ruta encontrada, las ubicaciones que debe recorrer el estudiante y una recomendación según las condiciones del campus.


Actividad 2. Estructuras lineales estáticas Incorporen al proyecto al menos un uso claro de vector y un uso claro de matriz. Deben mostrar operaciones significativas, por ejemplo: almacenamiento, recorrido, búsqueda, ordenamiento, conteo, consolidación o análisis de datos. Expliquen de forma breve la eficiencia básica de lo implementado. 

2.1 Uso de vectores

Se utiliza un vector para almacenar los nombres de las ubicaciones del campus.

```
String[] ubicaciones = {
       "Entrada Principal",
       "Biblioteca",
       "Laboratorio",
       "Cafeteria",
       "Aulas",
       "Administración"
};
```

Operaciones realizadas:

- Almacenamiento de ubicaciones.
- Recorrido del vector
- Búsqueda de edificios
- Consulta de información

2.2 Uso de matrices

Se utiliza una matriz para representar las conexiones entre las diferentes ubicaciones.

```
int[][] conexiones = {
       {0, 1, 1, 0, 0, 0},
       {1, 0, 1, 1, 0, 0},
       {1, 1, 0, 0, 1, 0},
       {0, 1, 0, 0, 1, 1},
       {0, 0, 1, 1, 0, 1},
       {0, 0, 0, 1, 1, 0}
};
```

Interpretación:

- El valor 1 representa una conexión entre dos ubicaciones.
- El valor 0 representa que no existe una conexión directa.
- Las filas y columnas representan los edificios.

2.3 Eficacia
- Recorrer un vector: O(n).
- Buscar un elemento en un vector: O(n).
- Consultar una conexión en una matriz: O(1).
- Recorrer toda la matriz: O(n²).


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

6.1. Representación del problema mediante un grafo
Para el desarrollo del sistema inteligente de rutas del campus universitario, se utilizará un grafo no dirigido y ponderado, donde se representarán las diferentes ubicaciones del campus y las conexiones existentes entre ellas.
Vértices (nodos): representan los lugares del campus, como edificios, aulas, laboratorios, bibliotecas y áreas administrativas.
Aristas: representan los caminos o conexiones que permiten desplazarse de una ubicación a otra.
Pesos: representan la distancia en metros o el tiempo estimado para trasladarse entre dos ubicaciones.
Por ejemplo, se puede representar una parte del campus de la siguiente manera:
Grafo de ubicaciones del campus
Representación conceptual. Los nodos corresponden a ubicaciones y las conexiones a caminos transitables.
Para el ejemplo práctico, se consideran las siguientes ubicaciones:

| Código | Ubicación |
|---|---|
| A | Entrada principal |
| B | Biblioteca |
| C | Edificio de aulas |
| D | Laboratorio |
| E | Cafetería |
| F | Área administrativa |

Las conexiones y distancias entre las ubicaciones serán:

| Conexión | Distancia |
|---|---|
| A - B | 100 m |
| A - C | 150 m |
| B - D | 120 m | 
| B - E | 180 m |
| C - D | 80 m |
| D - F | 100 m |
| E - F | 90 m |

6.2. Algoritmo de búsqueda seleccionado: BFS
Se utilizará el algoritmo BFS (Breadth-First Search o búsqueda en anchura), que permite recorrer un grafo explorando primero los nodos más cercanos al punto de partida antes de continuar con los siguientes niveles.
La lógica del algoritmo es la siguiente:
Seleccionar la ubicación de origen.
Marcar el nodo inicial como visitado e introducirlo en una cola.
Extraer el primer nodo de la cola.
Revisar sus nodos vecinos y agregar a la cola aquellos que todavía no fueron visitados.
Repetir el procedimiento hasta encontrar el destino o recorrer todos los nodos disponibles.
Reconstruir la ruta encontrada utilizando los nodos predecesores.

6.3. Aplicación del algoritmo
Supongamos que un estudiante se encuentra en la entrada principal (A) y necesita llegar al área administrativa (F).
El algoritmo BFS realizará el recorrido considerando las conexiones disponibles:

Inicio: A (Entrada principal).
Primer nivel: B (Biblioteca) y C (Edificio de aulas).
Segundo nivel: D (Laboratorio) y E (Cafetería).
Tercer nivel: F (Área administrativa).

Una de las rutas encontradas será:
Ruta encontrada
A. Entrada principal
B. Biblioteca
D. Laboratorio
F. Área administrativa

6.4. Utilidad del resultado obtenido
La aplicación del algoritmo BFS permite encontrar una ruta entre dos ubicaciones del campus, facilitando la orientación de estudiantes y visitantes.
Este algoritmo resulta útil para:
Encontrar caminos con la menor cantidad de conexiones entre dos ubicaciones.
Facilitar la orientación de personas que desconocen el campus.
Reducir el tiempo de búsqueda de edificios y ambientes.
Servir como base para el sistema de recomendaciones de rutas.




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
