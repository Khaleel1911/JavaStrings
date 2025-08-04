
# 1. What is a String in Java?

A **String** in Java is an object that represents a **sequence of characters**. It is part of `java.lang` package and is **immutable**, meaning once created, it cannot be changed.

### ✅ String – Package and Class Information

- **Package**: `java.lang`
- **Class**: `java.lang.String`
 📌 Details:

- The `String` class is part of the **`java.lang`** package, which is automatically imported in every Java program.
- It is a **final class**, meaning it **cannot be extended**.
- `String` implements these interfaces:
    - `Serializable` (for object serialization)
    - `Comparable<String>` (for comparing strings)
    - `CharSequence` (to treat it as a sequence of characters)

# 🧾 Declaring Strings in Java

In Java, a `String` can be declared in **four main ways**, both creating objects of the `String` class:

---

## 1. Using String Literal

`String s1 = "Maroon";
### How it works:

- JVM checks the **String Constant Pool**.
- If `"Hello"` already exists, it **reuses** the reference.
- Saves memory by avoiding duplicate objects.

**Example:**
`String s1 = "Hello";
`String s2 = "Hello";
`System.out.println(s1 == s2);       // true (same reference)

## 2. Using `new` Keyword

`String s2 = new String("Hello");`
### How it works:

- JVM creates a **new object** in the **heap memory**.
- Even if `"Hello"` exists in the String Pool, a new instance is created.
- Not memory efficient.

`String s1 = "Maroon";
`String s2 = new String("Maroon");
`System.out.println(s1 == s2); // false (different objects)

##  3. Using `StringBuilder`

`StringBuilder sb = new StringBuilder("Hello");`

- Stored in **heap** memory.
- **Mutable** – can be modified without creating a new object.
- **Not thread-safe**
- **Faster than String for string modifications

**Example:

`StringBuilder sb = new StringBuilder("Hello");
`sb.append(" World");
`System.out.println(sb); // Hello World


## 4. Using `StringBuffer`

`StringBuffer sbf = new StringBuffer("Hello");`

- Stored in **heap memory**.
- Mutable
- Thread-safe – synchronized methods
- Slightly slower than StringBuilder
- Used in multi-threaded scenarios

**Example:

`StringBuffer sbf = new StringBuffer("Hello");
`sbf.append(" Java"); 
`System.out.println(sbf); // Hello Java`

| Creation Type   | Class           | Mutable | Thread-Safe | Memory Efficient |  Stored In  | Use Case                     |
| --------------- | --------------- | ------- | ----------- | ---------------- | :---------: | ---------------------------- |
| String Literal  | `String`        | ❌       | N/A         | ✅                | String Pool | Constant values              |
| `new String()`  | `String`        | ❌       | N/A         | ❌                |    Heap     | Avoid – creates duplicate    |
| `StringBuilder` | `StringBuilder` | ✅       | ❌           | ✅                |    Heap     | Fast single-threaded updates |
| `StringBuffer`  | `StringBuffer`  | ✅       | ✅           | ✅                |    Heap     | Safe multi-threaded updates  |

### **StringBuilder and StringBuffer in Java**  

Both `StringBuilder` and `StringBuffer` are classes in Java used to create and manipulate **mutable (modifiable) sequences of characters**. They provide various methods to modify strings efficiently without creating new objects (unlike `String`, which is immutable).  

---

## **1. Key Differences Between StringBuilder and StringBuffer**  

| Feature          | **StringBuilder** | **StringBuffer** |
|-----------------|------------------|------------------|
| **Thread Safety** | **Not thread-safe** (faster) | **Thread-safe** (slower due to synchronization) |
| **Performance** | Faster (no synchronization overhead) | Slower (due to synchronized methods) |
| **Introduced in** | Java 1.5 | Java 1.0 |
| **When to Use** | Single-threaded applications | Multi-threaded applications |

---

## **2. Common Characteristics**  
- Both extend `AbstractStringBuilder`.  
- Both implement `Appendable`, `CharSequence`, and `Serializable`.  
- Both allow dynamic resizing (unlike `String`).  
- Both have **identical methods** (but `StringBuffer` methods are `synchronized`).  

---

## **3. When to Use Which?**  

### **Use `StringBuilder` when:**  
✔ **Performance is critical** (single-threaded apps).  
✔ **No thread safety is needed** (e.g., local variables).  

### **Use `StringBuffer` when:**  
✔ **Thread safety is required** (multiple threads modify the string).  
✔ **Working in legacy code** (pre-Java 1.5).  

---

## **4. Example Usage**  

### **StringBuilder Example (Single-Threaded)**
```java
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");  // Modifies the same object
sb.insert(5, ",");
System.out.println(sb.toString()); // Output: "Hello, World"
```

### **StringBuffer Example (Thread-Safe)**
```java
StringBuffer sbf = new StringBuffer("Hello");
sbf.append(" World");  // Synchronized modification
sbf.reverse();
System.out.println(sbf.toString()); // Output: "dlroW ,olleH"
```

---

## **5. Why Not Just Use `String`?**  
- **`String` is immutable** → Every modification creates a new object (inefficient for heavy string manipulations).  
- **`StringBuilder`/`StringBuffer` are mutable** → Modify the same object, saving memory and time.  

### **Example: Performance Comparison**
```java
// Inefficient (creates multiple String objects)
String str = "";
for (int i = 0; i < 1000; i++) {
    str += i;  // New String object each time!
}

// Efficient (modifies same StringBuilder)
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i);  // No new object created
}
```

---

## **6. Summary**  
| **Aspect** | **String** | **StringBuilder** | **StringBuffer** |
|------------|-----------|------------------|------------------|
| **Mutability** | Immutable | Mutable | Mutable |
| **Thread Safety** | Yes (immutable) | No | Yes |
| **Performance** | Slow for modifications | Fast | Slower (due to sync) |
| **Use Case** | Fixed strings | Single-threaded string ops | Multi-threaded string ops |

### General Recommendation:  
- **Prefer `StringBuilder`** unless thread safety is required.  
- **Use `StringBuffer`** only in multi-threaded environments.  

# 2.Java String Memory Handling

Java uses efficient memory management for `String` objects through the use of the **String Constant Pool**, **heap memory**, and **interning**. Here's an in-depth look at these concepts:

---

### 2.1 String Constant Pool (Interning)

The String Constant Pool is a special memory area within the Java heap used for storing **string literals**.
- When you create a string using double quotes (e.g., `"Java"`), Java checks if that literal already exists in the pool.
- If it does, the reference to the existing object is returned. If not, it creates a new one.
- This process is called **string interning** and is done to **save memory**.
    

