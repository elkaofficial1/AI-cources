В Java возможно наследование атрибутов и методов от одного класса к другому. Мы группируем "концепцию наследования" в две категории:

- **подкласс** (дочерний) — класс, который наследует от другого класса
- **суперкласс** (родительский) — класс, от которого наследуется

Для наследования от класса используйте `extends` ключевое слово.

В приведенном ниже примере класс `Car`(подкласс) наследует атрибуты и методы от `Vehicle`класса (суперкласса):

### Пример 
```java
class Vehicle {
  protected String brand = "Ford";        // Vehicle attribute
  public void honk() {                    // Vehicle method
    System.out.println("Tuut, tuut!");
  }
}

class Car extends Vehicle {
  private String modelName = "Mustang";    // Car attribute
  public static void main(String[] args) {

    // Create a myCar object
    Car myCar = new Car();

    // Call the honk() method (from the Vehicle class) on the myCar object
    myCar.honk();

    // Display the value of the brand attribute (from the Vehicle class) and the value of the modelName from the Car class
    System.out.println(myCar.brand + " " + myCar.modelName);
  }
}
 
```

 

Вы заметили `protected`модификатор в слове «Транспортное средство»?

Мы устанавливаем атрибут **марки** в **Vehicle** на `protected` [модификатор доступа](https://www.w3schools.com/java/java_modifiers.asp) . Если бы он был установлен на `private`, класс Car не смог бы получить к нему доступ.

#### Почему и когда следует использовать «наследование»?

- Это полезно для повторного использования кода: повторно используйте атрибуты и методы существующего класса при создании нового класса.

**Совет:** также ознакомьтесь со следующей главой « [Полиморфизм»](https://www.w3schools.com/java/java_polymorphism.asp) , в которой используются унаследованные методы для выполнения различных задач.

---

---

## Последнее ключевое слово

Если вы не хотите, чтобы другие классы наследовали от класса, используйте `final`ключевое слово:

Если вы попытаетесь получить доступ к `final`классу, Java выдаст ошибку:

```java
final class Vehicle {
  ...
}

class Car extends Vehicle {
  ...
}
```

Вывод будет примерно таким:

``` java
`Main.java:9: error: cannot inherit from final Vehicle   class Main extends Vehicle {                     ^   1 error)`

```
 