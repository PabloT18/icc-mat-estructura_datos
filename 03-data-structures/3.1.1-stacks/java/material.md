# Estructura de Datos

![UPS · Carrera de Computación](../../../assets/logos/ups-computacion.png)

## 3.1.1 Pilas · Java

**Autor:** Ing. Pablo Torres, Mgtr.  
**Unidad 3:** Estructura de Datos y Grafos


## Descripción general

Una pila organiza elementos según el orden inverso de inserción. Esta propiedad permite recuperar estados anteriores, validar expresiones anidadas, invertir secuencias y administrar operaciones pendientes. A diferencia de los arreglos utilizados en las unidades anteriores, el tipo abstracto pila restringe el acceso a un único extremo. El estudio comprende su contrato, implementación mediante arreglos y nodos, utilización de las colecciones de Java y análisis de complejidad.

**Prerrequisitos:** arreglos, ciclos, métodos, clases, referencias, tipos genéricos básicos y notación asintótica.

## Índice de contenidos

- [1. Conceptos y ejemplos](#conceptos)
  - [1.1 Tipo abstracto LIFO](#concepto-1)
  - [1.2 Operaciones y contrato](#concepto-2)
  - [1.3 Pilas con arreglos](#concepto-3)
  - [1.4 Pilas enlazadas](#concepto-4)
  - [1.5 Stack en Java](#concepto-5)
  - [1.6 Deque y ArrayDeque](#concepto-6)
  - [1.7 Complejidad](#concepto-7)
  - [1.8 Validación de delimitadores](#concepto-8)
  - [1.9 Errores frecuentes](#concepto-9)
- [2. Demostraciones guiadas](#demostracion)
  - [2.1 Validación de delimitadores](#demo-1)
  - [2.2 Inversión de palabras](#demo-2)
  - [2.3 Evaluación posfija](#demo-3)
- [3. Ejercicios prácticos](#ejercicios)
- [4. PC3.1.1 · Historial de acciones](#pc)
- [Lo esencial](#esencial)
- [Referencias](#referencias)

<a id="conceptos"></a>
## 1. Conceptos y ejemplos

<a id="concepto-1"></a>
### 1.1 Tipo abstracto LIFO

Una pila es un tipo abstracto de datos lineal que aplica la política LIFO (*Last In, First Out*): el último elemento insertado es el primero en retirarse. El tipo abstracto define las operaciones y su comportamiento, independientemente de la representación interna.

Una analogía es una pila de platos: colocar un plato corresponde a insertar un elemento; retirar el plato superior corresponde a extraerlo. Los platos inferiores permanecen inaccesibles mediante las operaciones propias de la pila.

```text
push(A)       push(B)       push(C)       pop()
                              ┌───┐
                ┌───┐         │ C │ tope
  ┌───┐         │ B │         ├───┤         ┌───┐
  │ A │         ├───┤         │ B │         │ B │ tope
  └───┘         │ A │         ├───┤         ├───┤
                └───┘         │ A │         │ A │
                              └───┘         └───┘
```

El tope identifica el elemento disponible para extracción. La base contiene el elemento más antiguo que todavía permanece almacenado. LIFO no implica ordenar por valor: insertar 8, 2 y 5 produce el orden de extracción 5, 2 y 8.

<a id="concepto-2"></a>
### 1.2 Operaciones y contrato

| Operación | Propósito | Modificación |
|---|---|---|
| `push(x)` | Insertar x en el tope | Aumenta el tamaño en uno |
| `pop()` | Retirar y retornar el tope | Disminuye el tamaño en uno |
| `peek()` | Consultar el tope | Ninguna |
| `isEmpty()` | Determinar si está vacía | Ninguna |
| `size()` | Consultar cantidad de elementos | Ninguna |
| `clear()` | Eliminar todos los elementos | Deja la pila vacía |

El contrato debe definir qué ocurre cuando se consulta o extrae de una pila vacía. Puede utilizarse una excepción, un valor ausente o una validación previa. Una pila de capacidad fija también debe definir el comportamiento al llenarse.

| Operación | Estado de base a tope | Retorno |
|---|---|---|
| push(10) | [10] | — |
| push(20) | [10, 20] | — |
| peek() | [10, 20] | 20 |
| pop() | [10] | 20 |
| size() | [10] | 1 |
| pop() | [] | 10 |
| isEmpty() | [] | true |

El invariante fundamental establece que el tope siempre corresponde al último elemento insertado que aún no se ha retirado. Los elementos repetidos son válidos y se extraen individualmente.

<a id="concepto-3"></a>
### 1.3 Implementación mediante arreglos

Un arreglo de capacidad fija permite almacenar elementos consecutivos. Una variable `size` representa la cantidad almacenada y también la próxima posición disponible. Si la pila no está vacía, el tope se encuentra en `size - 1`.

```text
índice:    0    1    2    3
arreglo: [10] [20] [  ] [  ]
                ↑    ↑
              tope  size = 2
```

**Implementación completa de la clase `IntStack`:**

```java
class IntStack {
    private final int[] data;
    private int size;

    public IntStack(int capacity) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("Capacidad inválida");
        }
        data = new int[capacity];
    }

    public void push(int value) {
        if (size == data.length) {
            throw new IllegalStateException("Pila llena");
        }
        data[size] = value;
        size++;
    }

    public int pop() {
        int value = peek();
        size--;
        return value;
    }

    public int peek() {
        if (isEmpty()) {
            throw new IllegalStateException("Pila vacía");
        }
        return data[size - 1];
    }

    public boolean isEmpty() {
        return size == 0;
    }

    public int size() {
        return size;
    }
}
```

**Fragmento de utilización dentro de un método:**

```java
IntStack stack = new IntStack(3);
stack.push(12);
stack.push(25);
System.out.println(stack.pop());
System.out.println(stack.peek());
```

Salida esperada:

```text
25
12
```

La extracción modifica el tamaño lógico, no requiere desplazar elementos ni borrar un valor primitivo. En un arreglo de referencias conviene liberar la referencia retirada asignando `null`. El invariante de representación es `0 <= size <= data.length`.

Un arreglo dinámico elimina la restricción de capacidad fija mediante la creación de un arreglo mayor y la copia de los elementos. Duplicar la capacidad cuando se llena permite obtener inserciones de costo constante amortizado, aunque una expansión individual requiere tiempo lineal.

<a id="concepto-4"></a>
### 1.4 Implementación mediante nodos enlazados

Un nodo almacena un dato y una referencia al siguiente nodo. La pila conserva una referencia `top` al nodo más reciente. No es necesario recorrer la estructura para insertar o retirar.

```text
top ──> [30 | •] ──> [20 | •] ──> [10 | null]
```

**Implementación completa de una pila genérica:**

```java
class LinkedStack<T> {
    private static class Node<T> {
        T value;
        Node<T> next;

        Node(T value, Node<T> next) {
            this.value = value;
            this.next = next;
        }
    }

    private Node<T> top;
    private int size;

    public void push(T value) {
        top = new Node<>(value, top);
        size++;
    }

    public T pop() {
        T value = peek();
        top = top.next;
        size--;
        return value;
    }

    public T peek() {
        if (isEmpty()) {
            throw new IllegalStateException("Pila vacía");
        }
        return top.value;
    }

    public boolean isEmpty() {
        return top == null;
    }

    public int size() {
        return size;
    }
}
```

`T` representa el tipo de dato almacenado. Al insertar, el nuevo nodo apunta al antiguo tope. Al extraer, se conserva el dato y se avanza la referencia al siguiente nodo. Si se retira el último nodo, `top` queda en `null`.

```java
// Fragmento dentro de un método
LinkedStack<String> stack = new LinkedStack<>();
stack.push("A");
stack.push("B");
System.out.println(stack.pop()); // B
System.out.println(stack.peek()); // A
```

El contador evita recorrer los nodos para determinar el tamaño. El invariante exige que `size` coincida con la cantidad de nodos alcanzables desde `top`.

<a id="concepto-5"></a>
### 1.5 Clase Stack de Java

`java.util.Stack<E>` es una implementación histórica que extiende `Vector`. Permite utilizar las operaciones clásicas de pila, pero también hereda operaciones de acceso por índice que exceden el contrato LIFO.

```java
// Fragmento dentro de un método; importar java.util.Stack
Stack<Integer> stack = new Stack<>();
stack.push(10);
stack.push(20);
System.out.println(stack.peek()); // 20
System.out.println(stack.pop());  // 20
System.out.println(stack.empty()); // false
System.out.println(stack.search(10)); // 1
```

`search` retorna la posición desde el tope, comenzando en 1, o -1 si no existe el elemento. `pop` y `peek` lanzan `EmptyStackException` cuando la pila está vacía. Para código nuevo, la documentación de Java recomienda utilizar `Deque` en lugar de `Stack`.

<a id="concepto-6"></a>
### 1.6 Interfaz Deque y clase ArrayDeque

`Deque<E>` representa una colección que admite operaciones en ambos extremos. Al utilizar exclusivamente las operaciones de pila, se conserva la política LIFO. `ArrayDeque<E>` implementa esta interfaz mediante un arreglo redimensionable.

```java
// Fragmento dentro de un método
// Importar java.util.Deque y java.util.ArrayDeque
Deque<String> stack = new ArrayDeque<>();
stack.push("Inicio");
stack.push("Configuración");
stack.push("Perfil");
System.out.println(stack.pop());
System.out.println(stack.peek());
System.out.println(stack.size());
System.out.println(stack);
```

Salida esperada:

```text
Perfil
Configuración
2
[Configuración, Inicio]
```

`push` inserta al principio del deque y `pop` retira de ese mismo extremo. Por ello, la representación impresa de `ArrayDeque` muestra primero el tope, a diferencia de las trazas de base a tope utilizadas en este material.

| Operación | Equivalencia en Deque | Comportamiento en vacío |
|---|---|---|
| `push(x)` | `addFirst(x)` | Inserta normalmente |
| `pop()` | `removeFirst()` | `NoSuchElementException` |
| `peek()` | `peekFirst()` | `null` |
| `pollFirst()` | Extracción alternativa | `null` |
| `getFirst()` | Consulta alternativa | `NoSuchElementException` |

`ArrayDeque` no admite elementos `null`. Esto permite distinguir inequívocamente una consulta ausente. Los tipos genéricos requieren clases envolventes como `Integer` y `Character`, no tipos primitivos como `int` y `char`.

```java
// Fragmento: extracción segura
if (!stack.isEmpty()) {
    System.out.println(stack.pop());
} else {
    System.out.println("Operación no disponible");
}
```

<a id="concepto-7"></a>
### 1.7 Complejidad y selección de implementación

| Operación | Arreglo fijo | Arreglo dinámico | Nodos enlazados |
|---|---|---|---|
| push | Θ(1), si hay espacio | Θ(1) amortizado; Θ(n) al expandir | Θ(1) |
| pop | Θ(1) | Θ(1), sin reducción del arreglo | Θ(1) |
| peek | Θ(1) | Θ(1) | Θ(1) |
| size / isEmpty | Θ(1) | Θ(1) | Θ(1), con contador |
| Buscar un valor | O(n) | O(n) | O(n) |
| Memoria | Θ(capacidad) | Θ(capacidad reservada) | Θ(n) para n nodos |

El costo amortizado distribuye el costo de las expansiones entre una secuencia de inserciones; no significa que cada inserción individual tenga costo constante. Los nodos requieren referencias adicionales por elemento, mientras que los arreglos pueden reservar posiciones sin utilizar. `ArrayDeque` es apropiada para la mayoría de aplicaciones de pila en Java; una implementación propia resulta pertinente cuando se estudia la representación interna o se requiere un contrato específico.

<a id="concepto-8"></a>
### 1.8 Validación de delimitadores

Las expresiones con paréntesis, corchetes y llaves requieren cerrar primero la apertura más reciente. Una pila conserva las aperturas pendientes. Cada cierre debe corresponder al tope; al finalizar no deben quedar aperturas pendientes.

<a id="traza"></a>
#### Traza de referencia

| Símbolo | Operación | Pila de base a tope |
|---|---|---|
| ( | push | ( |
| [ | push | ( [ |
| ] | pop de [ | ( |
| ) | pop de ( | vacía |

`([)]` es inválida aunque las cantidades de aperturas y cierres coincidan: el primer cierre no corresponde al tope. El invariante establece que, después de procesar cada prefijo válido, la pila contiene exactamente las aperturas pendientes en su orden de aparición.

La pila también permite invertir secuencias y evaluar expresiones posfijas, donde los operadores aparecen después de sus operandos. En una expresión como `8 3 -`, primero se extrae 3 como operando derecho y luego 8 como izquierdo; el resultado es 5.

<a id="concepto-9"></a>
### 1.9 Errores frecuentes y buenas prácticas

| Error | Causa | Corrección |
|---|---|---|
| Extraer de una pila vacía | No existe tope | Validar con `isEmpty()` |
| Utilizar `peek` para retirar | La consulta no modifica el estado | Utilizar `pop` |
| Insertar con `push` y retirar con `removeLast` | Se utilizan extremos diferentes | Utilizar `pop` |
| Declarar `Deque<int>` | Los genéricos no admiten primitivos | Utilizar `Deque<Integer>` |
| Insertar `null` en ArrayDeque | La implementación lo prohíbe | Validar el dato antes de insertar |
| Acceder a `data[size]` como tope | Es la próxima posición libre | Utilizar `data[size - 1]` |
| Perder el resto de los nodos | No enlazar el nuevo nodo al antiguo tope | Conservar la referencia anterior |
| Invertir operandos al evaluar una resta | El primero extraído es el derecho | Respetar el orden izquierdo-derecho |

<a id="demostracion"></a>
## 2. Demostraciones guiadas

<a id="demo-1"></a>
### 2.1 Validación de delimitadores

[Archivo fuente: Demo.java](ejemplos/Demo.java)

**Problema y contrato:** determinar si un texto no nulo contiene delimitadores correctamente anidados. Considerar `()`, `[]` y `{}`; ignorar otros caracteres. La cadena vacía es válida.

#### Paso 1. Representar las aperturas pendientes

```java
Deque<Character> stack = new ArrayDeque<>();
String open = "([{", close = ")]}";
```

Las cadenas contienen los tipos de delimitadores en posiciones correspondientes: índice 0 para paréntesis, 1 para corchetes y 2 para llaves.

#### Paso 2. Recorrer e insertar aperturas

```java
for (char c : text.toCharArray()) {
    if (open.indexOf(c) >= 0) stack.push(c);
```

`indexOf` retorna -1 cuando el carácter no aparece. Una apertura se inserta porque todavía no tiene cierre asociado. El fragmento muestra el inicio del ciclo, no un programa independiente.

#### Paso 3. Procesar cierres

```java
else if (close.indexOf(c) >= 0) {
    int kind = close.indexOf(c);
    if (stack.isEmpty() || stack.pop() != open.charAt(kind)) return false;
}
```

El operador `||` aplica cortocircuito: si la pila está vacía, no se ejecuta `pop`. Si contiene elementos, se extrae la última apertura y se compara con el tipo requerido. La comparación con `char` desempaqueta automáticamente el `Character` extraído. Un carácter ordinario no satisface ninguna condición y se ignora.

#### Paso 4. Comprobar el estado final

```java
return stack.isEmpty();
```

Una pila no vacía indica aperturas pendientes. La ausencia de errores durante el recorrido no garantiza por sí sola que la expresión sea válida.

#### Paso 5. Verificar los resultados

El método `check` lanza `AssertionError` si el resultado no coincide con el esperado. El método `main` utiliza arreglos paralelos de entradas y resultados para comprobar cada caso.

#### Código completo

El siguiente bloque conserva el código de `ejemplos/Demo.java`, fuente utilizada por `scripts/sync-code.py`.

<!-- DEMO:START -->
```java
import java.util.*;

public class Demo {
    static void check(boolean ok) {
        if (!ok) throw new AssertionError("Verificación fallida");
    }
static boolean balanced(String text) {
        Deque<Character> stack=new ArrayDeque<>();
        String open="([{", close=")]}";
        for (char c : text.toCharArray()) {
            if (open.indexOf(c)>=0) stack.push(c);
            else if (close.indexOf(c)>=0) {
                int kind=close.indexOf(c);
                if (stack.isEmpty() || stack.pop()!=open.charAt(kind)) return false;
            }
        }
        return stack.isEmpty();
    }
    public static void main(String[] args) {
        String[] inputs={"([])","([)]","","("};
        boolean[] expected={true,false,true,false};
        for (int i=0;i<inputs.length;i++) {
            check(balanced(inputs[i])==expected[i]);
            System.out.println(balanced(inputs[i])?"valido":"invalido");
        }
    }
}
```
<!-- DEMO:END -->

#### Ejecución y salida esperada

Desde `03-data-structures/3.1.1-stacks/java`:

```bash
java ejemplos/Demo.java
```

```text
valido
invalido
valido
invalido
```

| Entrada | Resultado | Justificación |
|---|---|---|
| `([])` | true | Anidamiento correcto |
| `([)]` | false | Tipos incompatibles |
| cadena vacía | true | Sin pendientes |
| `(` | false | Apertura pendiente |
| `)` | false | Cierre sin apertura |
| `a{b[c]}` | true | Ignora caracteres ordinarios |

Para n caracteres, el tiempo es Θ(n) en el peor caso. `toCharArray()` crea una copia de tamaño n, por lo que la memoria auxiliar total es Θ(n), aunque la pila por sí sola utiliza O(d), donde d es la profundidad máxima de anidamiento.

<a id="demo-2"></a>
### 2.2 Inversión del orden de palabras

**Problema:** invertir el orden de las palabras sin modificar sus caracteres. Recibir texto no nulo, separar por espacios en blanco y normalizar la salida a un espacio entre palabras. Retornar una cadena vacía si no existen palabras.

#### Construcción paso a paso

1. Eliminar espacios exteriores y comprobar si el texto está vacío.
2. Separar las palabras mediante `split("\\s+")` e insertarlas en una pila.
3. Extraer hasta vaciar la pila y construir el resultado con `StringBuilder`, una clase que permite acumular texto sin crear una cadena nueva en cada concatenación.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class ReverseWords {
    static String reverse(String text) {
        String clean = text.strip();
        if (clean.isEmpty()) return "";

        Deque<String> stack = new ArrayDeque<>();
        for (String word : clean.split("\\s+")) {
            stack.push(word);
        }

        StringBuilder result = new StringBuilder();
        while (!stack.isEmpty()) {
            if (result.length() > 0) result.append(" ");
            result.append(stack.pop());
        }
        return result.toString();
    }

    public static void main(String[] args) {
        System.out.println(reverse("Java usa pilas"));
    }
}
```

La pila contiene `Java, usa, pilas` de base a tope. Las extracciones producen `pilas`, `usa` y `Java`. La condición sobre `result.length()` evita un separador inicial.

Guardar como `ReverseWords.java` y ejecutar `java ReverseWords.java`.

Salida esperada: `pilas usa Java`.

| Entrada | Resultado |
|---|---|
| `uno dos tres` | `tres dos uno` |
| `  uno   dos  ` | `dos uno` |
| `Java` | `Java` |
| cadena vacía o solo espacios | cadena vacía |

Tiempo y memoria auxiliar O(n), considerando n caracteres de entrada.

<a id="demo-3"></a>
### 2.3 Evaluación de expresiones posfijas

**Problema y contrato:** evaluar expresiones formadas por enteros y operadores `+`, `-`, `*`, `/`, separados por espacios. Utilizar aritmética entera de Java; admitir únicamente operaciones cuyo resultado sea representable como `int`. Rechazar expresiones vacías, tokens inválidos, operandos insuficientes, operandos sobrantes y división por cero mediante excepciones.

#### Construcción paso a paso

1. Identificar si cada token representa un operador o un entero. `Integer.parseInt` convierte una cadena en entero y lanza `NumberFormatException` si no es representable.
2. Apilar los números. Para un operador, verificar que existan dos operandos.
3. Extraer primero el operando derecho y después el izquierdo. Calcular y apilar el resultado parcial.
4. Comprobar que al finalizar exista exactamente un resultado.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Postfix {
    static int evaluate(String expression) {
        if (expression.isBlank()) {
            throw new IllegalArgumentException("Expresión vacía");
        }
        Deque<Integer> stack = new ArrayDeque<>();
        for (String token : expression.strip().split("\\s+")) {
            if (!token.equals("+") && !token.equals("-")
                    && !token.equals("*") && !token.equals("/")) {
                stack.push(Integer.parseInt(token));
                continue;
            }
            if (stack.size() < 2) {
                throw new IllegalArgumentException("Operandos insuficientes");
            }
            int right = stack.pop();
            int left = stack.pop();
            int result;
            switch (token) {
                case "+": result = left + right; break;
                case "-": result = left - right; break;
                case "*": result = left * right; break;
                default:
                    if (right == 0) {
                        throw new IllegalArgumentException("División por cero");
                    }
                    result = left / right;
            }
            stack.push(result);
        }
        if (stack.size() != 1) {
            throw new IllegalArgumentException("Operandos sobrantes");
        }
        return stack.pop();
    }

    public static void main(String[] args) {
        System.out.println(evaluate("8 3 - 2 *"));
    }
}
```

| Token | Pila de base a tope |
|---|---|
| 8 | [8] |
| 3 | [8, 3] |
| - | [5] |
| 2 | [5, 2] |
| * | [10] |

Guardar como `Postfix.java` y ejecutar `java Postfix.java`. Salida esperada: `10`.

| Entrada | Resultado esperado |
|---|---|
| `7 2 /` | 3 |
| `-4 2 *` | -8 |
| `5` | 5 |
| `2 +` | Error: operandos insuficientes |
| `2 3` | Error: operandos sobrantes |
| `4 0 /` | Error: división por cero |
| `x` | NumberFormatException |

El algoritmo utiliza O(n) tiempo y memoria para n caracteres de entrada. La división entera trunca hacia cero. El contrato excluye desbordamientos; esta implementación no los detecta automáticamente.

<a id="ejercicios"></a>
## 3. Ejercicios prácticos

Separar los métodos de procesamiento de la entrada y presentación. Utilizar `Deque` con `ArrayDeque`, salvo cuando se solicite una implementación propia. Las secuencias de operaciones de las tablas se interpretan de izquierda a derecha; los estados se expresan de base a tope.

### 3.01 · Registro de números

**Enunciado:** implementar un registro de enteros que permita insertar, retirar y consultar el último valor. Informar `Pila vacía` ante una extracción o consulta sin elementos. Mostrar el tamaño final.

**Orientación:** distinguir consulta de extracción.

| Entrada | Salida esperada |
|---|---|
| push 4, push 7, peek, pop, size | 7, 7, 1 |
| pop, peek sobre pila vacía | Pila vacía, Pila vacía |

### 3.02 · Inversión de caracteres

**Enunciado:** implementar `reverse(String text)` para invertir una cadena no nula mediante una pila de caracteres. Conservar espacios y distinguir mayúsculas. Limitar las entradas a caracteres ASCII.

| Entrada | Salida esperada |
|---|---|
| `Java` | `avaJ` |
| `a b` | `b a` |
| cadena vacía | cadena vacía |

### 3.03 · Extracción de los últimos k elementos

**Enunciado:** implementar un método que reciba una pila y un entero k no negativo. Retirar hasta k elementos y retornar un arreglo en orden de extracción. Si k supera el tamaño, retirar únicamente los disponibles. No modificar la pila cuando k sea cero.

| Pila inicial; k | Retorno; estado final |
|---|---|
| [1, 2, 3]; 2 | [3, 2]; [1] |
| [1]; 5 | [1]; [] |
| [1]; 0 | []; [1] |

### 3.04 · Pila de capacidad fija

**Enunciado:** implementar una clase propia para enteros con arreglo de capacidad positiva, `push`, `pop`, `peek`, `size` e `isEmpty`. Rechazar inserciones cuando esté llena y extracciones cuando esté vacía mediante excepciones. Conservar el estado ante operaciones rechazadas.

| Escenario | Resultado esperado |
|---|---|
| capacidad 2; push 4, push 5, push 6 | Rechazar 6; [4, 5] |
| capacidad 1; push 8, pop, push 9 | Retorno 8; [9] |

### 3.05 · Conversión decimal a binario

**Enunciado:** convertir un entero no negativo a su representación binaria sin utilizar `Integer.toBinaryString`. Retornar `0` para la entrada cero.

**Guía de construcción:** dividir sucesivamente entre dos, apilar cada residuo y extraer los residuos para construir la cadena.

| Entrada | Salida esperada |
|---|---|
| 13 | 1101 |
| 8 | 1000 |
| 0 | 0 |

### 3.06 · Copia independiente de una pila

**Enunciado:** implementar un método que reciba una pila de enteros y retorne otra con el mismo orden LIFO, conservando la original. Utilizar exclusivamente operaciones de pila para acceder a los elementos. No utilizar constructores de copia ni iteradores.

**Guía de construcción:** utilizar una pila auxiliar para invertir temporalmente el orden y restaurar los elementos mientras se construye la copia.

| Entrada | Resultado esperado |
|---|---|
| [1, 2, 3] | Original y copia [1, 2, 3] |
| [] | Dos pilas vacías independientes |
| [5, 5] | Ambas conservan los dos valores |

### 3.07 · Eliminación de un valor

**Enunciado:** eliminar todas las apariciones de un entero objetivo en una pila, conservando el orden relativo de los restantes. Retornar la cantidad eliminada. Utilizar operaciones de pila y una pila auxiliar, sin acceso por índice.

**Guía de construcción:** transferir únicamente los valores que deben conservarse y restaurar su orden mediante una segunda transferencia.

| Pila; objetivo | Estado final; cantidad |
|---|---|
| [2, 4, 2, 7]; 2 | [4, 7]; 2 |
| [1, 3]; 8 | [1, 3]; 0 |
| [5, 5]; 5 | []; 2 |

### 3.08 · Diagnóstico de delimitadores

**Enunciado:** ampliar el problema de delimitadores para retornar el índice del primer cierre incompatible o sin apertura. Si solo quedan aperturas pendientes, retornar la longitud del texto. Retornar -1 si es válido. Ignorar caracteres ordinarios y utilizar índices desde cero.

**Guía de construcción:** recorrer mediante índices y diferenciar los errores detectados durante el recorrido de los pendientes al finalizar.

| Entrada | Retorno |
|---|---|
| `([)]` | 2 |
| `a)` | 1 |
| `a(` | 2 |
| `{[]}` | -1 |

### 3.09 · Pila con consulta del mínimo

**Enunciado:** diseñar una pila de enteros que permita insertar, retirar, consultar el tope y consultar el mínimo actual en tiempo O(1) amortizado por operación. Utilizar dos pilas y no recorrer los elementos para consultar el mínimo. Admitir mínimos repetidos. Rechazar consultas y extracciones vacías.

| Operaciones | Resultado esperado |
|---|---|
| push 5, push 2, push 2, pop, min | pop = 2; min = 2 |
| push 4, push 1, pop, min | pop = 1; min = 4 |

### 3.10 · Ordenamiento mediante pilas

**Enunciado:** ordenar una pila de enteros de forma que el menor valor quede en el tope. Utilizar una pila auxiliar y variables escalares, sin arreglos, listas ni métodos de ordenamiento de biblioteca. Conservar duplicados. Justificar el costo temporal en el peor caso.

| Pila inicial | Orden de extracción final |
|---|---|
| [3, 1, 4, 2] | 1, 2, 3, 4 |
| [2, -1, 2] | -1, 2, 2 |
| [] | Sin elementos |

### 3.11 · Colisión de objetos

**Enunciado:** procesar un arreglo de enteros no nulos en valor, donde el signo representa dirección y la magnitud representa tamaño. Los positivos se desplazan a la derecha y los negativos a la izquierda. Dos objetos colisionan únicamente cuando uno positivo precede a uno negativo. Desaparece el de menor magnitud; si son iguales, desaparecen ambos. Continuar resolviendo colisiones pendientes y retornar los supervivientes en orden original. Limitar magnitudes a 1–1000 y utilizar una pila.

| Entrada | Salida esperada |
|---|---|
| [5, 10, -5] | [5, 10] |
| [8, -8] | [] |
| [10, 2, -5] | [10] |
| [-2, 3] | [-2, 3] |

### 3.12 · Temperaturas futuras

**Enunciado:** recibir un arreglo de temperaturas enteras y retornar, para cada posición, la cantidad de días hasta encontrar una temperatura estrictamente mayor. Retornar cero cuando no exista. Utilizar una pila de índices y lograr tiempo O(n), sin comparar cada posición con todas las siguientes. Justificar cuántas veces puede insertarse y retirarse cada índice.

| Entrada | Salida esperada |
|---|---|
| [30, 25, 28, 35] | [3, 1, 1, 0] |
| [20, 20, 21] | [2, 1, 0] |
| [30, 20, 10] | [0, 0, 0] |
| [] | [] |

<a id="pc"></a>
## 4. PC3.1.1 · Práctica de clase: historial de acciones

### Contexto y enunciado

Implementar un historial de acciones con operaciones de deshacer y rehacer. Cada acción se representa mediante una cadena no nula ni vacía. El historial activo representa las acciones ejecutadas que no han sido deshechas; un segundo historial conserva las acciones disponibles para rehacer. No se requiere modificar un documento real.

### Requisitos funcionales y contratos

| Operación | Comportamiento |
|---|---|
| `execute(String action)` | Registrar una acción nueva y vaciar el historial de rehacer. Rechazar cadenas nulas o en blanco sin modificar el estado. |
| `undo()` | Transferir la última acción activa al historial de rehacer y retornar la acción; retornar null si no existe. |
| `redo()` | Transferir la última acción deshecha al historial activo y retornar la acción; retornar null si no existe. |
| `canUndo()` | Retornar si existen acciones activas. |
| `canRedo()` | Retornar si existen acciones pendientes de rehacer. |
| `showHistory()` | Mostrar las acciones activas en orden cronológico sin modificar las pilas. |

### Reglas y restricciones

- Utilizar dos pilas para representar el estado persistente del historial. Permitir una estructura auxiliar temporal para mostrar el historial cronológicamente.
- Separar la lógica de historial de la interacción y presentación.
- Mostrar `Operación no disponible` cuando deshacer o rehacer retorne null.
- Admitir acciones repetidas y conservar su orden.
- Garantizar que una acción deshecha pueda rehacerse únicamente mientras no se ejecute una acción nueva.
- Justificar los costos de ejecutar, deshacer, rehacer y mostrar. Considerar que vaciar el historial de rehacer puede requerir tiempo proporcional a su tamaño.

### Casos de aceptación

Cada fila comienza con un historial vacío. Los estados se muestran de base a tope.

| Secuencia | Historial activo | Rehacer | Resultado relevante |
|---|---|---|---|
| ejecutar A, B; deshacer | [A] | [B] | B |
| ejecutar A, B; deshacer; ejecutar C | [A, C] | [] | Rehacer no disponible |
| deshacer | [] | [] | Operación no disponible |
| ejecutar A, B, C; deshacer dos veces; rehacer | [A, B] | [C] | B |
| ejecutar A; deshacer; rehacer | [A] | [] | A |
| ejecutar A, A; deshacer | [A] | [A] | A |
| ejecutar A; deshacer; intentar ejecutar cadena vacía | [] | [A] | Acción rechazada |
| ejecutar A, B; mostrar dos veces | [A, B] | [] | A, B en ambas consultas |

### Entregables, ejecución y evidencia

- Implementar la actividad en una versión, a elección entre Java, Python y JavaScript. Las PL se entregan exclusivamente en Java.
- Documentar tipos, dominio, resultados y comportamiento ante errores. Conservar los casos de aceptación y agregar al menos un caso que compruebe el invariante LIFO.
- Ejecutar desde la carpeta de entrega mediante `java Main.java` para una solución Java en archivo único; utilizar los comandos de la plantilla cuando existan paquetes o varios archivos. Para otros lenguajes, utilizar el comando correspondiente.
- Registrar entrada, resultado esperado, resultado real y explicación de diferencias en `evidencias/PC3.1.1.md` del repositorio personal.
- Crear commits pequeños con mensajes descriptivos, por ejemplo `feat(pc3.1.1): implementar contrato`, `test(pc3.1.1): cubrir casos limite` y `docs(pc3.1.1): explicar costos`. Obtener el hash con `git rev-parse HEAD` y revisar una etapa mediante `git show HASH`.

La actividad no requiere continuar un proyecto acumulativo. No se proporciona una solución completa de la PC.

<a id="esencial"></a>
## Lo esencial

- LIFO determina el orden de extracción, no el orden numérico de los datos.
- `push` y `pop` modifican el estado; `peek` únicamente consulta.
- Una pila puede implementarse mediante arreglos o nodos enlazados sin modificar su contrato abstracto.
- `Deque` con `ArrayDeque` es la alternativa recomendada para utilizar pilas en Java moderno.
- Validar el estado vacío antes de extraer cuando la ausencia sea una situación normal.
- Distinguir el costo constante amortizado del costo de una expansión individual.
- Verificar el invariante, los casos de frontera y el orden de los operandos en cada aplicación.

<a id="referencias"></a>
## Referencias

- Programa analítico y referencias del docente: correspondencia en el documento docente de este contenido.
- [Java 21 — Deque](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html).
- [Java 21 — ArrayDeque](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayDeque.html).
- [Java 21 — Stack](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Stack.html).
- [Bibliografía y análisis de fuentes](../../../docs/analisis-referencias.md).
- [Registro de verificación del repositorio](../../../docs/verificacion.md).

[Índice del curso](../../../index.html)
