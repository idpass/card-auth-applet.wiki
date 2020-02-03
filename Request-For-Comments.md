# Description
These are perceived code changes and technical discussions.
## Response APDU 
These are code changes that changes the response APDU. 
### 00001:processDeletePersona
Propagate boolean from `PersonasRepository::delete` and subsequently decide invariant of the below method:
```java   
    private void processDeletePersona() {
        if (!(isCheckC_MAC() || isCheckC_DECRYPTION())) {
            ISOException.throwIt(ISO7816.SW_SECURITY_STATUS_NOT_SATISFIED);
        }   
        
        if (!(p1 == P1_DELETE_PERSONA)) {
            ISOException.throwIt(ISO7816.SW_WRONG_P1P2);
        }

        short personaIndex = Util.makeShort(Utils.BYTE_00, p2);
    
        if (!isPersonaExists(personaIndex)) {
            ISOException.throwIt(ISO7816.SW_WRONG_P1P2);
        }
    
        doBeforeDeletePersona(personaIndex);
        personasRepository.delete(personaIndex);
    }
```
## Architecture
These are code changes of architectural nature and mostly related to Javacard systems.  
### 00001:Applet Constructor
The `AuthApplet.java` needs the below constructor:
```java
    protected AuthApplet(byte[] bArray, short bOffset, byte bLength) {
        byte lengthAID = bArray[bOffset];
        short offsetAID = (short) (bOffset + 1);
        short offset = bOffset;
        offset += (bArray[offset]); // skip aid
        offset++;
        offset += (bArray[offset]); // skip privileges
        offset++;

        // default params
        short personaInitCount = 1;
        byte verifierType = VerifierBuilder.FINGERPRINT;
        byte secret = DEFAULT_SECRET;

        // read params
        short lengthIn = bArray[offset];
        if (lengthIn != 0) {
            if (lengthIn < LENGTH_INSTALL_PARAMS) {
                ISOException.throwIt(ISO7816.SW_WRONG_DATA);
            }

            if (1 <= lengthIn) {
                // param 1 - not mandatory
                verifierType = bArray[(short) (offset + 1)];
            }

            if (2 <= lengthIn) {
                // param 2 - not mandatory
                personaInitCount = Util.makeShort(Utils.BYTE_00, bArray[(short) (offset + 2)]);
            }
            if (3 <= lengthIn) {
                // param 3 - not mandatory
                secret = bArray[(short) (offset + 3)];
            }
        }    
        
        personasRepository = PersonasRepository.create(personaInitCount);
        this.verifierType = verifierType;
        this.secret = secret;
        this.listeners = new AID[0]; 
        
        register(bArray, offsetAID, lengthAID);
    }
```
Either it should be added as a new constructor and keep the rest as-is, or do minor subsequent adjustments to avoid redundancy and fit the new constructor. 

The above proposed constructor is then invoked by the Javacard static `install` method below:
```java
    public static void install(byte[] bArray, short bOffset, byte bLength) {
        new AuthApplet(bArray, bOffset, bLength);
    }
```
The main intention is to allow an external mirror class during `jcardsim` simulation. This mirror class looked like below:
```java
package org.idpass.fromstatus.applet;

public final class AuthApplet extends org.idpass.auth.AuthApplet
{
    @Override public final boolean select()
    {
        // Override and mocked during jcardsim simulation
        // TODO: Implement the methods of the SecureChannel interface
        secureChannel = new SecureChannel(); // GPSystem.getSecureChannel();
        return true;
    }

    public static void install(byte[] bArray, short bOffset, byte bLength)
    {
        new AuthApplet(bArray, bOffset, bLength);
    }

    private AuthApplet(byte[] bArray, short bOffset, byte bLength)
    {
        super(bArray, bOffset, bLength);
    }
}
```
The final effect is the plugging of an externally provided `SecureChannel` implementation. The `jcardsim` freeware simulator does not currently support `GPSystem.getSecureChannel()` so the use of the mirror class circumvents this freeware limitation for a more cohesive design.

The mirror class is then installed at simulation time by:
```java
    OffCard.install(DatastorageApplet.class);
    OffCard.install(SamApplet.class);
    OffCard.install(AuthApplet.class);
        
    OffCard.select(AuthApplet.class); // SamApplet = NO_SECURITY

    OffCard.initializeUpdate();
    OffCard.externalAuthenticate((byte)0x03); // AuthApplet = ENC|MAC

    // add persona
    byte[] verifierData = new byte[143];
    verifierData[0] = (byte)0xCA;
    verifierData[1] = (byte)0xFE;

    byte[] datastorageAID = DatastorageApplet.params.id_bytes;

    short idx = AuthApplet.AL(datastorageAID);

    short index0 = AuthApplet.AP();
    AuthApplet.AVP((byte)index0, verifierData);
    int scoreIndex = AuthApplet.AUP(verifierData);
```
~~General principle of API design uses static class~~ in order to scope the verbs where it belongs. As much as possible, no unnecessary object instantiation. Later iterations reveal the necessity of object instantiation (at least a singleton) in order for object *to participate* in the runtime state and checks most especially related to **security level** value and its effects. 

The mirror class intercepts the `install` and `select` system calls and then thereafter subsequent calls  goes into the applet. The `processSecurity` calls in `IdpassApplet` is routed externally to the mock implementation of a `SecureChannel` interface. This routing is made possible because the mirror class is now the applet class object that is installed into `jcardsim`. Therefore, this mirror class is able to intercept the `select` call which allows us to mocked the instantiation of a `secureChannel` variable of the applet. 

While these changes on the surface are in Java, but these changes are changes in the Javacard applet. Hence, it must pass careful examination to avoid side-effects. 

Along this `jcardsim` flow, our applet must now call the `register` method inside it's constructor:

```java
public class AuthApplet extends IdpassApplet {
    protected AuthApplet(byte[] bArray, short bOffset, byte bLength) {
        // ...
        register(bArray, offsetAID, lengthAID);       
    }
}
```

Similar constructor adjustments should also be made to: `SamApplet.java` and `DatastorageApplet.java`. 

We can keep our applet's existing constructor as-is, so as not to disrupt any Javacard related best practices and the above constructor additions should only cater for `jcardsim` simulation.

### 00002:Security State Symmetry

It seems that the model of the present design has uncovered certain insights of the physical card. I tested in jcop shell to prove the need of keeping the initialization vector synchronized https://asciinema.org/a/MNhZXzd7UKU5NMSudBjjH93Mj 

Therefore, wither needed or not, there is a need to place this statement `short lc = setIncomingAndReceiveUnwrap();` in order to keep the initialization vector synchronized between card and offcard. 

For example, in `AuthApplet.java` in method `processDeletePersona` we need to place that statement. Otherwise, the `IV` will get out-of-sync and will cause very hard to debug unusual behaviors. 