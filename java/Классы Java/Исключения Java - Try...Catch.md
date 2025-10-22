## Исключения Java

При выполнении кода Java могут возникать различные ошибки: ошибки кодирования, допущенные программистом, ошибки, вызванные неправильным вводом, или другие непредвиденные вещи.

При возникновении ошибки Java обычно останавливается и генерирует сообщение об ошибке. Технический термин для этого: Java выдает исключение **(** выдает ошибку).

---

## Java попытка и поймать

Оператор `try`позволяет определить блок кода, который будет проверяться на наличие ошибок во время его выполнения.

Оператор `catch`позволяет определить блок кода, который будет выполнен, если в блоке try возникнет ошибка.

Ключевые слова `try`и `catch`идут парами:

### Синтаксис 

```java
try {
  //  Block of code to try
}
catch(Exception e) {
  //  Block of code to handle errors
}
```

Рассмотрим следующий пример:

Это приведет к ошибке, поскольку **myNumbers[10]** не существует.

```java
public class Main {
  public static void main(String[ ] args) {
    int[] myNumbers = {1, 2, 3};
    System.out.println(myNumbers[10]); // error!
  }
}
```

Вывод будет примерно таким:

`Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: 10           at Main.main(Main.java:4)`

**Примечание:** `ArrayIndexOutOfBoundsException` возникает при попытке доступа к несуществующему индексному номеру.
 
Если возникает ошибка, мы можем использовать `try...catch`ее для перехвата и выполнения кода для ее обработки:

### Пример

```java
public class Main {
  public static void main(String[ ] args) {
    try {
      int[] myNumbers = {1, 2, 3};
      System.out.println(myNumbers[10]);
    } catch (Exception e) {
      System.out.println("Something went wrong.");
    }
  }
}
 
 
```

Результат будет следующим:

`Something went wrong.`

 

---

## Окончательно

Оператор `finally`позволяет выполнить код после `try...catch`, независимо от результата:

### Пример

```java
public class Main {
  public static void main(String[] args) {
    try {
      int[] myNumbers = {1, 2, 3};
      System.out.println(myNumbers[10]);
    } catch (Exception e) {
      System.out.println("Something went wrong.");
    } finally {
      System.out.println("The 'try catch' is finished.");
    }
  }
}
 
```

Результат будет следующим:

`Something went wrong.   The 'try catch' is finished.`

 

---

---

## Ключевое слово throw

Оператор `throw`позволяет создать пользовательскую ошибку.

Оператор `throw`используется вместе с **типом исключения** . В Java доступно множество типов исключений: `ArithmeticException`, `FileNotFoundException`, `ArrayIndexOutOfBoundsException`, `SecurityException`, и т. д.:

### Пример

Выдать исключение, если **возраст** меньше 18 (вывести «Доступ запрещен»). Если возраст 18 или больше, вывести «Доступ предоставлен»:

```java
public class Main {
  static void checkAge(int age) {
    if (age < 18) {
      throw new ArithmeticException("Access denied - You must be at least 18 years old.");
    }
    else {
      System.out.println("Access granted - You are old enough!");
    }
  }

  public static void main(String[] args) {
    checkAge(15); // Set age to 15 (which is below 18...)
  }
}
 
```

Результат будет следующим:

`Exception in thread "main" java.lang.ArithmeticException: Access denied - You must be at least 18 years old.           at Main.checkAge(Main.java:4)           at Main.main(Main.java:12)`

 
Если бы вам было 20 **лет** , вы бы **не** получили исключения:

### Пример

```java
checkAge(20);
```

Результат будет следующим:

`Access granted - You are old enough!`