**Example:

```
String
s1 = "Java";
String s2 = "Java";
System.out.println(s1 == s2); // true (same object from the pool)

```

You can also manually add a string to the pool using `intern()`:

```
String s3 = new String("Java");
String s4 = s3.intern();
System.out.println(s2 == s4); // true
```

### 2.2 Heap vs Constant Pool

| Feature            | Heap Memory                    | String Constant Pool             |
| ------------------ | ------------------------------ | -------------------------------- |
| Location           | General-purpose memory area    | Special memory region in heap    |
| Created by         | `new String()`                 | String literals or `intern()`    |
| Object Count       | New object every time          | Reused if already present        |
| Mutable?           | Immutable, same as pool        | Immutable                        |
| Garbage Collected? | Yes, when no longer referenced | Yes, when classloader is removed |
| Memory Efficient?  | No (duplicates allowed)        | Yes (references reused)          |

In summary:

- Strings created with `new String()` go into heap memory and are not reused.
- Strings created with literals (like `"Hello"`) go into the string pool and are reused.

### 2.3 Garbage Collection for Strings

- **Heap strings**: If you create strings using `new`, they reside in the heap and are eligible for garbage collection when they are no longer used.
- **String pool literals**: These are referenced globally and are typically collected only when the class loader that loaded them is garbage collected.
- Interned strings remain in memory longer than regular heap strings, which is why you should avoid interning excessively unless needed.

**Example:
```
String s1 = new String("Text"); // stored in heap
String s2 = "Text";             // stored in pool
```

JVM manages both areas but applies different rules for GC.
### **Conclusion**

- Use string literals when possible for better memory efficiency.
- Use `new String()` only when you explicitly need a new instance.
- Use `intern()` if you want to force a string to be stored in the pool.
- Remember: All strings are immutable, regardless of where they are stored.


---

# 3. String Methods

- **Method Name**
    
- **Method Signature**
    
- **Parameters & Return Type**
    
- **Syntax**
    
- **Example Code Line (not full program)**
    

---

### 🔹 1. `charAt()`

- **Signature**: `char charAt(int index)`
    
- **Parameters**: `index` – position of character (0-based)
    
- **Returns**: character at the given index
    
- **Syntax**: `string.charAt(index)`
    
- **Example**:
    
    ```java
    char c = "hello".charAt(1); // 'e'
    ```
    

---

### 🔹 2. `compareTo()`

- **Signature**: `int compareTo(String anotherString)`
    
- **Parameters**: `anotherString` – string to compare with
    
- **Returns**: 0 if equal, >0 if this > other, <0 if this < other
    
- **Syntax**: `string1.compareTo(string2)`
    
- **Example**:
    
    ```java
    int result = "apple".compareTo("banana"); // < 0
    ```
    

---

### 🔹 3. `compareToIgnoreCase()`

- **Signature**: `int compareToIgnoreCase(String str)`
    
- **Parameters**: `str` – string to compare ignoring case
    
- **Returns**: same as `compareTo()`, but ignores case
    
- **Syntax**: `string1.compareToIgnoreCase(string2)`
    
- **Example**:
    
    ```java
    int result = "Apple".compareToIgnoreCase("apple"); // 0
    ```
    

---

### 🔹 4. `concat()`

- **Signature**: `String concat(String str)`
    
- **Parameters**: `str` – string to concatenate
    
- **Returns**: new concatenated string
    
- **Syntax**: `string1.concat(string2)`
    
- **Example**:
    
    ```java
    String result = "Hello".concat(" World"); // "Hello World"
    ```
    

---

### 🔹 5. `contains()`

- **Signature**: `boolean contains(CharSequence s)`
    
- **Parameters**: `s` – sequence to search for
    
- **Returns**: `true` if found, else `false`
    
- **Syntax**: `string.contains(sequence)`
    
- **Example**:
    
    ```java
    boolean b = "Java".contains("av"); // true
    ```
    

---

### 🔹 6. `contentEquals()`

- **Signature**: `boolean contentEquals(CharSequence cs)`
    
- **Parameters**: `cs` – content to compare
    
- **Returns**: `true` if contents are same
    
- **Syntax**: `string.contentEquals(other)`
    
- **Example**:
    
    ```java
    boolean b = "test".contentEquals("test"); // true
    ```
    

---

### 🔹 7. `endsWith()`

- **Signature**: `boolean endsWith(String suffix)`
    
- **Parameters**: `suffix` – suffix string
    
- **Returns**: `true` if string ends with suffix
    
- **Syntax**: `string.endsWith(suffix)`
    
- **Example**:
    
    ```java
    boolean b = "index.html".endsWith(".html"); // true
    ```
    

---

### 🔹 8. `equals()`

- **Signature**: `boolean equals(Object obj)`
    
- **Parameters**: `obj` – object to compare
    
- **Returns**: `true` if strings are equal
    
- **Syntax**: `string1.equals(string2)`
    
- **Example**:
    
    ```java
    boolean b = "java".equals("java"); // true
    ```
    

---

### 🔹 9. `equalsIgnoreCase()`

- **Signature**: `boolean equalsIgnoreCase(String anotherString)`
    
- **Parameters**: `anotherString` – string to compare
    
- **Returns**: `true` if equal ignoring case
    
- **Syntax**: `string1.equalsIgnoreCase(string2)`
    
- **Example**:
    
    ```java
    boolean b = "Java".equalsIgnoreCase("java"); // true
    ```
    

---

### 🔹 10. `format()`

- **Signature**: `static String format(String format, Object... args)`
    
- **Parameters**: `format` – format string; `args` – arguments
    
- **Returns**: formatted string
    
- **Syntax**: `String.format(format, args...)`
    
- **Example**:
    
    ```java
    String s = String.format("Name: %s", "Khaleel");
    ```
    

---

### 🔹 11. `getBytes()`

- **Signature**: `byte[] getBytes()`
    
- **Returns**: byte array of string using platform charset
    
- **Syntax**: `string.getBytes()`
    
- **Example**:
    
    ```java
    byte[] bytes = "Hello".getBytes();
    ```
    

(Additional overloads exist using `Charset` or encoding string)

---

### 🔹 12. `indexOf()`

- **Signature**: `int indexOf(String str)`
    
- **Parameters**: `str` – substring
    
- **Returns**: index of first occurrence or -1
    
- **Syntax**: `string.indexOf(str)`
    
- **Example**:
    
    ```java
    int index = "hello".indexOf("l"); // 2
    ```
    

