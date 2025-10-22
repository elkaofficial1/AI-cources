## Строки - Специальные символы

Поскольку строки должны быть записаны в кавычках, Java неправильно поймет эту строку и выдаст ошибку:

```java
String txt = "We are the so-called "Vikings" from the north.";
```

Решением для изобежания этой проблемы является использование **символа экранирования обратной косой черты** .

Экранирующий символ обратной косой черты ( `\`) преобразует специальные символы в строковые символы:

|Escape character|Result|Description|
|---|---|---|
|\'|'|Single quote|
|\"|"|Double quote|
|\\|\|Backslash|

Последовательность `\"`  вставляет двойную кавычку в строку:

### Пример 

```java
String txt = "We are the so-called \"Vikings\" from the north.";
```
 
Последовательность `\'`  вставляет одинарную кавычку в строку:

### Пример

```java
String txt = "It\'s alright.";
```
 
Последовательность `\\`  вставляет один обратный слеш в строку:

### Пример

```java
String txt = "The character \\ is called backslash.";
```
 
Другие распространенные escape-последовательности, допустимые в Java:

|Code|Result|Try it|
|---|---|---|
|\n|New Line|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_strings_newline)|
|\r|Carriage Return|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_strings_r)|
|\t|Tab|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_strings_tab)|
|\b|Backspace|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_strings_b)|
|\f|Form Feed|
