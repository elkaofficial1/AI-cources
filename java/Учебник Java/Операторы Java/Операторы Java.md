Операторы используются для выполнения операций над переменными и значениями.

В приведенном ниже примере мы используем `+` **оператор** для сложения двух значений:

### Пример

```java
int x = 100 + 50;
```

[Попробуйте сами »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper)

Хотя `+`оператор часто используется для сложения двух значений, как в примере выше, его также можно использовать для сложения переменной и значения или переменной и другой переменной:

### Пример

```java
int sum1 = 100 + 50;        // 150 (100 + 50)
int sum2 = sum1 + 250;      // 400 (150 + 250)
int sum3 = sum2 + sum2;     // 800 (400 + 400)
```

Java делит операторы на следующие группы:

- Арифметические операторы
- Операторы присваивания
- Операторы сравнения
- Логические операторы
- Побитовые операторы

---

## Арифметические операторы

Арифметические операторы используются для выполнения обычных математических операций.

|Operator|Name|Description|Example|Try it|
|---|---|---|---|---|
|+|Addition|Adds together two values|x + y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_add)|
|-|Subtraction|Subtracts one value from another|x - y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_sub)|
|*|Multiplication|Multiplies two values|x * y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_mult)|
|/|Division|Divides one value by another|x / y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_div)|
|%|Modulus|Returns the division remainder|x % y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_mod)|
|++|Increment|Increases the value of a variable by 1|++x|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_inc)|
|--|Decrement|Decreases the value of a variable by 1|--x|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_dec)|

---

---

## Операторы присваивания Java

Операторы присваивания используются для присвоения значений переменным.

В приведенном ниже примере мы используем оператор **присваивания** ( `=`), чтобы присвоить значение **10** переменной с именем **x** :

### Пример

```java
int x = 10;
```

Оператор **присваивания сложения** ( `+=`) добавляет значение к переменной:

### Пример

```java
int x = 10;
x += 5;
```


Список всех операторов присваивания:

|Operator|Example|Same As|Try it|
|---|---|---|---|
|=|x = 5|x = 5|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass1)|
|+=|x += 3|x = x + 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass2)|
|-=|x -= 3|x = x - 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass3)|
|*=|x *= 3|x = x * 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass4)|
|/=|x /= 3|x = x / 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass5)|
|%=|x %= 3|x = x % 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass6)|
|&=|x &= 3|x = x & 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass7)|
|\|=|x \|= 3|x = x \| 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass8)|
|^=|x ^= 3|x = x ^ 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass9)|
|>>=|x >>= 3|x = x >> 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass10)|
|<<=|x <<= 3|x = x << 3|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_ass11)|

---

## Операторы сравнения Java

Операторы сравнения используются для сравнения двух значений (или переменных). Это важно в программировании, поскольку помогает нам находить ответы и принимать решения.

Возвращаемое значение сравнения — это либо `true`или `false`. Эти значения известны как _логические значения_ , и вы узнаете о них больше в главе [«Логические значения](https://www.w3schools.com/java/java_booleans.asp) и [If..Else](https://www.w3schools.com/java/java_conditions.asp) ».

В следующем примере мы используем оператор **«больше»** ( `>`), чтобы узнать, больше ли 5, чем 3:

### Пример

```java
int x = 5;
int y = 3;
System.out.println(x > y); // returns true, because 5 is higher than 3
```


|Operator|Name|Example|Try it|
|---|---|---|---|
|==|Equal to|x == y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_compare1)|
|!=|Not equal|x != y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_compare2)|
|>|Greater than|x > y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_compare3)|
|<|Less than|x < y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_compare4)|
|>=|Greater than or equal to|x >= y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_compare5)|
|<=|Less than or equal to|x <= y|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_compare6)|

---

## Логические операторы Java

Вы также можете проверять значения `true`или `false` с помощью логических операторов.

Логические операторы используются для определения логики между переменными или значениями:

|Operator|Name|Description|Example|Try it|
|---|---|---|---|---|
|&&|Logical and|Returns true if both statements are true|x < 5 &&  x < 10|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_logical1)|
|\||Logical or|Returns true if one of the statements is true|x < 5 \| x < 4|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_logical2)|
|!|Logical not|Reverse the result, returns false if the result is true|!(x < 5 && x < 10)|[Try it »](https://www.w3schools.com/java/tryjava.asp?filename=demo_oper_logical3)|
