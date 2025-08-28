> [!NOTE]
> REPLACE `VERSION` WITH THE ACTUAL RELEASE VERSION!<br>
> YOU FIND IT HERE: https://repo.larrox.dev/#/releases/dev/larrox/LarroxUtilsAPI

## MAVEN
```xml
<repository>
  <id>larroxutils-releases</id>
  <name>LarroxUtilsAPI</name>
  <url>https://repo.larrox.dev/releases</url>
</repository>
```

```xml
<dependency>
  <groupId>dev.larrox</groupId>
  <artifactId>LarroxUtilsAPI</artifactId>
  <version>VERSION</version>
</dependency>
```

## GRADLE - GROOVY
```gradle
maven {
    name "larroxutilsReleases"
    url "https://repo.larrox.dev/releases"
}
```

```gradle
implementation("dev.larrox:LarroxUtilsAPI:VERSION")
```

## GRADLE - KOTLIN
Kotlin user. U should know...

```gradle
maven {
    name = "larroxutilsReleases"
    url = uri("https://repo.larrox.dev/releases")
}
```

```gradle
implementation "dev.larrox:LarroxUtilsAPI:VERSION"
```

## SBT - DONT REPORT ANY ERRORS
```sbt
resolvers +=
  "larroxutils-releases"
     at "https://repo.larrox.dev/releases"
```

```sbt
"dev.larrox" %% "LarroxUtilsAPI" %% "VERSION"
```
