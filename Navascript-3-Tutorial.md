## Introduction

In this tutorial the Navascript 3 (NS3) language will be introduced. The new language also comes with a NS3 IDE plugin for Eclipse that should help you in writing NS3 scripts. This tutorial assumes familiarity with the current XML Navascript language.

## Using adapters and fields

Let's assume we have the following Java classes available:

```java
public class ComplexField {
     public int simpleField;
}

public class SomeAdapter {
     public int simpleField;
     public ComplexField complexField;
     public ComplexField [] complexArrayField;
}
```

In addition we have the following TML document available as a request/input:

```xml
  <tml>
      <message name="ComplexMessage">
         <property name="SimpleProperty" value="42" type="integer"/>
      </message>
      <message name="ComplexArrayMessage">
         <message name="ComplexArrayMessage">
              <property name="SimpleProperty" value="42" type="integer"/>
         </message>
         <message name="ComplexArrayMessage">
              <property name="SimpleProperty" value="43" type="integer"/>
         </message>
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

### Setting object array field using array message

without filter:

```
map.someadapter {
    $complexArrayField {
        [/ComplexArrayMessage] {
            $simpleField = [SimpleProperty];
        }
    }  
}
```

with filter:

```
map.someadapter {
    $complexArrayField {
        [/ComplexArrayMessage] (filter=[SimpleProperty] >= 42)  {
            $simpleField = [SimpleProperty];
        }
    }  
}
```