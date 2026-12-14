# Memory Leak in Java

## What is a Memory Leak?

A memory leak occurs when objects that are no longer needed remain reachable in an application. The Garbage Collector (GC) can only collect objects that are unreachable from GC Roots, so objects that are still referenced cannot be collected.

## ArrayList Example

An object added to a list remains reachable through that list, even after another reference to it is set to `null`:

```java
List<Object> list = new ArrayList<>();

Object obj = new Object();
list.add(obj);
obj = null;
```

Although `obj` is now `null`, the object is still reachable through `list` and cannot be collected while that reference remains. This can cause increased memory usage, reduced performance, more frequent GC activity, and eventually an `OutOfMemoryError` (OOME).

## Common Causes and Fixes

### Static Collections

A static collection can retain objects after local references go out of scope. For example, a static employee list continues to hold its employees until those references are removed:

```java
private static final List<Employee> employees = new ArrayList<>();

void addEmployee(Employee employee) {
    employees.add(employee);
}
```

Clear the collection when its contents are no longer needed:

```java
employees.clear();
```

### Unclosed Resources

Forgetting to close a resource such as a `FileInputStream` can retain resources:

```java
FileInputStream input = new FileInputStream("data.txt");
```

Use try-with-resources to close it automatically:

```java
try (FileInputStream input = new FileInputStream("data.txt")) {
    // Read from the file.
}
```

### Improper Caching

An unbounded static cache can keep entries in memory indefinitely:

```java
private static final Map<Integer, Employee> cache = new HashMap<>();
```

Limit the cache size and evict older entries, for example by using an LRU (Least Recently Used) eviction policy.

### ThreadLocal Values

In a reused thread pool, a thread can retain a `ThreadLocal` value after the work that needed it has finished. Remove the value in a `finally` block:

```java
try {
    threadLocal.set(value);
    // Do work.
} finally {
    threadLocal.remove();
}
```

## Diagnosing Memory Leaks

Heap dumps can help identify objects that remain reachable and what is retaining them. Useful tools include:

- Eclipse MAT
- VisualVM
- JProfiler
- JConsole
- Java Flight Recorder
