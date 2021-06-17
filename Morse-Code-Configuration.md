```java
public final class MorseCodeConfig
```
This is an optional configuration class used to configure the [Morse Code Converter]() Check the [default values](./Morse-Code-Configuration#Default-config-values)

The [word separator]() and [letter separator]() can be configured. They both cannot be the same character and they cannot be null or an empty string. If you want thinner spaces than the normal space bar check the [Spaces](./Morse-Code-Configuration#Spaces). You can also configure the [Morse Code Language]() either by using [International} or [American] Morse Code. 

## How to use MorseCodeConfig class
Only one instance of this class is allowed to use this class use the [getInstance()](./Morse-Code-Configuration#getInstance) method.

This class is completely optional if you do not set any of the separators the default values will be used.

## Default config values
Default word separator = "  " -> (2 spaces)
<br>
Default letter separator = " " -> (1 space)
<br>
Default Morse Code language = [International]()

Note: 
the default letter separator for american morse code is "   " -> (3 spaces)
the default word separator for american morse code is "|"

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

## Spaces
### THIN_SPACE
This value is used to get a thinner space
```java
public static final String THIN_SPACE;
```

Example:
```java
MorseCodeConfig.getInstance().setLetterSeparator(MorseCodeConfig.THIN_SPACE);
```

### HAIR_SPACE
This value is used to get an even thinner space than the [THIN_SPACE](./Morse-Code-Configuration#THIN_SPACE)

```java
public static final String HAIR_SPACE;
```

Example:
```java
MorseCodeConfig.getInstance().setLetterSeparator(MorseCodeConfig.HAIR_SPACE);
```
