Welcome to the **official Wiki** of **LarroxUtilsAPI** — a modern utility library for Spigot/Bukkit plugin developers.  
This API provides ready-to-use utilities that simplify common plugin development tasks, saving you time and boilerplate code.  

---

## 🚀 Features at a Glance
- ⚡ **ConfigManager** – Manage multiple `.yml` files with ease.  
- 🔧 **TaskUtil** – Run tasks instantly, delayed, or repeating on the main thread.  
- 📋 **HashMapUtil** – Create `Map` objects in a clean, readable way.  
- ✅ **BooleanManager** – Check build states (Dev, Release, LarroxDev).  
- 🧰 Many more helper utilities designed to make development faster.  

---

## 📥 Installation  

> [!NOTE]  
> **Always replace `VERSION` with the latest release!**  
> You can find the current version here: [Larrox Repo Releases](https://repo.larrox.dev/#/releases/dev/larrox/LarroxUtilsAPI)

### Maven
```xml
<repository>
  <id>larroxutils-releases</id>
  <name>LarroxUtilsAPI</name>
  <url>https://repo.larrox.dev/releases</url>
</repository>

<dependency>
  <groupId>dev.larrox</groupId>
  <artifactId>LarroxUtilsAPI</artifactId>
  <version>VERSION</version>
</dependency>
````

### Gradle (Groovy)

```gradle
maven {
    name "larroxutilsReleases"
    url "https://repo.larrox.dev/releases"
}

implementation("dev.larrox:LarroxUtilsAPI:VERSION")
```

### Gradle (Kotlin DSL)

```gradle
maven {
    name = "larroxutilsReleases"
    url = uri("https://repo.larrox.dev/releases")
}

implementation("dev.larrox:LarroxUtilsAPI:VERSION")
```

### SBT

```sbt
resolvers +=
  "larroxutils-releases" at "https://repo.larrox.dev/releases"

"dev.larrox" %% "LarroxUtilsAPI" %% "VERSION"
```

---

## 📚 Documentation

Explore the documentation for each utility:

* [[⚡ ConfigManager](https://github.com/copyandbuild/LarroxUtilsAPI/wiki/ConfigManager)
* [[🔧 TaskUtil](https://github.com/copyandbuild/LarroxUtilsAPI/wiki/Tasks)
* [[📋 HashMapUtil](https://github.com/copyandbuild/LarroxUtilsAPI/wiki/HashMap)
* [[✅ BooleanManager](https://github.com/copyandbuild/LarroxUtilsAPI/wiki/BooleanManager)

---

## 🤝 Contribution

Contributions are welcome! 🎉

* Report issues
* Suggest new utilities
* Open pull requests

---

## 📜 License

LarroxUtilsAPI is licensed under the **MIT License**.

```

Would you like me to make the homepage more **developer-friendly** (shorter + quickstart code snippet) or more like a **product landing page** (emojis, feature highlights, links)?
```