See https://github.com/Dexels/navajo/issues/270

Example that synchronizes on username and service name, timeout to acquire lock is 60s.
key is optional attribute that can be used to lock on user defined expression. Context can be left empty if a key is defined. It is not possible to leave both context and key empty.

```
    <synchronized context="service,user" key="'aap'" timeout="60000">
        <message name="Apenoot">
            <message name="Kip"/>
        </message>
    </synchronized>
```
## Parameters
* **breakOnNoLock**: Throw an exception when the lock could not be acquired