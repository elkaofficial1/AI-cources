## Java ArrayList

Класс представляет собой [массив](https://www.w3schools.com/java/java_arrays.asp)`ArrayList` изменяемого размера , который можно найти в пакете.[](https://www.w3schools.com/java/java_arrays.asp)`java.util`

Разница между встроенным массивом и `ArrayList`в Java заключается в том, что размер массива не может быть изменен (если вы хотите добавить или удалить элементы в/из массива, вам придется создать новый). В то время как элементы можно добавлять и удалять из когда `ArrayList`угодно. Синтаксис также немного отличается:

### Пример 

Создайте `ArrayList`объект с именем **cars** , который будет хранить строки:

```java
import java.util.ArrayList; // import the ArrayList class

ArrayList<String> cars = new ArrayList<String>(); // Create an ArrayList object
```

Если вы не знаете, что такое пакет, прочитайте наше [руководство по пакетам Java](https://www.w3schools.com/java/java_packages.asp) .

---

## Добавить элементы

Класс `ArrayList`имеет много полезных методов. Например, чтобы добавить элементы в список, используйте метод `add()`:

### Пример

```java
import java.util.ArrayList;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> cars = new ArrayList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("Mazda");
    System.out.println(cars);
  }
}
```
 
Вы также можете добавить элемент в указанную позицию, указав номер индекса:

### Пример

```java
import java.util.ArrayList;

public class Main {
  public static void main(String[] args) {
    ArrayList<String> cars = new ArrayList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");

    cars.add(0, "Mazda"); // Insert element at the beginning of the list (0)

    System.out.println(cars);
  }
}
```


**Помните:** индексы массива начинаются с 0: [0] — первый элемент. [1] — второй элемент и т. д.

---

## Доступ к элементу

Чтобы получить доступ к элементу в `ArrayList`, используйте `get()`метод и обратитесь к номеру индекса:

### Пример

```java
cars.get(0);
```


---

---

## Изменить элемент

Чтобы изменить элемент, используйте метод `set()`и обратитесь к номеру индекса:

### Пример

```java
cars.set(0, "Opel");
```


---

## Удалить элемент

Чтобы удалить элемент, используйте метод `remove()`и обратитесь к номеру индекса:

### Пример

```java
cars.remove(0);
```

Чтобы удалить все элементы в `ArrayList`, используйте `clear()`метод:

### Пример

```java
cars.clear();
```


---

## Размер ArrayList

Чтобы узнать, сколько элементов в ArrayList, используйте метод `size`:

### Пример

```java
cars.size();
```


---

## Цикл по ArrayList

Пройдитесь по элементам `ArrayList`с помощью цикла `for`и используйте `size()`метод, чтобы указать, сколько раз должен выполняться цикл:

### Пример

```java
public class Main {
  public static void main(String[] args) {
    ArrayList<String> cars = new ArrayList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("Mazda");
    for (int i = 0; i < cars.size(); i++) {
      System.out.println(cars.get(i));
    }
  }
}
```

Вы также можете выполнить цикл `ArrayList`с помощью цикла **for-each** :

### Пример

```java
public class Main {
  public static void main(String[] args) {
    ArrayList<String> cars = new ArrayList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("Mazda");
    for (String i : cars) {
      System.out.println(i);
    }
  }
}
```
 
---

## Другие типы

Элементы в ArrayList на самом деле являются объектами. В примерах выше мы создали элементы (объекты) типа "String". Помните, что String в Java является объектом (не примитивным типом). Чтобы использовать другие типы, такие как int, необходимо указать эквивалентный класс [-оболочку](https://www.w3schools.com/java/java_wrapper_classes.asp) : `Integer`. Для других примитивных типов используйте: `Boolean`для boolean, `Character`для char, `Double`для double и т. д.:

### Пример

Создайте `ArrayList`для хранения чисел (добавьте элементы типа `Integer`):

```java
import java.util.ArrayList;

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> myNumbers = new ArrayList<Integer>();
    myNumbers.add(10);
    myNumbers.add(15);
    myNumbers.add(20);
    myNumbers.add(25);
    for (int i : myNumbers) {
      System.out.println(i);
    }
  }
}
```


---

## Сортировка ArrayList

Еще одним полезным классом в `java.util`пакете является `Collections`класс, включающий `sort()`метод сортировки списков по алфавиту или по номерам:

### Пример

Сортировка массива строк:

```java
import java.util.ArrayList;
import java.util.Collections;  // Import the Collections class

public class Main {
  public static void main(String[] args) {
    ArrayList<String> cars = new ArrayList<String>();
    cars.add("Volvo");
    cars.add("BMW");
    cars.add("Ford");
    cars.add("Mazda");
    Collections.sort(cars);  // Sort cars
    for (String i : cars) {
      System.out.println(i);
    }
  }
}
```

 

### Пример

Сортировка массива целых чисел:

```java
import java.util.ArrayList;
import java.util.Collections;  // Import the Collections class

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> myNumbers = new ArrayList<Integer>();
    myNumbers.add(33);
    myNumbers.add(15);
    myNumbers.add(20);
    myNumbers.add(34);
    myNumbers.add(8);
    myNumbers.add(12);

    Collections.sort(myNumbers);  // Sort myNumbers

    for (int i : myNumbers) {
      System.out.println(i);
    }
  }
}
```

---

