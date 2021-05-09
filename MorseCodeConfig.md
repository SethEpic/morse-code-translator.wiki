<h1>Morse Code Config Class</h1>
This is an optional configuration class used to configure the [Morse Code Translator]()

The [word separator]() and [letter separator]() can be configured to any character of your choosing. They both cannot be the same character. They will be used to separate words and letters when [converting text to Morse code]()

## How to use MorseCodeConfig class
Only one instance of this class is allowed to use this class use the [getInstance()](./MorseCodeConfig#getInstance) method.

This class is completely optional if you do not set any of the separators the [default separator values](./MorseCodeConfig#Default separators) will be used.

## Default separators
Default word separator = "  " -> (2 spaces)
<br>
Default letter separator = " " -> (1 space)

## getInstance
Example 1:
```java
    MorseCodeConfig morseCodeConfig = MorseCodeConfig.getInstance();
    morseCodeConfig.setWordSeparator("^");
    morseCodeConfig.setLetterSeparator("3");
```
Example 2:
```java
    MorseCodeConfig.getInstance().setWordSeparator("^");
    MorseCodeConfig.getInstance().setLetterSeparator("3");
```