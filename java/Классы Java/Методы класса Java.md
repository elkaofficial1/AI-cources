## Методы класса Java

[Из главы «Методы Java»](https://www.w3schools.com/java/java_methods.asp) вы узнали , что методы объявляются внутри класса и используются для выполнения определенных действий:

### Пример 
Создайте метод с именем `myMethod()`в Main:

```java
public class Main {
  static void myMethod() {
    System.out.println("Hello World!");
  }
}
 
```

`myMethod()`печатает текст (действие) при вызове **.** Чтобы вызвать метод, напишите имя метода, за которым следуют две скобки **()** и точка с запятой **;**

### Пример

Внутри `main`звоните `myMethod()`:

```java
public class Main {
  static void myMethod() {
    System.out.println("Hello World!");
  }

  public static void main(String[] args) {
    myMethod();
  }
}

// Outputs "Hello World!"
 
```

---

## Статичный против публичного

Вы часто будете видеть программы Java, которые имеют либо `static`атрибуты, `public` либо методы.

В приведенном выше примере мы создали `static` метод, что означает, что к нему можно получить доступ без создания объекта класса, в отличие от `public`, к которому можно получить доступ только с помощью объектов:

### Пример

Пример, демонстрирующий различия между **методами**`static` и :`public`

```java
public class Main {
  // Static method
  static void myStaticMethod() {
    System.out.println("Static methods can be called without creating objects");
  }

  // Public method
  public void myPublicMethod() {
    System.out.println("Public methods must be called by creating objects");
  }

  // Main method
  public static void main(String[] args) {
    myStaticMethod(); // Call the static method
    // myPublicMethod(); This would compile an error

    Main myObj = new Main(); // Create an object of Main
    myObj.myPublicMethod(); // Call the public method on the object
  }
}
 
 
```


**Примечание:** более подробную информацию об этих ключевых словах (называемых модификаторами) вы найдете в главе [«Модификаторы Java»](https://www.w3schools.com/java/java_modifiers.asp) .

---

## Методы доступа с объектом

### Пример

Создайте объект Car с именем `myCar`. Вызовите методы `fullThrottle()`и `speed()` для `myCar`объекта и запустите программу:

```java
// Create a Main class
public class Main {
 
  // Create a fullThrottle() method
  public void fullThrottle() {
    System.out.println("The car is going as fast as it can!");
  }

  // Create a speed() method and add a parameter
  public void speed(int maxSpeed) {
    System.out.println("Max speed is: " + maxSpeed);
  }

  // Inside main, call the methods on the myCar object
  public static void main(String[] args) {
    Main myCar = new Main();   // Create a myCar object
    myCar.fullThrottle();      // Call the fullThrottle() method
    myCar.speed(200);          // Call the speed() method
  }
}

// The car is going as fast as it can!
// Max speed is: 200
```

### Пример объяснения

1) Мы создали пользовательский `Main`класс с `class`ключевым словом.

2) Мы создали методы `fullThrottle()`и `speed()` в `Main`классе.

3) `fullThrottle()`Метод и `speed()` метод выведут некоторый текст при вызове.

4) `speed()` Метод принимает `int`параметр, называемый `maxSpeed`- мы будем использовать его в **8)** .

5) Чтобы использовать `Main`класс и его методы, нам необходимо создать **объект** класса `Main`.

6) Затем перейдите к `main()`методу, который, как вы уже знаете, является встроенным методом Java, который запускает вашу программу (выполняется любой код внутри main).

7) Используя `new`ключевое слово, мы создали объект с именем `myCar`.

8) Затем мы вызываем методы `fullThrottle()`и `speed()` на `myCar`объекте и запускаем программу, используя имя объекта ( `myCar`), за которым следует точка ( `.`), а затем имя метода ( `fullThrottle();`и `speed(200);`). Обратите внимание, что мы добавляем `int`параметр **200** внутрь `speed()`метода.

### Помните это..

Точка ( `.`) используется для доступа к атрибутам и методам объекта.

Чтобы вызвать метод в Java, напишите имя метода, затем скобки **()** и точку с запятой ( `;`).

Класс должен иметь соответствующее имя файла ( `Main`и **Main.java** ).

---

---

## Использование нескольких классов

Как мы указали в [главе «Классы»](https://www.w3schools.com/java/java_classes.asp) , хорошей практикой является создание объекта класса и доступ к нему в другом классе.

Помните, что имя файла java должно совпадать с именем класса. В этом примере мы создали два файла в одном каталоге:

- Main.java
- Второй.java

#### Main.java

```java
public class Main {
  public void fullThrottle() {
    System.out.println("The car is going as fast as it can!");
  }

  public void speed(int maxSpeed) {
    System.out.println("Max speed is: " + maxSpeed);
  }
}
```

#### Второй.java

```java
class Second {
  public static void main(String[] args) {
    Main myCar = new Main();     // Create a myCar object
    myCar.fullThrottle();      // Call the fullThrottle() method
    myCar.speed(200);          // Call the speed() method
  }
}
```

После компиляции обоих файлов:

C:\Users\_Your Name_>javac Main.java  
C:\Users\_Your Name_>javac Second.java

Запустите файл Second.java:

C:\Users\_Your Name_>java Second

И вывод будет таким:

`The car is going as fast as it can!   Max speed is: 200`
