Используйте `else`оператор, чтобы указать блок кода, который будет выполнен, если условие равно `false`.

### Синтаксис 
```java
if (condition) {
  // block of code to be executed if the condition is true
} else {
  // block of code to be executed if the condition is false
}
```

### Пример

```java
int time = 20;
if (time < 18) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
// Outputs "Good evening."
 
```

 
#### Пример объяснения

В приведенном выше примере время (20) больше 18, поэтому условие `false`. Из-за этого переходим к `else`условию и выводим на экран "Добрый вечер". Если бы время было меньше 18, программа вывела бы "Добрый день".

---