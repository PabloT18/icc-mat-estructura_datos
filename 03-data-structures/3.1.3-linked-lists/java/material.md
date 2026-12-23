# Estructura de Datos

![UPS · Carrera de Computación](../../../assets/logos/ups-computacion.png)

## 3.1.3 Listas enlazadas · Java

**Autor:** Ing. Pablo Torres, Mgtr.  
**Unidad 3:** Estructura de Datos y Grafos

[Índice del curso](../../../index.html)

## Descripción general

Una lista enlazada organiza una secuencia de elementos mediante nodos conectados por referencias. A diferencia de un arreglo, no requiere que los nodos ocupen posiciones consecutivas de memoria ni permite acceder directamente a un nodo por su índice. Su representación facilita modificar enlaces sin desplazar todos los elementos posteriores. En este tema se estudian listas simples, dobles y circulares, la clase LinkedList de Java, sus operaciones, invariantes y costos.

**Prerrequisitos:** arreglos, ciclos, métodos, clases, objetos, referencias, tipos genéricos básicos y notación asintótica. Se utilizan índices desde cero.

## Índice de contenidos

- [1. Conceptos y ejemplos](#conceptos)
  - [1.1 Nodos y enlaces](#concepto-1)
  - [1.2 Operaciones, inserción y eliminación](#concepto-2)
  - [1.3 Implementación de una lista simplemente enlazada](#concepto-3)
  - [1.4 Invariantes de head, tail y size](#concepto-4)
  - [1.5 List y LinkedList en Java](#concepto-5)
  - [1.6 Listas doblemente enlazadas y circulares](#concepto-6)
  - [1.7 Complejidad y comparación con ArrayList](#concepto-7)
  - [1.8 Recorridos, iteradores y referencias a objetos](#concepto-8)
  - [1.9 Errores frecuentes y buenas prácticas](#concepto-9)
- [2. Demostraciones guiadas](#demostracion)
  - [2.1 Inserción y eliminación por valor](#demo-1)
  - [2.2 Gestión de una lista de reproducción](#demo-2)
  - [2.3 Fusión de listas ordenadas mediante enlaces](#demo-3)
- [3. Ejercicios prácticos](#ejercicios)
- [4. PC3.1.3 · Lista de tareas](#pc)
- [Lo esencial](#esencial)
- [Referencias](#referencias)

<a id="conceptos"></a>
## 1. Conceptos y ejemplos

<a id="concepto-1"></a>
### 1.1 Nodos y enlaces

Una lista es una secuencia ordenada por posición que puede admitir elementos repetidos. En una lista simplemente enlazada cada nodo contiene un dato y una referencia al siguiente nodo. El orden de la secuencia está determinado por los enlaces, no por direcciones de memoria consecutivas ni por el valor de los datos.

```text
head                                  tail
 ↓                                      ↓
[10 | •] ────→ [20 | •] ────→ [30 | null]
```

- **Nodo:** objeto que almacena el dato y las referencias necesarias.
- **head:** referencia al primer nodo.
- **tail:** referencia al último nodo, si se mantiene.
- **next:** referencia al siguiente nodo.
- **null:** ausencia de referencia; marca el final de una lista simple no circular.

Una lista vacía no contiene nodos. head y tail son null.

#### Representación de un nodo en Java

```java
class IntNode {
    int value;
    IntNode next;

    IntNode(int value) {
        this.value = value;
    }
}
```

Fragmento dentro de un método:

```java
IntNode a = new IntNode(10);
IntNode b = new IntNode(20);
IntNode c = new IntNode(30);

a.next = b;
b.next = c;
IntNode head = a;
IntNode tail = c;

System.out.println(head.value);
System.out.println(head.next.value);
System.out.println(tail.next);
```

Salida esperada:

```text
10
20
null
```

Las variables a, b, c, head y tail contienen referencias a objetos, no copias de los nodos. Por ejemplo, ejecutar `head.value = 15;` modifica el mismo nodo referenciado por a.

#### Referencias y memoria

En un arreglo de enteros, los valores se almacenan en posiciones indexadas. En una estructura enlazada, los nodos se crean como objetos independientes y pueden encontrarse en distintas regiones de memoria. Java no proporciona direcciones físicas portables para esas referencias ni garantiza una distribución específica de los objetos en RAM.

Un arreglo de referencias a objetos también puede apuntar a objetos dispersos, pero sus posiciones de referencia se acceden por índice. En una lista enlazada, la ubicación del siguiente nodo se obtiene leyendo next.

Para alcanzar el nodo de índice i desde head se avanzan i enlaces. El costo es Θ(i + 1); acceder al último nodo por recorrido cuesta Θ(n). Si se mantiene tail, consultar directamente el último nodo cuesta Θ(1).

<a id="concepto-2"></a>
### 1.2 Operaciones, inserción y eliminación

| Operación | Propósito |
|---|---|
| addFirst(value) | Insertar al inicio |
| addLast(value) | Insertar al final |
| add(index, value) | Insertar en una posición |
| get(index) | Consultar un elemento por índice |
| set(index, value) | Cambiar un dato ya almacenado |
| remove(index) | Retirar el elemento de una posición |
| removeValue(value) | Eliminar la primera coincidencia por valor |
| contains(value) | Buscar un valor |
| size() / isEmpty() | Consultar cantidad o estado vacío |

Los nombres son ilustrativos; una implementación propia puede definir otros mientras mantenga un contrato explícito. List de Java, por ejemplo, utiliza remove(Object) para eliminar por valor.

#### Inserción al inicio

Antes: head apunta a A. El nuevo nodo N debe apuntar a A antes de que head cambie.

```text
antes:     head → A → B → null
después:   head → N → A → B → null
```

```java
// Fragmento de una implementación propia.
Node<T> node = new Node<>(value);
node.next = head;
head = node;
if (tail == null) {
    tail = node;
}
size++;
```

Si la lista estaba vacía, el mismo nodo es primero y último.

#### Inserción al final

```java
Node<T> node = new Node<>(value);
if (tail == null) {
    head = node;
} else {
    tail.next = node;
}
tail = node;
size++;
```

Con tail, no se requiere recorrido. Sin tail, buscar el último nodo para insertar cuesta Θ(n).

#### Inserción después de un nodo conocido

```text
antes:     A → B
después:   A → N → B
```

```java
node.next = current.next;
current.next = node;
if (current == tail) {
    tail = node;
}
size++;
```

El orden de las asignaciones conserva el enlace al resto de los nodos. Se supone que current pertenece a la lista y que node es nuevo.

#### Eliminación al inicio

```java
// Precondición: la lista no está vacía.
T value = head.value;
head = head.next;
size--;
if (head == null) {
    tail = null;
}
```

Al modificar head se deja de alcanzar el nodo retirado desde la lista. Si el nodo tampoco está referenciado en otros lugares, podrá ser recuperado posteriormente por el recolector de basura.

#### Eliminación de un nodo intermedio

```text
antes:    A → B → C
después:  A ───→ C
```

```java
// prev apunta al predecesor de current.
prev.next = current.next;
if (current == tail) {
    tail = prev;
}
size--;
```

En una lista simple, conocer únicamente current no proporciona acceso directo a su predecesor. Eliminar un nodo conservando su identidad y el orden requiere conocer prev o buscarlo, salvo el caso de head. Reconectar enlaces cuesta Θ(1), pero encontrar el nodo y su predecesor puede costar Θ(n).

<a id="concepto-3"></a>
### 1.3 Implementación de una lista simplemente enlazada

La clase siguiente encapsula los nodos y mantiene head, tail y size. Admite valores no nulos y repetidos. La eliminación por valor retira solo la primera coincidencia. Los índices fuera de rango lanzan IndexOutOfBoundsException.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.NoSuchElementException;
import java.util.Objects;

class SinglyLinkedList<T> {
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

    public void addFirst(T value) {
        Node<T> node = new Node<>(Objects.requireNonNull(value));
        node.next = head;
        head = node;

        if (tail == null) {
            tail = node;
        }
        size++;
    }

    public void addLast(T value) {
        Node<T> node = new Node<>(Objects.requireNonNull(value));
        if (tail == null) {
            head = node;
        } else {
            tail.next = node;
        }
        tail = node;
        size++;
    }

    private Node<T> nodeAt(int index) {
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("Índice: " + index);
        }
        Node<T> current = head;
        for (int i = 0; i < index; i++) {
            current = current.next;
        }
        return current;
    }

    public T get(int index) {
        return nodeAt(index).value;
    }

    public void add(int index, T value) {
        if (index < 0 || index > size) {
            throw new IndexOutOfBoundsException("Índice: " + index);
        }
        if (index == 0) {
            addFirst(value);
        } else if (index == size) {
            addLast(value);
        } else {
            Node<T> prev = nodeAt(index - 1);
            Node<T> node = new Node<>(Objects.requireNonNull(value));
            node.next = prev.next;
            prev.next = node;
            size++;
        }
    }

    public T removeFirst() {
        if (isEmpty()) {
            throw new NoSuchElementException("Lista vacía");
        }
        T value = head.value;
        unlink(null, head);
        return value;
    }

    private void unlink(Node<T> prev, Node<T> current) {
        if (prev == null) {
            head = current.next;
        } else {
            prev.next = current.next;
        }
        if (current == tail) {
            tail = prev;
        }
        current.next = null;
        size--;
    }

    public T removeAt(int index) {
        if (index == 0) {
            // Consultar primero para conservar el contrato de índices.
            nodeAt(index);
            return removeFirst();
        }
        if (index < 0 || index >= size) {
            throw new IndexOutOfBoundsException("Índice: " + index);
        }
        Node<T> prev = nodeAt(index - 1);
        Node<T> current = prev.next;
        T value = current.value;
        unlink(prev, current);
        return value;
    }

    public boolean removeValue(T value) {
        Node<T> prev = null;
        Node<T> current = head;
        while (current != null && !Objects.equals(current.value, value)) {
            prev = current;
            current = current.next;
        }
        if (current == null) {
            return false;
        }
        unlink(prev, current);
        return true;
    }

    public boolean contains(T value) {
        for (Node<T> current = head; current != null; current = current.next) {
            if (Objects.equals(current.value, value)) {
                return true;
            }
        }
        return false;
    }

    public int size() {
        return size;
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public List<T> values() {
        List<T> result = new ArrayList<>();
        for (Node<T> current = head; current != null; current = current.next) {
            result.add(current.value);
        }
        return result;
    }
}
```

Node es una clase interna privada. El usuario de la lista no puede modificar next directamente ni introducir nodos externos. El método nodeAt centraliza la validación y el recorrido. unlink centraliza la actualización de enlaces, tail y size; solo se llama cuando current existe y prev es su predecesor correcto.

Los métodos add(index, value) y get(index) tienen dominios distintos: insertar admite index == size para añadir al final, mientras que consultar exige index < size. removeAt utiliza el mismo dominio que get.

Fragmento de utilización:

```java
SinglyLinkedList<Integer> list = new SinglyLinkedList<>();
list.addLast(10);
list.addLast(30);
list.add(1, 20);
list.addFirst(5);

System.out.println(list.values());
System.out.println(list.get(2));
System.out.println(list.removeValue(20));
System.out.println(list.removeAt(0));
System.out.println(list.values());
System.out.println(list.size());
```

Salida esperada:

```text
[5, 10, 20, 30]
20
true
5
[10, 30]
2
```

values crea una nueva lista de observación. Modificar la colección resultante no agrega ni retira nodos de la lista original. Si T es un tipo mutable, los objetos almacenados continúan siendo compartidos.

<a id="concepto-4"></a>
### 1.4 Invariantes de head, tail y size

Una implementación correcta debe mantener propiedades que describen estados válidos:

- size es no negativo.
- size == 0 si y solo si head y tail son null.
- Cuando size > 0, head y tail no son null, tail es alcanzable desde head y tail.next es null.
- Desde head se alcanzan exactamente size nodos distintos.
- No existen ciclos en una lista simple no circular.

<a id="traza"></a>
#### Traza de referencia

| Operación | Contenido | head | tail | size | Retorno |
|---|---|---|---|---:|---|
| Estado inicial | [] | null | null | 0 | — |
| append 10 | [10] | 10 | 10 | 1 | — |
| append 20 | [10, 20] | 10 | 20 | 2 | — |
| append 30 | [10, 20, 30] | 10 | 30 | 3 | — |
| remove 20 | [10, 30] | 10 | 30 | 2 | true |
| remove 99 | [10, 30] | 10 | 30 | 2 | false |
| remove 10 | [30] | 30 | 30 | 1 | true |
| remove 30 | [] | null | null | 0 | true |

Los valores de head y tail en la tabla representan el dato del nodo al que apuntan, no la referencia misma.

Una comprobación interna útil durante pruebas recorre hasta size nodos y verifica que el último alcanzado sea tail y que no queden nodos adicionales. Limitar el recorrido evita que una referencia circular accidental produzca un ciclo infinito.

```java
// Método de diagnóstico dentro de SinglyLinkedList<T>.
boolean valid() {
    if (size < 0) return false;
    if (size == 0) return head == null && tail == null;
    if (head == null || tail == null || tail.next != null) return false;

    Node<T> current = head;
    Node<T> last = null;
    int count = 0;
    while (current != null && count < size) {
        last = current;
        current = current.next;
        count++;
    }
    return count == size && current == null && last == tail;
}
```

El diagnóstico cuesta O(n). No forma parte de la operación de modificación de costo constante; si se invoca después de cada inserción, el costo total de una secuencia puede cambiar.

![Síntesis del tema 3.1.3](../assets/guia-visual.svg)

<a id="concepto-5"></a>
### 1.5 Interfaz List y clase LinkedList en Java

`java.util.List<E>` representa una colección ordenada por posición. `java.util.LinkedList<E>` implementa List y Deque mediante una lista doblemente enlazada, por lo que admite operaciones por índice y operaciones en ambos extremos.

```java
// Importar java.util.List y java.util.LinkedList.
List<Integer> list = new LinkedList<>();
list.add(10);
list.add(30);
list.add(1, 20);
System.out.println(list.get(1));
System.out.println(list);
```

Salida esperada:

```text
20
[10, 20, 30]
```

#### Métodos de uso frecuente

| Método | Comportamiento |
|---|---|
| add(e) | Agrega al final; retorna true para LinkedList |
| add(index, e) | Inserta en la posición indicada |
| get(index) | Retorna el elemento de la posición |
| set(index, e) | Reemplaza y retorna el elemento anterior |
| remove(index) | Elimina y retorna el elemento de la posición |
| remove(Object) | Elimina la primera coincidencia; retorna boolean |
| contains(e) | Comprueba existencia por igualdad |
| indexOf(e) | Índice de primera coincidencia o -1 |
| lastIndexOf(e) | Índice de última coincidencia o -1 |
| size(), isEmpty() | Consultan el estado sin modificarlo |
| clear() | Elimina todos los elementos |

Las operaciones con índices inválidos lanzan IndexOutOfBoundsException. LinkedList admite valores null, aunque puede ser conveniente prohibirlos mediante el contrato de la aplicación.

#### Diferencia entre eliminar por índice y por valor

```java
List<Integer> list = new LinkedList<>();
list.add(10);
list.add(20);
list.add(10);
list.add(30);

System.out.println(list.remove(1));
System.out.println(list.remove(Integer.valueOf(10)));
System.out.println(list);
```

Salida esperada:

```text
20
true
[10, 30]
```

remove(1) selecciona la sobrecarga que recibe int y elimina el índice 1. Integer.valueOf(10) entrega un objeto Integer y selecciona remove(Object), que elimina la primera coincidencia del valor 10.

#### Inserciones y búsquedas con duplicados

```java
List<String> list = new LinkedList<>();
list.add("A");
list.add("B");
list.add("A");
list.add(1, "C");
System.out.println(list);
System.out.println(list.indexOf("A"));
System.out.println(list.lastIndexOf("A"));
System.out.println(list.set(2, "D"));
System.out.println(list);
```

Salida esperada:

```text
[A, C, B, A]
0
3
B
[A, C, D, A]
```

#### Operaciones de extremos

```java
LinkedList<String> list = new LinkedList<>();
list.addFirst("B");
list.addFirst("A");
list.addLast("C");

System.out.println(list.getFirst());
System.out.println(list.removeLast());
System.out.println(list);
```

Salida esperada:

```text
A
C
[A, B]
```

LinkedList también admite offerFirst, offerLast, peekFirst, peekLast, pollFirst y pollLast, estudiados en colas. getFirst y removeFirst lanzan NoSuchElementException en vacío; peekFirst y pollFirst retornan null. La API seleccionada debe reflejar las operaciones requeridas: List para posiciones, Deque para extremos o Queue para procesamiento FIFO.

#### Traza progresiva con ciclos

```java
List<Integer> list = new LinkedList<>();
for (int i = 1; i <= 5; i++) {
    list.add(i * 10);
    if (i % 2 == 0) {
        list.add(0, i);
    }
}
System.out.println(list);
System.out.println(list.remove(2));
System.out.println(list);
```

| i | Lista tras la iteración |
|---:|---|
| 1 | [10] |
| 2 | [2, 10, 20] |
| 3 | [2, 10, 20, 30] |
| 4 | [4, 2, 10, 20, 30, 40] |
| 5 | [4, 2, 10, 20, 30, 40, 50] |

Salida esperada:

```text
[4, 2, 10, 20, 30, 40, 50]
10
[4, 2, 20, 30, 40, 50]
```

<a id="concepto-6"></a>
### 1.6 Listas doblemente enlazadas y circulares

#### Lista doblemente enlazada

Cada nodo tiene una referencia next y otra previous. Esto permite recorrer en ambos sentidos.

```text
              head                         tail
               ↓                            ↓
null ← [prev | A | next] ⇄ [prev | B | next] → null
```

La implementación debe conservar la correspondencia en ambos sentidos: si A.next es B, entonces B.previous es A. En una lista no circular, head.previous y tail.next son null.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.NoSuchElementException;
import java.util.Objects;

class DoublyLinkedList<T> {
    private static class Node<T> {
        T value;
        Node<T> previous;
        Node<T> next;

        Node(T value) {
            this.value = value;
        }
    }

    private Node<T> head;
    private Node<T> tail;
    private int size;

    public void addFirst(T value) {
        Node<T> node = new Node<>(Objects.requireNonNull(value));
        node.next = head;
        if (head == null) {
            tail = node;
        } else {
            head.previous = node;
        }
        head = node;
        size++;
    }

    public void addLast(T value) {
        Node<T> node = new Node<>(Objects.requireNonNull(value));
        node.previous = tail;
        if (tail == null) {
            head = node;
        } else {
            tail.next = node;
        }
        tail = node;
        size++;
    }

    private T unlink(Node<T> current) {
        Node<T> prev = current.previous;
        Node<T> next = current.next;

        if (prev == null) head = next;
        else prev.next = next;

        if (next == null) tail = prev;
        else next.previous = prev;

        current.previous = null;
        current.next = null;
        size--;
        return current.value;
    }

    public T removeFirst() {
        if (head == null) throw new NoSuchElementException();
        return unlink(head);
    }

    public T removeLast() {
        if (tail == null) throw new NoSuchElementException();
        return unlink(tail);
    }

    public boolean removeValue(T value) {
        for (Node<T> current = head; current != null; current = current.next) {
            if (Objects.equals(current.value, value)) {
                unlink(current);
                return true;
            }
        }
        return false;
    }

    public int size() {
        return size;
    }

    public List<T> values() {
        List<T> out = new ArrayList<>();
        for (Node<T> current = head; current != null; current = current.next) {
            out.add(current.value);
        }
        return out;
    }

    public List<T> backwardValues() {
        List<T> out = new ArrayList<>();
        for (Node<T> current = tail; current != null; current = current.previous) {
            out.add(current.value);
        }
        return out;
    }
}
```

Fragmento de utilización:

```java
DoublyLinkedList<String> list = new DoublyLinkedList<>();
list.addLast("B");
list.addFirst("A");
list.addLast("C");
System.out.println(list.values());
System.out.println(list.backwardValues());
System.out.println(list.removeValue("B"));
System.out.println(list.removeLast());
System.out.println(list.values());
```

Salida esperada:

```text
[A, B, C]
[C, B, A]
true
C
[A]
```

Al eliminar un nodo conocido, previous y next permiten reconectar sus vecinos en Θ(1). La búsqueda previa por valor mantiene costo Θ(n) en el peor caso.

#### Lista circular simplemente enlazada

El último nodo apunta al primero. No existe un next nulo que indique el final mientras la lista contiene elementos.

```text
        head                  tail
         ↓                     ↓
       [ A ] ───→ [ B ] ───→ [ C ]
         ↑                     │
         └─────────────────────┘
```

Se puede mantener únicamente tail y obtener head mediante tail.next. La siguiente implementación permite insertar al final, retirar al inicio y recorrer una vuelta.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.NoSuchElementException;
import java.util.Objects;

class CircularLinkedList<T> {
    private static class Node<T> {
        T value;
        Node<T> next;

        Node(T value) {
            this.value = value;
        }
    }

    private Node<T> tail;
    private int size;

    public void addLast(T value) {
        Node<T> node = new Node<>(Objects.requireNonNull(value));
        if (tail == null) {
            node.next = node;
        } else {
            node.next = tail.next;
            tail.next = node;
        }
        tail = node;
        size++;
    }

    public T removeFirst() {
        if (tail == null) throw new NoSuchElementException();
        Node<T> head = tail.next;

        if (head == tail) {
            tail = null;
        } else {
            tail.next = head.next;
        }
        head.next = null;
        size--;
        return head.value;
    }

    public void rotate() {
        if (tail != null) {
            tail = tail.next;
        }
    }

    public List<T> values() {
        List<T> result = new ArrayList<>();
        if (tail == null) return result;
        Node<T> current = tail.next;
        for (int i = 0; i < size; i++) {
            result.add(current.value);
            current = current.next;
        }
        return result;
    }

    public int size() {
        return size;
    }
}
```

Fragmento de utilización:

```java
CircularLinkedList<Integer> list = new CircularLinkedList<>();
list.addLast(10);
list.addLast(20);
list.addLast(30);
list.rotate();
System.out.println(list.values());
System.out.println(list.removeFirst());
System.out.println(list.values());
```

Salida esperada:

```text
[20, 30, 10]
20
[30, 10]
```

rotate cambia el inicio lógico sin crear nodos ni mover datos. El recorrido está limitado a size pasos. En una lista circular válida también puede terminar cuando vuelve a encontrar el nodo inicial, comparando referencias y no valores.

El invariante establece que, si size > 0, tail.next es el primer nodo, se visitan exactamente size nodos distintos antes de regresar a ese primero, y el último visitado es tail. Si size == 0, tail es null.

<a id="concepto-7"></a>
### 1.7 Complejidad y comparación con ArrayList

| Operación | ArrayList | Lista simple con head y tail | LinkedList de Java |
|---|---|---|---|
| Consultar por índice i | Θ(1) | Θ(i + 1), desde head | Θ(1 + min(i, n - 1 - i)) |
| Insertar al inicio | Θ(n) | Θ(1) | Θ(1) |
| Insertar al final | Θ(1) amortizado; Θ(n) si crece | Θ(1) | Θ(1) |
| Insertar por índice intermedio | Θ(n) peor caso | Θ(n) peor caso | Θ(n) peor caso |
| Retirar al inicio | Θ(n) | Θ(1) | Θ(1) |
| Retirar al final | Θ(1) | Θ(n) peor caso | Θ(1) |
| Eliminar nodo con enlaces necesarios ya localizados | No aplica | Θ(1) | Θ(1) para reconexión interna |
| Buscar por valor | O(n) | O(n) | O(n) |
| Recorrer todos los elementos | Θ(n) | Θ(n) | Θ(n) |
| size / isEmpty | Θ(1) | Θ(1), con contador | Θ(1) |

Los costos consideran comparaciones y asignaciones de costo constante, excluyendo el tiempo de procesamiento de los propios objetos. El costo de acceder mediante LinkedList se reduce al elegir el extremo más cercano. Esto no transforma un acceso intermedio en acceso aleatorio constante.

#### Efecto de los recorridos por índice

```java
// Si list es LinkedList de n elementos:
for (int i = 0; i < list.size(); i++) {
    System.out.println(list.get(i));
}
```

Cada get(i) puede recorrer enlaces. En conjunto, se realizan Θ(n²) pasos en el peor caso. Para recorrer una LinkedList completa es preferible utilizar un iterador:

```java
for (Integer value : list) {
    System.out.println(value);
}
```

El iterador avanza entre nodos sin reiniciar desde un extremo. El recorrido estructural cuesta Θ(n), excluyendo el costo de impresión.

#### Memoria y elección

- ArrayList mantiene un arreglo de referencias de capacidad C, con espacio Θ(C). El arreglo puede reservar posiciones todavía no utilizadas.
- Una lista simple mantiene un nodo por elemento y una referencia next por nodo, con espacio Θ(n).
- Una lista doble agrega previous por nodo, también Θ(n), pero con mayor sobrecarga de enlaces que una lista simple.
- Los objetos Java tienen encabezados, alineación y referencias cuyo tamaño depende de la JVM y su configuración. No es correcto asignar un número fijo universal de bytes a cada nodo.

ArrayList suele ofrecer mejor localidad para el recorrido de sus posiciones y acceso por índice. LinkedList es útil cuando se trabaja con modificaciones mediante iteradores o extremos. Para pilas y colas se suele preferir ArrayDeque. Una lista enlazada no es automáticamente más rápida que un arreglo dinámico por el solo hecho de insertar o eliminar elementos.

<a id="concepto-8"></a>
### 1.8 Recorridos, iteradores y referencias a objetos

#### Iterator: recorrido y eliminación segura

```java
import java.util.Iterator;
import java.util.LinkedList;
import java.util.List;

public class FilterList {
    public static void main(String[] args) {
        List<Integer> list = new LinkedList<>(List.of(2, 5, 8, 3, 10));
        Iterator<Integer> it = list.iterator();

        while (it.hasNext()) {
            int value = it.next();
            if (value % 2 == 0) {
                it.remove();
            }
        }
        System.out.println(list);
    }
}
```

Salida esperada:

```text
[5, 3]
```

next retorna el siguiente dato y avanza el iterador. remove elimina el último elemento retornado por next. No puede ejecutarse dos veces consecutivas sin otra llamada a next. Para LinkedList, recorrer y retirar elementos mediante su iterador evita buscar nuevamente cada posición.

Modificar estructuralmente una lista desde fuera del iterador mientras se recorre puede invalidarlo y producir ConcurrentModificationException. La detección fail-fast es un mecanismo de diagnóstico, no una garantía de seguridad concurrente.

#### ListIterator: cursor bidireccional

```java
// Importar java.util.List, java.util.LinkedList y java.util.ListIterator.
List<String> list = new LinkedList<>(List.of("A", "B", "C"));
ListIterator<String> it = list.listIterator();

System.out.println(it.next()); // A
it.add("X");
System.out.println(it.next()); // B
it.set("Y");
System.out.println(it.previous()); // Y
it.remove();
System.out.println(list);
```

Salida esperada:

```text
A
B
Y
[A, X, C]
```

El cursor se encuentra entre elementos. add inserta en la posición del cursor y lo deja después del elemento nuevo. previous retrocede y retorna el elemento anterior. set reemplaza el último elemento retornado por next o previous. El iterador debe haberse posicionado correctamente para ejecutar set o remove.

Si se crea un ListIterator en un índice intermedio de una LinkedList, localizar el cursor puede costar Θ(n). Las modificaciones posteriores mediante ese cursor no necesitan repetir la búsqueda.

#### Lista de objetos y copia superficial

```java
import java.util.LinkedList;
import java.util.List;

public class ObjectList {
    static class Task {
        final int id;
        String title;

        Task(int id, String title) {
            this.id = id;
            this.title = title;
        }
    }

    public static void main(String[] args) {
        List<Task> original = new LinkedList<>();
        original.add(new Task(10, "Diseñar"));
        original.add(new Task(20, "Probar"));

        List<Task> copy = new LinkedList<>(original);
        copy.get(0).title = "Implementar";
        copy.remove(1);

        System.out.println(original.get(0).title);
        System.out.println(original.size());
        System.out.println(copy.size());
    }
}
```

Salida esperada:

```text
Implementar
2
1
```

Las listas tienen nodos independientes, pero los datos referencian los mismos objetos Task. Eliminar un elemento de copy no cambia la cantidad de elementos de original; modificar un objeto compartido es visible desde ambas listas.

Objects.equals utiliza equals para comparar valores de objetos. Si una clase no redefine equals, la implementación heredada de Object compara identidad. Cuando se desea buscar por identificador de negocio, se puede comparar explícitamente el atributo id.

<a id="concepto-9"></a>
### 1.9 Errores frecuentes y buenas prácticas

| Error | Causa | Corrección |
|---|---|---|
| Acceder a head.value en vacío | head es null | Validar antes de acceder |
| Cambiar current.next antes de guardar el enlace | Se pierde el resto de la cadena | Conservar el siguiente nodo |
| No actualizar tail al eliminar el último | Referencia final inconsistente | Actualizar tail al predecesor |
| Dejar tail no nulo tras eliminar el único nodo | Invariante de vacío roto | Actualizar head y tail |
| No actualizar size | Contador distinto de nodos alcanzables | Modificarlo una vez por inserción o eliminación exitosa |
| Consultar índice size | Los índices válidos terminan en size - 1 | Validar el dominio |
| Confundir remove(10) con eliminación del valor 10 | Sobrecarga remove(int) | Utilizar remove(Integer.valueOf(10)) |
| Recorrer LinkedList con get(i) | Se repiten recorridos | Utilizar Iterator o for-each |
| Eliminar mediante list.remove durante for-each | Se invalida el iterador | Usar Iterator.remove |
| Comparar cadenas mediante == | Compara referencias | Usar equals u Objects.equals |
| Recorrer una lista circular hasta null | No hay final nulo | Limitar a size o regresar al nodo inicial |
| Actualizar solo next en una lista doble | Se pierde la reciprocidad | Actualizar también previous |
| Anunciar eliminación constante tras buscar un valor | La búsqueda no es constante | Incluir el costo del recorrido |

<a id="demostracion"></a>
## 2. Demostraciones guiadas

<a id="demo-1"></a>
### 2.1 Inserción y eliminación por valor

[Archivo fuente: Demo.java](ejemplos/Demo.java)

**Problema y contrato:** implementar una lista simple de enteros. add inserta al final, remove elimina la primera coincidencia y retorna true si existe, o false si no existe. Una eliminación sin coincidencia no modifica la lista. values genera una copia para observar el orden actual.

#### Paso 1. Definir el nodo y la representación

```java
static class Node { int value; Node next; Node(int v) { value=v; } }

static class Chain {
    Node head, tail; int size;
```

Node almacena un entero y la referencia siguiente. Chain mantiene los extremos y la cantidad de nodos. Java inicializa las referencias de instancia en null y el contador int en cero; por ello, una instancia nueva representa una lista vacía válida.

#### Paso 2. Agregar un nodo al final

```java
void add(int value) {
    Node n=new Node(value);
    if (tail==null) head=n; else tail.next=n;
    tail=n; size++;
}
```

Cuando la lista está vacía, el nodo nuevo se convierte en head. En otro caso se conecta mediante tail.next. Luego se actualiza tail y se incrementa size. No se recorre la lista, por lo que el costo es Θ(1).

#### Paso 3. Localizar la primera coincidencia

```java
Node prev=null, cur=head;
while (cur!=null && cur.value!=value) {
    prev=cur; cur=cur.next;
}
if (cur==null) return false;
```

cur representa el nodo actualmente inspeccionado; prev representa el anterior. Al comenzar, prev es null porque head no tiene predecesor. El ciclo avanza ambas referencias en cada iteración.

El operador && utiliza cortocircuito: si cur es null, no evalúa cur.value. Si se alcanza el final sin encontrar una coincidencia, el método retorna false sin alterar enlaces.

#### Paso 4. Reconectar la cadena

```java
if (prev==null) head=cur.next; else prev.next=cur.next;
if (cur==tail) tail=prev;
size--; return true;
```

Existen tres situaciones principales:

| Caso | Modificación |
|---|---|
| Eliminar el primero | head pasa al siguiente nodo |
| Eliminar un nodo intermedio | prev.next pasa al siguiente nodo de cur |
| Eliminar el último | Se actualiza tail a prev |

Los casos pueden coincidir: cuando se elimina el único nodo, prev y cur.next son null; por tanto, head y tail quedan en null.

En el ejemplo, cur es un nodo local sin referencias externas expuestas por la API utilizada. No es obligatorio asignar cur.next = null para conservar el invariante de la lista. Una vez que el nodo deja de estar referenciado, el recolector de basura puede recuperarlo.

#### Paso 5. Generar una representación observable

```java
List<Integer> values() {
    List<Integer> out=new ArrayList<>();
    for (Node n=head;n!=null;n=n.next) out.add(n.value);
    return out;
}
```

El ciclo visita los nodos desde head hasta null. out es una colección distinta y no contiene enlaces a los nodos internos. Se utiliza ArrayList para presentar los datos y comparar los resultados durante las pruebas.

#### Paso 6. Comprobar el contrato

El método check lanza AssertionError si la condición recibida es falsa. No necesita activar las aserciones de Java. El programa principal verifica la eliminación intermedia, la ausencia de un dato, el orden restante y la eliminación de todos los nodos.

#### Código completo

El siguiente bloque conserva el código de `ejemplos/Demo.java`, fuente utilizada por `scripts/sync-code.py`.

<!-- DEMO:START -->
```java
import java.util.*;

public class Demo {
    static void check(boolean ok) {
        if (!ok) throw new AssertionError("Verificación fallida");
    }
static class Node { int value; Node next; Node(int v) { value=v; } }
    static class Chain {
        Node head, tail; int size;
        void add(int value) {
            Node n=new Node(value);
            if (tail==null) head=n; else tail.next=n;
            tail=n; size++;
        }
        boolean remove(int value) {
            Node prev=null, cur=head;
            while (cur!=null && cur.value!=value) { prev=cur; cur=cur.next; }
            if (cur==null) return false;
            if (prev==null) head=cur.next; else prev.next=cur.next;
            if (cur==tail) tail=prev;
            size--; return true;
        }
        List<Integer> values() {
            List<Integer> out=new ArrayList<>();
            for (Node n=head;n!=null;n=n.next) out.add(n.value);
            return out;
        }
    }
    public static void main(String[] args) {
        Chain c=new Chain(); for (int x:new int[]{10,20,30}) c.add(x);
        check(c.remove(20)); check(!c.remove(99));
        check(c.values().equals(Arrays.asList(10,30)));
        System.out.println(c.values());
        check(c.remove(10)); check(c.remove(30));
        check(c.head==null && c.tail==null && c.size==0); System.out.println(c.size);
    }
}
```
<!-- DEMO:END -->

#### Ejecución y salida esperada

Desde `03-data-structures/3.1.3-linked-lists/java`:

```bash
java ejemplos/Demo.java
```

```text
[10, 30]
0
```

| Escenario | Resultado esperado |
|---|---|
| Insertar 10, 20 y 30 | [10, 20, 30] |
| Eliminar 20 | true; [10, 30] |
| Eliminar 99 | false; [10, 30] |
| Eliminar 10 | true; [30] |
| Eliminar 30 | true; []; head y tail en null |

Como pruebas adicionales, insertar valores repetidos, eliminar el último de una lista con varios elementos y volver a insertar después de vaciarla.

La búsqueda de remove cuesta O(n) y la reconexión Θ(1); remove requiere Θ(1) memoria auxiliar. values cuesta Θ(n) tiempo y Θ(n) espacio para su resultado.

<a id="demo-2"></a>
### 2.2 Gestión de una lista de reproducción

**Problema y contrato:** administrar canciones de una lista de reproducción utilizando la clase LinkedList de Java. Cada canción tiene un código único y un título no vacío. Permitir insertar después de una canción identificada por su código y eliminar por código. Retornar false si el código de referencia no existe. No modificar la lista al rechazar una operación.

#### Paso 1. Definir el modelo y la colección

```java
record Song(String code, String title) {}

List<Song> songs = new LinkedList<>();
```

Los datos se representan con record para agrupar los atributos de una canción. List define el acceso lógico y LinkedList proporciona la representación mediante nodos dobles. La aplicación compara los códigos, no las posiciones, para identificar una canción.

#### Paso 2. Localizar la posición con ListIterator

```java
ListIterator<Song> it = songs.listIterator();
while (it.hasNext()) {
    if (it.next().code().equals(reference)) {
        it.add(song);
        return true;
    }
}
```

Cuando next encuentra la canción de referencia, el cursor queda después de ella. add inserta en esa posición sin buscarla nuevamente. No se accede a los nodos internos de LinkedList.

#### Paso 3. Eliminar por código

```java
Iterator<Song> it = songs.iterator();
while (it.hasNext()) {
    if (it.next().code().equals(code)) {
        it.remove();
        return true;
    }
}
```

El iterador localiza la canción y retira el último elemento visitado. Si el ciclo termina sin coincidencia, se retorna false.

#### Código completo

```java
import java.util.Iterator;
import java.util.LinkedList;
import java.util.List;
import java.util.ListIterator;

public class Playlist {
    record Song(String code, String title) {}

    private final List<Song> songs = new LinkedList<>();

    private boolean containsCode(String code) {
        for (Song song : songs) {
            if (song.code().equals(code)) return true;
        }
        return false;
    }

    private boolean valid(Song song) {
        return song != null && song.code() != null && !song.code().isBlank()
                && song.title() != null && !song.title().isBlank()
                && !containsCode(song.code());
    }

    boolean add(Song song) {
        if (!valid(song)) return false;
        songs.add(song);
        return true;
    }

    boolean insertAfter(String reference, Song song) {
        if (!valid(song)) return false;
        ListIterator<Song> it = songs.listIterator();
        while (it.hasNext()) {
            if (it.next().code().equals(reference)) {
                it.add(song);
                return true;
            }
        }
        return false;
    }

    boolean remove(String code) {
        Iterator<Song> it = songs.iterator();
        while (it.hasNext()) {
            if (it.next().code().equals(code)) {
                it.remove();
                return true;
            }
        }
        return false;
    }

    List<String> titles() {
        List<String> result = new LinkedList<>();
        for (Song song : songs) {
            result.add(song.title());
        }
        return result;
    }

    public static void main(String[] args) {
        Playlist playlist = new Playlist();
        playlist.add(new Song("S1", "Introducción"));
        playlist.add(new Song("S3", "Cierre"));

        System.out.println(playlist.insertAfter("S1", new Song("S2", "Tema central")));
        System.out.println(playlist.titles());
        System.out.println(playlist.remove("S1"));
        System.out.println(playlist.remove("S9"));
        System.out.println(playlist.titles());
    }
}
```

Guardar como Playlist.java y ejecutar:

```bash
java Playlist.java
```

Salida esperada:

```text
true
[Introducción, Tema central, Cierre]
true
false
[Tema central, Cierre]
```

| Estado inicial, por códigos | Operación | Retorno | Estado final |
|---|---|---|---|
| [A, C] | Insertar B después de A | true | [A, B, C] |
| [A, B] | Insertar C después de B | true | [A, B, C] |
| [A, B] | Insertar C después de X | false | [A, B] |
| [A, B] | Insertar otro B después de A | false | [A, B] |
| [A] | Eliminar A | true | [] |
| [] | Eliminar X | false | [] |

La inserción tiene costo O(n) debido a la búsqueda de código duplicado y la búsqueda de la posición. La eliminación cuesta O(n) por búsqueda, seguida de una modificación del iterador en tiempo constante. No hay desplazamiento de elementos. titles tarda Θ(n) y construye una colección de n referencias.

<a id="demo-3"></a>
### 2.3 Fusión de listas ordenadas mediante enlaces

**Problema y contrato:** fusionar dos listas simplemente enlazadas de enteros, ordenadas de menor a mayor. Reutilizar sus nodos sin crear nodos de datos adicionales, conservar duplicados y producir una lista ordenada. Se supone que las listas iniciales no comparten nodos, son acíclicas y entregan la propiedad de sus cadenas al algoritmo: no deben seguir utilizándose como listas independientes después de la fusión.

#### Paso 1. Comparar los primeros pendientes

```java
Node chosen;
if (a.value <= b.value) {
    chosen = a;
    a = a.next;
} else {
    chosen = b;
    b = b.next;
}
chosen.next = null;
```

a y b representan las cabezas de las cadenas aún no procesadas. Se escoge el menor valor y se conserva la referencia al resto antes de desconectar chosen. Si los valores coinciden, se escoge el nodo de a primero.

#### Paso 2. Agregar el nodo al resultado

```java
if (head == null) {
    head = chosen;
} else {
    tail.next = chosen;
}
tail = chosen;
```

El resultado mantiene una referencia al inicio y otra al último nodo incorporado. Cada inserción utiliza solo enlaces existentes.

#### Paso 3. Conectar la cadena restante

```java
Node rest = a != null ? a : b;
if (head == null) return rest;
tail.next = rest;
return head;
```

Cuando una cadena se vacía, todos los nodos de la otra ya se encuentran ordenados y son mayores o iguales al último incorporado. Se pueden conectar directamente sin recorrerlos.

#### Código completo

```java
import java.util.ArrayList;
import java.util.List;

public class MergeChains {
    static class Node {
        final int value;
        Node next;

        Node(int value) {
            this.value = value;
        }
    }

    static Node chain(int... values) {
        Node head = null, tail = null;
        for (int value : values) {
            Node node = new Node(value);
            if (head == null) head = node;
            else tail.next = node;
            tail = node;
        }
        return head;
    }

    static Node merge(Node a, Node b) {
        Node head = null, tail = null;
        while (a != null && b != null) {
            Node chosen;
            if (a.value <= b.value) {
                chosen = a;
                a = a.next;
            } else {
                chosen = b;
                b = b.next;
            }
            chosen.next = null;
            if (head == null) head = chosen;
            else tail.next = chosen;
            tail = chosen;
        }

        Node rest = a != null ? a : b;
        if (head == null) return rest;
        tail.next = rest;
        return head;
    }

    static List<Integer> values(Node head) {
        List<Integer> result = new ArrayList<>();
        for (Node current = head; current != null; current = current.next) {
            result.add(current.value);
        }
        return result;
    }

    public static void main(String[] args) {
        Node a = chain(1, 4, 7);
        Node b = chain(2, 4, 6, 9);
        Node merged = merge(a, b);
        // Las cabezas originales ya no representan listas independientes.
        a = null;
        b = null;
        System.out.println(values(merged));
    }
}
```

Guardar como MergeChains.java y ejecutar:

```bash
java MergeChains.java
```

#### Traza de referencia

| Nodo elegido | Pendientes A | Pendientes B | Resultado parcial |
|---|---|---|---|
| 1 | [4, 7] | [2, 4, 6, 9] | [1] |
| 2 | [4, 7] | [4, 6, 9] | [1, 2] |
| 4 de A | [7] | [4, 6, 9] | [1, 2, 4] |
| 4 de B | [7] | [6, 9] | [1, 2, 4, 4] |
| 6 | [7] | [9] | [1, 2, 4, 4, 6] |
| 7 | [] | [9] | [1, 2, 4, 4, 6, 7] |
| Conectar resto | [] | — | [1, 2, 4, 4, 6, 7, 9] |

Salida esperada:

```text
[1, 2, 4, 4, 6, 7, 9]
```

| A | B | Resultado |
|---|---|---|
| [1, 5] | [2, 3] | [1, 2, 3, 5] |
| [] | [2, 4] | [2, 4] |
| [1, 1] | [1, 2] | [1, 1, 1, 2] |
| [] | [] | [] |

Para listas de n y m elementos, la fusión tiene tiempo O(n + m), ajustado en el peor caso, y espacio auxiliar Θ(1). La visualización mediante values requiere recorrer y almacenar los n + m valores. La función merge no crea nodos nuevos; chain solo construye las entradas de prueba.

Esta demostración usa referencias directas para mostrar la modificación de enlaces. No se realiza con java.util.LinkedList porque dicha clase no expone sus nodos para fusionarlos directamente desde la API pública.

El registro de ejecución del repositorio se conserva en [verificación](../../../docs/verificacion.md), separado de las salidas esperadas.

<a id="ejercicios"></a>
## 3. Ejercicios prácticos

Separar la lógica de la entrada y la presentación. Utilizar LinkedList mediante List cuando se indique una solución de biblioteca; para ejercicios de enlaces, trabajar con nodos propios. Cada caso comienza con una lista independiente. Las listas se expresan en orden desde el primer elemento hasta el último.

### 3.01 · Registro de valores por posición

**Enunciado:** implementar un registro de enteros mediante List<Integer> y LinkedList. Permitir agregar al final, insertar por índice, consultar y reemplazar un valor por posición. Controlar índices inválidos sin cambiar el estado.

| Operaciones | Resultado esperado |
|---|---|
| Agregar 10, 30; insertar 20 en índice 1; consultar índice 2 | Retorna 30; [10, 20, 30] |
| [4, 5]; reemplazar índice 0 por 9 | Retorna 4; [9, 5] |
| []; consultar índice 0 | Error controlado; [] |

### 3.02 · Búsqueda de coincidencias

**Enunciado:** recibir una lista de enteros y un valor objetivo. Retornar todos los índices de sus apariciones en orden ascendente utilizando un recorrido secuencial, sin llamar repetidamente a get(i).

| Lista; objetivo | Resultado |
|---|---|
| [5, 2, 5, 5]; 5 | [0, 2, 3] |
| [1, 2]; 3 | [] |
| []; 1 | [] |

### 3.03 · Eliminar valores según condición

**Enunciado:** eliminar todos los enteros negativos de una LinkedList utilizando Iterator. Retornar la cantidad eliminada. Conservar el orden y los duplicados de los valores no negativos.

| Lista inicial | Estado final; cantidad |
|---|---|
| [-2, 4, -3, 0, 4] | [4, 0, 4]; 2 |
| [-1, -1] | []; 2 |
| [0, 2] | [0, 2]; 0 |

### 3.04 · Lista simple con operaciones por índice

**Enunciado:** implementar una lista propia de enteros mediante head, tail, size y nodos con next. Incorporar inserción al inicio y al final, inserción y eliminación por índice, consulta y tamaño. No utilizar colecciones como representación principal.

| Escenario | Resultado esperado |
|---|---|
| Agregar 10, 30; insertar 20 en índice 1 | [10, 20, 30] |
| [10, 20, 30]; eliminar índice 2 | Retorna 30; [10, 20]; tail referencia 20 |
| [8]; eliminar índice 0 | Retorna 8; []; head y tail son null |

### 3.05 · Eliminar todas las coincidencias mediante enlaces

**Enunciado:** ampliar una lista simple propia con un método removeAll(int target) que elimine todas las ocurrencias de target y retorne la cantidad eliminada. Realizar una sola pasada y actualizar head, tail y size. No utilizar una lista auxiliar para reconstruir los nodos.

| Lista; objetivo | Estado final; cantidad |
|---|---|
| [2, 2, 4, 2, 7, 2]; 2 | [4, 7]; 4 |
| [5, 5]; 5 | []; 2 |
| [1, 3]; 8 | [1, 3]; 0 |

### 3.06 · Eliminar duplicados consecutivos

**Enunciado:** recibir una lista simplemente enlazada de enteros ordenada de menor a mayor. Eliminar duplicados dejando un nodo por valor. Reutilizar los nodos existentes y resolver en O(n) tiempo y O(1) memoria auxiliar.

| Lista inicial | Lista final |
|---|---|
| [1, 1, 2, 2, 2, 4] | [1, 2, 4] |
| [5, 5, 5] | [5] |
| [] | [] |

### 3.07 · Encontrar el nodo central

**Enunciado:** recibir la cabeza de una lista simple acíclica. Retornar el valor del nodo central mediante dos referencias que avanzan a velocidades distintas, sin conocer size y sin realizar dos recorridos completos. Para longitud par, retornar el segundo de los dos centrales. Para vacío, retornar null.

| Lista | Resultado |
|---|---|
| [1, 2, 3, 4, 5] | 3 |
| [1, 2, 3, 4] | 3 |
| [8] | 8 |
| [] | null |

### 3.08 · Registro de estudiantes con ListIterator

**Enunciado:** definir un tipo Estudiante con código único, nombre y nota entre 0 y 10. Mantener una LinkedList ordenada por nota ascendente y, ante empate, por código lexicográfico ascendente. Insertar un estudiante en su posición mediante ListIterator sin ordenar toda la lista. Rechazar códigos repetidos.

| Lista inicial (código:nota) | Inserción | Estado final |
|---|---|---|
| [A:5, C:8] | B:7 | [A:5, B:7, C:8] |
| [A:7, C:7] | B:7 | [A:7, B:7, C:7] |
| [A:7] | A:8 | Rechazada; [A:7] |

### 3.09 · Lista doble: navegación y eliminación

**Enunciado:** implementar una lista doble propia de cadenas con inserción y eliminación en ambos extremos, eliminación de primera coincidencia y recorrido hacia adelante y hacia atrás. Verificar la reciprocidad de los enlaces.

| Secuencia | Adelante | Atrás |
|---|---|---|
| Agregar A, B, C; eliminar B | [A, C] | [C, A] |
| Agregar A, B; eliminar último | [A] | [A] |
| Agregar A; eliminar primero | [] | [] |

### 3.10 · Ronda circular de participantes

**Enunciado:** implementar una lista circular simplemente enlazada de participantes con identificadores únicos. Mantener el turno actual, avanzar k posiciones y eliminar al participante actual. Después de eliminar, el siguiente participante adquiere el turno. No usar arreglos como representación principal.

| Estado inicial y turno | Operación | Estado y turno esperado |
|---|---|---|
| [A, B, C, D], A | Avanzar 2 | [A, B, C, D], C |
| [A, B, C], B | Eliminar actual | [A, C], C |
| [A], A | Eliminar actual | []; sin turno |

Rechazar k negativo. Si no hay participantes, informar que la operación no está disponible. Definir la posición inicial de la representación y el criterio de parada del recorrido.

### 3.11 · Intercalar nodos de dos listas

**Enunciado:** recibir dos cadenas simples disjuntas y acíclicas. Intercalar sus nodos comenzando por la primera cadena, sin crear nodos nuevos; si se agota una, conectar el resto de la otra. Las cadenas originales pasan a formar parte del resultado y no se conservan como listas independientes.

| A | B | Resultado |
|---|---|---|
| [1, 3, 5] | [2, 4, 6] | [1, 2, 3, 4, 5, 6] |
| [1, 3, 5] | [2] | [1, 2, 3, 5] |
| [] | [8, 9] | [8, 9] |

Justificar tiempo O(n + m) y memoria auxiliar O(1).

### 3.12 · Detección de ciclos

**Enunciado:** implementar un método que reciba la cabeza de una cadena de nodos y determine si existe un ciclo. No modificar la cadena ni utilizar conjuntos de nodos, arreglos o listas auxiliares. Comparar identidades de referencias, no igualdad de valores.

| Escenario | Resultado |
|---|---|
| A → B → C → null | false |
| A → B → C → B | true |
| A → A | true |
| [] | false |
| Dos nodos distintos con valor 5, seguidos de null | false |

Orientación: utilizar una referencia que avance un enlace por iteración y otra que avance dos; verificar que sea posible avanzar antes de acceder a next. Justificar O(n) tiempo y O(1) memoria auxiliar.

<a id="pc"></a>
## 4. PC3.1.3 · Práctica de clase: lista de tareas

### Contexto y enunciado

Implementar una lista simplemente enlazada de tareas. Cada tarea tiene un identificador entero positivo único y una descripción no vacía. Permitir insertar al inicio, insertar al final, eliminar por identificador, consultar el contenido e invertir el orden mediante un algoritmo iterativo que reutilice los mismos nodos.

### Requisitos funcionales y contratos

| Operación | Comportamiento |
|---|---|
| addFirst(task) | Insertar al inicio; rechazar tareas inválidas o identificador repetido |
| addLast(task) | Insertar al final; rechazar tareas inválidas o identificador repetido |
| removeById(id) | Eliminar la tarea con el identificador; retornar true si existe o false si no existe |
| findById(id) | Consultar la tarea sin retirarla; retornar null si no existe |
| reverse() | Invertir todos los enlaces de manera iterativa sin crear nodos nuevos |
| values() | Retornar una representación de las tareas en orden, sin alterar la estructura |
| size() / isEmpty() | Consultar estado |
| valid() | Verificar los invariantes después de cada operación durante las pruebas |

### Reglas y restricciones

- Utilizar nodos propios, next, head, tail y size. No utilizar LinkedList ni ArrayList como almacenamiento principal.
- El algoritmo reverse no debe intercambiar valores entre nodos, utilizar una pila, usar recursividad ni crear nodos nuevos.
- Después de reverse, el antiguo primer nodo debe ser el nuevo último y el antiguo último debe ser el nuevo primero.
- Las operaciones rechazadas no deben modificar la lista.
- La lista de un solo elemento o vacía debe conservar su estado al invertirla.
- Comprobar que desde head se alcanzan exactamente size nodos distintos, que tail sea el último y que tail.next sea null.
- Separar la representación interna de los nodos, el modelo de tarea, la lógica de la lista y la presentación.
- Justificar los costos separando la verificación de identificadores, la búsqueda y la reconexión. Si cada inserción valida duplicados mediante búsqueda lineal, su costo total es O(n), aunque enlazar el nuevo nodo al extremo sea Θ(1).

### Casos de aceptación

Cada fila comienza con una lista vacía, salvo que se indique un estado inicial. Las tablas muestran únicamente identificadores.

| Estado inicial | Operación | Resultado | Estado final |
|---|---|---|---|
| [] | Agregar al final 10, 20, 30; reverse | head referencia 30; tail referencia 10 | [30, 20, 10] |
| [20] | Agregar 10 al inicio y 30 al final | size = 3 | [10, 20, 30] |
| [10] | Eliminar 10 | true; head = tail = null; size = 0 | [] |
| [10, 20, 30] | Eliminar 99 | false | [10, 20, 30] |
| [10, 20, 30] | Eliminar 30 | true; tail referencia 20 | [10, 20] |
| [10, 20, 30] | Eliminar 20 | true | [10, 30] |
| [10, 20, 30] | reverse dos veces | Mismo orden y mismos nodos | [10, 20, 30] |
| [10] | reverse | head y tail referencian el mismo nodo | [10] |
| [] | reverse | head y tail en null | [] |
| [10] | Agregar tarea con ID 10 | Rechazo | [10] |
| [10, 20] | reverse; agregar 30 al final | tail referencia 30 | [20, 10, 30] |

### Entregables, ejecución y evidencia

- Implementar la actividad en una versión, a elección entre Java, Python y JavaScript. Las PL se entregan exclusivamente en Java.
- Documentar los tipos, dominios, resultados y gestión de errores. Conservar los casos de aceptación y agregar al menos un caso que compruebe la identidad de los nodos o los invariantes de la lista.
- Ejecutar desde la carpeta de entrega mediante `java Main.java` para un programa Java de archivo único. Si se utilizan paquetes o varios archivos, seguir los comandos de la plantilla. Para otros lenguajes, usar su comando correspondiente.
- Registrar entrada, resultado esperado, resultado real y explicación de diferencias en `evidencias/PC3.1.3.md` del repositorio personal.
- Crear commits pequeños con mensajes descriptivos, por ejemplo `feat(pc3.1.3): implementar contrato`, `test(pc3.1.3): cubrir casos limite` y `docs(pc3.1.3): explicar costos`. Obtener el hash con `git rev-parse HEAD` y revisar una etapa con `git show HASH`.

La actividad no necesita continuar un proyecto acumulativo. No se proporciona una solución completa de la PC.

<a id="esencial"></a>
## Lo esencial

- Una lista enlazada almacena elementos mediante nodos y referencias; el orden depende de los enlaces.
- head, tail y size describen el estado de una lista simple no circular.
- Insertar o eliminar mediante referencias ya localizadas puede costar Θ(1); buscar por índice o valor puede costar Θ(n).
- Una lista doble permite navegar y reconectar en ambos sentidos; una circular necesita un criterio de parada explícito.
- LinkedList implementa List y Deque. Distinguir remove(int) de remove(Object).
- Para recorrer LinkedList, preferir iteradores o for-each frente a llamadas repetidas a get(i).
- Modificar una colección no equivale a copiar los objetos que contiene.
- Mantener y comprobar invariantes antes de concluir que una modificación es correcta.

<a id="referencias"></a>
## Referencias

- Programa analítico y referencias del docente: correspondencia en el documento docente de este contenido.
- [Java 21 — List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html).
- [Java 21 — LinkedList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html).
- [Java 21 — ArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html).
- [Java 21 — Iterator](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Iterator.html).
- [Java 21 — ListIterator](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ListIterator.html).
- [Bibliografía y análisis de fuentes](../../../docs/analisis-referencias.md).
- [Registro de verificación del repositorio](../../../docs/verificacion.md).

[Índice del curso](../../../index.html)
