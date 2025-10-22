## Интерфейсы

Другой способ достижения [абстракции](https://www.w3schools.com/java/java_abstract.asp) в Java — использование интерфейсов.

An `interface`— это полностью « **абстрактный класс** », который используется для группировки связанных методов с пустыми телами:

### Пример 

```java
// interface
interface Animal {
  public void animalSound(); // interface method (does not have a body)
  public void run(); // interface method (does not have a body)
}
 
```

Чтобы получить доступ к методам интерфейса, интерфейс должен быть "реализован" (вроде как унаследован) другим классом с `implements` ключевым словом (вместо `extends`). Тело метода интерфейса предоставляется классом "implement":

### Пример

```java
// Interface
interface Animal {
  public void animalSound(); // interface method (does not have a body)
  public void sleep(); // interface method (does not have a body)
}

// Pig "implements" the Animal interface
class Pig implements Animal {
  public void animalSound() {
    // The body of animalSound() is provided here
    System.out.println("The pig says: wee wee");
  }
  public void sleep() {
    // The body of sleep() is provided here
    System.out.println("Zzz");
  }
}

class Main {
  public static void main(String[] args) {
    Pig myPig = new Pig();  // Create a Pig object
    myPig.animalSound();
    myPig.sleep();
  }
}


```

> [!Примечания по интерфейсам:]
> - Как и **абстрактные классы** , интерфейсы **не могут** использоваться для создания объектов (в приведенном выше примере невозможно создать объект «Animal» в MyMainClass).
> - Интерфейсные методы не имеют тела — тело предоставляется классом «implement».
> - При реализации интерфейса необходимо переопределить все его методы.
> - Методы интерфейса по умолчанию `abstract`и `public`
> - Атрибуты интерфейса по умолчанию `public`, `static`и`final`
> - Интерфейс не может содержать конструктор (так как его нельзя использовать для создания объектов)
> 
> #### Зачем и когда использовать интерфейсы?
> 
> 1) Для обеспечения безопасности — скройте определенные детали и покажите только важные детали объекта (интерфейса).
> 
> 2) Java не поддерживает «множественное наследование» (класс может наследовать только от одного суперкласса). Однако этого можно добиться с помощью интерфейсов, поскольку класс может **реализовывать** несколько интерфейсов. **Примечание:** чтобы реализовать несколько интерфейсов, разделите их запятой (см. пример ниже).
> 

---
## Несколько интерфейсов

Чтобы реализовать несколько интерфейсов, разделите их запятой:

### Пример

```java
interface FirstInterface {
  public void myMethod(); // interface method
}

interface SecondInterface {
  public void myOtherMethod(); // interface method
}

class DemoClass implements FirstInterface, SecondInterface {
  public void myMethod() {
    System.out.println("Some text..");
  }
  public void myOtherMethod() {
    System.out.println("Some other text...");
  }
}

class Main {
  public static void main(String[] args) {
    DemoClass myObj = new DemoClass();
    myObj.myMethod();
    myObj.myOtherMethod();
  }
}
```