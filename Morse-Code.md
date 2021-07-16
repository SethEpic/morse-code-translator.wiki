```java
public final class MorseCode
```
This is the converter class used to [convert to morse code](./Morse-Code#Converting-to-morse-code) and to [convert to text](./Morse-Code#Converting-to-text)

## How to use MorseCode class
No objects of the class can be instantiated.
There are a few configurable options in the [MorseCodeConfig](https://github.com/SethEpic/morse-code-translator/wiki/Morse-Code-Configuration) class
There is no lowercase in morse code so all values will be returned in uppercase

## Converting to morse code
Example 1:
```java
String morse = MorseCode.convertToMorseCode("Hello World");
// returns ..- ..-. .-. --- --.  --- ..-. ..-. . ....
```

## Converting to text
Example 1:
```java
String text = MorseCode.convertToMorseCode("..- ..-. .-. --- --.  --- ..-. ..-. . ....");
// returns "HELLO WORLD"
```