(Overloaded versions support index from position)

---

### 🔹 13. `intern()`

- **Signature**: `String intern()`
    
- **Returns**: canonical representation from string pool
    
- **Syntax**: `string.intern()`
    
- **Example**:
    
    ```java
    String s = new String("Java").intern();
    ```
    

---

### 🔹 14. `isEmpty()`

- **Signature**: `boolean isEmpty()`
    
- **Returns**: `true` if length is 0
    
- **Syntax**: `string.isEmpty()`
    
- **Example**:
    
    ```java
    boolean b = "".isEmpty(); // true
    ```
    

---

### 🔹 15. `isBlank()` (since Java 11)

- **Signature**: `boolean isBlank()`
    
- **Returns**: `true` if string is empty or only whitespace
    
- **Syntax**: `string.isBlank()`
    
- **Example**:
    
    ```java
    boolean b = "   ".isBlank(); // true
    ```
    

---

### 🔹 16. `join()` (static)

- **Signature**: `static String join(CharSequence delimiter, CharSequence... elements)`
    
- **Returns**: joined string with delimiter
    
- **Syntax**: `String.join(delimiter, elements)`
    
- **Example**:
    
    ```java
    String s = String.join("-", "2025", "08", "02"); // "2025-08-02"
    ```
    

---

### 🔹 17. `lastIndexOf()`

- **Signature**: `int lastIndexOf(String str)`
    
- **Returns**: last index of substring
    
- **Syntax**: `string.lastIndexOf(str)`
    
- **Example**:
    
    ```java
    int i = "banana".lastIndexOf("a"); // 5
    ```
    

---

### 🔹 18. `length()`

- **Signature**: `int length()`
    
- **Returns**: number of characters
    
- **Syntax**: `string.length()`
    
- **Example**:
    
    ```java
    int len = "hello".length(); // 5
    ```
    

---

### 🔹 19. `matches()`

- **Signature**: `boolean matches(String regex)`
    
- **Returns**: `true` if string matches regex
    
- **Syntax**: `string.matches(pattern)`
    
- **Example**:
    
    ```java
    boolean b = "abc123".matches("[a-z]+\\d+"); // true
    ```
    

---

### 🔹 20. `repeat()` (since Java 11)

- **Signature**: `String repeat(int count)`
    
- **Returns**: string repeated `count` times
    
- **Syntax**: `string.repeat(count)`
    
- **Example**:
    
    ```java
    String s = "ha".repeat(3); // "hahaha"
    ```
    

---

### 🔹 21. `replace()`

- **Signature**: `String replace(char oldChar, char newChar)`
    
- **Returns**: new string with replacements
    
- **Syntax**: `string.replace(oldChar, newChar)`
    
- **Example**:
    
    ```java
    String s = "java".replace('a', 'o'); // "jovo"
    ```
    

(Also overloaded for `replace(CharSequence, CharSequence)`)

---

### 🔹 22. `replaceAll()`

- **Signature**: `String replaceAll(String regex, String replacement)`
    
- **Returns**: new string with regex replaced
    
- **Syntax**: `string.replaceAll(regex, replacement)`
    
- **Example**:
    
    ```java
    String s = "abc123".replaceAll("\\d", ""); // "abc"
    ```
    

---

### 🔹 23. `replaceFirst()`

- **Signature**: `String replaceFirst(String regex, String replacement)`
    
- **Returns**: string with first match replaced
    
- **Syntax**: `string.replaceFirst(regex, replacement)`
    
- **Example**:
    
    ```java
    String s = "aaabbb".replaceFirst("a", "x"); // "xaabbb"
    ```
    

---

### 🔹 24. `split()`

- **Signature**: `String[] split(String regex)`
    
- **Returns**: array of substrings
    
- **Syntax**: `string.split(regex)`
    
- **Example**:
    
    ```java
    String[] parts = "a,b,c".split(","); // ["a", "b", "c"]
    ```
    

---

### 🔹 25. `startsWith()`

- **Signature**: `boolean startsWith(String prefix)`
    
- **Returns**: `true` if starts with prefix
    
- **Syntax**: `string.startsWith(prefix)`
    
- **Example**:
    
    ```java
    boolean b = "hello".startsWith("he"); // true
    ```
    

---

### 🔹 26. `strip()` (since Java 11)

- **Signature**: `String strip()`
    
- **Returns**: string without leading/trailing whitespace
    
- **Syntax**: `string.strip()`
    
- **Example**:
    
    ```java
    String s = "  hi  ".strip(); // "hi"
    ```
    

(Also: `stripLeading()`, `stripTrailing()`)

---

### 🔹 27. `substring()`

- **Signature**: `String substring(int beginIndex)`
    
- **Returns**: substring from index to end
    
- **Syntax**: `string.substring(index)`
    
- **Example**:
    
    ```java
    String s = "hello".substring(2); // "llo"
    ```
    

(Overload: `substring(int begin, int end)`)

---

### 🔹 28. `toCharArray()`

- **Signature**: `char[] toCharArray()`
    
- **Returns**: character array
    
- **Syntax**: `string.toCharArray()`
    
- **Example**:
    
    ```java
    char[] c = "test".toCharArray(); // ['t','e','s','t']
    ```
    

---

### 🔹 29. `toLowerCase()` / `toUpperCase()`

- **Signature**: `String toLowerCase()` / `String toUpperCase()`
    
- **Returns**: new string in lower/upper case
    
- **Syntax**: `string.toLowerCase()`
    
- **Example**:
    
    ```java
    String s = "JAVA".toLowerCase(); // "java"
    ```
    

---

### 🔹 30. `trim()`

- **Signature**: `String trim()`
    
- **Returns**: string without leading/trailing spaces
    
- **Syntax**: `string.trim()`
    
- **Example**:
    
    ```java
    String s = "  hello  ".trim(); // "hello"
    ```
    

---

This covers **all public methods** of the Java `String` class.

# String Builder and String Buffer Methods


Here is a comprehensive list of all `StringBuilder` and `StringBuffer` methods, including their signatures, descriptions, syntax, and example usage. Both classes have identical methods since `StringBuffer` is just a thread-safe version of `StringBuilder`.  

---

### **1. Constructors**  

#### **StringBuilder()**  
- **Signature**: `StringBuilder()`  
- **Description**: Creates an empty `StringBuilder` with an initial capacity of 16.  
- **Syntax**:  
  ```java
  StringBuilder sb = new StringBuilder();
  ```  
- **Example**:  
  ```java
  StringBuilder sb1 = new StringBuilder();
  ```  

