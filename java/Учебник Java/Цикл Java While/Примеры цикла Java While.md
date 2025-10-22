## Примеры из реальной жизни

Чтобы продемонстрировать практический пример цикла **while** , мы создали простую программу «обратного отсчета»:

### Пример 

```java
int countdown = 3;

while (countdown > 0) {
  System.out.println(countdown);
  countdown--;
}

System.out.println("Happy New Year!!");
```

 
Чтобы продемонстрировать практический пример цикла **while** в сочетании с **оператором if else** , предположим, что мы играем в игру Ятци:

### Пример

Выведите «Ятци!» Если выпавшее число равно 6:

```java
int dice = 1;

while (dice <= 6) {
  if (dice < 6) {
    System.out.println("No Yatzy.");
  } else {
    System.out.println("Yatzy!");
  }
  dice = dice + 1;
}
```



Если цикл проходит значения от 1 до 5, он печатает "No Yatzy!". Всякий раз, когда он проходит значение 6, он печатает "Yatzy!".