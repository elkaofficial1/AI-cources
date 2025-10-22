## Сортировка списка Java

В предыдущих главах вы узнали, как использовать два популярных списка в Java: [`ArrayList`](https://www.w3schools.com/java/java_arraylist.asp)и [`LinkedList`](https://www.w3schools.com/java/java_linkedlist.asp), которые находятся в `java.util`пакете.

Еще одним полезным классом в `java.util`пакете является `Collections`класс, включающий `sort()`метод сортировки списков по алфавиту или по номерам.

---

## Сортировка ArrayList

Сортировать ArrayList строк в алфавитном порядке по возрастанию:

### Пример 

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

 

Сортировать ArrayList целых чисел по возрастанию:

### Пример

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

## Изменить порядок

Вы также можете отсортировать список в обратном порядке, используя метод `reverseOrder()` .

В следующем примере мы сортируем ArrayList строк в алфавитном порядке в обратном/убывающем порядке:

### Пример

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

    Collections.sort(cars, Collections.reverseOrder()); // Sort myNumbers

    for (String i : cars) {
      System.out.println(i);
    }
  }
}
 
```
Сортировать ArrayList целых чисел по номерам в обратном/убывающем порядке:

### Пример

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

    Collections.sort(myNumbers, Collections.reverseOrder()); // Sort myNumbers

    for (int i : myNumbers) {
      System.out.println(i);
    }
  }
}
```