#### **StringBuilder(int capacity)**  
- **Signature**: `StringBuilder(int capacity)`  
- **Description**: Creates an empty `StringBuilder` with the specified initial capacity.  
- **Syntax**:  
  ```java
  StringBuilder sb = new StringBuilder(capacity);
  ```  
- **Example**:  
  ```java
  StringBuilder sb2 = new StringBuilder(100);
  ```  

#### **StringBuilder(String str)**  
- **Signature**: `StringBuilder(String str)`  
- **Description**: Creates a `StringBuilder` initialized with the given string.  
- **Syntax**:  
  ```java
  StringBuilder sb = new StringBuilder(str);
  ```  
- **Example**:  
  ```java
  StringBuilder sb3 = new StringBuilder("Hello");
  ```  

#### **StringBuilder(CharSequence seq)**  
- **Signature**: `StringBuilder(CharSequence seq)`  
- **Description**: Creates a `StringBuilder` initialized with the given `CharSequence`.  
- **Syntax**:  
  ```java
  StringBuilder sb = new StringBuilder(charSequence);
  ```  
- **Example**:  
  ```java
  CharSequence seq = "World";
  StringBuilder sb4 = new StringBuilder(seq);
  ```  

---

### **2. Append Methods**  

#### **append(boolean b)**  
- **Signature**: `StringBuilder append(boolean b)`  
- **Description**: Appends the boolean value.  
- **Syntax**:  
  ```java
  sb.append(booleanValue);
  ```  
- **Example**:  
  ```java
  sb.append(true);
  ```  

#### **append(char c)**  
- **Signature**: `StringBuilder append(char c)`  
- **Description**: Appends a single character.  
- **Syntax**:  
  ```java
  sb.append(charValue);
  ```  
- **Example**:  
  ```java
  sb.append('A');
  ```  

#### **append(char[] str)**  
- **Signature**: `StringBuilder append(char[] str)`  
- **Description**: Appends the entire char array.  
- **Syntax**:  
  ```java
  sb.append(charArray);
  ```  
- **Example**:  
  ```java
  char[] arr = {'J', 'a', 'v', 'a'};
  sb.append(arr);
  ```  

#### **append(char[] str, int offset, int len)**  
- **Signature**: `StringBuilder append(char[] str, int offset, int len)`  
- **Description**: Appends a portion of the char array.  
- **Syntax**:  
  ```java
  sb.append(charArray, offset, length);
  ```  
- **Example**:  
  ```java
  char[] arr = {'H', 'e', 'l', 'l', 'o'};
  sb.append(arr, 1, 3); // Appends "ell"
  ```  

#### **append(double d)**  
- **Signature**: `StringBuilder append(double d)`  
- **Description**: Appends a double value.  
- **Syntax**:  
  ```java
  sb.append(doubleValue);
  ```  
- **Example**:  
  ```java
  sb.append(3.14);
  ```  

#### **append(float f)**  
- **Signature**: `StringBuilder append(float f)`  
- **Description**: Appends a float value.  
- **Syntax**:  
  ```java
  sb.append(floatValue);
  ```  
- **Example**:  
  ```java
  sb.append(2.5f);
  ```  

#### **append(int i)**  
- **Signature**: `StringBuilder append(int i)`  
- **Description**: Appends an integer value.  
- **Syntax**:  
  ```java
  sb.append(intValue);
  ```  
- **Example**:  
  ```java
  sb.append(100);
  ```  

#### **append(long l)**  
- **Signature**: `StringBuilder append(long l)`  
- **Description**: Appends a long value.  
- **Syntax**:  
  ```java
  sb.append(longValue);
  ```  
- **Example**:  
  ```java
  sb.append(123456789L);
  ```  

#### **append(Object obj)**  
- **Signature**: `StringBuilder append(Object obj)`  
- **Description**: Appends the string representation of an object.  
- **Syntax**:  
  ```java
  sb.append(object);
  ```  
- **Example**:  
  ```java
  sb.append(new Object());
  ```  

#### **append(String str)**  
- **Signature**: `StringBuilder append(String str)`  
- **Description**: Appends a string.  
- **Syntax**:  
  ```java
  sb.append(stringValue);
  ```  
- **Example**:  
  ```java
  sb.append("Java");
  ```  

#### **append(StringBuffer sb)**  
- **Signature**: `StringBuilder append(StringBuffer sb)`  
- **Description**: Appends the contents of a `StringBuffer`.  
- **Syntax**:  
  ```java
  sb.append(stringBuffer);
  ```  
- **Example**:  
  ```java
  StringBuffer sbf = new StringBuffer("Buffer");
  sb.append(sbf);
  ```  

#### **append(CharSequence s)**  
- **Signature**: `StringBuilder append(CharSequence s)`  
- **Description**: Appends a `CharSequence`.  
- **Syntax**:  
  ```java
  sb.append(charSequence);
  ```  
- **Example**:  
  ```java
  CharSequence seq = "Sequence";
  sb.append(seq);
  ```  

#### **append(CharSequence s, int start, int end)**  
- **Signature**: `StringBuilder append(CharSequence s, int start, int end)`  
- **Description**: Appends a subsequence of a `CharSequence`.  
- **Syntax**:  
  ```java
  sb.append(charSequence, start, end);
  ```  
- **Example**:  
  ```java
  CharSequence seq = "HelloWorld";
  sb.append(seq, 5, 10); // Appends "World"
  ```  

---

### **3. Insert Methods**  

#### **insert(int offset, boolean b)**  
- **Signature**: `StringBuilder insert(int offset, boolean b)`  
- **Description**: Inserts a boolean at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, booleanValue);
  ```  
- **Example**:  
  ```java
  sb.insert(2, true);
  ```  

#### **insert(int offset, char c)**  
- **Signature**: `StringBuilder insert(int offset, char c)`  
- **Description**: Inserts a char at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, charValue);
  ```  
- **Example**:  
  ```java
  sb.insert(3, 'X');
  ```  

#### **insert(int offset, char[] str)**  
- **Signature**: `StringBuilder insert(int offset, char[] str)`  
- **Description**: Inserts a char array at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, charArray);
  ```  
- **Example**:  
  ```java
  char[] arr = {'A', 'B', 'C'};
  sb.insert(1, arr);
  ```  

#### **insert(int offset, char[] str, int pos, int len)**  
- **Signature**: `StringBuilder insert(int offset, char[] str, int pos, int len)`  
- **Description**: Inserts a portion of a char array at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, charArray, pos, len);
  ```  
