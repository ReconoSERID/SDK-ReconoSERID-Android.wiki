# **ReconoSerSdk** #


## **Instalación** ##

En gradle.properties debes agregar

![token.jpg](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/1466467624-token.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1587500112&Signature=DQhn3M8YMdW7ZVsJ0wkEvA0j2Ww%3D)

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


y para agregar el sdk solo es agregar dentro del build.gradle Module en las dependencies:

![gradle2.jpg](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/3455856124-gradle2.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1587500112&Signature=lwbSs934mMriewCNDw0yQJYlWAo%3D)

```
#!java

implementation 'org.bitbucket.reconoser_id:sdk_android:1.4.5'
```


Versión actual 1.4.5
versión anterior 1.4.3

Adicional en el build.gradle Module agrega dentro de android:

![gradle3.jpg](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/450046433-gradle3.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1587500112&Signature=KgJpk%2F%2F%2Bg%2BlHcUU%2FrzcEr4YDR%2F0%3D)


```
#!java

 compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
```


[volver](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki)