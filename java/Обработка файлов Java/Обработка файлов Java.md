Обработка файлов является важной частью любого приложения.

В Java имеется несколько методов для создания, чтения, обновления и удаления файлов.

---

## Обработка файлов Java

Класс `File`из `java.io`пакета позволяет нам работать с файлами.

Чтобы использовать `File`класс, создайте объект класса и укажите имя файла или имя каталога:

### Пример

```java
import java.io.File;  // Import the File class

File myObj = new File("filename.txt"); // Specify the filename
```

Если вы не знаете, что такое пакет, прочитайте наше [руководство по пакетам Java](https://www.w3schools.com/java/java_packages.asp) .

Класс `File`имеет много полезных методов для создания и получения информации о файлах. Например:

|Method|Type|Description|
|---|---|---|
|`canRead()`|Boolean|Tests whether the file is readable or not|
|`canWrite()`|Boolean|Tests whether the file is writable or not|
|`createNewFile()`|Boolean|Creates an empty file|
|`delete()`|Boolean|Deletes a file|
|`exists()`|Boolean|Tests whether the file exists|
|`getName()`|String|Returns the name of the file|
|`getAbsolutePath()`|String|Returns the absolute pathname of the file|
|`length()`|Long|Returns the size of the file in bytes|
|`list()`|String[]|Returns an array of the files in the directory|
|`mkdir()`|Boolean|Creates a directory|
