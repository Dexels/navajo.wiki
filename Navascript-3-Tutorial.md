# Navascript 3

## Using adapters and fields

Let's assume we have the following Java classes available:

```java
public class ComplexField {
     public int simpleField;
}

public class SomeAdapter {
     public int simpleField;
     public ComplexField complexField;
}
```

In the examples below we will learn how to use this Java class from a Navascript 3 script.

### Setting simple fields

```
map.someadapter {
    $simpleField = 34;
}
```
### Setting object field

The following example show how we can directly assign the complexField field.

```
map.someadapter {
    $complexField {
        $simpleField = 34;
    }  
}
```