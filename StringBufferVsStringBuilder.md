## .equals() vs ==

- .equals() checks for the comparison of String content. Returns the boolean value.
```
   String s = "ABC"
   String t = "DEF"
   String n = "ABC"

   if(s.equals(t)) // false (value is different)
   if(s.equals(n)) // true  (value is same)
```
- == checks for the refernces of the string literals and objects. Returns the boolen value.
```
  String s = "ABC"
  String t = "ABC"
  if(s==t) // true ( One string literal will get created inside String pool and Both s and t will refer to the same String object inside the String Pool. So reference will point to same location)

  String m = new String("DEF")
  if(s == m) // false ( A new String object will be created in the heap because of the new keyword. The references of s and m are different.)

```

## StringBuilder Vs StringBuffer
- As String is immutable, we can't modify the content of the existing String object.
- StringBuffer and StringBuilder are two mutable classes which are used to create and modify strings without creating a new object every time.

  # StringBuilder
    - StringBuilder s = new StringBuilder("ABC")
    - s.append(" DEF") - Adds content at the end of the existing string. // ABC DEF
    - s.insert(2, "ab") - Insert content at index 2 // ABabC DEF
    - s.replace(1,3,"AB") - Replace characters between the start and end indexes. // AABbC DEF
    - s.delete(4,7); - Deletes characters between the specified indexes // AABbEF
    - s.reverse(); Reverses the characters. // FEbBAA

  # Features of StringBuilder
  1. StringBuilder is mutable in nature.
  2. StringBuilder is not thread safe. If multiple threads try to modify the same StringBuilder object concurrently, race conditions can occur.
  3. StringBuilder is generally faster than StringBuffer because its methods are not synchronized.
 
  # StringBuffer
    - StringBuffer s = new StringBuffer("ABC")
    - s.append(" DEF") - Adds content at the end of the existing string. // ABC DEF
    - s.insert(2, "ab") - Insert content at index 2 // ABabC DEF
    - s.replace(1,3,"AB") - Replace characters between the start and end indexes. // AABbC DEF
    - s.delete(4,7); - Deletes characters between the specified indexes // AABbEF
    - s.reverse(); Reverses the characters. // FEbBAA

  # Features of StringBuffer
  1. StringBuffer is mutable in nature.
  2. StringBuffer is thread safe. If multiple threads try to modify the same StringBuffer object using synchronized methods, synchronization takes place.
  3. StringBuffer is generally slower than StringBuilder because its methods are synchronized.
 
  # toString()
  - Convert StringBuilder or StringBuffer to String
  - StringBuffer s = new StringBuffer("ABC")
  - String t = s.toString();
 
<img width="717" height="637" alt="image" src="https://github.com/user-attachments/assets/1499e43b-f933-469e-ab71-5c1f0a1b5860" />
