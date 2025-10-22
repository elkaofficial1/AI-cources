## Полиморфизм Java

Полиморфизм означает «множество форм» и возникает, когда у нас есть много классов, связанных друг с другом наследованием.

Как мы указали в предыдущей главе; [**Наследование**](https://www.w3schools.com/java/java_inheritance.asp) позволяет нам наследовать атрибуты и методы из другого класса. **Полиморфизм** использует эти методы для выполнения различных задач. Это позволяет нам выполнять одно и то же действие разными способами.

Например, представьте себе суперкласс с именем `Animal`, который имеет метод с именем `animalSound()`. Подклассами животных могут быть свиньи, кошки, собаки, птицы - и у них также есть своя собственная реализация звука животного (свинья хрюкает, а кошка мяукает и т. д.):

### Пример 
```java
class Animal {
  public void animalSound() {
    System.out.println("The animal makes a sound");
  }
}

class Pig extends Animal {
  public void animalSound() {
    System.out.println("The pig says: wee wee");
  }
}

class Dog extends Animal {
  public void animalSound() {
    System.out.println("The dog says: bow wow");
  }
}
```

Помните, из [главы «Наследование»](https://www.w3schools.com/java/java_inheritance.asp) мы используем `extends`ключевое слово для наследования от класса.

Теперь мы можем создать `Pig`объекты `Dog`и вызвать `animalSound()`метод для обоих из них:

### Пример

```java
class Animal {
  public void animalSound() {
    System.out.println("The animal makes a sound");
  }
}

class Pig extends Animal {
  public void animalSound() {
    System.out.println("The pig says: wee wee");
  }
}

class Dog extends Animal {
  public void animalSound() {
    System.out.println("The dog says: bow wow");
  }
}

class Main {
  public static void main(String[] args) {
    Animal myAnimal = new Animal();  // Create a Animal object
    Animal myPig = new Pig();  // Create a Pig object
    Animal myDog = new Dog();  // Create a Dog object
    myAnimal.animalSound();
    myPig.animalSound();
    myDog.animalSound();
  }
}
```