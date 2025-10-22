## Даты Явы

В Java нет встроенного класса Date, но мы можем импортировать пакет `java.time` для работы с API даты и времени. Пакет включает в себя множество классов даты и времени. Например:

|Class|Description|
|---|---|
|`LocalDate`|Represents a date (year, month, day (yyyy-MM-dd))|
|`LocalTime`|Represents a time (hour, minute, second and nanoseconds (HH-mm-ss-ns))|
|`LocalDateTime`|Represents both a date and a time (yyyy-MM-dd-HH-mm-ss-ns)|
|`DateTimeFormatter`|Formatter for displaying and parsing date-time objects|

Если вы не знаете, что такое пакет, прочитайте наше [руководство по пакетам Java](https://www.w3schools.com/java/java_packages.asp) .

---

## Показать текущую дату

Чтобы отобразить текущую дату, импортируйте `java.time.LocalDate`класс и используйте его `now()`метод:

### Пример 
```java
import java.time.LocalDate; // import the LocalDate class

public class Main {
  public static void main(String[] args) {
    LocalDate myObj = LocalDate.now(); // Create a date object
    System.out.println(myObj); // Display the current date
  }
}
```

Результат будет следующим:

`2024-09-09`
 
---

## Отображение текущего времени

Чтобы отобразить текущее время (часы, минуты, секунды и наносекунды), импортируйте класс `java.time.LocalTime`и используйте его `now()`метод:

### Пример

```java
import java.time.LocalTime; // import the LocalTime class

public class Main {
  public static void main(String[] args) {
    LocalTime myObj = LocalTime.now();
    System.out.println(myObj);
  }
}
```

В этом примере отображается локальное время сервера, которое может отличаться от вашего местного времени:

`8:13:30.953440`
 
---

## Отображение текущей даты и времени

Чтобы отобразить текущую дату и время, импортируйте `java.time.LocalDateTime`класс и используйте его `now()`метод:

### Пример

```java
import java.time.LocalDateTime; // import the LocalDateTime class

public class Main {
  public static void main(String[] args) {
    LocalDateTime myObj = LocalDateTime.now();
    System.out.println(myObj);
  }
}
```

Вывод будет примерно таким:

`2024-09-09T08:13:30.954396`


---

## Форматирование даты и времени

В приведенном выше примере "T" используется для отделения даты от времени. Вы можете использовать класс `DateTimeFormatter`с `ofPattern()`методом в том же пакете для форматирования или анализа объектов даты и времени. Следующий пример удалит и "T", и наносекунды из даты и времени:

### Пример

```java
import java.time.LocalDateTime; // Import the LocalDateTime class
import java.time.format.DateTimeFormatter; // Import the DateTimeFormatter class

public class Main {
  public static void main(String[] args) {
    LocalDateTime myDateObj = LocalDateTime.now();
    System.out.println("Before formatting: " + myDateObj);
    DateTimeFormatter myFormatObj = DateTimeFormatter.ofPattern("dd-MM-yyyy HH:mm:ss");

    String formattedDate = myDateObj.format(myFormatObj);
    System.out.println("After formatting: " + formattedDate);
  }
}
```

Результат будет следующим:

`Before Formatting: 2024-09-09T08:13:30.954153   After Formatting: 09-09-2024 08:13:30`

Метод `ofPattern()`принимает все виды значений, если вы хотите отобразить дату и время в другом формате. Например:

|Value|Example|Tryit|
|---|---|---|
|_yyyy-MM-dd_|"1988-09-29"|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_date_format)|
|_dd/MM/yyyy_|"29/09/1988"|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_date_formatter1)|
|_dd-MMM-yyyy_|"29-Sep-1988"|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_date_formatter2)|
|_E, MMM dd yyyy_|"Thu, Sep 29 1988"|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_date_formatter3)|