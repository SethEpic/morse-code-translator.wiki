```java
public final class MorseCodeException extends RuntimeException
```

This is a custom exception used if the Validation fails on the Morse code to text, text to Morse Code, or setting the word or letter separators.
This exception has a method for getting the [error messages](#Getting-error-messages). Possible [exception messages](#Exception-Messages)

## Catching the MorseCodeException
```java
public void CatchException() {
    try {
    // Converting or validation and exception is thrown
    } catch (MorseCodeException e) {
        System.out.println(e.getErrrorMessage());
    }
}
```

## Getting error messages
```java
public String getErrorMessage();
```

## Exception Messages
ExceptionMessages for the [Morse Code Exception](#MorseCodeException)

```java
public final class ExceptionMessages {
    public static final String VALIDATION_ERROR_1 = "Validation failed: morseCode String is null";
    public static final String VALIDATION_ERROR_2 = "Validation failed: morseCode String is empty";

    public static final String INVALID_WORD_SEPARATOR_1 = "Validation failed: word Separator cannot be null";
    public static final String INVALID_WORD_SEPARATOR_2 = "Validation failed: word Separator cannot be empty";
    public static final String INVALID_WORD_SEPARATOR_3 = "Validation failed: word Separator cannot be equal to letter separator"; 
    public static final String INVALID_WORD_SEPARATOR_4 = "Validation failed: word Separator cannot contain '.'";
    public static final String INVALID_WORD_SEPARATOR_5 = "Validation failed: word Separator cannot contain '-'";

    public static final String INVALID_LETTER_SEPARATOR_1 = "Validation failed: letter Separator cannot be null";
    public static final String INVALID_LETTER_SEPARATOR_2 = "Validation failed: letter Separator cannot be empty";
    public static final String INVALID_LETTER_SEPARATOR_3 = "Validation failed: letter Separator cannot be equal to word separator";
    public static final String INVALID_LETTER_SEPARATOR_4 = "Validation failed: letter Separator cannot contain '.'";
    public static final String INVALID_LETTER_SEPARATOR_5 = "Validation failed: letter Separator cannot contain '-'";
}
```

