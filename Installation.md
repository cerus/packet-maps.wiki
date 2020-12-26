# Installation

You can install / implement `packet-maps` into your project using Jitpack.io: https://jitpack.io/#cerus/packet-maps

## Maven

```xml

<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

```xml

<depencencies>
    <dependency>
        <groupId>com.github.cerus</groupId>
        <artifactId>packet-maps</artifactId>
        <version>Tag</version>
    </dependency>
</depencencies>
```

## Gradle

```
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}

dependencies {
    implementation 'com.github.cerus:packet-maps:Tag'
}
```