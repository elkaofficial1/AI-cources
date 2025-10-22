## Удалить файл

Чтобы удалить файл в Java, используйте `delete()`метод:

### Пример

```java
import java.io.File;  // Import the File class

public class DeleteFile {
  public static void main(String[] args) { 
    File myObj = new File("filename.txt"); 
    if (myObj.delete()) { 
      System.out.println("Deleted the file: " + myObj.getName());
    } else {
      System.out.println("Failed to delete the file.");
    } 
  } 
}
```

Результат будет следующим:

`Deleted the file: filename.txt`

---

## Удалить папку

Вы также можете удалить папку. Однако она должна быть пустой:

### Пример

```java
import java.io.File; 

public class DeleteFolder {
  public static void main(String[] args) { 
    File myObj = new File("C:\\Users\\MyName\\Test"); 
    if (myObj.delete()) { 
      System.out.println("Deleted the folder: " + myObj.getName());
    } else {
      System.out.println("Failed to delete the folder.");
    } 
  } 
```

Результат будет следующим:

`Deleted the folder: Test`
