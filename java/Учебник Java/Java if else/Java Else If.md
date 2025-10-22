## Оператор else if

Используйте `else if`оператор, чтобы указать новое условие, если первое условие — `false`.

### Синтаксис 

```java
if (condition1) {
  // block of code to be executed if condition1 is true
} else if (condition2) {
  // block of code to be executed if the condition1 is false and condition2 is true
} else {
  // block of code to be executed if the condition1 is false and condition2 is false
}
```

### Пример

```java
int time = 22;
if (time < 10) {
  System.out.println("Good morning.");
} else if (time < 18) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
// Outputs "Good evening."
 
```

 

#### Пример объяснения

В приведенном выше примере время (22) больше 10, поэтому **первое условие** — `false`. Следующее условие в операторе `else if`также — `false`, поэтому мы переходим к `else` условию, поскольку **условие1** и **условие2** — оба `false`— и выводим на экран «Добрый вечер».

Однако если бы время было 14, наша программа вывела бы «Добрый день».