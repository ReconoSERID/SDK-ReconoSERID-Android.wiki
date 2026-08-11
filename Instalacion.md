# **ReconoSerSdk** #


## **Instalación** ##

### El SDK Olimpia IT permite la integración con tecnologías hibrídas y nativas como por ejemplo: React Native, Flutter, Ionic y nativas Swift y Kotlin.

En gradle.properties debes agregar

![token.jpg](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/blob/master/gradleProperties.jpg)

En build.gradle Project debes agregar 

![gradle1.jpg](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/1259652769-gradle1.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1586806663&Signature=kgqyWbbu90tjXNc%2FH6CPIC%2BnAW4%3D)


```
#!java

allprojects {
    repositories {
        jcenter()
        maven {
            url 'https://jitpack.io'
            credentials { username authToken }
        }
   }
}
```

```
#!Kotlin

allprojects {
    repositories {
        jcenter()
        maven {
            url 'https://jitpack.io'
            credentials { username authToken }
        }
   }
}
```


y para agregar el sdk solo es agregar dentro del build.gradle Module en las dependencies:


versiones anteriores 1.5.5 & 1.5.8

### 1.5.15-beta5

Para esta nueva versión se cambio la forma de integración del SDK, se debe realizar la siguiente implementación:

``` implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk:1.5.15-beta5:staging@aar") { transitive = true }```

Para ambiente de desarrollo colocar **develop**

``` implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk:1.5.15-beta5:**ambiente**@aar") { transitive = true } ```

Para ambiente de pruebas para producción **production** 

``` implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk:1.5.15-beta5:**ambiente**@aar") { transitive = true } ```

![](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/blob/master/library%20154.jpg)

Adicional en el build.gradle Module agrega dentro de android:

![gradle3.jpg](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/450046433-gradle3.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1587500112&Signature=KgJpk%2F%2F%2Bg%2BlHcUU%2FrzcEr4YDR%2F0%3D)

### Update 1.5.8

Mejoras en la lectura de documentos Colombianos (CC, TI y CE)
Se cambia mascara en biometria facial

### Update 1.5.15-beta5 en adelante

Mejoras en la lectura de documentos Colombianos, lectura de documentos adicionales y extranjeros.
Mascara mejorada para lectura de documentos y validación de biometría facial.
Actualizaciones y optimizaciones en varios servicios.


Adicional en el build.gradle Module agrega dentro de android:

```
#!java & !Kotlin

 compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }

 //Para versiones superiores a la 2.2.8.beta5, usar DataBinding y ViewBinding
 buildFeatures {
        dataBinding true // for data binding
        viewBinding true // for view binding
    }

 kotlinOptions {
        jvmTarget = JavaVersion.VERSION_1_8
    }
```

### 1.6.0 en adelante

Para esta nueva versión se cambio la forma de integración del SDK, se debe realizar la siguiente implementación:

``` implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk:1.6.0:staging@aar") { transitive = true }```

Para ambiente de desarrollo colocar **develop**

Ejemplo

``` implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk:1.6.0:develop@aar") { transitive = true }```

Para ambiente de pruebas para producción **production** 

Ejemplo

``` implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk:1.6.0:producción@aar") { transitive = true }```

![](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/blob/master/library%20154.jpg)

Sin embargo, una forma mas elegante, simple y fácil de implementar se puede realizar en el build.gradle Module dentro de android:

``` 
ext {
    flavorSDK = 'develop'
    sdkVersion = '1.6.0'
    reconoserIdVersion = "org.bitbucket.reconoser_id.sdk_android:reconosersdk:$sdkVersion:$flavorSDK@aar"
}
```

![token.jpg](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/blob/master/Ext.png)

Siendo para este ejemplo "flavorSDK", uno de los ambientes de desarrollos anteriormente nombrados, "sdkVersion" la versión del sdk a implementar, mientras que "reconoserIdVersion" la implementación completa de la librería donde se aloja el SDK.

Adicionalmente, en el build.gradle app solo con la siguiente linea de código se puede descargar e implementar la librería del SDK, ya que en build.gradle Module se realizó la concatenación de caracteres (Strings) para su respectiva implementación:

 ```
 /* ReconoSER ID */
    implementation("$reconoserIdVersion"){ transitive = true }
```

![token.jpg](https://github.com/ReconoSERID/SDK-ReconoSERID-Android/blob/master/Implement.png)

![gradle3.jpg](https://bitbucket-assetroot.s3.amazonaws.com/repository/xXjoGMq/450046433-gradle3.jpg?AWSAccessKeyId=AKIA6KOSE3BNJRRFUUX6&Expires=1587500112&Signature=KgJpk%2F%2F%2Bg%2BlHcUU%2FrzcEr4YDR%2F0%3D)


```diff
+ Actualización en la integración del SDK 3.0.0+
```
La nueva forma de integrar el SDK se debe hacer como se venía realizando, pero se deben hacer algunos ajustes:

-se debe remover : { transitive = true }

-se debe remover luego del número de versión el ambiente al que va enfocado la integración, en este ejemplo : :staging@aar

``` implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk:1.6.0:staging@aar") { transitive = true }```

Por otra parte se debe adicionar el ambiente previo al número  de versión, es decir para este ejemplo se vería de la siguiente forma: 

```diff
- implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk-develop:3.1.0")

```

Haciendo el cambio de staging por el ambiente que se requiera en ese momento, es decir se puede sustituir staging por develop o production

```diff
+ Actualización en la integración del SDK 3.2.5.+
```
La nueva forma de integrar el SDK se debe hacer como se venía realizando, pero se deben hacer algunos ajustes:

-se debe cambiar el dominio del repositorio "org.bitbucket.reconoser_id.sdk_android" por este nuevo "org.bitbucket.sdkolimpia.sdk_android".

```diff 
- Viejo:
- implementation("org.bitbucket.reconoser_id.sdk_android:reconosersdk-develop:3.1.0")
``` 

```diff
+ Nuevo: 3.2.6+
+ implementation ("org.bitbucket.sdkolimpia.sdk_android:reconosersdk-develop:3.2.6")
```

[volver](https://github.com/ReconoSERID/SDK-ReconoSerId-Android/wiki)