
## Цикл For-Each

Существует также цикл « **for-each** », который используется исключительно для перебора элементов массива [**(**](https://www.w3schools.com/java/java_arrays.asp) или других наборов данных):

### Синтаксис 

```java
for (type variableName : arrayName) {
  // code block to be executed
}
```

В следующем примере выводятся все элементы массива **cars** с использованием цикла « **for-each** »:

### Пример

```java
String[] cars = {"Volvo", "BMW", "Ford", "Mazda"};
for (String i : cars) {
  System.out.println(i);
}
```

 

> [!**Примечание:** ]
> Не волнуйтесь, если вы не понимаете пример выше. Вы узнаете больше о массивах в [главе Массивы Java](https://www.w3schools.com/java/java_arrays.asp) .

