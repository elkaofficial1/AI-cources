## Итератор Java

Это `Iterator`объект, который можно использовать для циклического перебора коллекций, таких как [ArrayList](https://www.w3schools.com/java/java_arraylist.asp) и [HashSet](https://www.w3schools.com/java/java_hashset.asp) . Он называется «итератор», потому что «итерация» — это технический термин для цикла.

Чтобы использовать итератор, его необходимо импортировать из `java.util`пакета.

---

## Получение итератора

Метод `iterator()`можно использовать для получения `Iterator`любой коллекции:

### Пример 

```java
// Import the ArrayList class and the Iterator class
import java.util.ArrayList;
import java.util.Iterator;

public class Main {
  public static void main(String[] args) {

    // Make a collection
    ArrayList<String> cars = new ArrayList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("Mazda");

    // Get the iterator
    Iterator<String> it = cars.iterator();

    // Print the first item
    System.out.println(it.next());
  }
}
```

 

---

## Цикл по коллекции

Для прохода по коллекции используйте методы `hasNext()`и :`next()``Iterator`

### Пример

```java
while(it.hasNext()) {
  System.out.println(it.next());
}
```

 

---

---

## Удаление элементов из коллекции

Итераторы разработаны для легкого изменения коллекций, по которым они проходят циклом. `remove()`Метод может удалять элементы из коллекции во время цикла.

### Пример

Используйте итератор для удаления чисел меньше 10 из коллекции:

```java
import java.util.ArrayList;
import java.util.Iterator;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> numbers = new ArrayList<Integer>();
    numbers.add(12);
    numbers.add(8);
    numbers.add(2);
    numbers.add(23);
    Iterator<Integer> it = numbers.iterator();
    while(it.hasNext()) {
      Integer i = it.next();
      if(i < 10) {
        it.remove();
      }
    }
    System.out.println(numbers);
  }
}
```
 

> [!Примечание:]
> 
> попытка удалить элементы с помощью **цикла for** или **цикла for-each** не будет работать правильно, поскольку коллекция изменяет размер в то же самое время, когда код пытается выполнить цикл.