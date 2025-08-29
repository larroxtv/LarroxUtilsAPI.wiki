To use **LarroxUtilsAPI** in your project, you need to add the repository and dependency to your build tool configuration.  

---

> [!NOTE]  
> **REPLACE `VERSION` WITH THE ACTUAL RELEASE VERSION!**  
> You can find the latest version here: [Larrox Repo Releases](https://repo.larrox.dev/#/releases/dev/larrox/LarroxUtilsAPI)  

---

## 🛠️ Maven Setup  

### Repository
```xml
<repository>
  <id>larroxutils-releases</id>
  <name>LarroxUtilsAPI</name>
  <url>https://repo.larrox.dev/releases</url>
</repository>
````

### Dependency

```xml
<dependency>
  <groupId>dev.larrox</groupId>
  <artifactId>LarroxUtilsAPI</artifactId>
  <version>VERSION</version>
</dependency>
```

---

## 🛠️ Gradle (Groovy) Setup

### Repository

```gradle
maven {
    name "larroxutilsReleases"
    url "https://repo.larrox.dev/releases"
}
```

### Dependency

```gradle
implementation("dev.larrox:LarroxUtilsAPI:VERSION")
```

---

## 🛠️ Gradle (Kotlin DSL) Setup

Kotlin users — you should know.

### Repository

```gradle
maven {
    name = "larroxutilsReleases"
    url = uri("https://repo.larrox.dev/releases")
}
```

### Dependency

```gradle
implementation("dev.larrox:LarroxUtilsAPI:VERSION")
```

---

## 🛠️ SBT Setup

### Repository

```sbt
resolvers +=
  "larroxutils-releases" at "https://repo.larrox.dev/releases"
```

### Dependency

```sbt
"dev.larrox" %% "LarroxUtilsAPI" %% "VERSION"
```

---

## ✅ Best Practices


* For production projects, **avoid using devbuilds** or **larroxbuilds** unless you want the latest development changes.

```
```