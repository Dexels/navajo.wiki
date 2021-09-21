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

### Setting simple fields

```
map.someadapter {
    $simpleField = 34;
}
```
### Setting object field

```
map.someadapter {
    $complexField {
        $simpleField = 34;
    }  
}
```