## Параметры и аргументы

Информация может быть передана методам в качестве параметра. Параметры действуют как переменные внутри метода.

Параметры указываются после имени метода, внутри скобок. Вы можете добавить столько параметров, сколько захотите, просто разделяя их запятой.

В следующем примере есть метод, который принимает в качестве параметра `String`вызываемый **fname** . Когда метод вызывается, мы передаем имя, которое используется внутри метода для вывода полного имени:

### Пример 

```java
public class Main {
  static void myMethod(String fname) {
    System.out.println(fname + " Refsnes");
  }

  public static void main(String[] args) {
    myMethod("Liam");
    myMethod("Jenny");
    myMethod("Anja");
  }
}
// Liam Refsnes
// Jenny Refsnes
// Anja Refsnes
 
 
 
 
```

 

Когда **параметр** передается в метод, он называется **аргументом** . Таким образом, из примера выше: `fname`является **параметром** , тогда `Liam`как `Jenny`и `Anja`являются **аргументами** .

---

## Несколько параметров

Вы можете иметь столько параметров, сколько захотите:

### Пример

```java
public class Main {
  static void myMethod(String fname, int age) {
    System.out.println(fname + " is " + age);
  }

  public static void main(String[] args) {
    myMethod("Liam", 5);
    myMethod("Jenny", 8);
    myMethod("Anja", 31);
  }
}

// Liam is 5
// Jenny is 8
// Anja is 31 
```

 
Обратите внимание, что при работе с несколькими параметрами вызов метода должен иметь столько же аргументов, сколько имеется параметров, и аргументы должны передаваться в том же порядке.

---

## Метод с If...Else

`if...else`Внутри методов принято использовать операторы:

### Пример

```java
public class Main {

  // Create a checkAge() method with an integer variable called age
  static void checkAge(int age) {

    // If age is less than 18, print "access denied"
    if (age < 18) {
      System.out.println("Access denied - You are not old enough!");

    // If age is greater than, or equal to, 18, print "access granted"
    } else {
      System.out.println("Access granted - You are old enough!");
    }

  }

  public static void main(String[] args) {
    checkAge(20); // Call the checkAge method and pass along an age of 20
  }
}

// Outputs "Access granted - You are old enough!"
```