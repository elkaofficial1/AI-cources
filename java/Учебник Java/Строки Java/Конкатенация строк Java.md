## Конкатенация строк

Оператор `+`может быть использован между строками для их объединения. Это называется **конкатенацией** :

### Пример 

```java
String firstName = "John";
String lastName = "Doe";
System.out.println(firstName + " " + lastName);
```
 
Обратите внимание, что мы добавили пустой текст (" "), чтобы создать пробел между firstName и lastName при печати.

Вы также можете использовать этот `concat()`метод для объединения двух строк:

### Пример

```java
String firstName = "John ";
String lastName = "Doe";
System.out.println(firstName.concat(lastName));
```

 