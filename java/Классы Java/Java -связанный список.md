## Java-связанный список

В предыдущей главе вы узнали о классе [`ArrayList`](https://www.w3schools.com/java/java_arraylist.asp). `LinkedList`Класс почти идентичен `ArrayList`:

### Пример 

```java
// Import the LinkedList class
import java.util.LinkedList;

public class Main {
  public static void main(String[] args) {
    LinkedList<String> cars = new LinkedList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("Mazda");
    System.out.println(cars);
  }
}
```

 

---

## ArrayList против LinkedList

Класс `LinkedList`представляет собой коллекцию, которая может содержать множество объектов одного типа, как и `ArrayList`.

Класс `LinkedList`имеет все те же методы, что и `ArrayList`класс, потому что они оба реализуют `List`интерфейс. Это означает, что вы можете добавлять элементы, изменять элементы, удалять элементы и очищать список тем же способом.

Однако, хотя `ArrayList`класс и `LinkedList`класс можно использовать одинаково, они построены совершенно по-разному.

### Как работает ArrayList

Класс `ArrayList`имеет внутри себя обычный массив. Когда добавляется элемент, он помещается в массив. Если массив недостаточно большой, создается новый, больший массив для замены старого, а старый удаляется.

### Как работает LinkedList

Хранит `LinkedList`свои элементы в «контейнерах». Список имеет ссылку на первый контейнер, а каждый контейнер имеет ссылку на следующий контейнер в списке. Чтобы добавить элемент в список, элемент помещается в новый контейнер, а этот контейнер связывается с одним из других контейнеров в списке.

### Когда использовать

Используйте `ArrayList`для хранения и доступа к данным, а также `LinkedList` для манипулирования данными.

---

## Методы LinkedList

Во многих случаях `ArrayList`более эффективен, поскольку часто требуется доступ к случайным элементам в списке, но предоставляет `LinkedList`несколько методов для более эффективного выполнения определенных операций:

|Method|Description|Try it|
|---|---|---|
|addFirst()|Adds an item to the beginning of the list|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_linkedlist_addfirst)|
|addLast()|Add an item to the end of the list|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_linkedlist_addlast)|
|removeFirst()|Remove an item from the beginning of the list|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_linkedlist_removefirst)|
|removeLast()|Remove an item from the end of the list|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_linkedlist_removelast)|
|getFirst()|Get the item at the beginning of the list|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_linkedlist_getfirst)|
|getLast()|Get the item at the end of the list|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_linkedlist_getlast)|