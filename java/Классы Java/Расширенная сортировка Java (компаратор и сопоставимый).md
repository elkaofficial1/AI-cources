## Расширенная сортировка Java

В [главе «Сортировка списков»](https://www.w3schools.com/java/java_sort_list.asp) вы узнали, как сортировать списки по алфавиту и по номерам, но что делать, если в списке есть объекты?

Для сортировки объектов вам нужно указать правило, которое определяет, как должны сортироваться объекты. Например, если у вас есть список автомобилей, которые вы хотите отсортировать по году, правило может быть таким: автомобили с более ранним годом выпуска идут первыми.

Интерфейсы `Comparator`и `Comparable`позволяют указать, какое правило используется для сортировки объектов.

Возможность указать правило сортировки также позволяет изменить способ сортировки строк и чисел.

---

## Компараторы

Объект, реализующий `Comparator`интерфейс, называется компаратором.

Интерфейс `Comparator`позволяет создать класс с `compare()`методом, который сравнивает два объекта, чтобы решить, какой из них должен идти первым в списке.

Метод `compare()`должен возвращать число, которое:

- Отрицательное значение, если первый объект должен идти первым в списке.
- Положительно, если второй объект должен идти первым в списке.
- Ноль, если порядок не имеет значения.

Класс, реализующий `Comparator`интерфейс, может выглядеть примерно так:

```java
// Sort Car objects by year
class SortByYear implements Comparator {
  public int compare(Object obj1, Object obj2) {
    // Make sure that the objects are Car objects
    Car a = (Car) obj1;
    Car b = (Car) obj2;
    
    // Compare the objects
    if (a.year < b.year) return -1; // The first car has a smaller year
    if (a.year > b.year) return 1;  // The first car has a larger year
    return 0; // Both cars have the same year
  }
}
```

Чтобы использовать компаратор, передайте его в качестве аргумента в метод сортировки:

```java
// Use a comparator to sort the cars
Comparator myComparator = new SortByYear();
Collections.sort(myCars, myComparator);
```

Вот полный пример использования компаратора для сортировки списка автомобилей по году выпуска:

### Пример 
```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;

// Define a Car class
class Car {
  public String brand;
  public String model;
  public int year;
  
  public Car(String b, String m, int y) {
    brand = b;
    model = m;
    year = y;
  }
}

// Create a comparator
class SortByYear implements Comparator {
  public int compare(Object obj1, Object obj2) {
    // Make sure that the objects are Car objects
    Car a = (Car) obj1;
    Car b = (Car) obj2;
    
    // Compare the year of both objects
    if (a.year < b.year) return -1; // The first car has a smaller year
    if (a.year > b.year) return 1;  // The first car has a larger year
    return 0; // Both cars have the same year
  }
}

public class Main { 
  public static void main(String[] args) { 
    // Create a list of cars
    ArrayList<Car> myCars = new ArrayList<Car>();    
    myCars.add(new Car("BMW", "X5", 1999));
    myCars.add(new Car("Honda", "Accord", 2006));
    myCars.add(new Car("Ford", "Mustang", 1970));

    // Use a comparator to sort the cars
    Comparator myComparator = new SortByYear();
    Collections.sort(myCars, myComparator);

    // Display the cars
    for (Car c : myCars) {
      System.out.println(c.brand + " " + c.model + " " + c.year);
    }
  } 
}
```

 

### Использование лямбда-выражения

Чтобы сделать код короче, компаратор можно заменить лямбда-выражением, которое имеет те же аргументы и возвращаемое значение, что и метод `compare()`:

### Пример

Используйте лямбда-выражение в качестве компаратора:

```java
Collections.sort(myCars, (obj1, obj2) -> {
  Car a = (Car) obj1;
  Car b = (Car) obj2;
  if (a.year < b.year) return -1;
  if (a.year > b.year) return 1;
  return 0;
});
```

 

### Специальные правила сортировки

Компараторы также могут использоваться для создания специальных правил сортировки для строк и чисел. В этом примере мы используем компаратор для перечисления всех четных чисел перед нечетными:

### Пример

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;

class SortEvenFirst implements Comparator {
  public int compare(Object obj1, Object obj2) {
    // Make sure the objects are integers
    Integer a = (Integer)obj1;
    Integer b = (Integer)obj2;
    
    // Check each number to see if it is even
    // A number is even if the remainder when dividing by 2 is 0
    boolean aIsEven = (a % 2) == 0;
    boolean bIsEven = (b % 2) == 0;
    
    if (aIsEven == bIsEven) {
    
      // If both numbers are even or both are odd then use normal sorting rules
      if (a < b) return -1;
      if (a > b) return 1;
      return 0;
      
    } else {
    
      // If a is even then it goes first, otherwise b goes first
      if (aIsEven) {
      	return -1;
      } else {
        return 1;
      }
    }
  }
}

public class Main {
  public static void main(String[] args) {
    ArrayList<Integer> myNumbers = new ArrayList<Integer>();
    myNumbers.add(33);
    myNumbers.add(15);
    myNumbers.add(20);
    myNumbers.add(34);
    myNumbers.add(8);
    myNumbers.add(12);

    Comparator myComparator = new SortEvenFirst();
    Collections.sort(myNumbers, myComparator);

    for (int i : myNumbers) {
      System.out.println(i);
    }
  }
}
```

 

---

## Сравнимый интерфейс

Интерфейс `Comparable`позволяет объекту указывать собственное правило сортировки с помощью `compareTo()`метода.

Метод `compareTo()`принимает объект в качестве аргумента и сравнивает его с аргументом, чтобы решить, какой из них должен идти первым в списке.

Как и компаратор, `compareTo()`метод возвращает число, которое равно:

- Отрицательно, если сопоставимый объект должен идти первым в списке.
- Положительно, если другой объект должен идти первым в списке.
- Ноль, если порядок не имеет значения.

Многие собственные классы Java реализуют `Comparable`интерфейс, такие как `String`и `Integer`.

Вот почему для сортировки строк и чисел не требуется компаратор.

Объект, реализующий `Comparable`интерфейс, может выглядеть примерно так:

```java
class Car implements Comparable {
  public String brand;
  public String model;
  public int year;
  
  // Decide how this object compares to other objects
  public int compareTo(Object obj) {
  	Car other = (Car)obj;
    if(year < other.year) return -1; // This object is smaller than the other one
    if(year > other.year) return 1;  // This object is larger than the other one
    return 0; // Both objects are the same
  }
}
```

Вот тот же пример, что и раньше, но с использованием `Comparable`интерфейса вместо компаратора:

### Пример

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;

// Define a Car class which is comparable
class Car implements Comparable {
  public String brand;
  public String model;
  public int year;
  
  public Car(String b, String m, int y) {
    brand = b;
    model = m;
    year = y;
  }
  
  // Decide how this object compares to other objects
  public int compareTo(Object obj) {
  	Car other = (Car)obj;
    if(year < other.year) return -1; // This object is smaller than the other one
    if(year > other.year) return 1;  // This object is larger than the other one
    return 0; // Both objects are the same
  }
}

public class Main { 
  public static void main(String[] args) { 
    // Create a list of cars
    ArrayList<Car> myCars = new ArrayList<Car>();    
    myCars.add(new Car("BMW", "X5", 1999));
    myCars.add(new Car("Honda", "Accord", 2006));
    myCars.add(new Car("Ford", "Mustang", 1970));

    // Sort the cars
    Collections.sort(myCars);

    // Display the cars
    for (Car c : myCars) {
      System.out.println(c.brand + " " + c.model + " " + c.year);
    }
  } 
}
```
 
---

### Распространенный прием сортировки

Самый очевидный способ естественной сортировки двух чисел — это записать что-то вроде этого:

```java
if(a.year < b.year) return -1; // a is less than b
if(a.year > b.year) return 1; // a is greater than b
return 0; // a is equal to b
```

Но на самом деле это можно сделать всего одной строкой:

```java
return a.year - b.year;
```

Этот прием также можно использовать для простой сортировки в обратном порядке:

```java
return b.year - a.year;
```

---

## Компаратор против Сравнимого

Компаратор — это объект с одним методом, который используется для сравнения двух разных объектов.

Сопоставимый объект — это объект, который можно сравнить с другими объектами.

`Comparable`По возможности проще использовать интерфейс, но `Comparator`он более мощный, поскольку позволяет сортировать объекты любого типа, даже если вы не можете изменить их код.