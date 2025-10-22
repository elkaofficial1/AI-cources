## Конструкторы Java

Конструктор в Java — это **специальный метод** , который используется для инициализации объектов. Конструктор вызывается при создании объекта класса. Его можно использовать для установки начальных значений атрибутов объекта:

### Пример 
Создайте конструктор:

```java
// Create a Main class
public class Main {
  int x;  // Create a class attribute

  // Create a class constructor for the Main class
  public Main() {
    x = 5;  // Set the initial value for the class attribute x
  }

  public static void main(String[] args) {
    Main myObj = new Main(); // Create an object of class Main (This will call the constructor)
    System.out.println(myObj.x); // Print the value of x
  }
}

// Outputs 5
 
```

 
Обратите внимание, что имя конструктора должно **совпадать с именем класса** и не может иметь **возвращаемый тип** (например `void`, ).

Также обратите внимание, что конструктор вызывается при создании объекта.

Все классы имеют конструкторы по умолчанию: если вы не создаете конструктор класса самостоятельно, Java создает его за вас. Однако тогда вы не сможете задать начальные значения для атрибутов объекта.

---

---

## Параметры конструктора

Конструкторы также могут принимать параметры, которые используются для инициализации атрибутов.

Следующий пример добавляет `int y`параметр в конструктор. Внутри конструктора мы устанавливаем x в y (x=y). Когда мы вызываем конструктор, мы передаем параметр в конструктор (5), который установит значение x в 5:

### Пример

```java
public class Main {
  int x;

  public Main(int y) {
    x = y;
  }

  public static void main(String[] args) {
    Main myObj = new Main(5);
    System.out.println(myObj.x);
  }
}

// Outputs 5
 
```

 
Вы можете иметь столько параметров, сколько захотите:

### Пример

```java
public class Main {
  int modelYear;
  String modelName;

  public Main(int year, String name) {
    modelYear = year;
    modelName = name;
  }

  public static void main(String[] args) {
    Main myCar = new Main(1969, "Mustang");
    System.out.println(myCar.modelYear + " " + myCar.modelName);
  }
}

// Outputs 1969 Mustang
```