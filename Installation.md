## **ReconoSerSdk** ## **Installation** ##


## **Installation** ##

![token.jpg](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/blob/master/gradleProperties.jpg)

En build.gradle Project debes agregar 

![gradle1.jpg](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/1259652769-gradle1.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1586806663&Signature=kgqyWbbu90tjXNc%2FH6CPIC%2BnAW4%3D)

```
#!java

jcenter()
        maven {
            url 'https://jitpack.io'
            credentials { username authToken }
        }
```

and to add the sdk just add it inside the build.gradle Module in the dependencies:


Current version 1.5.8

previous version 1.5.5

### 1.5.5

For this new version the SDK integration way was changed, the following implementation must be done:

```` implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk:1.5.5:staging@aar") { transitive = true }`````

For test environment place **staging** for production **production**. 

Example
implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk:1.5.5:**environment**@aar") { transitive = true }

![](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/blob/master/library%20154.jpg)

Additional in the build.gradle Module add inside android:

![gradle3.jpg](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/450046433-gradle3.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1587500112&Signature=KgJpk%2F%2F%2Bg%2BlHcUU%2FrzcEr4YDR%2F0%3D)

### Update 1.5.8

```
#!java

 compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
```

[back](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/wiki/Home---English-Version)