# Memory Leak in Java

## Memory Leak in Java

A memory leak occurs when objects are no longer needed by the
application but are still reachable through references somewhere in the
code.

The Garbage Collector (GC) removes objects that are unreachable from GC
Roots. It cannot remove objects that are still reachable, even if the
application no longer needs them.

## Example

### Step 1: Creating an object and adding it to an ArrayList

<img width="1643" height="481" alt="image" src="https://github.com/user-attachments/assets/e24f355b-c77b-4334-94c1-2ce211a90891" />


1.  `obj` is created in heap memory.
2.  An `ArrayList` is created in heap memory, and the reference variable
    `list` points to it.
3.  When we add `obj` to the list using `list.add(obj)`, the ArrayList
    stores the reference of `obj` in its internal array. For example,
    `list.get(0)` returns the stored object reference.

### Step 2: When `obj` is assigned `null`
<img width="875" height="423" alt="image" src="https://github.com/user-attachments/assets/dba793c2-5f65-4b27-8496-5a80a48eed4b" />


1.  When `obj = null` is executed, the local reference variable `obj` no
    longer points to the object.
2.  However, the ArrayList still holds a reference to that object.
3.  If the list is still reachable, the object inside it is also
    reachable. Therefore, GC cannot collect that object.

This can lead to increased memory consumption, decreased performance,
frequent garbage collection, and eventually an `OutOfMemoryError`.

## Causes and Fixes of Memory Leaks

### 1. Static Collections

Static variables belong to the class rather than individual objects.
A static collection that keeps adding elements without timely removal
can lead to a memory leak. Even if we don't need those objects anymore,
they remain reachable through the static collection.

<img width="1507" height="396" alt="image" src="https://github.com/user-attachments/assets/bee71c41-f7de-48df-9181-d31a7ff2f94e" />
<img width="782" height="380" alt="image" src="https://github.com/user-attachments/assets/59bb7149-760e-4aa1-b0cb-698221b37e88" />


At the end of the method, local variables `e1` and `e2` go out of scope.
Their stack frame is removed when the method finishes.

Even though `e1` and `e2` are no longer available, the ArrayList still
holds their references. Because `employees` is static, the list remains
reachable through the class's static state.



Therefore, Employee 101 and Employee 102 are still reachable, and GC
cannot collect them.

**Suggested fix:**

``` java
employees.clear();
```

This removes the references to the elements from the ArrayList. If no
other references to the Employee objects exist, they become eligible for
garbage collection.

### 2. Unclosed Resources

1.  Resources such as database connections and file streams consume
    system resources and may also retain memory.
2.  Suppose you open a file, read it, and forget to close it. The file
    resource might remain open, consuming operating-system resources.

**Example:**

``` java
FileInputStream fis = new FileInputStream("data.txt");

// Read file

// Forgot to close fis!
```

**Suggested fix: Use try-with-resources.**

``` java
try (FileInputStream fis =
         new FileInputStream("data.txt")) {

    // Read file

}
```

Java automatically closes the resource when the try block finishes.

### 3. Improper Caching

1.  Caching helps improve application performance by storing frequently
    accessed data.
2.  However, an unlimited cache can cause a memory leak.

**Example:**

``` java
static Map<Integer, Employee> cache = new HashMap<>();

public void addToCache(Employee emp) {
    cache.put(emp.getId(), emp);
}
```

The cache holds references to Employee objects. If we continuously add
employees without removing old entries, the cache keeps growing, and GC
cannot collect those employees while they remain reachable through the
cache.

**Suggested fixes:**

-   Use a maximum cache size.
-   Use eviction policies like LRU (Least Recently Used).

### 4. ThreadLocal

1.  `ThreadLocal` provides a separate value for each thread.
2.  Suppose we have a thread pool with multiple worker threads. Each
    thread stores its own value in `ThreadLocal`.
3.  After completing a task, a worker thread returns to the thread pool
    and may be reused for another task.
4.  However, the previous `ThreadLocal` value might still be associated
    with that thread. If this happens repeatedly without cleanup, old
    values can remain retained.

**Example:**

``` java
public class ThreadExample {

    static ThreadLocal<String> userContext =
            new ThreadLocal<>();

    public static void main(String[] args) {
        userContext.set("Ritika");
    }
}
```

**Suggested fix: Always clean up ThreadLocal values.**

``` java
try {
    userContext.set("Ritika");
} finally {
    userContext.remove();
}
```

## How to Diagnose Memory Leaks?

### 1. Heap Dump

A heap dump is a snapshot of the JVM heap memory at a particular point
in time. It contains information about objects in memory, their sizes,
and their references.

It helps identify which objects are consuming memory and why they are
still reachable.

### 2. Tools to Identify Memory Leaks

-   **Eclipse MAT:** Analyzes heap dumps.
-   **VisualVM:** Monitors heap and memory usage.
-   **JProfiler:** Analyzes memory allocation and object references.
-   **JConsole:** Monitors JVM memory, threads, and garbage collection.
-   **Java Flight Recorder (JFR):** Records JVM events, memory
    allocation, and garbage collection activity.
