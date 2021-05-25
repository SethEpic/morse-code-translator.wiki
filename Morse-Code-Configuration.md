```java
public final class MorseCodeConfig
```
This is an optional configuration class used to configure the [Morse Code Translator]()

The [word separator]() and [letter separator]() can be configured. They both cannot be the same character and they cannot be null or an empty string. The default letter separator is 1 space and the default word separator is 2 spaces. You can use the [THIN_SPACE](.\Morse-Code-Configuration#THIN_SPACE) or [HAIR_SPACE](.\Morse-Code-Configuration#HAIR_SPACE) to get them much smaller. They will be used to separate words and letters when [converting text to Morse code]()

## How to use MorseCodeConfig class
Only one instance of this class is allowed to use this class use the [getInstance()](./Morse-Code-Configuration#getInstance) method.

This class is completely optional if you do not set any of the separators the default separator values will be used.

## Default separators
Default word separator = "  " -> (2 spaces)
<br>
Default letter separator = " " -> (1 space)

## getInstance
Example 1:
```java
    MorseCodeConfig morseCodeConfig = MorseCodeConfig.getInstance();
```

Example 2:
```java
    MorseCodeConfig morseCodeConfig = MorseCodeConfig.getInstance();
    morseCodeConfig.setWordSeparator("^");
    morseCodeConfig.setLetterSeparator("3");
```
Example 3:
```java
    MorseCodeConfig.getInstance().setWordSeparator("^");
    MorseCodeConfig.getInstance().setLetterSeparator("3");
```

## setWordSeparator
This method sets the word separator. To call this method you must first call the [getInstance()](./Morse-Code-Configuration#getInstance) method.
 If you do not set one the default word separator will be used. setWordSeparator(String wordSeparator) required a parameter of a string,
 if the string is invalid, [see here for invalid separators](), the [Validation Service]() will throw a [MorseCodeException](https://github.com/SethEpic/morse-code-translator/wiki/Morse-Code-Exception)

```java
public final void setWordSeparator(String wordSeparator);
```

## setLetterSeparator
This method sets the letter separator. To call this method you must first call the [getInstance()](./Morse-Code-Configuration#getInstance) method.
 If you do not set one the default letter separator will be used. setLetterSeparator(String letterSeparator) required a parameter of a string,
 if the string is invalid, [see here for invalid separators](), the [Validation Service]() will throw a [MorseCodeException](https://github.com/SethEpic/morse-code-translator/wiki/Morse-Code-Exception)

```java
public final void setLetterSeparator(String setLetterSeparator);
```