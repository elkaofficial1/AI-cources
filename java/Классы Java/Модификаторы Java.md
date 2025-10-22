## Модификаторы

К настоящему моменту вы уже хорошо знакомы с `public`ключевым словом, которое встречается почти во всех наших примерах:

```java
public class Main
```

Ключевое `public`слово является **модификатором доступа** , то есть оно используется для установки уровня доступа для классов, атрибутов, методов и конструкторов.

Мы делим модификаторы на две группы:

- **Модификаторы доступа** — управляют уровнем доступа.
- **Модификаторы недоступа** — не контролируют уровень доступа, но предоставляют другие функции.

---

## Модификаторы доступа

Для **классов** можно использовать либо `public`значение _по умолчанию_ :

|Modifier|Description|Try it|
|---|---|---|
|`public`|The class is accessible by any other class|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_mod_public)|
|_default_|The class is only accessible by classes in the same package. This is used when you don't specify a modifier. You will learn more about packages in the [Packages chapter](https://www.w3schools.com/java/java_packages.asp)|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_mod_default)|

Для **атрибутов, методов и конструкторов** можно использовать один из следующих вариантов:

|Modifier|Description|Try it|
|---|---|---|
|`public`|The code is accessible for all classes|[Try it »](https://www.w3schools.com/java/tryjava_multi.asp?filename=demo_mod_public2&multi=demo_mod_public2_multi)|
|`private`|The code is only accessible within the declared class|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_access_mod)|
|_default_|The code is only accessible in the same package. This is used when you don't specify a modifier. You will learn more about packages in the [Packages chapter](https://www.w3schools.com/java/java_packages.asp)|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_mod_default2)|
|`protected`|The code is accessible in the same package and **subclasses**. You will learn more about subclasses and superclasses in the [Inheritance chapter](https://www.w3schools.com/java/java_inheritance.asp)|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_mod_protected)|

---

## Модификаторы недоступа

Для **классов** вы можете использовать либо , `final`либо `abstract`:

|Modifier|Description|Try it|
|---|---|---|
|`final`|The class cannot be inherited by other classes (You will learn more about inheritance in the [Inheritance chapter](https://www.w3schools.com/java/java_inheritance.asp))|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_inherit_final)|
|`abstract`|The class cannot be used to create objects (To access an abstract class, it must be inherited from another class. You will learn more about inheritance and abstraction in the [Inheritance](https://www.w3schools.com/java/java_inheritance.asp) and [Abstraction](https://www.w3schools.com/java/java_abstract.asp) chapters)|[Try it »](https://www.w3schools.com/java/tryjava_multi.asp?filename=demo_mod_abstract&multi=demo_mod_abstract_multi)|

Для **атрибутов и методов** можно использовать один из следующих вариантов:

|Modifier|Description|
|---|---|
|`final`|Attributes and methods cannot be overridden/modified|
|`static`|Attributes and methods belongs to the class, rather than an object|
|`abstract`|Can only be used in an abstract class, and can only be used on methods. The method does not have a body, for example **abstract void run();**. The body is provided by the subclass (inherited from). You will learn more about inheritance and abstraction in the [Inheritance](https://www.w3schools.com/java/java_inheritance.asp) and [Abstraction](https://www.w3schools.com/java/java_abstract.asp) chapters|
|`transient`|Attributes and methods are skipped when serializing the object containing them|
|`synchronized`|Methods can only be accessed by one thread at a time|
|`volatile`|The value of an attribute is not cached thread-locally, and is always read from the "main memory"|

---

---

## Финал

Если вам не нужна возможность переопределять существующие значения атрибутов, объявите атрибуты следующим образом `final`:

### Пример

```java
public class Main {
  final int x = 10;
  final double PI = 3.14;

  public static void main(String[] args) {
    Main myObj = new Main();
    myObj.x = 50; // will generate an error: cannot assign a value to a final variable
    myObj.PI = 25; // will generate an error: cannot assign a value to a final variable
    System.out.println(myObj.x);
  }
}
 
 
```

 
---

## Статичный

Метод `static`означает, что к нему можно получить доступ без создания объекта класса, в отличие от `public`:

### Пример

Пример, демонстрирующий различия между методами `static`и :`public`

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
  public static void main(String[ ] args) {
    myStaticMethod(); // Call the static method
    // myPublicMethod(); This would output an error

    Main myObj = new Main(); // Create an object of Main
    myObj.myPublicMethod(); // Call the public method
  }
}
 
 
```

[Попробуйте сами »](https://www.w3schools.com/java/tryjava.asp?filename=demo_class_method_static)

---

## Абстрактный

Метод `abstract`принадлежит классу `abstract`и не имеет тела. Тело предоставляется подклассом:

### Пример

```java
// Code from filename: Main.java
// abstract classabstract class Main {
  public String fname = "John";
  public int age = 24;
  public abstract void study(); // abstract method
}

// Subclass (inherit from Main)
class Student extends Main {
  public int graduationYear = 2018;
  public void study() { // the body of the abstract method is provided here
    System.out.println("Studying all day long");
  }
}
// End code from filename: Main.java

// Code from filename: Second.java
class Second {
  public static void main(String[] args) {
    // create an object of the Student class (which inherits attributes and methods from Main)
    Student myObj = new Student();

    System.out.println("Name: " + myObj.fname);
    System.out.println("Age: " + myObj.age);
    System.out.println("Graduation Year: " + myObj.graduationYear);
    myObj.study(); // call abstract method  }
}
```