## Примеры из реальной жизни

В этом примере показано, как можно использовать **if..else,** чтобы «открыть дверь», если пользователь введет правильный код:

### Пример 

```java
int doorCode = 1337;

if (doorCode == 1337) {
  System.out.println("Correct code. The door is now open.");
} else {
  System.out.println("Wrong code. The door remains closed.");
}
```

 

В этом примере показано, как можно использовать **if..else** , чтобы узнать, является ли число положительным или отрицательным:

### Пример

```java
int myNum = 10; // Is this a positive or negative number?

if (myNum > 0) {
  System.out.println("The value is a positive number.");
} else if (myNum < 0) {
  System.out.println("The value is a negative number.");
} else {
  System.out.println("The value is 0.");
}
```

 

Узнайте, достаточно ли человек взрослый, чтобы голосовать:

### Пример

```java
int myAge = 25;
int votingAge = 18;

if (myAge >= votingAge) {
  System.out.println("Old enough to vote!");
} else {
  System.out.println("Not old enough to vote.");
}
```

 

Узнайте, является ли число четным или нечетным:

### Пример

```java
int myNum = 5;

if (myNum % 2 == 0) {
  System.out.println(myNum + " is even");
} else {
  System.out.println(myNum + " is odd");
} 
```

 