- **Example**:  
  ```java
  char[] arr = {'X', 'Y', 'Z'};
  sb.insert(2, arr, 1, 2); // Inserts "YZ"
  ```  

#### **insert(int offset, double d)**  
- **Signature**: `StringBuilder insert(int offset, double d)`  
- **Description**: Inserts a double at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, doubleValue);
  ```  
- **Example**:  
  ```java
  sb.insert(4, 99.99);
  ```  

#### **insert(int offset, float f)**  
- **Signature**: `StringBuilder insert(int offset, float f)`  
- **Description**: Inserts a float at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, floatValue);
  ```  
- **Example**:  
  ```java
  sb.insert(0, 5.5f);
  ```  

#### **insert(int offset, int i)**  
- **Signature**: `StringBuilder insert(int offset, int i)`  
- **Description**: Inserts an integer at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, intValue);
  ```  
- **Example**:  
  ```java
  sb.insert(1, 42);
  ```  

#### **insert(int offset, long l)**  
- **Signature**: `StringBuilder insert(int offset, long l)`  
- **Description**: Inserts a long at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, longValue);
  ```  
- **Example**:  
  ```java
  sb.insert(3, 123456789L);
  ```  

#### **insert(int offset, Object obj)**  
- **Signature**: `StringBuilder insert(int offset, Object obj)`  
- **Description**: Inserts an object's string representation at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, object);
  ```  
- **Example**:  
  ```java
  sb.insert(2, new Object());
  ```  

#### **insert(int offset, String str)**  
- **Signature**: `StringBuilder insert(int offset, String str)`  
- **Description**: Inserts a string at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, stringValue);
  ```  
- **Example**:  
  ```java
  sb.insert(0, "Inserted");
  ```  

