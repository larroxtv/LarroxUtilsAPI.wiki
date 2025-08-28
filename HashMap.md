

> [!NOTE]
> Dont forget to Import the HashMapUtil!
> ```java
> import dev.larrox.HashMapUtil
> ```

## Empty map
```java
Map<String, Integer> empty = HashMapUtil.create();
```

## Map with entries (varargs)
```java
Map<String, String> map1 = HashMapUtil.of(
    "Name", "Steve",
    "World", "Overworld"
);
```

## Map with a single key-value pair
```java
Map<Integer, String> map2 = HashMapUtil.of(1, "One");
```

## Builder style
```java
Map<String, Integer> map3 = HashMapUtil.<String, Integer>builder()
    .put("Apple", 5)
    .put("Banana", 10)
    .build();
```