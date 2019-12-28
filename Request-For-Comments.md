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