#### **insert(int offset, CharSequence s)**  
- **Signature**: `StringBuilder insert(int offset, CharSequence s)`  
- **Description**: Inserts a `CharSequence` at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, charSequence);
  ```  
- **Example**:  
  ```java
  CharSequence seq = "Text";
  sb.insert(1, seq);
  ```  

#### **insert(int offset, CharSequence s, int start, int end)**  
- **Signature**: `StringBuilder insert(int offset, CharSequence s, int start, int end)`  
- **Description**: Inserts a subsequence of a `CharSequence` at the specified position.  
- **Syntax**:  
  ```java
  sb.insert(offset, charSequence, start, end);
  ```  
- **Example**:  
  ```java
  CharSequence seq = "HelloWorld";
  sb.insert(3, seq, 5, 10); // Inserts "World"
  ```  

---

### **4. Delete Methods**  

#### **delete(int start, int end)**  
- **Signature**: `StringBuilder delete(int start, int end)`  
- **Description**: Removes characters from `start` to `end-1`.  
- **Syntax**:  
  ```java
  sb.delete(start, end);
  ```  
- **Example**:  
  ```java
  sb.delete(1, 3);
  ```  

#### **deleteCharAt(int index)**  
- **Signature**: `StringBuilder deleteCharAt(int index)`  
- **Description**: Removes the character at the specified index.  
- **Syntax**:  
  ```java
  sb.deleteCharAt(index);
  ```  
- **Example**:  
  ```java
  sb.deleteCharAt(0);
  ```  

---

### **5. Replace Method**  

#### **replace(int start, int end, String str)**  
- **Signature**: `StringBuilder replace(int start, int end, String str)`  
- **Description**: Replaces characters from `start` to `end-1` with the given string.  
- **Syntax**:  
  ```java
  sb.replace(start, end, stringValue);
  ```  
- **Example**:  
  ```java
  sb.replace(2, 5, "XYZ");
  ```  

---

### **6. Reverse Method**  

#### **reverse()**  
- **Signature**: `StringBuilder reverse()`  
- **Description**: Reverses the sequence of characters.  
- **Syntax**:  
  ```java
  sb.reverse();
  ```  
- **Example**:  
  ```java
  sb.reverse();
  ```  

---

### **7. Capacity & Length Methods**  

#### **capacity()**  
- **Signature**: `int capacity()`  
- **Description**: Returns the current capacity.  
- **Syntax**:  
  ```java
  int cap = sb.capacity();
  ```  
- **Example**:  
  ```java
  int cap = sb.capacity();
  ```  

#### **ensureCapacity(int minimumCapacity)**  
- **Signature**: `void ensureCapacity(int minimumCapacity)`  
- **Description**: Ensures the capacity is at least `minimumCapacity`.  
- **Syntax**:  
  ```java
  sb.ensureCapacity(minCapacity);
  ```  
- **Example**:  
  ```java
  sb.ensureCapacity(100);
  ```  

#### **length()**  
- **Signature**: `int length()`  
- **Description**: Returns the length of the sequence.  
- **Syntax**:  
  ```java
  int len = sb.length();
  ```  
- **Example**:  
  ```java
  int len = sb.length();
  ```  

#### **setLength(int newLength)**  
- **Signature**: `void setLength(int newLength)`  
- **Description**: Sets the length of the sequence.  
- **Syntax**:  
  ```java
  sb.setLength(newLength);
  ```  
- **Example**:  
  ```java
  sb.setLength(10);
  ```  

#### **trimToSize()**  
- **Signature**: `void trimToSize()`  
- **Description**: Reduces storage space to match current length.  
- **Syntax**:  
  ```java
  sb.trimToSize();
  ```  
- **Example**:  
  ```java
  sb.trimToSize();
  ```  

---

### **8. Char & Substring Methods**  

#### **charAt(int index)**  
- **Signature**: `char charAt(int index)`  
- **Description**: Returns the character at the specified index.  
- **Syntax**:  
  ```java
  char ch = sb.charAt(index);
  ```  
- **Example**:  
  ```java
  char ch = sb.charAt(2);
  ```  

#### **codePointAt(int index)**  
- **Signature**: `int codePointAt(int index)`  
- **Description**: Returns the Unicode code point at the specified index.  
- **Syntax**:  
  ```java
  int codePoint = sb.codePointAt(index);
  ```  
- **Example**:  
  ```java
  int cp = sb.codePointAt(1);
  ```  

#### **codePointBefore(int index)**  
- **Signature**: `int codePointBefore(int index)`  
- **Description**: Returns the Unicode code point before the specified index.  
- **Syntax**:  
  ```java
  int codePoint = sb.codePointBefore(index);
  ```  
- **Example**:  
  ```java
  int cp = sb.codePointBefore(2);
  ```  

#### **codePointCount(int beginIndex, int endIndex)**  
- **Signature**: `int codePointCount(int beginIndex, int endIndex)`  
- **Description**: Returns the number of Unicode code points in the specified range.  
- **Syntax**:  
  ```java
  int count = sb.codePointCount(begin, end);
  ```  
- **Example**:  
  ```java
  int count = sb.codePointCount(0, 3);
  ```  

#### **getChars(int srcBegin, int srcEnd, char[] dst, int dstBegin)**  
- **Signature**: `void getChars(int srcBegin, int srcEnd, char[] dst, int dstBegin)`  
- **Description**: Copies characters into a destination char array.  
- **Syntax**:  
  ```java
  sb.getChars(srcStart, srcEnd, destArray, destStart);
  ```  
- **Example**:  
  ```java
  char[] dest = new char[5];
  sb.getChars(0, 3, dest, 0);
  ```  

#### **indexOf(String str)**  
- **Signature**: `int indexOf(String str)`  
- **Description**: Returns the index of the first occurrence of the substring.  
- **Syntax**:  
  ```java
  int index = sb.indexOf(str);
  ```  
- **Example**:  
  ```java
  int idx = sb.indexOf("Java");
  ```  

#### **indexOf(String str, int fromIndex)**  
- **Signature**: `int indexOf(String str, int fromIndex)`  
- **Description**: Returns the index of the first occurrence of the substring starting from `fromIndex`.  
- **Syntax**:  
  ```java
  int index = sb.indexOf(str, fromIndex);
  ```  
- **Example**:  
  ```java
  int idx = sb.indexOf("Java", 3);
  ```  

#### **lastIndexOf(String str)**  
- **Signature**: `int lastIndexOf(String str)`  
- **Description**: Returns the index of the last occurrence of the substring.  
- **Syntax**:  
  ```java
  int index = sb.lastIndexOf(str);
  ```  
- **Example**:  
  ```java
  int idx = sb.lastIndexOf("World");
  ```  

#### **lastIndexOf(String str, int fromIndex)**  
- **Signature**: `int lastIndexOf(String str, int fromIndex)`  
- **Description**: Returns the index of the last occurrence of the substring before `fromIndex`.  
- **Syntax**:  
  ```java
  int index = sb.lastIndexOf(str, fromIndex);
  ```  
- **Example**:  
  ```java
  int idx = sb.lastIndexOf("Java", 10);
  ```  

#### **offsetByCodePoints(int index, int codePointOffset)**  
- **Signature**: `int offsetByCodePoints(int index, int codePointOffset)`  
- **Description**: Returns the index after offsetting by code points.  
- **Syntax**:  
  ```java
  int newIndex = sb.offsetByCodePoints(index, offset);
  ```  
- **Example**:  
  ```java
  int newIdx = sb.offsetByCodePoints(2, 3);
  ```  

#### **setCharAt(int index, char ch)**  
- **Signature**: `void setCharAt(int index, char ch)`  
- **Description**: Sets the character at the specified index.  
- **Syntax**:  
  ```java
  sb.setCharAt(index, newChar);
  ```  
- **Example**:  
  ```java
  sb.setCharAt(0, 'X');
  ```  

#### **subSequence(int start, int end)**  
- **Signature**: `CharSequence subSequence(int start, int end)`  
- **Description**: Returns a subsequence as a `CharSequence`.  
- **Syntax**:  
  ```java
  CharSequence seq = sb.subSequence(start, end);
  ```  
- **Example**:  
  ```java
  CharSequence sub = sb.subSequence(1, 4);
  ```  

#### **substring(int start)**  
- **Signature**: `String substring(int start)`  
- **Description**: Returns a substring from `start` to end.  
- **Syntax**:  
  ```java
  String sub = sb.substring(start);
  ```  
- **Example**:  
  ```java
  String sub = sb.substring(3);
  ```  

#### **substring(int start, int end)**  
- **Signature**: `String substring(int start, int end)`  
- **Description**: Returns a substring from `start` to `end-1`.  
- **Syntax**:  
  ```java
  String sub = sb.substring(start, end);
  ```  
- **Example**:  
  ```java
  String sub = sb.substring(1, 4);
  ```  

---

### **9. toString() Method**  

#### **toString()**  
- **Signature**: `String toString()`  
- **Description**: Converts the `StringBuilder` to a `String`.  
- **Syntax**:  
  ```java
  String str = sb.toString();
  ```  
- **Example**:  
  ```java
  String result = sb.toString();
  ```  

---

# **Comparison of Two Strings**

### **Ways to Compare Strings in Java (String, StringBuilder, StringBuffer)**  

Comparing strings in Java depends on how they are created (`String`, `StringBuilder`, or `StringBuffer`). Since `String` is **immutable** while `StringBuilder` and `StringBuffer` are **mutable**, the comparison methods vary.  

---

## **1. Comparing `String` Objects**
`String` is immutable, so we can use standard comparison methods.

### **(a) Using `equals()` (Case-Sensitive Content Comparison)**
- **Checks content equality** (not memory reference).
- **Case-sensitive** ("HELLO" ≠ "hello").

```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

System.out.println(s1.equals(s2)); // true (same content)
System.out.println(s1.equals(s3)); // true (same content)
System.out.println(s1.equals("hello")); // false (case-sensitive)
```

### **(b) Using `equalsIgnoreCase()` (Case-Insensitive Comparison)**
- Ignores case differences.

```java
System.out.println("HELLO".equalsIgnoreCase("hello")); // true
```

### **(c) Using `==` (Reference Comparison)**
- **Compares memory addresses**, not content.
- Works only for **String literals** (due to **String Pool**).

```java
String s1 = "Java"; // Stored in String Pool
String s2 = "Java"; // Reuses from String Pool
String s3 = new String("Java"); // New object in heap

System.out.println(s1 == s2); // true (same reference)
System.out.println(s1 == s3); // false (different references)
```

### **(d) Using `compareTo()` (Lexicographical Order)**
- Returns:
  - `0` if equal.
  - `> 0` if the first string is lexicographically greater.
  - `< 0` if the first string is lexicographically smaller.

```java
System.out.println("apple".compareTo("banana")); // -1 ("apple" comes before "banana")
System.out.println("banana".compareTo("apple")); // 1 ("banana" comes after "apple")
System.out.println("apple".compareTo("apple")); // 0 (equal)
```

---

## **2. Comparing `StringBuilder` and `StringBuffer`**
Since `StringBuilder` and `StringBuffer` are **mutable**, they **do not override `equals()`** from `Object`.  
- **`equals()` behaves like `==` (reference comparison)**.
- **To compare content, convert to `String` first**.

### **(a) Convert to `String` and Use `equals()`**
```java
StringBuilder sb1 = new StringBuilder("Hello");
StringBuilder sb2 = new StringBuilder("Hello");

