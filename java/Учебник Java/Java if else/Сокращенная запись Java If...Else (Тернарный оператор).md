## Сокращенная запись if...else

Существует также сокращенная запись [if else](https://www.w3schools.com/java/java_conditions.asp) , которая известна как **тернарный оператор,** поскольку состоит из трех операндов.

Его можно использовать для замены нескольких строк кода одной строкой, и чаще всего он используется для замены простых операторов if else:

### Синтаксис 

_```java
variable = (condition) ? expressionTrue :  expressionFalse;
```_

Вместо того, чтобы писать:

### Пример

```java
int time = 20;
if (time < 18) {
  System.out.println("Good day.");
} else {
  System.out.println("Good evening.");
}
```

 

Вы можете просто написать:

### Пример

```java
int time = 20;
String result = (time < 18) ? "Good day." : "Good evening.";
System.out.println(result);
```

 