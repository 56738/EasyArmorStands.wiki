# Dependency

The EasyArmorStands API is available in the [TrainCarts](https://github.com/bergerhealer/TrainCarts) Maven repository:

## Maven

```xml
<repository>
    <id>mgdev-repo</id>
    <url>https://ci.mg-dev.eu/plugin/repository/everything</url>
</repository>
```

```xml
<dependency>
  <groupId>me.m56738</groupId>
  <artifactId>easyarmorstands-api</artifactId>
  <version>2.5.0</version>
  <scope>provided</scope>
</dependency>
```

## Gradle

```kts
maven("https://ci.mg-dev.eu/plugin/repository/everything")
```

```kts
compileOnly("me.m56738:easyarmorstands-api:2.5.0")
```