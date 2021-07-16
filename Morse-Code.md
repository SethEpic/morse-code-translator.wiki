```java
public final class MorseCode
```
This is the converter class used to [convert to morse code](./Morse-Code#Converting-to-morse-code) Check the [default values](./Morse-Code-Configuration#Default-config-values)

## How to use MorseCode class
No objects of the class can be instantiated.
There are a few configurable options in the [MorseCodeConfig](https://github.com/SethEpic/morse-code-translator/wiki/Morse-Code-Configuration) class

## Converting to morse code
Example 1:
```java
String morse = MorseCode.convertToMorseCode("Hello World");
// returns ..- ..-. .-. --- --.  --- ..-. ..-. . ....
```

