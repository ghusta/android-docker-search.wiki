## Problem

Default generated apk file names are _app-debug.apk_ or _app-release.apk_.  
It would be better to customize it, including the version name.

## Solution

```groovy
android {
    compileSdkVersion 22
    buildToolsVersion "22.0.1"
    defaultConfig {
        applicationId "com.company.app"
        minSdkVersion 13
        targetSdkVersion 21
        versionCode 14       // increment with every release
        versionName '1.4.8'   // change with every release
        setProperty("archivesBaseName", "MyCompany-MyAppName-$versionName")
    }
}
```

## References
See : 
- [“ app-release.apk” how to change this default generated apk name](https://stackoverflow.com/questions/28249036/app-release-apk-how-to-change-this-default-generated-apk-name)
- [How to set versionName in APK filename using gradle?](https://stackoverflow.com/questions/18332474/how-to-set-versionname-in-apk-filename-using-gradle)