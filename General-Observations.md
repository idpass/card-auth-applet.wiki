# Description
These are casual observations only, and noted here as informational. 
## Security
### 00001
The listener applet also receives the notifier `AID` in addition to the `byte` parameter shared secret. At present, only the `byte` parameter is used to verify validity of notification. We can also use the notifier's AID as additional check in certain cases. 
```java
    public Shareable getShareableInterfaceObject(AID clientAID, byte parameter) {
        if (secret != parameter) 
            return null;

        return (SIOAuthListener) this;
    }
```
Return value of a notification call boolean result of `onPersonaDeleted()` is never used. 
```java
    private void doBeforeDeletePersona(short personaIndex) {
        for (short i = 0; i < listeners.length; i++) {
            SIOAuthListener listener = getSIOAuthListener(listeners[i]);
            if (listener != null)
                listener.onPersonaDeleted(personaIndex);
        }
    }
```

### 00002
I notice that the `verifierType` value gets fixed into `AuthApplet` during installation, after which there is no more way to add a different type of verifier. We add more verifier data, but it is constrained to the single verifier type that got setup during install of `AuthApplet`. 

### 00003

It looks like that the checking of the `secret` is done at the listener side. This means, any listener can listen.