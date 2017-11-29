# References
- [Support Library](https://developer.android.com/topic/libraries/support-library/)
- [Support Library Packages](https://developer.android.com/topic/libraries/support-library/packages.html) : list of libraries
- [Support Library Setup](https://developer.android.com/topic/libraries/support-library/setup.html)

# Potential issues
- [Could not find com.android.support:appcompat-v7:25.3.1](https://stackoverflow.com/questions/44213176/could-not-find-com-android-supportappcompat-v725-3-1/44575750#44575750) : my answer

# Setup
From now on : 

    The support libraries are now available through Google's Maven repository. 
    You do not need to download the support repository from the SDK Manager.

Configure the access to [Google's Maven repository](https://developer.android.com/studio/build/dependencies.html#google-maven) like this in _<PROJECT_ROOT>/build.gradle_ : 

```groovy
allprojects {
    repositories {
        google()
        jcenter()
    }
}
```

# Check latest version

For example for **com/android/support/appcompat-v7**, you can check the latest version by following [this link](https://dl.google.com/dl/android/maven2/com/android/support/appcompat-v7/maven-metadata.xml).