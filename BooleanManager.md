> [!NOTE]
> BooleanManager was added in DEV-BUILD-1.0.0

With the BooleanManager you can Check True/False States of LarroxUtilsAPI.

### Booleans in BoolenManager
Until a Release is out, refer to your TabCompleter.


### Examples
**EXAMPLE** (with System#println)
```java
    public static void printBuildInfo() {
        // Checking if its the Dev-Build
        if (isDevBuild) {
            System.out.println("💻 Running LarroxUtilsAPI Dev!");
        }
        // Check if its the Release Build
        if (isReleaseBuild) {
            System.out.println("🚀 Running LarroxUtilsAPI Release!");
        }
        // You probably dont need it, except you are me (Larrox).
        if (isLarroxBuild) {
            System.out.println("🔧 Running LarroxUtilsAPI LarroxDev!");
        }
    }
```

**EXAMPLE 2** (with LarroxUtilAPI's Logger)
```java

import dev.larrox.Logger;

    public static void printBuildInfo() {
        // Checking if its the Dev-Build
        if (isDevBuild) {
            Logger.info("💻 Running LarroxUtilsAPI Dev!");
        }
        // Check if its the Release Build
        if (isReleaseBuild) {
            Logger.info("🚀 Running LarroxUtilsAPI Release!");
        }
        // You probably dont need it, except you are me (Larrox).
        if (isLarroxBuild) {
            Logger.info("🔧 Running LarroxUtilsAPI LarroxDev!");
        }
    }
```


