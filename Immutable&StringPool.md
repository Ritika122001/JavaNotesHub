# Why is String Immutable in Java?

## String literal
```
   String a = "ABC" // a stores the reference to the "ABC" object.
   String b = a
```
1. In literals, we directly provide the String value in double quotes.
2. a =  a + 'D' 
    - It will create the new String as "ABCD" and a will now refer to new Object.
```
    print(b) // "ABC"  
    print(a) // "ABCD"
```
- When you say a changed -> The value you get by accessing a changed.
- But the original String object's content did NOT change. The variable a simply started referring to a different object.
- String immutability means that once a String object is created, its character content cannot be modified.
- It does NOT mean that a String reference variable cannot point to another object.

<img width="901" height="190" alt="image" src="https://github.com/user-attachments/assets/ef79ee09-69f6-4d7b-8de3-8d1aa11e8ba5" />


## Reason why string immutable ?
### 1. Security

Suppose a String stores sensitive information related to an application or client, e.g., configuration values, file paths or authentication-related details. If Strings were mutable, another part of the application could unexpectedly modify their values, resulting in security issues or unexpected behaviour.

Therefore, Strings are immutable to prevent modification of their contents after creation.

### 2. Thread Safety

In multithreading, if multiple threads could modify the same String object simultaneously, it could result in inconsistent values and data-related issues.

Therefore, because Strings are immutable, multiple threads can safely read and share the same String object without requiring synchronization.

### 3. HashCode Caching (HashMap)

Suppose I'm inserting a String `s = "ABC"` into a HashMap with a hashcode of 10.

If Strings were mutable and someone modified `"ABC"` to `"A"`, its hashcode could change.

Now, HashMap might look into a different bucket while retrieving the key, resulting in lookup problems.

Therefore, because Strings are immutable, their content and hashcode remain unchanged. Java can cache the hashcode and reuse it for subsequent calls, improving performance.


# String Pool

String Pool is the special pool maintained within the Java Heap memory where String literals are maintained.

If the same String literal is already present in the String Pool, Java reuses the existing object instead of creating a new one.

### 1. String literals

- String s = "ABC";
- String t = "ABC";

1. `String s = "ABC"` → Java checks the String Pool. If "ABC" doesn't exist, it creates the object in the pool, and s refers to it.
2. `String t = "ABC"` → Java checks whether "ABC" already exists in the String Pool. Since it exists, t will refer to the existing object instead of creating a new one.
```
    if(s == t)       // true (same memory reference)
    if(s.equals(t))  // true (content comparison)
```
<img width="945" height="628" alt="image" src="https://github.com/user-attachments/assets/9e17fe81-7fd0-409b-82a0-5d5c60846d0e" />

### 2. String created using new keyword

String s = new String("ABC");
String t = new String("ABC");

1. `String s = new String("ABC")` → "ABC" literal is maintained in the String Pool (if not already present), and a new String object is created in Heap memory. s refers to the new Heap object.
2. `String t = new String("ABC")` → Another new String object is created in Heap memory. t refers to this new object.

```
    if(s == t)       // false (different memory references)
    if(s.equals(t))  // true (content comparison)
```
3. intern() returns the canonical pooled reference (returns a reference to that object) . If an equal String is already in the pool, it returns that existing reference; otherwise, it adds a canonical entry.
```
String s = new String("ABC");
String t = new String("ABC");

String r = s.intern();

System.out.println(s == r);       // false
System.out.println(s.equals(r));  // true

String x = "ABC";

System.out.println(x == r);       // true
```
<img width="977" height="645" alt="image" src="https://github.com/user-attachments/assets/5f64d86d-7de7-4c9f-bc9a-62a61189d633" />


# Benefits of String Pool

1. Less Memory Usage – Avoids creating duplicate String objects for identical literals.

2. Reusability – Multiple reference variables can refer to the same String object.

3. Performance Improvement – Reduces unnecessary object creation and memory allocation overhead.
