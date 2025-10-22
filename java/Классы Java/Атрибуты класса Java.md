## Атрибуты класса Java

В предыдущей главе мы использовали термин «переменная» для `x`примера (как показано ниже). На самом деле это **атрибут** класса. Или можно сказать, что атрибуты класса — это переменные внутри класса:

### Пример

Создайте класс с именем " `Main`" и двумя атрибутами: `x`и `y`:

```java
public class Main {
  int x = 5;
  int y = 3;
}
```

Другой термин для атрибутов класса — **поля** .

---

## Доступ к атрибутам

Доступ к атрибутам можно получить, создав объект класса и используя точечный синтаксис ( `.`):

Следующий пример создаст объект класса `Main`с именем `myObj`. Мы используем `x` атрибут объекта, чтобы вывести его значение:

### Пример

Создайте объект с именем " `myObj`" и выведите его значение `x`:

```java
public class Main {
  int x = 5;

  public static void main(String[] args) {
    Main myObj = new Main();
    System.out.println(myObj.x);
  }
}
 
 
```

 

---

## Изменить атрибуты

Вы также можете изменить значения атрибутов:

### Пример

Установите значение `x`40:

```java
public class Main {
  int x;

  public static void main(String[] args) {
    Main myObj = new Main();
    myObj.x = 40;
    System.out.println(myObj.x);
  }
}
 
```


Или переопределите существующие значения:

### Пример

Измените значение `x`на 25:

```java
public class Main {
  int x = 10;

  public static void main(String[] args) {
    Main myObj = new Main();
    myObj.x = 25; // x is now 25
    System.out.println(myObj.x);
  }
}
 
```

Если вы не хотите иметь возможность переопределять существующие значения, объявите атрибут следующим образом `final`:

### Пример

```java
public class Main {
  final int x = 10;

  public static void main(String[] args) {
    Main myObj = new Main();
    myObj.x = 25; // will generate an error: cannot assign a value to a final variable
    System.out.println(myObj.x);
  }
}
 
```


Ключевое `final`слово полезно, когда вы хотите, чтобы переменная всегда хранила одно и то же значение, например ПИ (3,14159...).

Ключевое `final`слово называется «модификатор». Подробнее о них вы узнаете в [главе «Модификаторы Java»](https://www.w3schools.com/java/java_modifiers.asp) .

---

---

## Несколько объектов

Если вы создаете несколько объектов одного класса, вы можете изменить значения атрибутов в одном объекте, не влияя на значения атрибутов в другом:

### Пример

Измените значение `x`на 25 в `myObj2`и оставьте `x`без `myObj1`изменений:

```java
public class Main {
  int x = 5;

  public static void main(String[] args) {
    Main myObj1 = new Main();  // Object 1
    Main myObj2 = new Main();  // Object 2
    myObj2.x = 25;
    System.out.println(myObj1.x);  // Outputs 5
    System.out.println(myObj2.x);  // Outputs 25
  }
}
```

---

## Множественные атрибуты

Вы можете указать столько атрибутов, сколько захотите:

### Пример

```java
public class Main {
  String fname = "John";
  String lname = "Doe";
  int age = 24;

  public static void main(String[] args) {
    Main myObj = new Main();
    System.out.println("Name: " + myObj.fname + " " + myObj.lname);
    System.out.println("Age: " + myObj.age);
  }
}
```