# Description
These are casual observations only, and noted here as informational. 
## Security
### SIOAuthListener
The listener applet also receives the notifier `AID` in addition to the `byte` parameter shared secret. At present, only the `byte` parameter is used to verify validity of notification. We can also use the notifier's AID as additional check in certain cases. 
```java
    public Shareable getShareableInterfaceObject(AID clientAID, byte parameter) {
        if (secret != parameter) 
            return null;

        return (SIOAuthListener) this;
    }
```
Furthermore, return value of a notification call is never used. 
```java
    private void doAfterAddPersona(short personaIndex) {
        for (short i = 0; i < listeners.length; i++) {
            SIOAuthListener listener = getSIOAuthListener(listeners[i]);
            if (listener != null)
                listener.onPersonaAdded(personaIndex);
        }
    }
```