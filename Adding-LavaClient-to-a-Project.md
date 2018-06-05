## Adding LavaClient to a Project

Adding LavaClient to a project is pretty easy. The full library -- with dependencies added -- takes up around 34MB (as of v1.2). You can find the sources .jar, the javadocs and the .jar with dependencies added on [the latest release](https://github.com/SamOphis/LavaClient/releases). This is the manual option for those who cannot use a proper build tool for example.

The recommended approach is to add LavaClient through JitPack using a good build tool such as Gradle. Replace `version` in the example Gradle code below with the version printed on this badge: [![Release](https://jitpack.io/v/SamOphis/LavaClient.svg?style=flat-square)](https://jitpack.io/#SamOphis/LavaClient)

```gradle
repositories {
    jcenter()
    maven {url 'https://jitpack.io'}
}

dependencies {
    compile 'com.github.SamOphis:LavaClient:version'
}
```

The equivalent code for other build tools such as Maven should work exactly the same too, however Gradle is used in this project and I'm not competent enough with Maven or any other build tools to write examples. After this stage, you're all sorted!