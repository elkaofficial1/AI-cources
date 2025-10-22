## Приведение типов Java

Приведение типов — это процесс присвоения значения одного примитивного типа данных другому типу.

В Java существует два типа приведения типов:

- **Расширенное литье** (автоматически) — преобразование меньшего шрифта в больший размер шрифта  
    `byte`-> `short`-> `char`-> `int`-> `long`-> `float`->`double`  
      
    
- **Сужающее приведение** (вручную) — преобразование большего шрифта в меньший размер шрифта  
    `double`-> `float`-> `long`-> `int`-> `char`-> `short`->`byte`

---

## Расширяющееся литье

Расширяющее приведение выполняется автоматически при переходе от шрифта меньшего размера к шрифту большего размера:

### Пример 

```java
public class Main {
  public static void main(String[] args) {
    int myInt = 9;
    double myDouble = myInt; // Automatic casting: int to double

    System.out.println(myInt);      // Outputs 9
    System.out.println(myDouble);   // Outputs 9.0
  }
}
```

 

---

## Сужающееся литье

Сужающее приведение необходимо выполнить вручную, поместив тип в скобки `()` перед значением:

### Пример

```java
public class Main {
  public static void main(String[] args) {
    double myDouble = 9.78d;
    int myInt = (int) myDouble; // Manual casting: double to int

    System.out.println(myDouble);   // Outputs 9.78
    System.out.println(myInt);      // Outputs 9
  }
}
```

 

---

## Пример из реальной жизни

Вот реальный пример приведения типов, где мы создаем программу для расчета процента очков пользователя по отношению к максимальному счету в игре.

Мы используем приведение типов, чтобы гарантировать, что результатом будет значение **с плавающей точкой** , а не целое число:

### Пример

```java
// Set the maximum possible score in the game to 500
int maxScore = 500;

// The actual score of the user
int userScore = 423;

/* Calculate the percantage of the user's score in relation to the maximum available score.
Convert userScore to float to make sure that the division is accurate */
float percentage = (float) userScore / maxScore * 100.0f;

System.out.println("User's percentage is " + percentage);
```

 