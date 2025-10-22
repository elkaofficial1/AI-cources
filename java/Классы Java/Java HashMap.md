## Java HashMap

В этой [`ArrayList`](https://www.w3schools.com/java/java_arraylist.asp)главе вы узнали, что массивы хранят элементы в виде упорядоченной коллекции, и доступ к ним осуществляется с помощью индексного номера ( `int`типа). `HashMap`Однако массивы хранят элементы в парах « **ключ** / **значение** », и доступ к ним осуществляется с помощью индекса другого типа (например, a `String`).

Один объект используется как ключ (индекс) к другому объекту (значению). Он может хранить разные типы: `String`ключи и `Integer`значения, или один и тот же тип, например: `String`ключи и `String`значения:

### Пример

Создайте `HashMap`объект с именем **capitalCities** , который будет хранить `String` **ключи** и `String` **значения** :

```java
import java.util.HashMap; // import the HashMap class

HashMap<String, String> capitalCities = new HashMap<String, String>();
```

---

## Добавить элементы

Класс `HashMap`имеет много полезных методов. Например, чтобы добавить в него элементы, используйте метод `put()`:

### Пример

```java
// Import the HashMap class
import java.util.HashMap;

public class Main {
  public static void main(String[] args) {
    // Create a HashMap object called capitalCities
    HashMap<String, String> capitalCities = new HashMap<String, String>();

    // Add keys and values (Country, City)
    capitalCities.put("England", "London");
    capitalCities.put("Germany", "Berlin");
    capitalCities.put("Norway", "Oslo");
    capitalCities.put("USA", "Washington DC");
    System.out.println(capitalCities);
  }
}
```

---

## Доступ к элементу

Чтобы получить доступ к значению в `HashMap`, используйте `get()`метод и обратитесь к его ключу:

### Пример

```java
capitalCities.get("England");
```

---

## Удалить элемент

Чтобы удалить элемент, используйте метод `remove()`и обратитесь к ключу:

### Пример

```java
capitalCities.remove("England");
```


Чтобы удалить все элементы, используйте `clear()`метод:

### Пример

```java
capitalCities.clear();
```


---

---

## Размер HashMap

Чтобы узнать количество предметов, используйте `size()`метод:

### Пример

```java
capitalCities.size();
```

---

## Цикл по HashMap

Перебираем элементы a `HashMap`с помощью цикла **for-each** .

**Примечание:** Используйте `keySet()`метод , если вам нужны только ключи, и метод , `values()`если вам нужны только значения:

### Пример

```java
// Print keys
for (String i : capitalCities.keySet()) {
  System.out.println(i);
}
```

### Пример

```java
// Print values
for (String i : capitalCities.values()) {
  System.out.println(i);
}
```

### Пример

```java
// Print keys and values
for (String i : capitalCities.keySet()) {
  System.out.println("key: " + i + " value: " + capitalCities.get(i));
}
```

---

## Другие типы

Ключи и значения в HashMap на самом деле являются объектами. В приведенных выше примерах мы использовали объекты типа "String". Помните, что String в Java является объектом (а не примитивным типом). Чтобы использовать другие типы, такие как int, необходимо указать эквивалентный [класс-оболочку](https://www.w3schools.com/java/java_wrapper_classes.asp) : `Integer`. Для других примитивных типов используйте: `Boolean`для boolean, `Character`для char, `Double`для double и т. д.:

### Пример

Создайте `HashMap`объект с именем **people** , который будет хранить `String` **ключи** и `Integer` **значения** :

```java
// Import the HashMap class
import java.util.HashMap;

public class Main {
  public static void main(String[] args) {

    // Create a HashMap object called people
    HashMap<String, Integer> people = new HashMap<String, Integer>();

    // Add keys and values (Name, Age)
    people.put("John", 32);
    people.put("Steve", 30);
    people.put("Angie", 33);

    for (String i : people.keySet()) {
      System.out.println("key: " + i + " value: " + people.get(i));
    }
  }
}
```


---