System.out.println(sb1.toString().equals(sb2.toString())); // true (content compared)
System.out.println(sb1.equals(sb2)); // false (reference comparison)
```

### **(b) Using `contentEquals()` (From `String` class)**
- A `String` can compare itself with `CharSequence` (`StringBuilder`/`StringBuffer` implement `CharSequence`).

```java
String str = "Hello";
StringBuilder sb = new StringBuilder("Hello");
StringBuffer sbf = new StringBuffer("Hello");

System.out.println(str.contentEquals(sb)); // true
System.out.println(str.contentEquals(sbf)); // true
```

### **(c) Manually Compare Character by Character**
```java
boolean areEqual = sb1.length() == sb2.length();
for (int i = 0; i < sb1.length() && areEqual; i++) {
    if (sb1.charAt(i) != sb2.charAt(i)) {
        areEqual = false;
    }
}
System.out.println(areEqual); // true if content matches
```

---

## **3. Comparing `String` vs `StringBuilder`/`StringBuffer`**
Since `String` is immutable and `StringBuilder`/`StringBuffer` are mutable, direct comparison requires conversion.

### **(a) Convert `StringBuilder`/`StringBuffer` to `String`**
```java
String str = "Java";
StringBuilder sb = new StringBuilder("Java");

System.out.println(str.equals(sb.toString())); // true
```

### **(b) Using `contentEquals()`**
```java
System.out.println(str.contentEquals(sb)); // true
```

---

## **4. Summary of Comparison Methods**

| **Comparison Type** | **Method** | **Works With** | **Notes** |
|---------------------|------------|----------------|-----------|
| **Content (Case-Sensitive)** | `equals()` | `String` | Works only for `String` |
| **Content (Case-Insensitive)** | `equalsIgnoreCase()` | `String` | Ignores case |
| **Reference Check** | `==` | `String` | Avoid for logical comparison |
| **Lexicographical Order** | `compareTo()` | `String` | Used for sorting |
| **String vs StringBuilder/Buffer** | `contentEquals()` | `String` → `StringBuilder`/`StringBuffer` | Best for cross-type comparison |
| **StringBuilder/StringBuffer Comparison** | `toString().equals()` | `StringBuilder`/`StringBuffer` | Convert to `String` first |

---

## **5. Best Practices**
✔ **For `String` comparison, prefer `equals()` or `equalsIgnoreCase()`.**  
✔ **For `StringBuilder`/`StringBuffer`, convert to `String` first.**  
✔ **Use `contentEquals()` when comparing `String` with `StringBuilder`/`StringBuffer`.**  
✔ **Avoid `==` for logical string comparison (use only for reference checks).**  

---

### **Example: Full Comparison Workflow**
```java
String str = "Java";
StringBuilder sb = new StringBuilder("Java");
StringBuffer sbf = new StringBuffer("Java");

// String vs String
System.out.println(str.equals("Java")); // true

// StringBuilder vs String
System.out.println(str.contentEquals(sb)); // true

// StringBuilder vs StringBuilder
System.out.println(sb.toString().equals(sbf.toString())); // true

// Case-Insensitive Check
System.out.println("JAVA".equalsIgnoreCase(str)); // true
```


---
# Conversions:


# **Conversions in Java (Numbers ↔ Strings ↔ Characters)**

Here’s a detailed guide on converting between:
1. **Integers ↔ Characters** (e.g., `1` → `'1'`)  
2. **Strings ↔ Integers** (e.g., `"345"` → `345`)  
3. **Other useful conversions** (e.g., `char` ↔ `int`, `String` ↔ `char[]`)

---

## **1. Converting an Integer (e.g., `1`, `2`) to a Char (e.g., `'1'`, `'2'`)**
### **(a) Using `Character.forDigit()`**
- Converts a **digit** (0-9) to its `char` representation.
- Works for **base-10 (decimal)** and **base-16 (hexadecimal)**.

```java
int num = 5;
char ch = Character.forDigit(num, 10); // '5'
System.out.println(ch); // Output: '5'
```

### **(b) Using Arithmetic Addition (`'0' + num`)**
- **ASCII trick**: `'0'` has ASCII value `48`, so adding `num` gives the correct `char`.

```java
int num = 7;
char ch = (char) ('0' + num); // '7'
System.out.println(ch); // Output: '7'
```

### **(c) Using `Integer.toString()` + `charAt()`**
- Converts the number to a `String` and extracts the `char`.

```java
int num = 9;
char ch = Integer.toString(num).charAt(0); // '9'
System.out.println(ch); // Output: '9'
```

---

## **2. Converting a String (e.g., `"345"`) to an Integer (e.g., `345`)**
### **(a) Using `Integer.parseInt()`**
- Parses a `String` into an `int` (throws `NumberFormatException` if invalid).

```java
String str = "345";
int num = Integer.parseInt(str); // 345
System.out.println(num); // Output: 345
```

### **(b) Using `Integer.valueOf()`**
- Returns an `Integer` object (auto-unboxing to `int`).

```java
String str = "789";
int num = Integer.valueOf(str); // 789
System.out.println(num); // Output: 789
```

### **(c) Using `Scanner` (for user input)**
```java
Scanner sc = new Scanner(System.in);
System.out.print("Enter a number: ");
int num = sc.nextInt(); // Reads an integer
```

---

## **3. Converting an Integer (e.g., `345`) to a String (e.g., `"345"`)**
### **(a) Using `Integer.toString()`**
```java
int num = 345;
String str = Integer.toString(num); // "345"
System.out.println(str); // Output: "345"
```

### **(b) Using `String.valueOf()`**
```java
int num = 123;
String str = String.valueOf(num); // "123"
System.out.println(str); // Output: "123"
```

### **(c) Using Concatenation with `""`**
```java
int num = 456;
String str = "" + num; // "456"
System.out.println(str); // Output: "456"
```

### **(d) Using `String.format()`**
```java
int num = 789;
String str = String.format("%d", num); // "789"
System.out.println(str); // Output: "789"
```

---

## **4. Converting a Char (e.g., `'5'`) to an Integer (e.g., `5`)**
### **(a) Using `Character.getNumericValue()`**
- Works for digits (`'0'`-`'9'`) and letters (`'A'`-`'F'` in hex).

```java
char ch = '5';
int num = Character.getNumericValue(ch); // 5
System.out.println(num); // Output: 5
```

### **(b) Using ASCII Subtraction (`ch - '0'`)**
- `'0'` is ASCII `48`, `'1'` is `49`, etc.

```java
char ch = '7';
int num = ch - '0'; // 7
System.out.println(num); // Output: 7
```

### **(c) Using `Integer.parseInt()` (after converting to String)**
```java
char ch = '9';
int num = Integer.parseInt(String.valueOf(ch)); // 9
System.out.println(num); // Output: 9
```

---

## **5. Other Useful Conversions**
### **(a) `char[]` ↔ `String`**
```java
// String → char[]
String str = "Hello";
char[] charArray = str.toCharArray();

