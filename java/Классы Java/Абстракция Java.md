l## Абстрактные классы и методы

**Абстракция** данных — это процесс сокрытия определенных деталей и отображения только необходимой информации для пользователя.  
Абстракция может быть достигнута либо с помощью **абстрактных классов** , либо с [**помощью интерфейсов**](https://www.w3schools.com/java/java_interface.asp) (о которых вы узнаете больше в следующей главе).

Ключевое `abstract`слово является модификатором отсутствия доступа, используемым для классов и методов:

- **Абстрактный класс:** ограниченный класс, который нельзя использовать для создания объектов (чтобы получить к нему доступ, он должен быть унаследован от другого класса).
  
- **Абстрактный метод:** может использоваться только в абстрактном классе и не имеет тела. Тело предоставляется подклассом (унаследовано от).

Абстрактный класс может иметь как абстрактные, так и обычные методы:

```java
abstract class Animal {
  public abstract void animalSound();
  public void sleep() {
    System.out.println("Zzz");
  }
}
 
 
```

Из приведенного выше примера следует, что создать объект класса Animal невозможно:

```java
Animal myObj = new Animal(); // will generate an error
```

Чтобы получить доступ к абстрактному классу, он должен быть унаследован от другого класса. Давайте преобразуем класс Animal, который мы использовали в главе [Полиморфизм](https://www.w3schools.com/java/java_polymorphism.asp) , в абстрактный класс:

Помните, из [главы «Наследование»](https://www.w3schools.com/java/java_inheritance.asp) мы используем `extends`ключевое слово для наследования от класса.

### Пример 
```java
// Abstract class
abstract class Animal {
  // Abstract method (does not have a body)
  public abstract void animalSound();
  // Regular method
  public void sleep() {
    System.out.println("Zzz");
  }
}

// Subclass (inherit from Animal)
class Pig extends Animal {
  public void animalSound() {
    // The body of animalSound() is provided here
    System.out.println("The pig says: wee wee");
  }
}

class Main {
  public static void main(String[] args) {
    Pig myPig = new Pig(); // Create a Pig object
    myPig.animalSound();
    myPig.sleep();
  }
}
```