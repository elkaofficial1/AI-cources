## Перегрузка метода

При **перегрузке методов** несколько методов могут иметь одно и то же имя с разными параметрами:

### Пример 
```csharp
int myMethod(int x)
float myMethod(float x)
double myMethod(double x, double y)
```

Рассмотрим следующий пример, в котором есть два метода, которые складывают числа разного типа:

### Пример

```csharp
static int plusMethodInt(int x, int y) {
  return x + y;
}

static double plusMethodDouble(double x, double y) {
  return x + y;
}

public static void main(String[] args) {
  int myNum1 = plusMethodInt(8, 5);
  double myNum2 = plusMethodDouble(4.3, 6.26);
  System.out.println("int: " + myNum1);
  System.out.println("double: " + myNum2);
}
```

 
Вместо определения двух методов, которые должны выполнять одно и то же действие, лучше перегрузить один из них.

В примере ниже мы перегружаем `plusMethod` метод, чтобы он работал как для , так `int` и для `double`:

### Пример

```csharp
static int plusMethod(int x, int y) {
  return x + y;
}

static double plusMethod(double x, double y) {
  return x + y;
}

public static void main(String[] args) {
  int myNum1 = plusMethod(8, 5);
  double myNum2 = plusMethod(4.3, 6.26);
  System.out.println("int: " + myNum1);
  System.out.println("double: " + myNum2);
} 
 
 
 
```



> [!Примечание:]
>  Несколько методов могут иметь одно и то же имя, если количество и/или тип параметров различаются.
