Класс `Scanner`используется для получения пользовательского ввода и находится в `java.util`пакете.

Чтобы использовать `Scanner`класс, создайте объект класса и используйте любой из доступных методов, найденных в `Scanner`документации класса. В нашем примере мы будем использовать `nextLine()`метод, который используется для чтения строк:

### Пример 

```java
import java.util.Scanner;  // Import the Scanner class

class Main {
  public static void main(String[] args) {
    Scanner myObj = new Scanner(System.in);  // Create a Scanner object
    System.out.println("Enter username");

    String userName = myObj.nextLine();  // Read user input
    System.out.println("Username is: " + userName);  // Output user input
  }
}
```

---

## Типы входных данных

В примере выше мы использовали `nextLine()`метод, который используется для чтения строк. Чтобы прочитать другие типы, посмотрите на таблицу ниже:

|Method|Description|
|---|---|
|`nextBoolean()`|Reads a `boolean` value from the user|
|`nextByte()`|Reads a `byte` value from the user|
|`nextDouble()`|Reads a `double` value from the user|
|`nextFloat()`|Reads a `float` value from the user|
|`nextInt()`|Reads a `int` value from the user|
|`nextLine()`|Reads a `String` value from the user|
|`nextLong()`|Reads a `long` value from the user|
|`nextShort()`|Reads a `short` value from the user|

В приведенном ниже примере мы используем разные методы для чтения данных разных типов:

### Пример

```java
import java.util.Scanner;

class Main {
  public static void main(String[] args) {
    Scanner myObj = new Scanner(System.in);

    System.out.println("Enter name, age and salary:");

    // String input
    String name = myObj.nextLine();

    // Numerical input
    int age = myObj.nextInt();
    double salary = myObj.nextDouble();

    // Output input by user
    System.out.println("Name: " + name);
    System.out.println("Age: " + age);
    System.out.println("Salary: " + salary);
  }
}
```

 

> [!Примечание:]
> Если вы введете неправильные данные (например, текст в числовом поле), вы получите сообщение об исключении/об ошибке (например, «InputMismatchException»).
> 
> Подробнее об исключениях и способах обработки ошибок можно прочитать в [главе «Исключения»](https://www.w3schools.com/java/java_try_catch.asp) .

