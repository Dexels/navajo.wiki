## Introduction

In this tutorial the Navascript 3 (NS3) language will be introduced. The new language also comes with a NS3 IDE plugin for Eclipse that should help you in writing NS3 scripts. This tutorial assumes familiarity with the current XML Navascript language.

## Using adapters and fields

Let's assume we have the following Java classes available:

```java
public class ComplexField {
     public int fieldValue;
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

### Setting/getting simple fields

```
map.someadapter {
    $simpleField = 34;
}
```

Also for getting the value of a simple field:

```
map.someadapter {
    message "Result" {
        property "ASimpleProperty" = $simpleField;
    }
}
```

### Setting object field

The following example show how we can directly assign the complexField field.

```
map.someadapter {
    $complexField {
        $fieldValue = 34;
    }  
}
```

### Setting/getting object field using message

The following example show how we can assign the complexField field using a request message.

```
map.someadapter {
    $complexField {
        [/ComplexMessage] {
            $fieldValue = [SimpleProperty];
        }
    }  
}
```

And for getting the value of a field within a complex field:
```
map.someadapter {
    message "ComplexMessage" {
        $complexField {
           property "SimpleProperty" = $fieldValue;
        }  
    }
}
```

### Setting/getting object array field using array message

without filter:

```
map.someadapter {
    $complexArrayField {
        [/ComplexArrayMessage] {
            $fieldValue = [SimpleProperty];
        }
    }  
}
```

with filter:

```
map.someadapter {
    $complexArrayField {
        [/ComplexArrayMessage] (filter=[SimpleProperty] >= 42)  {
            $fieldValue = [SimpleProperty];
        }
    }  
}
```

and for getting (with filter):
```
map.someadapter {
    message "ArrayMesage" {
       $complexArrayField (filter=$fieldValue >= 40) {
           property "SimpleProperty" = $fieldValue;
       }  
    }
}
```

## Using adapters and methods

In this section we will show how (xml defined) methods can be used from a NS3 script.
Let's create a new class Adder.

```
public class Adder {
     public int operandA;
     public int operandB;
     public int result;
     public ComplexField complexField;
     public ComplexField [] complexArrayField;

     public void setCalculate(boolean b) {
          result = operandA + operandB;
     }

}
```

and the following xml adapter definition:

```xml
<map>
		<tagname>adder</tagname>
		<object>Adder</object>
		<methods>
			<method name="plus">
				<param name="left" field="operandA" type="integer" required="true" />
				<param name="right" field="operandB" type="integer" required="true" />
				<param name="value" field="calculate" type="boolean" required="automatic" value="true" />
			</method>
                </methods>
</map>
```