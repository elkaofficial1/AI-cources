## Что такое регулярное выражение?

Регулярное выражение — это последовательность символов, которая формирует шаблон поиска. Когда вы ищете данные в тексте, вы можете использовать этот шаблон поиска, чтобы описать, что вы ищете.

Регулярное выражение может представлять собой один символ или более сложный шаблон.

Регулярные выражения можно использовать для выполнения всех типов операций **поиска** и **замены текста** .

В Java нет встроенного класса Regular Expression, но мы можем импортировать пакет `java.util.regex` для работы с регулярными выражениями. Пакет включает в себя следующие классы:

- `Pattern`Класс — определяет шаблон (для использования при поиске)
- `Matcher`Класс - Используется для поиска шаблона.
- `PatternSyntaxException`Класс — указывает на синтаксическую ошибку в шаблоне регулярного выражения.

### Пример 
Узнайте, встречается ли слово «w3schools» в предложении:

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Main {
  public static void main(String[] args) {
    Pattern pattern = Pattern.compile("w3schools", Pattern.CASE_INSENSITIVE);
    Matcher matcher = pattern.matcher("Visit W3Schools!");
    boolean matchFound = matcher.find();
    if(matchFound) {
      System.out.println("Match found");
    } else {
      System.out.println("Match not found");
    }
  }
}
// Outputs Match found
```

 
### Пример объяснения

В этом примере в предложении ищется слово «w3schools».

Сначала шаблон создается с помощью `Pattern.compile()`метода. Первый параметр указывает, какой шаблон ищется, а второй параметр имеет флаг, указывающий, что поиск должен быть без учета регистра. Второй параметр необязателен.

Метод `matcher()`используется для поиска шаблона в строке. Он возвращает объект Matcher, содержащий информацию о выполненном поиске.

Метод `find()`возвращает значение true, если шаблон найден в строке, и значение false, если он не найден.

---

---

## Флаги

Флаги в `compile()`методе изменяют способ выполнения поиска. Вот некоторые из них:

- `Pattern.CASE_INSENSITIVE`- При поиске регистр букв будет игнорироваться.
- `Pattern.LITERAL`- Специальные символы в шаблоне не будут иметь особого значения и будут обрабатываться как обычные символы при выполнении поиска.
- `Pattern.UNICODE_CASE`- Используйте его вместе с `CASE_INSENSITIVE`флагом, чтобы также игнорировать регистр букв, не входящих в английский алфавит.

---

## Шаблоны регулярных выражений

Первый параметр метода `Pattern.compile()`— шаблон. Он описывает то, что ищется.

Скобки используются для поиска диапазона символов:

|Expression|Description|
|---|---|
|[abc]|Find one character from the options between the brackets|
|[^abc]|Find one character NOT between the brackets|
|[0-9]|Find one character from the range 0 to 9|

## Метасимволы

Метасимволы — это символы, имеющие особое значение:

|Metacharacter|Description|
|---|---|
|\||Find a match for any one of the patterns separated by \| as in: cat\|dog\|fish|
|.|Find just one instance of any character|
|^|Finds a match as the beginning of a string as in: ^Hello|
|$|Finds a match at the end of the string as in: World$|
|\d|Find a digit|
|\s|Find a whitespace character|
|\b|Find a match at the beginning of a word like this: \bWORD, or at the end of a word like this: WORD\b|
|\uxxxx|Find the Unicode character specified by the hexadecimal number xxxx|

## Квантификаторы

Квантификаторы определяют количество:

|Quantifier|Description|
|---|---|
|n+|Matches any string that contains at least one _n_|
|n*|Matches any string that contains zero or more occurrences of _n_|
|n?|Matches any string that contains zero or one occurrences of _n_|
|n{x}|Matches any string that contains a sequence of _X_ _n_'s|
|n{x,y}|Matches any string that contains a sequence of X to Y _n_'s|
|n{x,}|Matches any string that contains a sequence of at least X _n_'s|