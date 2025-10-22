## Перечисления

An `enum`— это особый «класс», представляющий собой группу **констант** (неизменяемых переменных, подобных `final`переменным).

Чтобы создать `enum`, используйте `enum`ключевое слово (вместо class или interface) и разделите константы запятой. Обратите внимание, что они должны быть в верхнем регистре:

### Пример

```java
enum Level {
  LOW,
  MEDIUM,
  HIGH
}
```

`enum`Доступ к константам можно получить с помощью **точечного** синтаксиса:

Level myVar = Level.MEDIUM;


**Enum** — это сокращение от «enumerations», что означает «специально перечисленные».

---

## Перечисление внутри класса

Вы также можете иметь `enum`внутри класса:

### Пример

```java
public class Main {
  enum Level {
    LOW,
    MEDIUM,
    HIGH
  }

  public static void main(String[] args) {
    Level myVar = Level.MEDIUM; 
    System.out.println(myVar);
  }
}
```

Результат будет следующим:

`MEDIUM`

---

## Перечисление в операторе Switch

Перечисления часто используются в `switch`операторах для проверки соответствующих значений:

### Пример

```java
enum Level {
  LOW,
  MEDIUM,
  HIGH
}

public class Main {
  public static void main(String[] args) {
    Level myVar = Level.MEDIUM;

    switch(myVar) {
      case LOW:
        System.out.println("Low level");
        break;
      case MEDIUM:
         System.out.println("Medium level");
        break;
      case HIGH:
        System.out.println("High level");
        break;
    }
  }
}
```

Результат будет следующим:

`Medium level`

---

---

## Цикл по перечислению

Тип enum имеет `values()`метод, который возвращает массив всех констант enum. Этот метод полезен, когда вы хотите выполнить цикл по константам enum:

### Пример

```java
for (Level myVar : Level.values()) {
  System.out.println(myVar);
}
```

Результат будет следующим:

`LOW   MEDIUM   HIGH`


> [!Разница между перечислениями и классами]
> An `enum`может, как и a `class`, иметь атрибуты и методы. Единственное отличие в том, что константы enum — это `public`, `static`и `final` (неизменяемые — не могут быть переопределены).
> 
> Его `enum`нельзя использовать для создания объектов, и он не может расширять другие классы (но может реализовывать интерфейсы).
> 
> #### Зачем и когда использовать перечисления?
> 
> Используйте перечисления, когда у вас есть значения, которые, как вы знаете, не изменятся, например, дни месяца, дни, цвета, колоды карт и т. д.