**Save Biometrics** ### **Save Biometrics** ###

Method to save a citizen's biometric information.

```
#!java

public void saveBiometry(@NotNull SaveBiometryIn saveBiometryIn, @NotNull CallbackSaveBiometry listener)
```

```diff
- Next New Save Biometrics
```


```
#!java


```
Receives as parameters

Parameters ## Parameters ##

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 SaveBiometryIn | Object | SI | SI | Object with required parameters
 CallbackSaveBiometry| Callback | Callback | YES | Returns a SaveBiometry and TransactionResponse


## Parameters SaveBiometryIn ## Parameter | Type | Required

Parameter | Type | Required | Description
------------------- | ------------- | ------------- | -------------
 GuidCiu | String | SI | Citizen's unique identification
 IdService | int | SI | Service Id
 SubType | String | SI | Differentiates the service
 value | String | SI | Biometric data Base64
 format | String | SI | Image format type
 dataAdi data | String | SI | Additional Data
 user | String | SI | User storing information

```
#!java

public GuardarBiometriaIn(String guidCiu, //Citizen's unique identifier
                          String idService, //Id of the service
                          String subType, //Differentiates the service
                          String value, //Base64 biometric data
                          String format, //Image format type
                          String dataAdi data, //Additional data
                          String user) //User saving information
```

and returns the class SaveBiometrics

#### Parameters SaveBiometry ####

Parameter | Type | Description
------------------- | ------------- | ------------- 
 guidBio | String | Biometrics Unique Identifier
 TransactionResponse | List | Transaction response

```
#!java

public SaveBiometrics(String guidBio, TransactionResponse transactionResponseTransaction)
```

e.g:


```
#!java

SaveBiometryIn saveBiometryIn = new SaveBiometryIn();
        saveBiometriaIn.setGuidCiu(guidCiu);
        saveBiometriaIn.setIdService("5");
        saveBiometriaIn.setSubType(subtype);
        saveBiometriaIn.setFormat("JPG_B64");
        saveBiometriaIn.setDataAdi("");
        saveBiometriaIn.setUser("test");
        saveBiometriaIn.setValue(ImageUtils.getEncodedBase64FromFilePath(stringExtra));

        ServicesOlimpia.getInstance().saveBiometry(saveBiometryIn, new OlimpiaInterface.CallbackSaveBiometry() {
            @Override
            public void onSuccess(SaveBiometry saveBiometry) {
                //
            }

            @Override
            public void onError(TransactionResponse transactionResponse) {
                //
            }
        });
```
[return to services](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Services)