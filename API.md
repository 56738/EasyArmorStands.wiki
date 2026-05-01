# Dependency

The EasyArmorStands API is available in a Maven repository:

## Maven

```xml
<repository>
    <id>m56738-repo</id>
    <url>https://repo.56738.me/repository/maven-public/</url>
</repository>
```

```xml
<dependency>
  <groupId>me.m56738</groupId>
  <artifactId>easyarmorstands-api</artifactId>
  <version>3.0.0</version>
  <scope>provided</scope>
</dependency>
```

## Gradle

```kts
maven("https://repo.56738.me/repository/maven-public/")
```

```kts
compileOnly("me.m56738:easyarmorstands-api:3.0.0")
```