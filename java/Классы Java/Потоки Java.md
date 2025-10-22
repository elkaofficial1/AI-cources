## Потоки Java

Потоки позволяют программе работать более эффективно, выполняя несколько задач одновременно.

Потоки можно использовать для выполнения сложных задач в фоновом режиме, не прерывая основную программу.

---

## Создание темы

Создать тему можно двумя способами.

Его можно создать, расширив `Thread`класс и переопределив его `run()` метод:

### Расширить синтаксис

```java
public class Main extends Thread {
  public void run() {
    System.out.println("This code is running in a thread");
  
```

Другой способ создания потока — реализация интерфейса `Runnable`:

### Реализовать синтаксис

```java
public class Main implements Runnable {
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

---

## Текущие темы

Если класс расширяет `Thread`класс, поток можно запустить, создав экземпляр класса и вызвав его `start()`метод:

### Пример расширения

```java
public class Main extends Thread {
  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    System.out.println("This code is outside of the thread");
  }
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

Если класс реализует `Runnable`интерфейс, поток можно запустить, передав экземпляр класса конструктору `Thread`объекта и затем вызвав метод потока `start()`:

### Пример реализации

```java
public class Main implements Runnable {
  public static void main(String[] args) {
    Main obj = new Main();
    Thread thread = new Thread(obj);
    thread.start();
    System.out.println("This code is outside of the thread");
  }
  public void run() {
    System.out.println("This code is running in a thread");
  }
}
```

**Различия между «расширением» и «реализацией» потоков**

Главное отличие заключается в том, что когда класс расширяет класс Thread, вы не можете расширить какой-либо другой класс, но, реализуя интерфейс Runnable, вы можете расширить и другой класс, например: class `MyClass extends OtherClass implements Runnable`.

---

## Проблемы параллелизма

Поскольку потоки запускаются одновременно с другими частями программы, нет способа узнать, в каком порядке будет выполняться код. Когда потоки и основная программа считывают и записывают одни и те же переменные, значения непредсказуемы. Проблемы, возникающие в результате этого, называются проблемами параллелизма.

### Пример

Пример кода, в котором значение переменной **amount** непредсказуемо:

```java
public class Main extends Thread {
  public static int amount = 0;

  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    System.out.println(amount);
    amount++;
    System.out.println(amount);
  
```

Чтобы избежать проблем с параллелизмом, лучше всего делить между потоками как можно меньше атрибутов. Если атрибуты должны быть общими, одним из возможных решений является использование метода `isAlive()` потока для проверки того, завершил ли поток выполнение, перед использованием любых атрибутов, которые поток может изменить.

### Пример

Используйте `isAlive()`для предотвращения проблем с параллелизмом:

```java
public class Main extends Thread {
  public static int amount = 0;

  public static void main(String[] args) {
    Main thread = new Main();
    thread.start();
    // Wait for the thread to finish
    while(thread.isAlive()) {
      System.out.println("Waiting...");
    
```