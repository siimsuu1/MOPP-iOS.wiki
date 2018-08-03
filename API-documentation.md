* ###### MoppLib API calls and types
    * [_MoppLib Manager_](#mopplib_manager)
        * [setup](#manager_setup)
        * [moppLibVersion](#manager_mopplibversion)
        * [libdigidocppVersion](#manager_digidocversion)
    * [_Container Actions_](#container_actions)
        * [openContainer](#container_actions_open_container)
        * [createContainer](#container_actions_create_container)
        * [addDataFilesToContainer](#container_actions_add_file)
        * [removeDataFileFromContainer](#container_actions_remove_file)
        * [getContainers](#container_actions_getcontainers)
        * [removeSignature](#container_actions_removesignatures)
        * [saveDataFile](#container_actions_savedatafile)
        * [addSignature](#container_actions_addsignature)
    * [_Card Actions_](#card_actions)
        * [minimalCardPersonalData](#card_actions_minimaldata)
        * [cardPersonalData](#card_actions_personaldata)
        * [isReaderConnected](#card_actions_isreaderconnected)
        * [isCardInserted](#card_actions_iscardinserted)
        * [signingCertificate](#card_actions_signingcert)
        * [authenticationCertificate](#card_actions_authenticationcert)
        * [pin1RetryCount](#card_actions_pin1retrycount)
        * [pin2RetryCount](#card_actions_pin2retrycount)
        * [pukRetryCount](#card_actions_pukretrycount)
    * [_Pin Actions_](#pin_actions)
        * [changePuk](#pin_actions_changepuk)
        * [changePin1WithPin1](#pin_actions_changepin1withpin1)
        * [changePin1WithPuk](#pin_actions_changepin1withpuk)
        * [changePin2WithPin2](#pin_actions_changepin2withpin2)
        * [changePin2WithPuk](#pin_actions_changepin2withpuk)
        * [unblockPin1](#pin_actions_unlockpin1)
        * [unblockPin2](#pin_actions_unlockpin2)
    * [_Crypto Actions_](#crypto_actions)
        * [searchLdapData](#crypto_actions_searchldap)
        * [encryptData](#crypto_actions_encryptdata)
        * [decryptData](#crypto_actions_decryptdata)
        * [parseCdocInfo](#crypto_actions_parsecdoc)
    * [_Mobile-ID service_](#mobile_id)
        * [mobileCreateSignature](#mobile_id_create_signature)
        * [cancelMobileSignatureStatusPolling](#mobile_id_cancel_polling)
    * [_Smart-card Readers Manager_](#readers_manager)
        * [startDiscoveringReaders](#readers_manager_start)
        * [stopDiscoveringReaders](#readers_manager_stop)
        * [setDelegate](#readers_manager_set_delegate)
        * [MoppLibCardReaderManagerDelegate protocol](#readers_manager_delegate)
        * [MoppLibCardReaderStatus enum](#readers_manager_reader_status)
  * [_Constants and types_](#constants)
    * [MoppLibSignatureStatus enum](#constants_signature_status)
    * [MoppLibErrorCode enum](#constants_errorcode)
    * [Notifications](#constants_notifications)
    * [Block type definitions](#constants_blocks)
  * [_Response objects_](#response_objects)
    * [MoppLibCertificateData](#response_object_certdata)
    * [MoppLibPersonalData](#response_object_personaldata)
    * [MoppLibContainer](#response_object_container)
    * [MoppLibDataFile](#response_object_datafile)
    * [MoppLibSignature](#response_object_signature)
    * [MoppLibMobileCreateSignatureResponse](#response_object_mobilecreatesignatureresponse)
    * [CdocInfo](#response_object_cdocinfo)
    * [Addressee](#response_object_addressee)
    * [CryptoDataFile](#response_object_cryptodatafile)

<br><a name="mopplib_manager"></a></br>
### <span style="color:#006EB5">_MoppLib Manager_</span>
First-time setup and version info



<br><a name="manager_setup"></a></br>
## setup

MoppLibManager.h, @interface MoppLibManager
#### Syntax
```objectivec
- (void)setupWithSuccess:(EmptySuccessBlock)success andFailure:(FailureBlock)failure usingTestDigiDocService:(BOOL)useTestDDS;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```EmptySuccessBlock```](#constants_blocks) | Called by the ```setupWithSuccess``` when setup is completed successfully
| failure | [```FailureBlock```](#constants_blocks) | Called when something goes wrong with the setup
| useTestDDS | ```BOOL``` | Set to ```YES``` when need to use Digidoc Test Service
#### Return value
None
#### Remarks
Preliminary setup for MoppLib. Digidocpp is configured and initialized. TLS certificates cache is updated.
> This method should be called before any other API call



<br><a name="manager_mopplibversion"></a></br>
## moppLibVersion

MoppLibManager.h, @interface MoppLibManager
#### Syntax
```objectivec
- (NSString *)moppLibVersion;
```
#### Parameters
None
#### Return value
| Type | Description
| ------ | ----
| ```NSString*``` | Textual representation of MoppLib version
#### Remarks
This method returns textual representation of MoppLib version



<br><a name="manager_digidocversion"></a></br>
<a name="manager_digidocversion"/>
## libdigidocppVersion

MoppLibManager.h, @interface MoppLibManager
#### Syntax
```objectivec
- (NSString *)libdigidocppVersion;
```
#### Parameters
None
#### Return value
| Type | Description
| ------ | ----
| ```NSString*``` | Textual representation of libdigidocpp version
#### Remarks
This method returns textual representation of libdigidocpp version

<br><a name="container_actions"></a></br>
### <span style="color:#006EB5">_Container Actions_</span>
Signed container actions:
* creating container
* validating container
* removing and adding signature to and from container
* adding and removing data files to and from container
* extracting data files from container



<br><a name="container_actions_open_container"></a></br>
## openContainer

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)openContainerWithPath:(NSString *)containerPath success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | File path to existing container file
| success | [```ContainerBlock```](#constants_blocks) | Called when container is successfully validated; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when invalidating container fails; has ```NSError*``` object as parameter for additional information
#### Return value
None
#### Remarks
This method is used to validate container. If container is successfully validated then ```MoppLibContainer``` object is returned
as ```ContainerBlock``` parameter



<br><a name="container_actions_create_container"></a></br>
## createContainer

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)createContainerWithPath:(NSString *)containerPath withDataFilePaths:(NSArray *)dataFilePaths success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | File path for new container
| dataFilePaths | ```NSArray*``` | Array of strings containing file paths to data files for including to created container
| success | [```ContainerBlock```](#constants_blocks) | Called when container is successfully created; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when creating new container fails; has ```NSError*``` object as parameter for additional information
#### Return value
None
#### Remarks
This method creates a new container and validates it. ```MoppLibContainer``` object is returned from ContainerBlock if operations is successful



<br><a name="container_actions_add_file"></a></br>
## addDataFilesToContainer

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)addDataFilesToContainerWithPath:(NSString *)containerPath withDataFilePaths:(NSArray *)dataFilePaths success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | Existing file path to container
| dataFilePaths | ```NSArray*``` | Array of data file paths to add to container
| success | [```ContainerBlock```](#constants_blocks) | Called when data files are successfully added to container; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when adding data files to container fails; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method adds files to container



<br><a name="container_actions_remove_file"></a></br>
## removeDataFileFromContainer

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objective-c
- (void)removeDataFileFromContainerWithPath:(NSString *)containerPath atIndex:(NSUInteger)dataFileIndex success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | Path to existing container file
| dataFileIndex | ```NSUInteger``` | Index to data file to remove from container
| success | [```ContainerBlock```](#constants_blocks) | Called when data file is successfully removed from container; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when removing data file from container fails; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method removes data file from container



<br><a name="container_actions_getcontainers"></a></br>
## getContainers

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objective-c
- (void)getContainersWithSuccess:(void(^)(NSArray *containers))success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | ```void(^)(NSArray *containers)``` | Called when data file is successfully removed from container; has array of ```MoppLibContainer``` type objects as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving available containers fail; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method receives all available containers



<br><a name="container_actions_removesignatures"></a></br>
## removeSignature

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)removeSignature:(MoppLibSignature *)moppSignature fromContainerWithPath:(NSString *)containerPath success:(ContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| moppSignature | [```MoppLibSignature ```](#response_object_signature) | Signature to remove from container
| containerPath | ```NSString*``` | Path to existing container file
| success | [```ContainerBlock```](#constants_blocks) | Called when signature is successfully removed from container; has ```MoppLibContainer``` object as a parameter
| failure | [```FailureBlock```](#constants_blocks) | Called when removing signature from container fails; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method removes signature from container



<br><a name="container_actions_savedatafile"></a></br>
## saveDataFile

MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)container:(NSString *)containerPath saveDataFile:(NSString *)fileName to:(NSString *)path success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | Path to existing container file
| filename | ```NSString*``` | File name to save data file as
| path | ```NSString*``` | Folder path to save data file to
| success | ```VoidBlock``` | Called when data file is successfully extracted from container and saved to specified location
| failure | [```FailureBlock```](#constants_blocks) | Called when extracting data file from container fails to saving data file to specified location fails; has ```NSError*``` object as parameter for additional error information
#### Return value
None
#### Remarks
This method extracts data file from the container and saves it to the specified location



<br><a name="container_actions_addsignature"></a></br>
## addSignature
MoppLibContainerActions.h, @interface MoppLibContainerActions
#### Syntax
```objectivec
- (void)addSignature:(NSString *)containerPath withPin2:(NSString*)pin2 success:(void(^)(MoppLibContainer *container, BOOL signatureWasAdded))success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | File path to existing container
| pin2 | ```NSString*``` | PIN2 code
| success | ```void(^)(MoppLibContainer *container, BOOL signatureWasAdded)``` | Returns ```MoppLibContainer``` as a parameter; signatureWasAdded indicates whether signature was added
| failure | [```FailureBlock```](#constants_blocks) | Called when adding signature to container fails;
#### Return value
None
#### Remarks
This method adds a signature to the container



<br><a name="card_actions"></a></br>
### <span style="color:#006EB5">Card Actions</span>
ID-card actions


<br><a name="card_actions_minimaldata"></a></br>
## minimalCardPersonalData
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)minimalCardPersonalDataWithSuccess:(PersonalDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```PersonalDataBlock```](#constants_blocks) | Called when minimal card personal data is received successfully
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving minimal card personal data fails
#### Return value
None
#### Remarks
This method receives minimal card personal data



<br><a name="card_actions_personaldata"></a></br>
## cardPersonalData
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)cardPersonalDataWithSuccess:(PersonalDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```PersonalDataBlock```](#constants_blocks) | Called when receiving card personal data succeeds
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving card personal data fails
#### Return value
None
#### Remarks
This method receives card personal data



<br><a name="card_actions_isreaderconnected"></a></br>
## isReaderConnected
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (BOOL)isReaderConnected;
```
#### Parameters
None
#### Return value
| Type | Description
| ------ | ----
| ```BOOL``` | ```YES``` if reader connected, ```NO ``` otherwise
#### Remarks
This method checks if reader is connected



<br><a name="card_actions_iscardinserted"></a></br>
## isCardInserted
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)isCardInserted:(BoolBlock) completion;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| completion | [```BoolBlock```](#constants_blocks) | ```YES``` if card is inserted, ```NO ``` otherwise
#### Return value
None
#### Remarks
This method checks if card is inserted into the reader

<br><a name="card_actions_signingcert"></a></br>
## signingCertificate
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)signingCertificateWithSuccess:(CertDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```CertDataBlock```](#constants_blocks) | Called when information about signing certificate is successfully received
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving information about signing certificate fails
#### Return value
None
#### Remarks
This method provides information about signing certificate



<br><a name="card_actions_authenticationcert"></a></br>
## authenticationCertificate
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)authenticationCertificateWithSuccess:(CertDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```CertDataBlock```](#constants_blocks) | Called when information about authentication certificate is successfully received
| failure | [```FailureBlock```](#constants_blocks) | Called when receiving information about authentication certificate fails
#### Return value
None
#### Remarks
This method provides information about authentication certificate



<br><a name="card_actions_pin1retrycount"></a></br>
## pin1RetryCount
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)pin1RetryCountWithSuccess:(NumberBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```NumberBlock```](#constants_blocks) | Success block returning PIN1 retry count as NSNumber
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong requesting PIN1 retry count
#### Return value
None
#### Remarks
This method provides number of PIN1 attempts left before PIN1 is blocked.


<br><a name="card_actions_pin2retrycount"></a></br>
## pin2RetryCount
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)pin1RetryCountWithSuccess:(NumberBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```NumberBlock```](#constants_blocks) | Success block returning PIN2 retry count as NSNumber
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong requesting PIN2 retry count
#### Return value
None
#### Remarks
This method provides number of PIN2 attempts left before PIN2 is blocked.



<br><a name="card_actions_pukretrycount"></a></br>
## pukRetryCount
MoppLibCardActions.h, @interface MoppLibCardActions
#### Syntax
```objectivec
+ (void)pukRetryCountWithSuccess:(NumberBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| success | [```NumberBlock```](#constants_blocks) | Success block returning PUK retry count as NSNumber
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong requesting PUK retry count
#### Return value
None
#### Remarks
This method provides number of PUK attempts left before PUK is blocked.



<br><a name="pin_actions"></a></br>
### <span style="color:#006EB5">Pin Actions</span>

<br><a name="pin_actions_changepuk"></a></br>
## changePuk
MoppLinPinActions.h, @interface MoppLinPinActions
#### Syntax
```objectivec
+ (void)changePukTo:(NSString *)newPuk withOldPuk:(NSString *)oldPuk success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPuk | ```NSString*``` | New PUK code
| oldPuk | ```NSString*``` | Current PUK code
| success | [```VoidBlock```](#constants_blocks) | Called when PUK is successfully changed to a new one
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong changing PUK code
#### Return value
None
#### Remarks
This method changes PUK code from old to new one



<br><a name="pin_actions_changepin1withpin1"></a></br>
## changePin1WithPin1
MoppLinPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)changePin1To:(NSString *)newPin1 withOldPin1:(NSString *)oldPin1 success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPin1 | ```NSString*``` | New PIN1 code
| oldPin1 | ```NSString*``` | Old PIN1 code
| success | [```VoidBlock```](#constants_blocks) | Called when PIN1 is changed successfully using PIN1
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong changing PIN1 code
#### Return value
None
#### Remarks
This method changes PIN1 code using old PIN1



<br><a name="pin_actions_changepin1withpuk"></a></br>
## changePin1WithPuk
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)changePin1To:(NSString *)newPin1 withPuk:(NSString *)puk success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPin1 | ```NSString*``` | New PIN1 code
| puk | ```NSString*``` | PUK code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN1 is successfully changed with PUK code
| failure | [```FailureBlock```](#constants_blocks) | Called something went wrong changing PIN1 with PUK code
#### Return value
None
#### Remarks
This method changes PIN1 code using PUK code



<br><a name="pin_actions_changepin2withpin2"></a></br>
## changePin2WithPin2
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)changePin2To:(NSString *)newPin2 withOldPin2:(NSString *)oldPin2 success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPin2 | ```NSString*``` | New PIN2 code
| oldPin2 | ```NSString*``` | Old PIN2 code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN2 is successfully changed with PIN2 code
| failure | [```FailureBlock```](#constants_blocks) | Called when something went wrong changing PIN2 code
#### Return value
None
#### Remarks
This method changes PIN2 code using old PIN2



<br><a name="pin_actions_changepin2withpuk"></a></br>
## changePin2WithPuk
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)changePin2To:(NSString *)newPin2 withPuk:(NSString *)puk success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| newPin1 | ```NSString*``` | New PIN1 code
| puk | ```NSString*``` | PUK code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN2 is successfully changed
| failure | [```FailureBlock```](#constants_blocks) | Called when PIN2 changing failed
#### Return value
None
#### Remarks
This method changes PIN2 code using PUK code



<br><a name="pin_actions_unlockpin1"></a></br>
## unblockPin1
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)unblockPin1WithPuk:(NSString *)puk newPin1:(NSString *)newPin1 success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| puk | ```NSString*``` | PUK code
| newPin1 | ```NSString*``` | new PIN1 code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN1 code successfully unblocked
| failure | [```FailureBlock```](#constants_blocks) | Called when PIN1 code unblocking fails
#### Return value
None
#### Remarks
This method unblocks PIN1 using PUK code



<br><a name="pin_actions_unlockpin2"></a></br>
## unblockPin2
MoppLibPinActions.h, @interface MoppLibPinActions
#### Syntax
```objectivec
+ (void)unblockPin2WithPuk:(NSString *)puk newPin2:(NSString *)newPin2 success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| puk | ```NSString*``` | PUK code
| newPin2 | ```NSString*``` | New PIN2 code
| success | [```SuccessBlock```](#constants_blocks) | Called when PIN2 code successfully unblocked
| failure | [```FailureBlock```](#constants_blocks) | Called when PIN2 code unblocking fails
#### Return value
None
#### Remarks
This method unblocks PIN2 code using PUK

<br><a name="crypto_actions"></a></br>
### <span style="color:#006EB5">Crypto Actions</span>

<br><a name="crypto_actions_searchldap"></a></br>
## searchLdapData
MoppLibCryptoActions.h, @interface MoppLibCryptoActions
#### Syntax
```objectivec
- (void)searchLdapData:(NSString *)identifier success:(LdapBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| identifier | ```NSString*``` | LDAP search request identifier
| success | ```LdapBlock``` | Called on successful completion of action. Includes ldap respone data as ```LdapResponse```.
| failure | ```FailureBlock``` | Block to be called when action fails. Includes error
#### Return value
None
#### Remarks
This method is used to search ldap data

<br><a name="crypto_actions_encryptdata"></a></br>
## encryptData
MoppLibCryptoActions.h, @interface MoppLibCryptoActions
#### Syntax
```objectivec
- (void)encryptData:(NSString *)fullPath withDataFiles:(NSArray*)dataFiles withAddressees:(NSArray*)addressees success:(VoidBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| fullPath | ```NSString*``` | Full path of encrypted file
| dataFiles | ```NSArray*``` | Array of ```CryptoDataFile``` associated with data files to be encrypted
| addressees | ```NSArray*``` | Array of ```Addressee``` associated with addressees of the encrypted file
| success | ```VoidBlock``` | Called when file is encrypted successfully
| failure | ```FailureBlock``` | Called when something went wrong with encryption
#### Return value
None
#### Remarks
This method is used to encrypt data

<br><a name="crypto_actions_decryptdata"></a></br>
## decryptData
MoppLibCryptoActions.h, @interface MoppLibCryptoActions
#### Syntax
```objectivec
- (void)decryptData:(NSString *)fullPath withPin1:(NSString*)pin1 success:(DecryptedDataBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| fullPath | ```NSString*``` | Full path of encrypted file
| pin1 | ```NSString*``` | PIN1 code
| success | ```DecryptedDataBlock``` | Called when file is decrypted successfully
| failure | ```FailureBlock``` | Called when something went wrong with decryption
#### Return value
None
#### Remarks
This method is used to decrypt CDOC

<br><a name="crypto_actions_parsecdoc"></a></br>
## parseCdocInfo
MoppLibCryptoActions.h, @interface MoppLibCryptoActions
#### Syntax
```objectivec
- (void)parseCdocInfo:(NSString *)fullPath success:(CdocContainerBlock)success failure:(FailureBlock)failure;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| fullPath | ```NSString*``` | Full path of CDOC container
| success | ```CdocContainerBlock``` | Called when file is parsed successfully
| failure | ```FailureBlock``` | Called when something went wrong with parsing
#### Return value
None
#### Remarks
This method is used to parse and get info of CDOC container

<br><a name="mobile_id"></a></br>
### <span style="color:#006EB5">Mobile-ID Service</span>

<br><a name="mobile_id_create_signature"></a></br>
## mobileCreateSignatureWithContainer
MoppLibService.h, @interface MoppLibService
#### Syntax
```objectivec
- (void)mobileCreateSignatureWithContainer:(NSString *)containerPath idCode:(NSString *)idCode language:(NSString *)language phoneNumber:(NSString *)phoneNumber withCompletion:(MobileCreateSignatureResponseBlock)completion andStatus:(SignatureStatusBlock)signatureStatus;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| containerPath | ```NSString*``` | File path to existing container
| idCode | ```NSString*``` | Personal identification code
| language | ```NSString*``` | ISO language code
| phoneNumber | ```NSString*``` | Phone number with country code
| completion | [```MobileCreateSignatureResponseBlock```](#constants_blocks) | Called when container successfully signed using Mobile-ID
| status | [```SignatureStatusBlock```](#constants_blocks) | Status code returned in Mobile-ID signing process;
#### Return value
None
#### Remarks
This is method is used to sign a container using Mobile-ID signing.
Language parameter indicates in which language Mobile-ID challenge dialog in the phone is displayed.


<br><a name="mobile_id_cancel_polling"></a></br>
## cancelMobileSignatureStatusPolling
MoppLibService.h, @interface MoppLibService
#### Syntax
```objectivec
- (void)cancelMobileSignatureStatusPolling;
```
#### Parameters
None
#### Return value
None
#### Remarks
This method cancels Mobile-ID signing process


<br><a name="readers_manager"></a></br>
### <span style="color:#006EB5">Smart-card readers manager</span>

<br><a name="readers_manager_start"></a></br>
## startDiscoveringReaders
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
- (void)startDiscoveringReaders;
```
#### Parameters
None
#### Return value
None
#### Remarks
Starts supported smart-card readers discovery.
```MoppLibCardReaderManagerDelegate ``` can be used for discovered reader
status change


<br><a name="readers_manager_stop"></a></br>
## stopDiscoveringReaders
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
- (void)stopDiscoveringReaders;
```
#### Parameters
None
#### Return value
None
#### Remarks
Prevents supported smart-card readers discovery when called


<br><a name="readers_manager_set_delegate"></a></br>
## setDelegate
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
- (void)setDelegate:id<MoppLibCardReaderManagerDelegate> delegate;
```
#### Parameters
| Parameter | Type | Description
| ------ | ------ | ----
| delegate | ```MoppLibCardReaderManagerDelegate ``` | Protocol to propagate card reader status change events
#### Return value
None
#### Remarks
Set's status change delegate for ```MoppLibCardReaderManager```



<br><a name="readers_manager_delegate"></a></br>
## MopplibCardReaderManagerDelegate protocol
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
@protocol MoppLibCardReaderManagerDelegate
```
#### Methods
- (void)moppLibCardReaderStatusDidChange:(MoppLibCardReaderStatus)status;
#### Remarks
Used to delegate card reader status to the protocol implementation.



<br><a name="readers_manager_reader_status"></a></br>
## MoppLibCardReaderStatus enum
MoppLibCardReaderManager.h, @interface MoppLibCardReaderManager
#### Syntax
```objectivec
@protocol MoppLibCardReaderManagerDelegate
```
#### Values
| Name | Value | Description
| ------ | ------ | ----
| ReaderNotConnected | 0 | Supported readr is discovered
| ReaderConnected | 1 | Reader is discovered and connection to it has been made
| CardConnected | 2 | Card is inserted into the reader and powered on
#### Remarks
Smart-card reader status returned from MopplibCardReaderManagerDelegate's moppLibCardReaderStatusDidChange


<br><a name="constants"></a></br>
### <span style="color:#006EB5">Constants and types</span>

<br><a name="constants_signature_status"></a></br>
## enum MoppLibSignatureStatus
MoppLibConstants.h
#### Syntax
```objectivec
typedef NS_ENUM(int, MoppLibSignatureStatus)
```
#### Parameters
| Name | Value | Description
| ------ | ------ | ----
| Valid | 0 | Signature is valid and equal to a handwritten signature
| Warning | 1 | Signature is valid but has warnings. Container has a specific feature that usually has arisen accidentally when containers were created.
| NonQSCD | 2 | The signature is not created by a QSCD
| Invalid | 3 | Digital signature has been declared invalid
| UnknownStatus | 4 | Programme was unable to check the validity of the signature at the given moment.


<br><a name="constants_errorcode"></a></br>
## enum MoppLibErrorCode
MoppLibConstants.h
#### Syntax
```objectivec
typedef NS_ENUM(NSUInteger, MoppLibErrorCode)
```
#### Entries
| Name | Value | Description
| ------ | ------ | ----
| moppLibErrorReaderNotFound | 10001 | Reader is not connected to phone
| moppLibErrorCardNotFound | 10002 | Reader is connected, but card is not detected
| moppLibErrorCardVersionUnknown | 10003 | Unknown card version
| moppLibErrorWrongPin | 10004 | Provided pin is wrong
| moppLibErrorGeneral | 10005 | General error
| moppLibErrorInvalidPin | 10006 | New pin does not apply to rules
| moppLibErrorPinMatchesVerificationCode | 10007 | New pin must be different from old pin or puk
| moppLibErrorIncorrectPinLength | 10008 | New pin is too short or too long
| moppLibErrorPinTooEasy | 10009 | New pin is too easy
| moppLibErrorPinContainsInvalidCharacters | 10010 | Pin contains invalid characters. Only numbers are allowed
| moppLibErrorUrlSessionCanceled | 10012 | NSURLErrorCanceled occured when connecting to external service.
| moppLibErrorXmlParsingError | 10013 | AEXMLDocument loadXml failed to parse data to XML.
| MoppLibErrorDDSError | 10014 | DigiDoc Service error
| moppLibErrorPinNotProvided | 10015 | User did not provide pin for action that required authentication
| moppLibErrorPinBlocked | 10016 | User did not provide pin for action that required authentication
| moppLibErrorFileNameTooLong | 10017 | File name too long
| moppLibErrorNoInternetConnection | 10018 | No internet connection
| moppLibErrorPinMatchesOldCode | 10019 | New pin must be different from old pin or puk
| moppLibErrorReaderSelectionCanceled | 10020 | User canceled card reader selection
| moppLibErrorRestrictedApi | 10021 | Restricted API. Some functionality is not available for third-party apps
| moppLibErrorLdapResponseNotFound | 10022 | Empty Ldap response
| moppLibErrorDuplicatedFilename | 10023 | Filename already exists in container

<br><a name="constants_notifications"></a></br>
## Notifications
MoppLibConstants.h
#### Notifications names
| Name | Description
| ---- | ----
| kMoppLibNotificationReaderStatusChanged | Notification to indicate reader status change
| kMoppLibNotificationRetryCounterChanged | Notification to indicate retry counter change


<br><a name="constants_blocks"></a></br>
## Block type definitions
MoppLibConstants.h

| Name | Type | Description
| ------ | ------ | ----
| DataSuccessBlock | ```void (^)(NSData *responseData);``` | NSData* type object returned on successful operation
| ObjectSuccessBlock | ```void (^)(NSObject *responseObject);``` | NSObject* type object returned on successful operation
| FailureBlock | ```void (^)(NSError *error);``` | NSError* type object return upon operation failure
| CertDataBlock | ```void (^)(MoppLibCertificateData *certData);``` | MoppLibCertificateData* type object returned on successful operation
| PersonalDataBlock | ```void (^)(MoppLibPersonalData *personalData);``` | MoppLibPersonalData* type object returned on successful operation
| SignatureStatusBlock | ```void (^) (MoppLibContainer *container, NSError *error, NSString *status);``` | Block used for signature status information
| ContainerBlock | ```void (^)(MoppLibContainer *container);``` | MoppLibContainer* type object returned on successful container operation
| LdapBlock | ```void (^)(NSMutableArray *ldapResponse);```| NSMutableArray* of  ```Addressee``` objects returned on successful operation
| CdocContainerBlock | ```void (^)(CdocInfo *cdocInfo);```| CdocInfo* type object returned on successful operation
| DecryptedDataBlock | ```void (^)(NSMutableDictionary *decryptedData);```| NSMutableDictionary* type object returned on successful operation
| MobileCreateSignatureResponseBlock | ```void (^)(MoppLibMobileCreateSignatureResponse);``` | Mobile-ID signature response object return on successful Mobile-ID sign operation
| BoolBlock | ```void (^)(BOOL);``` | Block type with ```BOOL``` as a parameter
| NumberBlock | ```void (^)(NSNumber*)``` | Block type with ```NSNumber*``` as a parameter
| VoidBlock | ```void (^)(void);``` | Empty callback block


<br><a name="response_objects"></a></br>
### <span style="color:#006EB5">Response objects</span>
Objects returned from various MoppLib operations

<br><a name="response_object_certdata"></a></br>
## MoppLibCertificateData
MoppLibCertificateData.h, @interface MoppLibCertificateData
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| isValid | ```BOOL``` | ```YES``` if ceritifcate is valid, ```NO ``` otherwise
| expiryDate | ```NSDate*``` | Expiry date of certificate
| organization | ```MoppLibCertOrganization``` | Organization of ceritifcate
#### MoppLibCertOrganization enum
| Name | Value | Description
| ---- | ----- | ----
| IDCard | 0 | ID-card
| MobileID | 1 |  Mobile-ID
| DigiID | 2 | Digi-ID
| EResident | 3 | E-resident
| Unknown | 4 | Unknown

<br><a name="response_object_personaldata"></a></br>
## MoppLibPersonalData
MoppLibPersonalData.h, @interface MoppLibPersonalData
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| firstNameLine1 | ```NSString*``` | Person's given name
| firstNameLine2 | ```NSString*``` | Person's given name
| surname | ```NSString*``` | Person's surname
| sex | ```NSString*``` |  Person's sex
| nationality | ```NSString*``` | Person's nationality
| birthDate | ```NSString*``` | Person's birth date
| personalIdentificationCode | ```NSString*``` |  Personal identification code
| documentNumber | ```NSString*``` | Document number
| expiryDate | ```NSString*``` |  Expiration date
| dateIssued | ```NSString*``` | Date issued
| residentPermitType | ```NSString*``` | Type of residence permit


<br><a name="response_object_container"></a></br>
## MoppLibContainer
MoppLibContainer.h, @interface MoppLibContainer
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| fileName | ```NSString*``` | Name of the container
| filePath | ```NSString*``` | File path of the container
| fileAttributes | ```NSDictionary*``` | File attributes of the container
| dataFiles | ```NSArray*``` | Array of ```MoppLibDataFile ``` objects associated with the container
| signatures | ```NSArray*``` | Array of ```MoppLibSignature ``` objects associated with the container
#### Member methods
| Name | Return value | Description
| ---- | ------------ | ---
| isSigned | ```BOOL``` | Returns ```YES``` if container is signed, ```NO ``` otherwise
| isEmpty | ```BOOL``` | Returns ```YES``` if container has no signatures of data files, ```NO ``` otherwise
| isDDocType | ```BOOL``` | Returns ```YES``` container is DDOC type, ```NO ``` otherwise
| isAsiceType | ```BOOL``` | Returns ```YES``` if container is ASiC-E type, ```NO ``` otherwise
| isLegacyType | ```BOOL``` | Return ```YES``` if container is legacy type (ADOC, EDOC, DDOC, ASICS, PDF), ```NO ``` otherwise
| fileNameWithoutExtension | ```NSString*``` | Container name without the extension
| getNextSignatureId | ```NSString*``` | Returns next signature ID

<br><a name="response_object_datafile"></a></br>
## MoppLibDataFile
MoppLibDataFile.h, @interface MoppLibDataFile
#### Properties
| Name | Type | Descriptione
| ---- | ---- | ----
| mediaType | ```NSString*``` | Media type of the data file
| fieldId | ```NSString*``` | File ID of the data file
| fileName | ```NSString*``` | Filename of data file
| fileSize | ```long``` | File size of data file

<br><a name="response_object_signature"></a></br>
## MoppLibSignature
MoppLibSignature.h, @interface MoppLibSignature
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| subjectName | ```NSString*``` | Contains signer's fullname and personal identification code
| timestamp | ```NSDate*``` | Signature timestamp
| status | ```MoppLibSignatureStatus``` | Signature status

<br><a name="response_object_mobilecreatesignatureresponse"></a></br>
## MoppLibMobileCreateSignatureResponse
MoppLibMobileCreateSignatureResponse.h, @interface MoppLibMobileCreateSignatureResponse
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| challengeId | ```NSString*``` | Mobile-ID challenge ID
| sessCode | ```NSInteger``` | Session code
| status | ```NSString*``` | Signature response status

<br><a name="response_object_cdocinfo"></a></br>
## CdocInfo
CdocInfo.h, @interface CdocInfo
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| addressees | ```NSMutableArray<Addressee *>``` | Cdoc container addressees
| dataFiles | ```NSMutableArray<CryptoDataFile *>``` | Cdoc container data files

<br><a name="response_object_addressee"></a></br>
## Addressee
Addressee.h, @interface Addressee
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| givenName | ```NSString*``` | Given name of addressee
| surname | ```NSString*``` | Surname of addressee
| identifier | ```NSString*``` | Identifier of addressee
| type | ```NSString*``` | Type of addressee certificate
| cert | ```NSData*``` | Auth certificate of addressee
| validTo | ```NSDate*``` | Expiration date of addressee auth certificate

<br><a name="response_object_cryptodatafile"></a></br>
## CryptoDataFile
CryptoDataFile.h, @interface CryptoDataFile
#### Properties
| Name | Type | Description
| ---- | ---- | ----
| filename | ```NSString*``` | Filename of data file
| filePath | ```NSString*``` | File path of data file
