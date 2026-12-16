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
| Mariagracia Cadillo Jiménez | Participante | Actividad 5 y 7 |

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

## Actividad 5. Recursividad y ordenamiento recursivo

### 5.1 Operación recursiva vinculada al problema

Se desarrolló la operación `explorarRutas`, que encuentra **todas las rutas posibles**
entre dos ubicaciones del campus (por ejemplo, de la Entrada al Laboratorio). Usa un
recorrido en profundidad (DFS) con retroceso (backtracking) sobre el grafo del campus.

**Funcionamiento:**
1. Se marca el nodo actual como visitado y se agrega al camino.
2. Si el nodo actual es el destino, se guarda la ruta con su distancia total.
3. Si no, se llama de nuevo a la función por cada vecino que aún no fue visitado.
4. Al terminar, se quita el nodo del camino y de los visitados para poder probar otras ramas.

| Elemento | Explicación |
|---|---|
| Caso base | El nodo actual es el destino: se guarda la ruta y no se sigue explorando. |
| Llamada recursiva | `explorarRutas(vecino, destino, ...)` por cada vecino no visitado. |
| Condición de finalización | Se agotan los vecinos no visitados o se llega al destino. |

Resultado: se encontraron **6 rutas** de E (Entrada) a L (Laboratorio).

### 5.2 Algoritmo recursivo de ordenamiento: Merge Sort

Las rutas encontradas se ordenan con Merge Sort según un criterio intercambiable:
distancia en metros o cantidad de tramos.

| Elemento | Explicación |
|---|---|
| Caso base | Una lista de 0 o 1 ruta ya está ordenada. |
| Llamada recursiva | `mergeSort` sobre la mitad izquierda y sobre la mitad derecha. |
| Combinación | `mezclar` une las dos mitades ya ordenadas. |

Costo aproximado: **O(n log n)**.

**Ordenadas por distancia:**

| Ruta | Metros | Tramos |
|---|---|---|
| E -> AD -> B -> L | 270 | 3 |
| E -> B -> L | 270 | 2 |
| E -> AD -> B -> P -> L | 280 | 4 |
| E -> B -> P -> L | 280 | 3 |
| E -> C -> AU -> P -> L | 310 | 4 |
| E -> C -> AU -> P -> B -> L | 480 | 5 |

La mejor ruta mide 270 m, igual que el resultado obtenido con A* en el Proceso de
Aprendizaje 4. Al ordenar por tramos, la primera es E -> B -> L (2 tramos).

**Por qué es útil el enfoque recursivo:** el grafo tiene ramas anidadas que se
exploran de forma natural con llamadas recursivas, y Merge Sort divide el problema en
partes más pequeñas (divide y vencerás) con un costo eficiente.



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




## Actividad 7. Árbol de decisión basado en IA básica

### 7.1 Estructura del árbol

El árbol decide **qué algoritmo debe ejecutar el módulo** según la consulta del usuario:

```
¿Es una exploración general o rutas de evacuación?
├── SÍ -> DFS: listar y explorar todas las rutas
└── NO -> ¿Prioriza la menor distancia en metros?
          ├── SÍ -> A*: ruta de menor distancia
          └── NO -> BFS: ruta con menos tramos
```

Cada nodo interno es una pregunta y cada hoja es una decisión. La clasificación se
hace de forma recursiva: el caso base es llegar a una hoja y la llamada recursiva
avanza por la rama que corresponde a la respuesta.

### 7.2 Relación con la IA básica del sílabo

- **Sistema basado en reglas (IA simbólica):** el árbol representa el razonamiento de
  un experto que elige el algoritmo adecuado según la situación.
- **Búsqueda heurística:** una de las decisiones posibles es A*, que usa conocimiento
  del problema para llegar a la meta.
- **Agentes inteligentes:** el sistema percibe la consulta, evalúa las condiciones y
  decide una acción.
- **Aprendizaje supervisado:** los árboles de decisión son la base de modelos de
  machine learning, donde las reglas se aprenden a partir de datos en lugar de
  escribirse a mano.

### 7.3 Decisión que produce dentro del sistema

| Caso | Decisión |
|---|---|
| Estudiante pide la ruta más corta | A* |
| Estudiante quiere pasar por menos edificios | BFS |
| Administrador verifica rutas de evacuación | DFS |

Esto formaliza la conclusión del Proceso de Aprendizaje 4: A* como núcleo del módulo,
apoyado por BFS y DFS para consultas puntuales.

---

## Ejecución

