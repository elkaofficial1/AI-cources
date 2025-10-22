## Отображение переменных

Этот `println()`метод часто используется для отображения переменных.

Чтобы объединить текст и переменную, используйте `+`символ:

### Пример
```java
String name = "John";
System.out.println("Hello " + name);
```

---

Вы также можете использовать этот `+`символ для добавления переменной к другой переменной:

### Пример

```java
String firstName = "John ";
String lastName = "Doe";
String fullName = firstName + lastName;
System.out.println(fullName);
```

 

Для числовых значений `+`символ работает как математический [оператор](https://www.w3schools.com/java/java_operators.asp) (обратите внимание, что здесь мы используем `int`(целочисленные) переменные):

### Пример

```java
int x = 5;
int y = 6;
System.out.println(x + y); // Print the value of x + y
```
