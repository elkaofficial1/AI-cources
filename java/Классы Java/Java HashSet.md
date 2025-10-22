## Java HashSet

HashSet — это коллекция элементов, каждый из которых уникален и находится в `java.util` пакете:

### Пример

Создайте `HashSet`объект с именем **cars** , который будет хранить строки:

```java
import java.util.HashSet; // Import the HashSet class

HashSet<String> cars = new HashSet<String>();
```

---

## Добавить элементы

Класс `HashSet`имеет много полезных методов. Например, чтобы добавить в него элементы, используйте метод `add()`:

### Пример

```java
// Import the HashSet class
import java.util.HashSet;

public class Main {
  public static void main(String[] args) {
    HashSet<String> cars = new HashSet<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("BMW");
    cars.add("Mazda");
    System.out.println(cars);
  }
}
```

**Примечание:** в приведенном выше примере, несмотря на то, что BMW добавлен дважды, он появляется в наборе только один раз, поскольку каждый элемент в наборе должен быть уникальным.

---

## Проверить, существует ли элемент

Чтобы проверить, существует ли элемент в HashSet, используйте метод `contains()`:

### Пример

```java
cars.contains("Mazda");
```



---

## Удалить элемент

Чтобы удалить элемент, используйте `remove()`метод:

### Пример

```java
cars.remove("Volvo");
```


Чтобы удалить все элементы, используйте `clear()`метод:

### Пример

```java
cars.clear();
```


---

---

## Размер HashSet

Чтобы узнать количество предметов, используйте `size`метод:

### Пример

```java
cars.size();
```


---

## Цикл по HashSet

Перебираем элементы `HashSet`с помощью цикла **for-each** :

### Пример

```java
for (String i : cars) {
  System.out.println(i);
}
```

---

## Другие типы

Элементы в HashSet на самом деле являются объектами. В приведенных выше примерах мы создали элементы (объекты) типа "String". Помните, что String в Java является объектом (не примитивным типом). Чтобы использовать другие типы, такие как int, необходимо указать эквивалентный [класс-оболочку](https://www.w3schools.com/java/java_wrapper_classes.asp) : `Integer`. Для других примитивных типов используйте: `Boolean`для boolean, `Character`для char, `Double`для double и т. д.:

### Пример

Используйте `HashSet`, который хранит `Integer`объекты:

```java
import java.util.HashSet;

public class Main {
  public static void main(String[] args) {

    // Create a HashSet object called numbers
    HashSet<Integer> numbers = new HashSet<Integer>();

    // Add values to the set
    numbers.add(4);
    numbers.add(7);
    numbers.add(8);

    // Show which numbers between 1 and 10 are in the set
    for(int i = 1; i <= 10; i++) {
      if(numbers.contains(i)) {
        System.out.println(i + " was found in the set.");
      } else {
        System.out.println(i + " was not found in the set.");
      }
    }
  }
}
```
