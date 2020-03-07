# Splitting String and String Lists

## String

**Given the String:**

```java
String data = "Collect THIS text";
```

**Basic Usage:**

```java
String result = StringSplit
    .newStringSplit(7, 11)
    .split(data);

System.out.println(result);
```

Will result in:

```
THIS
```

**Lower Case**

```java
String resultLowerCase = StringSplit
    .newStringSplit(7, 11, WordCase.LOWER_CASE)
    .split(data);

System.out.println(resultLowerCase);
```

Will result in:

```
this
```

**Upper Case**

```java
String resultUpperCase = StringSplit
    .newStringSplit(0, 7, WordCase.UPPER_CASE)
    .split(data);

System.out.println(resultUpperCase);
```

Will result in:

```
COLLECT
```

## String Arrays

**Given the String:**

```java
String data = "STRINGSPLITTER";
```

**Basic Usage**

```java
StringArraySplit StringArraySplit = new StringArraySplit();

StringArraySplit splitter = new StringArraySplit();

StringSplit stringSplit1 = StringSplit.newSplit(0, 6);
StringSplit stringSplit2 = StringSplit.newSplit(6);

splitter.addSplit(stringSplit1);
splitter.addSplit(stringSplit2);

List<String> result = splitter.split(data);

System.out.println(result);
```

Will result in:

```
[STRING, SPLITTER]
```

**Using a builder:**

```java
List<String> result =
    StringArraySplitterBuilder
        .newSplitter()
        .addStringSplit(0, 6)
        .addStringSplit(6)
        .build()
        .split(data);

System.out.println(result);
```

Will result in:

```
[STRING, SPLITTER]
```


[Back to Tech Pages](Tech-Pages.md)

[Back to Home](../Home.md)
