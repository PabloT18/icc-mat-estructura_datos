# Estructura de Datos

![UPS · Carrera de Computación](../../../assets/logos/ups-computacion.png)

## 3.1.2 Colas · Java

**Autor:** Ing. Pablo Torres, Mgtr.  
**Unidad 3:** Estructura de Datos y Grafos

[Índice del curso](../../../index.html)

## Descripción general

Una cola organiza elementos según su orden de llegada. Permite atender solicitudes, administrar tareas pendientes, procesar mensajes y recorrer estructuras por niveles. A diferencia de una pila, que trabaja por un mismo extremo, una cola FIFO inserta por el final y retira por el frente. En este tema se estudian su contrato, su representación mediante arreglos circulares y nodos enlazados, las colecciones de Java y el análisis de sus operaciones.

**Prerrequisitos:** arreglos, ciclos, métodos, clases, referencias, tipos genéricos básicos y notación asintótica.

## Índice de contenidos

- [1. Conceptos y ejemplos](#conceptos)
  - [1.1 Tipo abstracto FIFO](#concepto-1)
  - [1.2 Operaciones y contrato](#concepto-2)
  - [1.3 Colas con arreglos y buffer circular](#concepto-3)
  - [1.4 Colas enlazadas](#concepto-4)
  - [1.5 Queue y LinkedList en Java](#concepto-5)
  - [1.6 Deque y ArrayDeque](#concepto-6)
  - [1.7 Complejidad](#concepto-7)
  - [1.8 Colas de prioridad y diferencias con FIFO](#concepto-8)
  - [1.9 Errores frecuentes](#concepto-9)
- [2. Demostraciones guiadas](#demostracion)
  - [2.1 Cola circular acotada](#demo-1)
  - [2.2 Procesamiento de solicitudes](#demo-2)
  - [2.3 Planificación por turnos: Round Robin](#demo-3)
- [3. Ejercicios prácticos](#ejercicios)
- [4. PC3.1.2 · Simulador de turnos](#pc)
- [Lo esencial](#esencial)
- [Referencias](#referencias)

<a id="conceptos"></a>
## 1. Conceptos y ejemplos

<a id="concepto-1"></a>
### 1.1 Tipo abstracto FIFO

Una cola es un tipo abstracto de datos lineal que, cuando aplica la política FIFO (*First In, First Out*), retira primero el elemento que ingresó primero y todavía permanece en la estructura.

El **frente** identifica el próximo elemento que debe salir. El **final** corresponde al extremo por el cual ingresan los elementos nuevos.

```text
encolar A, B, C:

salida ← frente [ A ][ B ][ C ] final ← entrada

desencolar:

sale A ← frente [ B ][ C ] final

encolar D:

salida ← frente [ B ][ C ][ D ] final ← entrada
```

El orden FIFO depende de la llegada, no del valor almacenado. Si ingresan 8, 2 y 5, el orden de atención es 8, 2 y 5.

| Estructura | Inserción | Extracción | Política |
|---|---|---|---|
| Pila | Tope | Tope | LIFO |
| Cola FIFO | Final | Frente | FIFO |
| Deque | Ambos extremos | Ambos extremos | Depende de las operaciones utilizadas |
| Cola de prioridad | Según su implementación | Por prioridad | No necesariamente FIFO |

El tipo abstracto define el comportamiento observable. Un arreglo, un buffer circular o una cadena de nodos pueden implementar ese mismo contrato.

<a id="concepto-2"></a>
### 1.2 Operaciones y contrato

| Operación abstracta | Propósito | Modificación |
|---|---|---|
| enqueue(x) | Agregar x al final | Aumenta el tamaño en uno |
| dequeue() | Retirar y retornar el frente | Disminuye el tamaño en uno |
| front() | Consultar el frente sin retirarlo | Ninguna |
| isEmpty() | Determinar si está vacía | Ninguna |
| size() | Consultar la cantidad de elementos | Ninguna |
| clear() | Vaciar la estructura | Elimina todos los elementos |

Los nombres abstractos no tienen que coincidir con los métodos de una biblioteca. En Java, por ejemplo, se puede usar `offer` para encolar, `poll` para desencolar y `peek` para consultar.

| Operación | Estado de frente a final | Retorno |
|---|---|---|
| enqueue(10) | [10] | — |
| enqueue(20) | [10, 20] | — |
| front() | [10, 20] | 10 |
| dequeue() | [20] | 10 |
| enqueue(30) | [20, 30] | — |
| size() | [20, 30] | 2 |
| dequeue() | [30] | 20 |

El invariante fundamental establece que el frente es el elemento más antiguo que aún no se ha retirado. Los valores repetidos son válidos y se atienden individualmente.

El contrato debe definir qué ocurre al retirar o consultar una cola vacía y, si existe un límite de capacidad, al insertar en una cola llena. Una operación rechazada no debe modificar los elementos pendientes.

<a id="concepto-3"></a>
### 1.3 Implementación mediante arreglos y buffer circular

#### Cola mediante desplazamiento

Una implementación sencilla almacena el frente en el índice cero. Al retirar el primer elemento, desplaza los restantes una posición hacia la izquierda.

```java
// Fragmento: data es int[], size es la cantidad de elementos.
if (size == 0) {
    throw new NoSuchElementException("Cola vacía");
}
int value = data[0];
for (int i = 1; i < size; i++) {
    data[i - 1] = data[i];
}
size--;
```

Para n elementos, retirar cuesta Θ(n) en el peor caso. Aunque el arreglo permite acceder a una posición en tiempo constante, desplazar todos los elementos no es constante.

#### Cola circular de capacidad fija

Una representación circular evita ese desplazamiento. Conserva tres datos:

- `data`: arreglo de capacidad positiva C.
- `head`: índice físico del frente; cuando está vacía, indica dónde se insertará el próximo elemento.
- `size`: cantidad de elementos activos.

La próxima posición de inserción es `(head + size) % C`. Después de retirar, el frente avanza a `(head + 1) % C`. El operador módulo permite regresar al índice cero al alcanzar el final.

```text
Capacidad = 3, head = 1, size = 2

índice físico:     0      1      2
data:            [null] [ 20 ] [ 30 ]
                         frente   final lógico

próxima inserción = (1 + 2) % 3 = 0

Después de encolar 40:

índice físico:     0      1      2
data:            [ 40 ] [ 20 ] [ 30 ]
                          frente

orden lógico: 20 → 30 → 40
```

<a id="traza"></a>
#### Traza de referencia

| Operación, C = 3 | head | size | Arreglo físico | Orden lógico | Retorno |
|---|---:|---:|---|---|---|
| Inicial | 0 | 0 | [null, null, null] | [] | — |
| Encolar 10 | 0 | 1 | [10, null, null] | [10] | — |
| Encolar 20 | 0 | 2 | [10, 20, null] | [10, 20] | — |
| Encolar 30 | 0 | 3 | [10, 20, 30] | [10, 20, 30] | — |
| Desencolar | 1 | 2 | [null, 20, 30] | [20, 30] | 10 |
| Encolar 40 | 1 | 3 | [40, 20, 30] | [20, 30, 40] | — |
| Desencolar | 2 | 2 | [40, null, 30] | [30, 40] | 20 |
| Desencolar | 0 | 1 | [40, null, null] | [40] | 30 |
| Desencolar | 1 | 0 | [null, null, null] | [] | 40 |

El arreglo físico y el orden lógico no son necesariamente iguales. Para consultar el elemento lógico de posición i, comenzando en cero, se utiliza `data[(head + i) % C]`.

#### Implementación genérica de una cola circular

```java
import java.util.NoSuchElementException;
import java.util.Objects;

class CircularQueue<T> {
    private final Object[] data;
    private int head;
    private int size;

    CircularQueue(int capacity) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("Capacidad inválida");
        }
        data = new Object[capacity];
    }

    public void enqueue(T value) {
        Objects.requireNonNull(value, "Elemento nulo");
        if (size == data.length) {
            throw new IllegalStateException("Cola llena");
        }
        int index = (int) (((long) head + size) % data.length);
        data[index] = value;
        size++;
    }

    @SuppressWarnings("unchecked")
    public T front() {
        if (isEmpty()) {
            throw new NoSuchElementException("Cola vacía");
        }
        return (T) data[head];
    }

    public T dequeue() {
        T value = front();
        data[head] = null;
        head = (head + 1) % data.length;
        size--;
        return value;
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public int size() {
        return size;
    }
}
```

Se usa `Object[]` porque Java no permite crear directamente un arreglo de tipo genérico con `new T[capacity]`. La conversión a T se encapsula en `front`; es válida mientras solo se inserten valores de tipo T mediante el contrato de la clase. Se promueve la suma de índices a `long` antes del módulo para evitar un posible desbordamiento de `int` con capacidades extremas.

Fragmento de utilización dentro de un método:

```java
CircularQueue<String> q = new CircularQueue<>(3);
q.enqueue("A");
q.enqueue("B");
System.out.println(q.dequeue());
q.enqueue("C");
q.enqueue("D");
System.out.println(q.front());
System.out.println(q.size());
```

Salida esperada:

```text
A
B
3
```

#### Invariantes de representación

- `0 <= size && size <= data.length`.
- `0 <= head && head < data.length`.
- Los size elementos activos ocupan las posiciones circulares que empiezan en head.
- `size == 0` indica vacío; `size == data.length` indica lleno.
- Las posiciones inactivas contienen null en esta implementación.
- Una extracción conserva el orden relativo de los demás elementos.

No es necesario restablecer head a cero cuando la cola se vacía. Limpiar la posición retirada elimina la referencia que mantiene el buffer; no garantiza una liberación inmediata de memoria, ya que el objeto puede seguir referenciado en otros lugares.

La representación requiere Θ(C) posiciones de almacenamiento. Encolar, desencolar y consultar el frente cuestan Θ(1) tras la creación del arreglo.

![Síntesis del tema 3.1.2](../assets/guia-visual.svg)

<a id="concepto-4"></a>
### 1.4 Implementación mediante nodos enlazados

Cada nodo contiene un valor y una referencia al siguiente nodo. Para mantener inserciones y extracciones constantes, la cola conserva dos referencias: `head` al primero y `tail` al último.

```text
head                                  tail
 ↓                                      ↓
[ A | • ] ───→ [ B | • ] ───→ [ C | null ]
   frente                         final
```

Encolar enlaza un nodo después de tail. Desencolar guarda el valor de head y avanza head al siguiente nodo. Cuando se retira el último elemento, ambas referencias deben quedar en null.

```java
import java.util.NoSuchElementException;
import java.util.Objects;

class LinkedQueue<T> {
    private static class Node<T> {
        T value;
        Node<T> next;

        Node(T value) {
            this.value = value;
        }
    }

    private Node<T> head;
    private Node<T> tail;
    private int size;

    public void enqueue(T value) {
        Node<T> node = new Node<>(Objects.requireNonNull(value));
        if (isEmpty()) {
            head = node;
        } else {
            tail.next = node;
        }
        tail = node;
        size++;
    }

    public T front() {
        if (isEmpty()) {
            throw new NoSuchElementException("Cola vacía");
        }
        return head.value;
    }

    public T dequeue() {
        T value = front();
        head = head.next;
        size--;
        if (head == null) {
            tail = null;
        }
        return value;
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public int size() {
        return size;
    }
}
```

Fragmento de utilización:

```java
LinkedQueue<Integer> q = new LinkedQueue<>();
q.enqueue(15);
q.enqueue(25);
System.out.println(q.dequeue()); // 15
System.out.println(q.dequeue()); // 25
q.enqueue(40);
System.out.println(q.front());   // 40
```

La última inserción comprueba que es posible reutilizar una cola que quedó vacía. El invariante exige que head y tail sean null cuando size es cero; en caso contrario, tail es alcanzable desde head, tail.next es null y existen exactamente size nodos.

Con head y tail, encolar y desencolar cuestan Θ(1). Sin tail, una inserción al final requeriría recorrer los nodos. La memoria para n nodos es Θ(n), sin contar el almacenamiento externo de los objetos referenciados.

<a id="concepto-5"></a>
### 1.5 Interfaz Queue y clase LinkedList en Java

`java.util.Queue<E>` es una interfaz que representa una colección destinada a mantener elementos pendientes de procesamiento. No todas sus implementaciones utilizan FIFO: por ejemplo, `PriorityQueue` ordena por prioridad.

`LinkedList<E>` implementa List y Deque, y por ello también Queue. Internamente utiliza nodos doblemente enlazados. Se puede declarar una variable mediante la interfaz Queue para expresar que se desea trabajar con operaciones de cola.

```java
// Importar java.util.Queue y java.util.LinkedList.
Queue<Integer> q = new LinkedList<>();
q.offer(10);
q.offer(20);
q.add(30);

System.out.println(q.peek());
System.out.println(q.poll());
System.out.println(q.size());
System.out.println(q);
```

Salida esperada:

```text
10
10
2
[20, 30]
```

#### Métodos principales de Queue

La interfaz ofrece dos familias de métodos que distinguen cómo reportar ciertas operaciones que no son posibles.

| Acción | Variante que lanza excepción | Variante con valor especial |
|---|---|---|
| Insertar | `add(e)`: true, o IllegalStateException si no cabe por capacidad | `offer(e)`: true, o false si no cabe por capacidad |
| Retirar | `remove()`: NoSuchElementException si está vacía | `poll()`: null si está vacía |
| Consultar frente | `element()`: NoSuchElementException si está vacía | `peek()`: null si está vacía |

Las dos familias pueden lanzar otras excepciones si el dato viola restricciones de tipo o nulidad de la implementación.

```java
Queue<String> q = new LinkedList<>();
System.out.println(q.peek()); // null
System.out.println(q.poll()); // null

q.offer("A");
q.offer("B");
System.out.println(q.element()); // A
System.out.println(q.remove());  // A
System.out.println(q);          // [B]
```

`remove()` sin argumentos retira el frente, mientras que `remove(Object)` busca y elimina una ocurrencia del valor indicado. Esta última operación no corresponde al contrato FIFO estricto.

```java
Queue<Integer> q = new LinkedList<>();
q.offer(5);
q.offer(9);
q.offer(5);
q.remove(Integer.valueOf(9)); 
System.out.println(q); // [5, 5]
```

LinkedList admite null, pero se recomienda no encolarlo cuando se utiliza como Queue, porque poll y peek también usan null para indicar ausencia.

#### Traza con ciclos y condiciones

```java
Queue<Integer> q = new LinkedList<>();
for (int i = 1; i <= 5; i++) {
    q.offer(i * 10);
    if (i % 2 == 0) {
        System.out.println(q.poll());
    }
}
System.out.println(q);
```

| i | Elemento insertado | Elemento retirado | Cola al terminar la iteración |
|---:|---:|---:|---|
| 1 | 10 | — | [10] |
| 2 | 20 | 10 | [20] |
| 3 | 30 | — | [20, 30] |
| 4 | 40 | 20 | [30, 40] |
| 5 | 50 | — | [30, 40, 50] |

Salida esperada:

```text
10
20
[30, 40, 50]
```

#### Colas de objetos

Los genéricos permiten almacenar objetos de un tipo específico. El criterio FIFO sigue siendo el orden de llegada, independientemente de los atributos.

```java
import java.util.LinkedList;
import java.util.Queue;

public class ObjectQueue {
    record Solicitud(String codigo, String cliente) {}

    public static void main(String[] args) {
        Queue<Solicitud> q = new LinkedList<>();
        q.offer(new Solicitud("S-01", "Ana"));
        q.offer(new Solicitud("S-02", "Luis"));
        q.offer(new Solicitud("S-03", "María"));

        Solicitud next = q.poll();
        if (next != null) {
            System.out.println(next.codigo() + ": " + next.cliente());
        }
        System.out.println(q.size());
    }
}
```

Salida esperada:

```text
S-01: Ana
2
```

El record agrupa atributos en un tipo de dato. La cola almacena referencias a las solicitudes, no copias independientes de sus objetos. Se emplea el código para identificar cada solicitud atendida.

<a id="concepto-6"></a>
### 1.6 Interfaz Deque y clase ArrayDeque

`Deque<E>` extiende Queue y permite agregar, consultar o retirar por ambos extremos. `ArrayDeque<E>` utiliza un arreglo redimensionable y no admite elementos null.

Para usarla exclusivamente como cola FIFO, se inserta al final y se retira por el principio. Puede declararse mediante Queue cuando no se requiere acceso a ambos extremos.

```java
// Importar java.util.Queue y java.util.ArrayDeque.
Queue<String> q = new ArrayDeque<>();
q.offer("Inicio");
q.offer("Registro");
q.offer("Confirmación");

System.out.println(q.poll());
System.out.println(q.peek());
System.out.println(q);
```

Salida esperada:

```text
Inicio
Registro
[Registro, Confirmación]
```

#### Equivalencias de las operaciones

| Operación de Queue | Operación de Deque | Efecto |
|---|---|---|
| add(e) | addLast(e) | Insertar al final |
| offer(e) | offerLast(e) | Intentar insertar al final |
| remove() | removeFirst() | Retirar el frente |
| poll() | pollFirst() | Retirar el frente o devolver null |
| element() | getFirst() | Consultar el frente |
| peek() | peekFirst() | Consultar el frente o devolver null |

```java
// Importar java.util.Deque y java.util.ArrayDeque.
Deque<Integer> q = new ArrayDeque<>();
q.offerLast(10);
q.offerLast(20);
q.offerLast(30);
System.out.println(q.pollFirst()); // 10
q.offerFirst(5);
System.out.println(q.peekLast());  // 30
System.out.println(q);             // [5, 20, 30]
```

Insertar 5 por el frente utiliza el doble extremo del deque y no respeta el orden de llegada global. No es una operación de cola FIFO ordinaria. En cambio, las operaciones push y pop trabajan ambas por el frente y permiten utilizar la misma implementación como pila.

| Uso de ArrayDeque | Inserción | Extracción |
|---|---|---|
| Cola FIFO | offerLast | pollFirst |
| Pila LIFO | push | pop |
| Doble extremo | offerFirst u offerLast | pollFirst o pollLast |

ArrayDeque crece según sea necesario; el argumento de su constructor establece una capacidad inicial, no un máximo de elementos. Una cola circular con un límite estricto debe controlarlo explícitamente.

#### Selección de la implementación

| Característica | LinkedList | ArrayDeque |
|---|---|---|
| Representación | Nodos doblemente enlazados | Arreglo redimensionable |
| Inserción/extracción en extremos | Constante | Constante amortizada en inserción; constante en extracción |
| Valores null | Admitidos | No admitidos |
| Acceso por índice | Sí, mediante List, no mediante Queue | No |
| Uso habitual como FIFO | Válido | Generalmente preferible |

Ninguna de las dos garantiza seguridad para accesos concurrentes sin coordinación adicional. En este material todos los ejemplos se ejecutan secuencialmente.

<a id="concepto-7"></a>
### 1.7 Complejidad y selección de implementación

| Operación | Arreglo con desplazamiento | Circular fijo | Circular dinámico típico | Cola enlazada con head y tail |
|---|---|---|---|---|
| Encolar | Θ(1), con espacio | Θ(1), con espacio | Θ(1) amortizado; Θ(n) al crecer | Θ(1) |
| Desencolar | Θ(n) en peor caso | Θ(1) | Θ(1), sin reducción | Θ(1) |
| Consultar frente | Θ(1) | Θ(1) | Θ(1) | Θ(1) |
| size / isEmpty | Θ(1) | Θ(1) | Θ(1) | Θ(1), con contador |
| Buscar por valor | O(n) | O(n) | O(n) | O(n) |
| Memoria de la estructura | Θ(C) | Θ(C) | Θ(capacidad reservada) | Θ(n), para n nodos |

C representa la capacidad del arreglo. n representa la cantidad de elementos activos. Los costos corresponden a las operaciones estructurales y suponen comparaciones, asignaciones y asignación de nodos de costo constante en el modelo de análisis.

Ejemplo de vaciado:

```java
// q contiene n elementos; poll tiene costo constante.
while (!q.isEmpty()) {
    q.poll();
}
```

El ciclo realiza n extracciones. Su tiempo total es Θ(n). Si retirar requiriera desplazar todos los elementos, el costo total sería Θ(n²).

Una cola dinámica puede necesitar crecer y copiar los elementos. Con crecimiento geométrico, el costo se distribuye entre una secuencia de inserciones y se obtiene Θ(1) amortizado. Esto no convierte una expansión individual en una operación constante.

En ArrayDeque, las operaciones habituales de extremos son eficientes, pero buscar un valor mediante contains o eliminarlo mediante remove(Object) puede requerir recorrido lineal. Limpiar todas las referencias también puede requerir tiempo proporcional al número de elementos.

<a id="concepto-8"></a>
### 1.8 Colas de prioridad y diferencias con FIFO

Una cola de prioridad retira primero el elemento que tiene precedencia según un criterio, no necesariamente el que llegó primero. En Java, `PriorityQueue<E>` utiliza el orden natural o un Comparator proporcionado.

```java
import java.util.ArrayDeque;
import java.util.PriorityQueue;
import java.util.Queue;

public class QueueComparison {
    public static void main(String[] args) {
        Queue<Integer> fifo = new ArrayDeque<>();
        Queue<Integer> priority = new PriorityQueue<>();

        for (int n : new int[]{8, 2, 5}) {
            fifo.offer(n);
            priority.offer(n);
        }

        while (!fifo.isEmpty()) {
            System.out.print(fifo.poll() + " ");
        }
        System.out.println();

        while (!priority.isEmpty()) {
            System.out.print(priority.poll() + " ");
        }
        System.out.println();
    }
}
```

Salida esperada, sin considerar el espacio final de cada línea:

```text
8 2 5
2 5 8
```

PriorityQueue de enteros utiliza el menor elemento como cabeza por defecto. Un comparador puede invertir o modificar este criterio; los empates no garantizan orden de llegada. La representación impresa mediante println o el orden de iteración de una PriorityQueue no necesariamente coincide con su orden de extracción.

En PriorityQueue, offer y poll tienen costo O(log n), mientras que peek tiene costo O(1). Su estructura interna se profundizará al estudiar montículos.

También debe distinguirse una cola circular, que describe una representación de memoria, de una planificación Round Robin, que vuelve a encolar tareas no terminadas después de asignarles un turno.

<a id="concepto-9"></a>
### 1.9 Errores frecuentes y buenas prácticas

| Error | Causa | Corrección |
|---|---|---|
| Ejecutar remove() en vacío | No existe elemento disponible | Validar isEmpty() o utilizar poll() |
| Consumir una cola con peek dentro de un ciclo | La consulta no modifica la estructura | Utilizar poll o remove cuando se quiere retirar |
| Encolar con push y retirar con pop | Se utiliza comportamiento LIFO | Utilizar offer y poll para FIFO |
| Usar remove(valor) para atender | Elimina por coincidencia y no por turno | Utilizar remove() sin argumento |
| Confundir size con capacidad | size cuenta elementos, no posiciones reservadas | Mantener ambas cantidades diferenciadas |
| No aplicar módulo a head | El índice puede salir del arreglo | Avanzar con (head + 1) % C |
| Sobrescribir datos cuando el buffer está lleno | Falta validar capacidad | Rechazar antes de escribir |
| No limpiar una referencia retirada | El arreglo conserva el objeto innecesariamente | Asignar null a la posición anterior |
| Dejar tail apuntando al último nodo eliminado | Invariante de vacío inconsistente | Asignar tail = null al retirar el último |
| Declarar Queue<int> | Los genéricos no aceptan tipos primitivos | Utilizar Queue<Integer> |
| Asignar poll() a int en una cola vacía | Desempaquetado de null | Consultar mediante Integer y verificar ausencia |
| Suponer que PriorityQueue es FIFO | Su criterio es prioridad | Elegir ArrayDeque o LinkedList para FIFO |

<a id="demostracion"></a>
## 2. Demostraciones guiadas

<a id="demo-1"></a>
### 2.1 Cola circular acotada

[Archivo fuente: Demo.java](ejemplos/Demo.java)

**Problema y contrato:** implementar un buffer circular de enteros con capacidad positiva. Una inserción cuando está lleno produce IllegalStateException y una extracción en vacío produce NoSuchElementException, sin modificar el estado de la cola. El programa comprueba la reutilización del buffer de capacidad tres.

#### Paso 1. Definir el estado y construir la cola

```java
final Integer[] data; int head=0, size=0;
Queue(int capacity) {
    if (capacity<=0) throw new IllegalArgumentException("capacidad");
    data=new Integer[capacity];
}
```

La clase Queue es una clase interna propia de la demostración, no la interfaz java.util.Queue. Se almacena Integer en lugar de int para poder limpiar las posiciones retiradas mediante null. final impide reasignar la referencia data, pero no impide modificar sus posiciones.

head comienza en cero y size en cero. El constructor rechaza una capacidad no positiva antes de crear el arreglo. En los ejemplos de biblioteca posteriores se utilizará la interfaz java.util.Queue, en programas independientes.

#### Paso 2. Insertar por el final lógico

```java
void add(int value) {
    if (size==data.length) throw new IllegalStateException("llena");
    data[(head+size)%data.length]=value; size++;
}
```

La primera condición protege los elementos pendientes cuando la cola está llena. La suma head + size indica la posición siguiente al último elemento lógico; el módulo la convierte en un índice físico válido para las capacidades pequeñas de la demostración. Por ejemplo, con head = 1, size = 2 y C = 3, se escribe en el índice cero.

Java convierte automáticamente el int en Integer al almacenarlo. Se incrementa size únicamente después de insertar. Para capacidades extremas puede promoverse la suma a long como en la implementación genérica de la sección 1.3; el ejemplo fuente se conserva sin cambios.

#### Paso 3. Retirar por el frente

```java
int remove() {
    if (size==0) throw new NoSuchElementException("vacía");
    int value=data[head]; data[head]=null;
    head=(head+1)%data.length; size--; return value;
}
```

La validación impide consultar una posición inactiva. El valor se guarda antes de limpiar la referencia. Después, head avanza circularmente y size disminuye. No se desplazan otros elementos ni se recorre el arreglo.

La extracción preserva FIFO: el nuevo frente es el siguiente elemento según el orden lógico de llegada.

#### Paso 4. Llenar, comprobar rechazo y reutilizar una posición

```java
Queue q=new Queue(3); q.add(10); q.add(20); q.add(30);
try { q.add(99); throw new AssertionError(); }
catch (IllegalStateException expected) { }
check(q.size==3); System.out.println(q.remove()); q.add(40);
```

Se ocupa toda la capacidad. El intento de insertar 99 debe lanzar IllegalStateException. Si no la lanza, se genera AssertionError, que no es capturado por ese catch. El método check verifica que size sigue siendo tres. Al retirar 10, se libera el índice cero; la inserción de 40 vuelve a utilizarlo.

#### Paso 5. Comprobar el orden de extracción y casos límite

```java
for (int expected : new int[]{20,30,40}) {
    int value=q.remove(); check(value==expected); System.out.println(value);
}
try { q.remove(); throw new AssertionError(); }
catch (NoSuchElementException expected) { }
try { new Queue(0); throw new AssertionError(); }
catch (IllegalArgumentException expected) { }
```

El ciclo compara cada extracción con la secuencia esperada. Al final verifica que retirar en vacío produce la excepción correspondiente y que una capacidad cero se rechaza. El método check lanza AssertionError cuando la condición es falsa, sin requerir activar las aserciones con -ea.

#### Código completo

El siguiente bloque conserva el código de `ejemplos/Demo.java`, utilizado por `scripts/sync-code.py`.

<!-- DEMO:START -->
```java
import java.util.*;

public class Demo {
    static void check(boolean ok) {
        if (!ok) throw new AssertionError("Verificación fallida");
    }
static class Queue {
        final Integer[] data; int head=0, size=0;
        Queue(int capacity) {
            if (capacity<=0) throw new IllegalArgumentException("capacidad");
            data=new Integer[capacity];
        }
        void add(int value) {
            if (size==data.length) throw new IllegalStateException("llena");
            data[(head+size)%data.length]=value; size++;
        }
        int remove() {
            if (size==0) throw new NoSuchElementException("vacía");
            int value=data[head]; data[head]=null;
            head=(head+1)%data.length; size--; return value;
        }
    }
    public static void main(String[] args) {
        Queue q=new Queue(3); q.add(10); q.add(20); q.add(30);
        try { q.add(99); throw new AssertionError(); }
        catch (IllegalStateException expected) { }
        check(q.size==3); System.out.println(q.remove()); q.add(40);
        for (int expected : new int[]{20,30,40}) {
            int value=q.remove(); check(value==expected); System.out.println(value);
        }
        try { q.remove(); throw new AssertionError(); }
        catch (NoSuchElementException expected) { }
        try { new Queue(0); throw new AssertionError(); }
        catch (IllegalArgumentException expected) { }
    }
}
```
<!-- DEMO:END -->

#### Ejecución y salida esperada

Desde `03-data-structures/3.1.2-queues/java`:

```bash
java ejemplos/Demo.java
```

```text
10
20
30
40
```

| Escenario | Resultado esperado |
|---|---|
| Capacidad tres, insertar 10, 20 y 30 | Cola llena |
| Insertar 99 | IllegalStateException; conserva los tres elementos |
| Retirar e insertar 40 | Sale 10; quedan [20, 30, 40] |
| Vaciar | Salen 20, 30 y 40 |
| Retirar nuevamente | NoSuchElementException |
| Construir con capacidad cero | IllegalArgumentException |

Los casos anteriores corresponden al programa fuente. Como comprobación adicional, se puede construir una cola de capacidad uno, insertar, retirar y volver a insertar para comprobar la reutilización.

Cada operación de modificación tarda Θ(1) y emplea Θ(1) memoria auxiliar. Crear la cola reserva Θ(C) espacio y requiere inicializar C posiciones.

<a id="demo-2"></a>
### 2.2 Procesamiento de solicitudes

**Problema y contrato:** recibir una secuencia de solicitudes válidas identificadas por cadenas no nulas y no vacías. Agregar todas en orden de llegada y atender hasta k solicitudes, siendo k no negativo. Las solicitudes pendientes deben conservar su orden. Si hay menos de k, atender solamente las disponibles.

#### Paso 1. Crear la cola y registrar solicitudes

```java
Queue<String> pending = new ArrayDeque<>();
pending.offer("S-101");
pending.offer("S-102");
pending.offer("S-103");
pending.offer("S-104");
```

Queue define las operaciones que necesita el programa y ArrayDeque proporciona la representación. Cada offer agrega una solicitud después de las registradas anteriormente.

#### Paso 2. Atender hasta el límite

```java
while (attended.size() < limit && !pending.isEmpty()) {
    attended.add(pending.remove());
}
```

El ciclo termina si se alcanza el límite o no existen solicitudes. La extracción está protegida por isEmpty y se conserva el resultado en una lista. Cada iteración retira exactamente una solicitud de la cola.

#### Código completo

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.List;
import java.util.Queue;

public class RequestQueue {
    static List<String> attend(Queue<String> pending, int limit) {
        if (limit < 0) {
            throw new IllegalArgumentException("Límite inválido");
        }

        List<String> attended = new ArrayList<>();
        while (attended.size() < limit && !pending.isEmpty()) {
            attended.add(pending.remove());
        }
        return attended;
    }

    public static void main(String[] args) {
        Queue<String> pending = new ArrayDeque<>();
        pending.offer("S-101");
        pending.offer("S-102");
        pending.offer("S-103");
        pending.offer("S-104");

        System.out.println("Atendidas: " + attend(pending, 2));
        pending.offer("S-105");

        System.out.println("Siguiente: " + pending.peek());
        System.out.println("Pendientes: " + pending);
        System.out.println("Atendidas: " + attend(pending, 5));
        System.out.println("Pendientes: " + pending);
    }
}
```

Guardar como RequestQueue.java y ejecutar `java RequestQueue.java`.

Salida esperada:

```text
Atendidas: [S-101, S-102]
Siguiente: S-103
Pendientes: [S-103, S-104, S-105]
Atendidas: [S-103, S-104, S-105]
Pendientes: []
```

| Cola inicial | Límite | Atendidas | Pendientes |
|---|---:|---|---|
| [A, B, C] | 2 | [A, B] | [C] |
| [A] | 5 | [A] | [] |
| [A, B] | 0 | [] | [A, B] |
| [] | 3 | [] | [] |
| [A] | -1 | IllegalArgumentException | [A] |

Si t = min(k, n), se realizan t extracciones. El tiempo del método es Θ(t + 1) utilizando ArrayDeque y la lista dinámica, con Θ(t + 1) espacio para el resultado incluyendo la lista vacía. No se recorre la cola para consultar el próximo turno.

<a id="demo-3"></a>
### 2.3 Planificación por turnos: Round Robin

**Problema y contrato:** simular la ejecución de tareas con identificadores distintos y tiempos enteros positivos. Cada turno consume como máximo un quantum entero positivo. Una tarea no terminada vuelve al final de la cola; una terminada se registra en la lista de finalización.

No se simulan hilos, concurrencia real ni tiempos de espera físicos. Las tareas se reciben antes de comenzar y el tiempo acumulado debe ser representable mediante long.

#### Paso 1. Representar la información de una tarea

```java
record Task(String id, int remaining) {}
```

Cada objeto conserva el identificador y el tiempo pendiente de ejecución. Como el record es inmutable, cuando una tarea necesita otro turno se crea un objeto actualizado.

#### Paso 2. Seleccionar la tarea y calcular su turno

```java
Task current = pending.remove();
int executed = Math.min(quantum, current.remaining());
int remaining = current.remaining() - executed;
time += executed;
```

La primera tarea pendiente siempre se encuentra en el frente. Se ejecuta el menor valor entre el quantum y el tiempo restante para no consumir más tiempo del necesario.

#### Paso 3. Reinsertar o registrar la finalización

```java
if (remaining > 0) {
    pending.offer(new Task(current.id(), remaining));
} else {
    completed.add(current.id() + "@" + time);
}
```

Una tarea que todavía tiene trabajo se encola después de las otras pendientes. Si ya no tiene trabajo, no se reinserta. Como cada turno reduce el tiempo pendiente al menos en una unidad, el proceso termina para una entrada finita.

#### Código completo

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Queue;
import java.util.Set;

public class RoundRobin {
    record Task(String id, int remaining) {}

    static List<String> schedule(List<Task> tasks, int quantum) {
        if (quantum <= 0) {
            throw new IllegalArgumentException("Quantum inválido");
        }

        Queue<Task> pending = new ArrayDeque<>();
        Set<String> ids = new HashSet<>();
        for (Task task : tasks) {
            if (task == null || task.id() == null || task.id().isBlank()
                    || task.remaining() <= 0 || !ids.add(task.id())) {
                throw new IllegalArgumentException("Tarea inválida");
            }
            pending.offer(task);
        }

        List<String> completed = new ArrayList<>();
        long time = 0;
        while (!pending.isEmpty()) {
            Task current = pending.remove();
            int executed = Math.min(quantum, current.remaining());
            int remaining = current.remaining() - executed;
            time += executed;

            if (remaining > 0) {
                pending.offer(new Task(current.id(), remaining));
            } else {
                completed.add(current.id() + "@" + time);
            }
        }
        return completed;
    }

    public static void main(String[] args) {
        List<Task> tasks = List.of(
                new Task("A", 5),
                new Task("B", 3),
                new Task("C", 1)
        );
        System.out.println(schedule(tasks, 2));
    }
}
```

Guardar como RoundRobin.java y ejecutar `java RoundRobin.java`. Se presupone una lista de entrada no nula.

#### Traza de ejecución, quantum = 2

| Tarea | Ejecutado | Tiempo acumulado | Cola pendiente, frente a final | Finalizada |
|---|---:|---:|---|---|
| A | 2 | 2 | [B:3, C:1, A:3] | — |
| B | 2 | 4 | [C:1, A:3, B:1] | — |
| C | 1 | 5 | [A:3, B:1] | C |
| A | 2 | 7 | [B:1, A:1] | — |
| B | 1 | 8 | [A:1] | B |
| A | 1 | 9 | [] | A |

Salida esperada:

```text
[C@5, B@8, A@9]
```

| Tareas | Quantum | Resultado |
|---|---:|---|
| A:3, B:2 | 2 | [B@4, A@5] |
| A:1, B:2 | 5 | [A@1, B@3] |
| A:4 | 2 | [A@4] |
| Ninguna | 2 | [] |
| A:1 | 0 | IllegalArgumentException |

Para n tareas con tiempos t₁, ..., tₙ, el número de turnos R es la suma de ceil(tᵢ / quantum). El procesamiento de turnos cuesta Θ(R) para operaciones de cola amortizadas constantes. Incluyendo las validaciones, el costo esperado es O(n + R) en el modelo habitual de HashSet, suponiendo identificadores de longitud acotada. Se utiliza O(n) espacio para tareas pendientes, identificadores y resultados.

El registro de ejecuciones del repositorio se conserva en [verificación](../../../docs/verificacion.md), separado de las salidas esperadas de este documento.

<a id="ejercicios"></a>
## 3. Ejercicios prácticos

Separar los métodos de procesamiento de la interacción y presentación. Utilizar Queue con ArrayDeque o LinkedList, salvo cuando se solicite una implementación propia o una estructura específica. Los estados de las tablas se expresan de frente a final. Cada escenario comienza con una estructura independiente.

### 3.01 · Registro de turnos

**Enunciado:** implementar un registro de turnos identificados por enteros positivos. Permitir agregar, atender, consultar el siguiente y mostrar la cantidad pendiente. Ante una consulta o atención sin elementos, informar `Cola vacía`.

| Operaciones | Resultado esperado |
|---|---|
| agregar 10, 20, 30; consultar; atender; tamaño | 10; 10; 2 |
| atender; consultar sobre cola vacía | Cola vacía; Cola vacía |

### 3.02 · Atención de los primeros k elementos

**Enunciado:** implementar un método que reciba una cola de enteros y un entero k no negativo. Retirar hasta k elementos y retornarlos en una lista en orden FIFO. Conservar los restantes. Rechazar k negativo sin modificar el estado.

| Cola inicial; k | Retorno; estado final |
|---|---|
| [4, 7, 9, 2]; 2 | [4, 7]; [9, 2] |
| [8]; 5 | [8]; [] |
| [1, 2]; 0 | []; [1, 2] |

### 3.03 · Reordenamiento por rotación

**Enunciado:** implementar un método que reciba una cola y un entero k no negativo. Trasladar el frente al final k veces. Si está vacía, no realizar cambios. Evitar rotaciones completas innecesarias.

| Cola inicial; k | Estado final |
|---|---|
| [10, 20, 30, 40]; 2 | [30, 40, 10, 20] |
| [1, 2, 3]; 4 | [2, 3, 1] |
| []; 5 | [] |

### 3.04 · Cola circular de enteros

**Enunciado:** implementar una cola de capacidad fija positiva mediante int[], head y size. Incorporar enqueue, dequeue, front, size e isEmpty. Las operaciones llenas o vacías deben lanzar excepciones apropiadas sin modificar el estado. No desplazar elementos del arreglo.

| Escenario | Resultado esperado |
|---|---|
| C=2; agregar 5, 6, 7 | 7 rechazado; [5, 6] |
| C=2; agregar 5, 6; retirar; agregar 7 | Sale 5; [6, 7] |
| C=1; agregar 8; retirar; agregar 9; retirar | Salen 8 y 9; [] |
| C=0 | IllegalArgumentException |

### 3.05 · Filtrado de solicitudes

**Enunciado:** eliminar de una cola de identificadores de tipo String todas las ocurrencias de un identificador objetivo no nulo. Retornar la cantidad eliminada y conservar el orden relativo de los restantes. Utilizar únicamente operaciones de cola y variables auxiliares; no utilizar remove(Object), iteradores ni listas.

| Cola inicial; objetivo | Estado final; cantidad |
|---|---|
| [A, B, A, C]; A | [B, C]; 2 |
| [X, Y]; Z | [X, Y]; 0 |
| [A, A]; A | []; 2 |

### 3.06 · Intercalación de dos colas

**Enunciado:** recibir dos colas distintas de enteros no nulos. Construir una tercera cola alternando una extracción de la primera y una de la segunda, comenzando por la primera. Cuando alguna se vacíe, transferir los pendientes de la otra. Las colas originales deben quedar vacías.

| Cola A | Cola B | Cola resultante |
|---|---|---|
| [1, 3, 5] | [2, 4, 6] | [1, 2, 3, 4, 5, 6] |
| [1, 3, 5] | [2] | [1, 2, 3, 5] |
| [] | [7, 8] | [7, 8] |

### 3.07 · Generación de números binarios

**Enunciado:** generar las representaciones binarias de los primeros n enteros positivos utilizando una cola de cadenas, sin emplear Integer.toBinaryString. Si n es cero, no generar resultados. Rechazar n negativo.

**Orientación:** comenzar encolando "1". Cada cadena retirada permite generar dos nuevas cadenas, agregando "0" y "1" al final de aquella. Procesar solamente los n resultados solicitados.

| Entrada | Salida esperada |
|---:|---|
| 1 | [1] |
| 5 | [1, 10, 11, 100, 101] |
| 7 | [1, 10, 11, 100, 101, 110, 111] |
| 0 | [] |

Analizar el número de operaciones de cola y el espacio empleado por las cadenas.

### 3.08 · Cola de objetos: atención según llegada

**Enunciado:** definir una clase o record Pedido con código único, cliente y número positivo de artículos. Registrar pedidos en una cola y procesarlos en orden FIFO. Si existe un presupuesto de artículos por jornada, atender un pedido completo solo si cabe en el presupuesto restante; si el próximo no cabe, finalizar la jornada sin retirarlo. No dividir pedidos ni adelantar otros.

| Pedidos iniciales | Presupuesto | Atendidos | Pendientes |
|---|---:|---|---|
| [P1:3, P2:2, P3:4] | 5 | [P1, P2] | [P3] |
| [P1:4, P2:1] | 3 | [] | [P1, P2] |
| [P1:2, P2:1] | 6 | [P1, P2] | [] |
| [] | 5 | [] | [] |

### 3.09 · Inversión parcial de una cola

**Enunciado:** invertir los primeros k elementos de una cola de enteros sin cambiar el orden relativo de los restantes. Utilizar una pila auxiliar y operaciones de cola. Rechazar k negativo o mayor que el tamaño sin modificar la entrada.

| Cola inicial; k | Estado final |
|---|---|
| [1, 2, 3, 4, 5]; 3 | [3, 2, 1, 4, 5] |
| [1, 2, 3]; 3 | [3, 2, 1] |
| [1, 2, 3]; 0 | [1, 2, 3] |

### 3.10 · Cola implementada con dos pilas

**Enunciado:** diseñar una cola genérica mediante dos pilas. Implementar offer, poll, peek, size e isEmpty. No utilizar una estructura de cola internamente. Rechazar null y retornar null en consultas o extracciones vacías.

**Orientación:** una pila recibe inserciones y otra permite las extracciones. Transferir elementos solo cuando no queden elementos disponibles en la pila de salida.

| Operaciones | Resultado esperado |
|---|---|
| offer 1, 2; poll; offer 3; poll; poll | 1, 2, 3 |
| offer 4, 5; peek; size; poll | 4, 2, 4 |
| poll sobre cola vacía | null |

Justificar por qué una extracción individual puede requerir Θ(n) operaciones y por qué la secuencia de operaciones tiene costo constante amortizado.

### 3.11 · Eliminación circular

**Enunciado:** n participantes se numeran desde 1 hasta n y se colocan en una cola. A partir del frente, trasladar k-1 participantes al final y eliminar al siguiente. Repetir hasta que solo quede uno. Retornar el identificador del superviviente. n y k deben ser positivos.

| n | k | Superviviente |
|---:|---:|---:|
| 5 | 2 | 3 |
| 7 | 3 | 4 |
| 1 | 10 | 1 |
| 4 | 1 | 4 |

Explicar el costo de la solución mediante operaciones de cola y cómo evitar rotaciones completas innecesarias.

### 3.12 · Ventana deslizante de máximos

**Enunciado:** recibir un arreglo de enteros de longitud n y una ventana de tamaño k, con 1 <= k <= n. Retornar el máximo de cada ventana consecutiva. Utilizar un Deque<Integer> de índices y lograr tiempo O(n), sin recorrer todos los elementos de cada ventana.

**Orientación:** mantener únicamente índices candidatos a máximo, en orden de valores no creciente. Eliminar del frente los índices que ya no pertenecen a la ventana y del final aquellos que dejan de ser candidatos.

| Arreglo | k | Resultado |
|---|---:|---|
| [1, 3, 2, 5, 4] | 3 | [3, 5, 5] |
| [4, 4, 2] | 2 | [4, 4] |
| [5, 4, 3] | 1 | [5, 4, 3] |
| [2, 1, 7] | 3 | [7] |

Justificar cuántas veces puede entrar y salir cada índice. Esta aplicación utiliza ambos extremos de Deque, no solamente las operaciones FIFO.

<a id="pc"></a>
## 4. PC3.1.2 · Práctica de clase: simulador de turnos

### Contexto y enunciado

Construir un simulador de atención de turnos con una cola circular de capacidad configurable. Cada turno se representa mediante una cadena no nula ni en blanco. El objetivo es aplicar una representación acotada reutilizable y mantener el orden FIFO aunque los índices físicos completen varias vueltas al arreglo.

### Requisitos funcionales y contratos

| Operación | Comportamiento |
|---|---|
| Construcción con capacidad C | Aceptar exclusivamente C > 0; rechazar capacidades inválidas |
| agregar(turno) | Insertar el turno al final lógico; rechazar si está llena o el turno es inválido, conservando el estado |
| atender() | Retirar y retornar la solicitud más antigua; retornar null si está vacía |
| siguiente() | Consultar la solicitud más antigua sin retirarla; retornar null si está vacía |
| listar() | Retornar los turnos pendientes en orden FIFO sin modificar la cola |
| size() | Retornar cantidad de turnos pendientes |
| isEmpty() / isFull() | Informar si la cola está vacía o llena |

### Reglas y restricciones

- Implementar el almacenamiento mediante un arreglo de capacidad fija, head y size. No utilizar LinkedList, ArrayDeque ni otra colección como almacenamiento principal.
- Permitir turnos repetidos y atenderlos en el orden en que se registraron.
- No desplazar elementos para atender.
- Limpiar referencias de los elementos retirados.
- Mantener el estado al rechazar inserciones.
- Separar la lógica del simulador de la interacción y presentación.
- Mostrar un mensaje apropiado al intentar agregar a una cola llena, registrar un turno inválido o atender una cola vacía.
- Justificar los costos de agregar, atender, consultar y listar. Listar n turnos debe recorrer las n posiciones activas en orden lógico.

### Casos de aceptación

Cada fila comienza con una cola nueva de la capacidad indicada. El estado se expresa de frente a final.

| Capacidad | Secuencia | Resultado relevante | Estado final |
|---:|---|---|---|
| 2 | agregar A, B, C | C rechazado | [A, B] |
| 2 | agregar A, B; atender; agregar C | Sale A | [B, C] |
| 3 | atender | Operación no disponible | [] |
| 1 | agregar A; atender; agregar B; atender | Salen A, B | [] |
| 3 | agregar A, B, C; atender; agregar D; atender; agregar E; atender; agregar F; atender; agregar G | Salen A, B, C, D | [E, F, G] |
| 3 | agregar A, B; consultar dos veces | A en ambas consultas | [A, B] |
| 2 | agregar A, A; atender | Sale A | [A] |
| 2 | agregar A; intentar agregar cadena en blanco | Turno rechazado | [A] |
| 3 | agregar A, B, C; atender; agregar D; listar dos veces | [B, C, D] en ambas consultas | [B, C, D] |
| 0 | construir | Capacidad inválida | No se crea la cola |

### Entregables, ejecución y evidencia

- Implementar la actividad en una versión, a elección entre Java, Python y JavaScript. Las PL se entregan exclusivamente en Java.
- Documentar los tipos, dominio válido, resultado y comportamiento ante errores. Conservar los casos de aceptación y agregar al menos uno que compruebe el invariante FIFO o la reutilización circular.
- Ejecutar desde la carpeta de entrega mediante `java Main.java` para un programa Java de archivo único; utilizar los comandos de la plantilla si se emplean paquetes o varios archivos. Para otros lenguajes, utilizar su comando correspondiente.
- Registrar entrada, resultado esperado, resultado real y explicación de diferencias en `evidencias/PC3.1.2.md` del repositorio personal.
- Crear commits pequeños con mensajes descriptivos, por ejemplo `feat(pc3.1.2): implementar contrato`, `test(pc3.1.2): cubrir casos limite` y `docs(pc3.1.2): explicar costos`. Obtener el hash con `git rev-parse HEAD` y revisar una etapa con `git show HASH`.

La actividad no necesita continuar un proyecto acumulativo. No se proporciona una solución completa de esta PC.

<a id="esencial"></a>
## Lo esencial

- Una cola FIFO inserta al final y retira por el frente.
- En Java, Queue define operaciones de cola; LinkedList y ArrayDeque permiten implementar FIFO.
- offer, poll y peek ofrecen alternativas a add, remove y element para ciertas operaciones no disponibles.
- Un buffer circular reutiliza posiciones gracias al módulo y evita desplazar elementos al retirar.
- Una cola enlazada necesita referencias al frente y al final para modificar ambos extremos en tiempo constante.
- ArrayDeque puede funcionar como cola, pila o deque; la política depende de las operaciones elegidas.
- PriorityQueue no garantiza FIFO: su cabeza depende de la prioridad.
- Distinguir tamaño lógico, capacidad, orden físico y orden lógico; comprobar invariantes y casos límite.

<a id="referencias"></a>
## Referencias

- Programa analítico y referencias del docente: correspondencia en el documento docente de este contenido.
- [Java 21 — Queue](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Queue.html).
- [Java 21 — LinkedList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html).
- [Java 21 — Deque](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html).
- [Java 21 — ArrayDeque](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html).
- [Java 21 — PriorityQueue](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/PriorityQueue.html).
- [Bibliografía y análisis de fuentes](../../../docs/analisis-referencias.md).
- [Registro de verificación del repositorio](../../../docs/verificacion.md).

[Índice del curso](../../../index.html)
