## Строки Java
Строки используются для хранения текста.

Переменная `String`содержит набор символов, заключенных в двойные кавычки:

### Пример

Создайте переменную типа `String`и присвойте ей значение:

```java
String greeting = "Hello";
```

 

---

## Длина строки

Строка в Java на самом деле является объектом, содержащим методы, которые могут выполнять определенные операции со строками. Например, длину строки можно узнать с помощью метода `length()`:

### Пример

```java
String txt = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
System.out.println("The length of the txt string is: " + txt.length());
```
 
---

## Больше методов работы со строками

Доступно множество строковых методов, например `toUpperCase()`и `toLowerCase()`:

### Пример

```java
String txt = "Hello World";
System.out.println(txt.toUpperCase());   // Outputs "HELLO WORLD"
System.out.println(txt.toLowerCase());   // Outputs "hello world"
```
 
---

## Поиск символа в строке

Метод `indexOf()`возвращает **индекс** (позицию) первого вхождения указанного текста в строку (включая пробелы):

### Пример

```java
String txt = "Please locate where 'locate' occurs!";
System.out.println(txt.indexOf("locate")); // Outputs 7
```
 
Java считает позиции с нуля.  
0 — первая позиция в строке, 1 — вторая, 2 — третья...

---

## Полный справочник строк

Полную справку по методам String можно найти в нашем [Справочнике по методам String в Java](https://www.w3schools.com/java/java_ref_string.asp) .

Справочник содержит описания и примеры всех строковых методов.