```
import java.util.*;

/**
 * Módulo de orientación del campus
 * Actividad 5: Recursividad y ordenamiento recursivo
 * Actividad 7: Árbol de decisión basado en IA básica
 */
public class CampusIA {

    // ============================================================
    // GRAFO DEL CAMPUS (mismo de Proceso de Aprendizaje 4)
    // ============================================================
    static Map<String, Map<String, Integer>> grafo = new LinkedHashMap<>();

    static void arista(String a, String b, int metros) {
        grafo.computeIfAbsent(a, k -> new LinkedHashMap<>()).put(b, metros);
        grafo.computeIfAbsent(b, k -> new LinkedHashMap<>()).put(a, metros);
    }

    static void construirGrafo() {
        arista("E", "AD", 50);
        arista("E", "C", 80);
        arista("E", "B", 120);
        arista("AD", "B", 70);
        arista("C", "AU", 100);
        arista("B", "P", 90);
        arista("B", "L", 150);
        arista("AU", "P", 60);
        arista("P", "L", 70);
    }

    static class Ruta {
        List<String> nodos;
        int metros;

        Ruta(List<String> nodos, int metros) {
            this.nodos = nodos;
            this.metros = metros;
        }

        int tramos() { return nodos.size() - 1; }

        public String toString() {
            return String.join(" -> ", nodos) + "  (" + metros + " m, " + tramos() + " tramos)";
        }
    }

    // ============================================================
    // ACTIVIDAD 5 - OPERACIÓN RECURSIVA: buscar TODAS las rutas
    // posibles entre dos lugares (recorrido DFS con retroceso)
    // ============================================================
    static void explorarRutas(String actual, String destino, Set<String> visitados,
                              List<String> camino, int metros, List<Ruta> resultado) {
        visitados.add(actual);
        camino.add(actual);

        if (actual.equals(destino)) {
            // CASO BASE: se llegó al destino, se guarda la ruta
            resultado.add(new Ruta(new ArrayList<>(camino), metros));
        } else {
            for (Map.Entry<String, Integer> vecino : grafo.get(actual).entrySet()) {
                if (!visitados.contains(vecino.getKey())) {
                    // LLAMADA RECURSIVA: se explora desde el vecino
                    explorarRutas(vecino.getKey(), destino, visitados, camino,
                            metros + vecino.getValue(), resultado);
                }
            }
        }

        // Retroceso: se deshace el paso para probar otras ramas
        visitados.remove(actual);
        camino.remove(camino.size() - 1);
    }

    // ============================================================
    // ACTIVIDAD 5 - ORDENAMIENTO RECURSIVO: Merge Sort de rutas
    // ============================================================
    static List<Ruta> mergeSort(List<Ruta> lista, Comparator<Ruta> criterio) {
        // CASO BASE: una lista de 0 o 1 elemento ya está ordenada
        if (lista.size() <= 1) {
            return lista;
        }
        int mitad = lista.size() / 2;
        // LLAMADAS RECURSIVAS sobre cada mitad
        List<Ruta> izq = mergeSort(new ArrayList<>(lista.subList(0, mitad)), criterio);
        List<Ruta> der = mergeSort(new ArrayList<>(lista.subList(mitad, lista.size())), criterio);
        return mezclar(izq, der, criterio);
    }

    static List<Ruta> mezclar(List<Ruta> izq, List<Ruta> der, Comparator<Ruta> criterio) {
        List<Ruta> res = new ArrayList<>();
        int i = 0, j = 0;
        while (i < izq.size() && j < der.size()) {
            if (criterio.compare(izq.get(i), der.get(j)) <= 0) res.add(izq.get(i++));
            else res.add(der.get(j++));
        }
        while (i < izq.size()) res.add(izq.get(i++));
        while (j < der.size()) res.add(der.get(j++));
        return res;
    }

    // ============================================================
    // ACTIVIDAD 7 - ÁRBOL DE DECISIÓN
    // Decide qué algoritmo usa el módulo según la consulta del estudiante
    // ============================================================
    static class Consulta {
        boolean exploracionGeneral;   // ¿verificar zonas / rutas de evacuación?
        boolean priorizaMetros;       // ¿quiere la ruta más corta en metros?

        Consulta(boolean exploracionGeneral, boolean priorizaMetros) {
            this.exploracionGeneral = exploracionGeneral;
            this.priorizaMetros = priorizaMetros;
        }
    }

    static class NodoDecision {
        String pregunta;      // nodo interno
        NodoDecision si, no;
        String decision;      // hoja

        NodoDecision(String pregunta, NodoDecision si, NodoDecision no) {
            this.pregunta = pregunta; this.si = si; this.no = no;
        }

        NodoDecision(String decision) { this.decision = decision; }
    }

    static NodoDecision construirArbol() {
        return new NodoDecision(
                "¿Es una exploración general o rutas de evacuación?",
                new NodoDecision("DFS: listar y explorar todas las rutas"),
                new NodoDecision(
                        "¿Prioriza la menor distancia en metros?",
                        new NodoDecision("A*: ruta de menor distancia"),
                        new NodoDecision("BFS: ruta con menos tramos")));
    }

    static String respuesta(NodoDecision nodo, Consulta c) {
        // CASO BASE: se llegó a una hoja
        if (nodo.decision != null) return nodo.decision;

        boolean r = nodo.pregunta.startsWith("¿Es una exploración")
                ? c.exploracionGeneral : c.priorizaMetros;
        System.out.println("  Pregunta: " + nodo.pregunta + " -> " + (r ? "SÍ" : "NO"));
        // LLAMADA RECURSIVA hacia la rama elegida
        return respuesta(r ? nodo.si : nodo.no, c);
    }

    // ============================================================
    // PRUEBA
    // ============================================================
    public static void main(String[] args) {
        construirGrafo();

        System.out.println("=== ACTIVIDAD 5: RECURSIVIDAD Y ORDENAMIENTO ===");
        List<Ruta> rutas = new ArrayList<>();
        explorarRutas("E", "L", new HashSet<>(), new ArrayList<>(), 0, rutas);
        System.out.println("Rutas encontradas de E (Entrada) a L (Laboratorio): " + rutas.size());

        System.out.println("\nOrdenadas por distancia (Merge Sort recursivo):");
        for (Ruta r : mergeSort(rutas, Comparator.comparingInt(x -> x.metros)))
            System.out.println("  " + r);

        System.out.println("\nOrdenadas por cantidad de tramos (Merge Sort recursivo):");
        for (Ruta r : mergeSort(rutas, Comparator.comparingInt(Ruta::tramos)))
            System.out.println("  " + r);

        System.out.println("\n=== ACTIVIDAD 7: ÁRBOL DE DECISIÓN ===");
        NodoDecision arbol = construirArbol();

        Consulta[] casos = {
                new Consulta(false, true),   // ruta más corta
                new Consulta(false, false),  // menos edificios
                new Consulta(true, false)    // evacuación / exploración
        };
        String[] textos = {
                "Estudiante pide la ruta más corta",
                "Estudiante quiere pasar por menos edificios",
                "Administrador verifica rutas de evacuación"
        };
        for (int i = 0; i < casos.length; i++) {
            System.out.println("\nCaso " + (i + 1) + ": " + textos[i]);
            System.out.println("  DECISIÓN: " + respuesta(arbol, casos[i]));
        }
    }
}
```

