## Java Switch Statements

Вместо того, чтобы писать **множество** `if..else` утверждений, вы можете использовать одно `switch`утверждение.

Оператор `switch`выбирает один из многих блоков кода для выполнения:

### Синтаксис 

```java
switch(expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}
```

Вот как это работает:

- Выражение `switch`вычисляется один раз.
- Значение выражения сравнивается со значениями каждого `case`.
- Если есть совпадение, выполняется соответствующий блок кода.
- Ключевые слова `break`и `default`являются необязательными и будут описаны далее в этой главе.

В приведенном ниже примере номер дня недели используется для расчета названия дня недели:

### Пример

```java
int day = 4;
switch (day) {
  case 1:
    System.out.println("Monday");
    break;
  case 2:
    System.out.println("Tuesday");
    break;
  case 3:
    System.out.println("Wednesday");
    break;
  case 4:
    System.out.println("Thursday");
    break;
  case 5:
    System.out.println("Friday");
    break;
  case 6:
    System.out.println("Saturday");
    break;
  case 7:
    System.out.println("Sunday");
    break;
}
// Outputs "Thursday" (day 4)
```

---

## Ключевое слово перерыва

Когда Java достигает `break` ключевого слова, он выходит из блока switch.

Это остановит выполнение дополнительного кода и тестирование случаев внутри блока.

Когда совпадение найдено и работа сделана, наступает время перерыва. Нет необходимости в дополнительных испытаниях.

Break может сэкономить много времени выполнения, поскольку он «игнорирует» выполнение всего остального кода в блоке switch.

---

---

## Ключевое слово по умолчанию

Ключевое `default`слово указывает код, который будет запущен, если регистр не совпадает:

### Пример

```java
int day = 4;
switch (day) {
  case 6:
    System.out.println("Today is Saturday");
    break;
  case 7:
    System.out.println("Today is Sunday");
    break;
  default:
    System.out.println("Looking forward to the Weekend");
}
// Outputs "Looking forward to the Weekend"
 
```

Обратите внимание: если `default`оператор используется в качестве последнего оператора в блоке switch, то прерывать его не нужно.