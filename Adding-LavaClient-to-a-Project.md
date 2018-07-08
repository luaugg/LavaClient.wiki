Adding LavaClient to a project is pretty easy. The full library -- with dependencies added -- takes up around 24MB (as of v3.0.0). You can find the sources .jar, the javadocs and the .jar with dependencies added on [the latest release](https://github.com/SamOphis/LavaClient/releases/latest). This is the manual option for those who cannot use a proper build tool for example.

The recommended approach is to add LavaClient through JCenter using a good build tool such as Gradle. Replace `version` in the example Gradle code below with the version printed on this badge: [![Download](https://api.bintray.com/packages/samophis/maven/LavaClient/images/download.svg) ](https://bintray.com/samophis/maven/LavaClient/_latestVersion)

```gradle
repositories {
    jcenter()
}

dependencies {
    compile 'com.github.samophis:LavaClient:version'
}
```

Here's the dependency itself with Maven:
```xml
<dependency>
  <groupId>com.github.samophis</groupId>
  <artifactId>LavaClient</artifactId>
  <version>version</version>
  <type>pom</type>
</dependency>
```

The equivalent code for other build tools such as Maven should work exactly the same too, however Gradle is used in this project and I'm not competent enough with Maven or any other build tools to write examples. After this stage, you're all sorted!