Actividad 8. Integración final y sustentación Presenten el sistema de manera articulada. La solución debe incluir GitHub, README, explicación técnica, video en YouTube con cámaras prendidas y exposición final del equipo




 Matriz de participación

| Integrante | Desarrollo | Pruebas | Documentación | Exposición | Evidencia de participación |
|---|---|---|---|---|---|
| [Nombre 1] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Sí/No] | [Commits, avances, etc.] |
| [Correa Barriga Cristian Martin] | [Alta] | [Alta] | [Alta] | [Sí] | [INFORME + ACTIVIDAD 1 Y 2 + VIDEO] |
| [Nombre 3] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Alta/Media/Baja] | [Sí/No] | [Commits, avances, etc.] |
| ROMERO PARIONA DIANA | Alta | Alta | Alta | Sí | INFORME + ACTIVIDAD 6 Y 8 + VIDEO |

## 6. Video de exposición

**Video público de YouTube:** [PEGAR AQUÍ EL ENLACE]

Todos los integrantes deben participar en la exposición con sus cámaras prendidas y explicar el procedimiento, la solución desarrollada y las decisiones tomadas.

## 7. Conclusiones

La recursividad permite explorar el grafo del campus de forma organizada: cada llamada resuelve una versión más pequeña del problema hasta llegar al caso base, que es encontrar el destino.

Merge Sort es un algoritmo recursivo eficiente (O(n log n)) que permite ordenar las rutas por distintos criterios, como distancia o cantidad de tramos, y así identificar la mejor opción.

El árbol de decisión permite al sistema elegir automáticamente el algoritmo más adecuado (A*, BFS o DFS) según la consulta, lo que muestra cómo una regla simple de IA básica mejora la solución.

La integración de recursividad, ordenamiento y árbol de decisión permite construir un módulo de orientación del campus más completo, eficiente y justificable.

---

**Última actualización:** [15/12/2026]