// char[] → String
char[] arr = {'J', 'a', 'v', 'a'};
String newStr = new String(arr); // "Java"
```

### **(b) `int` ↔ `long`/`double`**
```java
int num = 100;
long bigNum = num; // Implicit widening
double decimal = num; // 100.0

// Explicit narrowing (may lose precision)
double pi = 3.1416;
int approxPi = (int) pi; // 3
```

### **(c) `String` ↔ `StringBuilder`/`StringBuffer`**
```java
// String → StringBuilder
String str = "Hello";
StringBuilder sb = new StringBuilder(str);

// StringBuilder → String
String newStr = sb.toString();
```

---

## **6. Summary Table**
| **Conversion** | **Method** | **Example** |
|---------------|------------|-------------|
| **`int` → `char`** | `Character.forDigit()` | `char ch = Character.forDigit(5, 10);` |
| **`int` → `char`** | `'0' + num` | `char ch = (char) ('0' + 3);` |
| **`String` → `int`** | `Integer.parseInt()` | `int num = Integer.parseInt("123");` |
| **`int` → `String`** | `Integer.toString()` | `String str = Integer.toString(456);` |
| **`char` → `int`** | `Character.getNumericValue()` | `int num = Character.getNumericValue('8');` |
| **`char` → `int`** | `ch - '0'` | `int num = '7' - '0';` |
| **`String` ↔ `char[]`** | `toCharArray()` / `new String(arr)` | `char[] arr = "Hi".toCharArray();` |
| **`String` ↔ `StringBuilder`** | `new StringBuilder(str)` / `sb.toString()` | `StringBuilder sb = new StringBuilder("Hey");` |

---

## **7. Key Takeaways**
✔ Use `Character.forDigit()` or `'0' + num` to convert **digits to `char`**.  
✔ Use `Integer.parseInt()` or `Integer.valueOf()` to convert **`String` to `int`**.  
✔ Use `Integer.toString()` or `String.valueOf()` to convert **`int` to `String`**.  
✔ Use `Character.getNumericValue()` or `ch - '0'` to convert **`char` to `int`**.  
✔ Avoid `(int) ch` for digit conversion (gives ASCII value, not the digit itself).  


---

# **Interview Questions & Answers:

# Top String-Based Interview Questions 

## **1. Basic String Operations**
### **Q1: How to reverse a String in Java?**
**Answer:**
```java
String str = "hello";
String reversed = new StringBuilder(str).reverse().toString(); // "olleh"
```

### **Q2: Check if a String is a palindrome?**
**Answer:**
```java
String s = "madam";
boolean isPalindrome = s.equals(new StringBuilder(s).reverse().toString());
```

### **Q3: Compare two Strings?**
**Answer:**
- **`==`** → Compares references (avoid for content).  
- **`equals()`** → Compares content (case-sensitive).  
- **`equalsIgnoreCase()`** → Case-insensitive comparison.  

```java
String a = "Java";
String b = "java";
System.out.println(a.equals(b)); // false
System.out.println(a.equalsIgnoreCase(b)); // true
```

---

## **2. String Immutability**
### **Q4: Why is String immutable in Java?**
**Answer:**  
- **Security** (prevent tampering in hashing, network connections).  
- **Thread-safety** (no synchronization needed).  
- **Performance** (caching hash values, string pooling).  

---

## **3. String Pool & Memory**
### **Q6: What is the String Pool?**
**Answer:**  
- A special heap memory area where Java stores **unique String literals** to save memory.  
- `String s1 = "Java";` (uses pool) vs `String s2 = new String("Java");` (creates new object).  

### **Q7: What is `intern()` method?**
**Answer:**  
Forces a String to be added to the pool (or reuse existing one).  
```java
String s1 = new String("Java").intern(); // Reuses pool "Java"
```

---

## **4. String Manipulation**
### **Q8: How to convert `String` to `int` and vice versa?**
**Answer:**  
```java
// String → int
int num = Integer.parseInt("123");

// int → String
String str = Integer.toString(123);
```

### **Q9: Split a String by whitespace?**
**Answer:**  
```java
String s = "Hello World Java";
String[] words = s.split("\\s+"); // ["Hello", "World", "Java"]
```

### **Q10: Remove leading/trailing whitespace?**
**Answer:**  
```java
String s = "  hello  ";
String trimmed = s.trim(); // "hello"
```

---

## **5. Advanced String Handling**
### **Q11: How to count character occurrences in a String?**
**Answer:**  
```java
String s = "programming";
long count = s.chars().filter(ch -> ch == 'm').count(); // 2
```

### **Q12: Check if two Strings are anagrams?**
**Answer:**  
```java
String a = "listen";
String b = "silent";
boolean isAnagram = Arrays.equals(
    a.chars().sorted().toArray(),
    b.chars().sorted().toArray()
);
```

### **Q13: Find the first non-repeated character?**
**Answer:**  
```java
String s = "swiss";
char firstUnique = s.chars()
    .filter(ch -> s.indexOf(ch) == s.lastIndexOf(ch))
    .findFirst()
    .getAsInt(); // 'w'
```

---

## **6. Tricky Questions**
### **Q14: What’s wrong with `str == "hello"`?**
**Answer:**  
- **`==` compares references**, not content.  
- Use `equals()` instead:  
  ```java
  String str = new String("hello");
  System.out.println(str == "hello"); // false
  System.out.println(str.equals("hello")); // true
  ```

### **Q15: How many objects are created in `String s = new String("abc")`?**
**Answer:**  
- **Two objects**:  
  1. `"abc"` (in String pool).  
  2. `new String()` (in heap).  

---

## **Key Takeaways**
✔ **Immutability**: Strings can’t be modified (use `StringBuilder` for mutations).  
✔ **String Pool**: Saves memory by reusing literals.  
✔ **Comparison**: Always use `equals()`, not `==`.  
✔ **Conversions**: `parseInt()`, `valueOf()`, `toString()`.  
✔ **Performance**: Avoid heavy String operations in loops.  

