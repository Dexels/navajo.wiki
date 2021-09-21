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

In addition we have the following TML document available as a request/input:

```xml
  <tml>
      <message name="ComplexMessage">
         <property name="SimpleProperty" value="42" type="integer"/>
      </message>
  </tml>
```

In the examples below we will learn how to use these Java classes and TML request in a Navascript 3 script.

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

### Setting object field using message

The following example show how we can assign the complexField field using a request message.

```
map.someadapter {
    $complexField {
        [/ComplexMessage] {
            $simpleField = [SimpleProperty];
        }
    }  
}
```