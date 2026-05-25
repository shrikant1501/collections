# Java Collections Framework - Interview Guide

## 🎯 What is Java Collections Framework?

**Simple Definition:** A unified architecture for storing and manipulating groups of objects.

Think of it as a **toolbox** where each tool (collection type) is designed for specific tasks:
- **List** = Ordered shopping list (duplicates allowed)
- **Set** = Unique items only (no duplicates)
- **Map** = Dictionary (key-value pairs)
- **Queue** = Line at a ticket counter (FIFO)

---

## 📊 Collection Hierarchy

```
                    Collection (Interface)
                          |
        +-----------------+-----------------+
        |                 |                 |
      List              Set               Queue
        |                 |                 |
   ArrayList          HashSet          LinkedList
   LinkedList         TreeSet          PriorityQueue
   Vector             LinkedHashSet    ArrayDeque
```

```
                    Map (Interface)
                          |
        +-----------------+-----------------+
        |                 |                 |
    HashMap           TreeMap          LinkedHashMap
    Hashtable         WeakHashMap      ConcurrentHashMap
```

---

## 1️⃣ LIST Interface

### **ArrayList** ⭐ Most Popular
```java
List<String> list = new ArrayList<>();
list.add("Apple");
list.add("Banana");
list.add("Apple"); // Duplicates allowed
```

**Key Points:**
- ✅ Fast random access (get by index)
- ✅ Maintains insertion order
- ✅ Allows duplicates
- ❌ Slow insertion/deletion in middle
- 📝 Uses dynamic array internally

**When to Use:** When you need fast access by index and don't modify list frequently.

**Interview Questions:**
- Q: ArrayList vs Array?
  - A: ArrayList is dynamic (grows automatically), Array is fixed size
- Q: Time complexity of get()?
  - A: O(1) - constant time
- Q: Time complexity of add() in middle?
  - A: O(n) - needs to shift elements

---

### **LinkedList**
```java
List<String> list = new LinkedList<>();
list.add("First");
list.addFirst("New First"); // Special method
list.addLast("Last");
```

**Key Points:**
- ✅ Fast insertion/deletion at beginning/end
- ✅ Implements both List and Deque
- ❌ Slow random access
- 📝 Uses doubly-linked nodes internally

**When to Use:** When you frequently add/remove elements at beginning or end.

**Interview Questions:**
- Q: ArrayList vs LinkedList?
  - A: ArrayList: fast access, slow insertion. LinkedList: slow access, fast insertion
- Q: Memory usage?
  - A: LinkedList uses more memory (stores references to next/previous nodes)

---

### **Vector** (Legacy)
```java
Vector<String> vector = new Vector<>();
vector.add("Item");
```

**Key Points:**
- ✅ Thread-safe (synchronized)
- ❌ Slower than ArrayList
- 📝 Legacy class (use ArrayList instead)

**Interview Tip:** Mention that Vector is synchronized but ArrayList is not. For thread-safety, prefer `Collections.synchronizedList()` or `CopyOnWriteArrayList`.

---

## 2️⃣ SET Interface

### **HashSet** ⭐ Most Popular
```java
Set<String> set = new HashSet<>();
set.add("Apple");
set.add("Banana");
set.add("Apple"); // Won't be added (duplicate)
// Output: [Apple, Banana] - no specific order
```

**Key Points:**
- ✅ No duplicates
- ✅ Fast operations (O(1) average)
- ❌ No ordering guaranteed
- 📝 Uses HashMap internally

**When to Use:** When you need unique elements and don't care about order.

**Interview Questions:**
- Q: How does HashSet check for duplicates?
  - A: Uses hashCode() and equals() methods
- Q: Can HashSet contain null?
  - A: Yes, one null element allowed

---

### **LinkedHashSet**
```java
Set<String> set = new LinkedHashSet<>();
set.add("Zebra");
set.add("Apple");
set.add("Mango");
// Output: [Zebra, Apple, Mango] - insertion order maintained
```

**Key Points:**
- ✅ Maintains insertion order
- ✅ No duplicates
- 📝 Slightly slower than HashSet

**When to Use:** When you need unique elements AND want to maintain insertion order.

---

### **TreeSet**
```java
Set<String> set = new TreeSet<>();
set.add("Zebra");
set.add("Apple");
set.add("Mango");
// Output: [Apple, Mango, Zebra] - sorted order
```

**Key Points:**
- ✅ Sorted order (natural or custom)
- ✅ No duplicates
- ❌ Slower operations (O(log n))
- 📝 Uses Red-Black tree internally

**When to Use:** When you need unique elements in sorted order.

**Interview Questions:**
- Q: HashSet vs TreeSet?
  - A: HashSet: O(1) operations, no order. TreeSet: O(log n) operations, sorted
- Q: Can TreeSet contain null?
  - A: No (will throw NullPointerException)

---

## 3️⃣ MAP Interface

### **HashMap** ⭐ Most Popular
```java
Map<String, Integer> map = new HashMap<>();
map.put("Apple", 10);
map.put("Banana", 20);
map.put("Apple", 15); // Updates value
// Output: {Apple=15, Banana=20}
```

**Key Points:**
- ✅ Key-value pairs
- ✅ Fast operations (O(1) average)
- ✅ One null key allowed, multiple null values
- ❌ No ordering
- 📝 Uses hashing internally

**When to Use:** When you need fast key-value lookups.

**Interview Questions:**
- Q: How does HashMap work internally?
  - A: Uses array of buckets, hashCode() to find bucket, equals() to find exact key
- Q: What happens on hash collision?
  - A: Uses linked list (or tree if many collisions) in same bucket
- Q: Initial capacity and load factor?
  - A: Default capacity: 16, load factor: 0.75

---

### **LinkedHashMap**
```java
Map<String, Integer> map = new LinkedHashMap<>();
map.put("Zebra", 1);
map.put("Apple", 2);
// Output: {Zebra=1, Apple=2} - insertion order
```

**Key Points:**
- ✅ Maintains insertion order
- 📝 Slightly slower than HashMap

**When to Use:** When you need predictable iteration order.

---

### **TreeMap**
```java
Map<String, Integer> map = new TreeMap<>();
map.put("Zebra", 1);
map.put("Apple", 2);
// Output: {Apple=2, Zebra=1} - sorted by keys
```

**Key Points:**
- ✅ Sorted by keys
- ❌ Slower (O(log n))
- ❌ No null keys

**When to Use:** When you need sorted key-value pairs.

---

### **Hashtable** (Legacy)
```java
Hashtable<String, Integer> table = new Hashtable<>();
table.put("Key", 1);
```

**Key Points:**
- ✅ Thread-safe (synchronized)
- ❌ No null keys or values
- 📝 Legacy (use ConcurrentHashMap instead)

---

## 4️⃣ QUEUE Interface

### **LinkedList** (as Queue)
```java
Queue<String> queue = new LinkedList<>();
queue.offer("First");
queue.offer("Second");
queue.poll(); // Removes "First"
```

**Key Points:**
- ✅ FIFO (First In First Out)
- 📝 offer() adds, poll() removes

---

### **PriorityQueue**
```java
Queue<Integer> pq = new PriorityQueue<>();
pq.offer(5);
pq.offer(1);
pq.offer(3);
pq.poll(); // Returns 1 (smallest)
```

**Key Points:**
- ✅ Elements ordered by priority (natural or custom)
- 📝 Uses heap internally

**When to Use:** When you need elements in priority order.

---

## 🎯 Quick Comparison Table

| Collection | Ordered | Sorted | Duplicates | Null | Thread-Safe | Performance |
|-----------|---------|--------|------------|------|-------------|-------------|
| ArrayList | ✅ | ❌ | ✅ | ✅ | ❌ | O(1) get |
| LinkedList | ✅ | ❌ | ✅ | ✅ | ❌ | O(1) add/remove |
| HashSet | ❌ | ❌ | ❌ | ✅ (1) | ❌ | O(1) |
| LinkedHashSet | ✅ | ❌ | ❌ | ✅ (1) | ❌ | O(1) |
| TreeSet | ✅ | ✅ | ❌ | ❌ | ❌ | O(log n) |
| HashMap | ❌ | ❌ | Values | ✅ (1 key) | ❌ | O(1) |
| LinkedHashMap | ✅ | ❌ | Values | ✅ (1 key) | ❌ | O(1) |
| TreeMap | ✅ | ✅ | Values | ❌ | ❌ | O(log n) |

---

## 🔥 Top Interview Questions & Answers

### 1. **Difference between Collection and Collections?**
- **Collection:** Interface (parent of List, Set, Queue)
- **Collections:** Utility class with static methods (sort, reverse, etc.)

### 2. **How to make a collection thread-safe?**
```java
List<String> syncList = Collections.synchronizedList(new ArrayList<>());
Map<String, Integer> syncMap = Collections.synchronizedMap(new HashMap<>());
// Or use concurrent collections
ConcurrentHashMap<String, Integer> concurrentMap = new ConcurrentHashMap<>();
```

### 3. **How to make a collection read-only?**
```java
List<String> readOnly = Collections.unmodifiableList(list);
```

### 4. **Fail-fast vs Fail-safe iterators?**
- **Fail-fast:** Throws ConcurrentModificationException if modified during iteration (ArrayList, HashMap)
- **Fail-safe:** Works on copy, no exception (CopyOnWriteArrayList, ConcurrentHashMap)

### 5. **Comparable vs Comparator?**
```java
// Comparable - natural ordering (inside class)
class Student implements Comparable<Student> {
    public int compareTo(Student s) {
        return this.age - s.age;
    }
}

// Comparator - custom ordering (outside class)
Comparator<Student> nameComparator = (s1, s2) -> s1.name.compareTo(s2.name);
Collections.sort(students, nameComparator);
```

### 6. **When to use which collection?**
- **Need fast access by index?** → ArrayList
- **Frequent add/remove at ends?** → LinkedList
- **Need unique elements?** → HashSet
- **Need unique + sorted?** → TreeSet
- **Need key-value pairs?** → HashMap
- **Need sorted keys?** → TreeMap
- **Need thread-safety?** → ConcurrentHashMap, CopyOnWriteArrayList

### 7. **Internal working of HashMap?**
1. Calculates hashCode() of key
2. Finds bucket index using hash % array_length
3. If bucket empty, adds entry
4. If bucket has entries, uses equals() to check for duplicate key
5. If duplicate, updates value; else adds to linked list/tree

### 8. **What is load factor in HashMap?**
- Default: 0.75
- When size > capacity × load_factor, HashMap resizes (doubles capacity)
- Lower load factor: more memory, fewer collisions
- Higher load factor: less memory, more collisions

---

## 💡 Pro Tips for Interviews

1. **Always mention time complexity** when discussing operations
2. **Know the internal implementation** (array, linked list, tree, hash table)
3. **Understand thread-safety** - most collections are NOT thread-safe
4. **Practice coding** - implement common operations
5. **Know when to use what** - real-world scenarios matter

---

## 🚀 Common Coding Questions

### 1. Remove duplicates from ArrayList
```java
List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 2, 3, 3, 4));
Set<Integer> set = new LinkedHashSet<>(list);
list = new ArrayList<>(set);
// Result: [1, 2, 3, 4]
```

### 2. Find frequency of elements
```java
List<String> list = Arrays.asList("a", "b", "a", "c", "b", "a");
Map<String, Integer> frequency = new HashMap<>();
for (String s : list) {
    frequency.put(s, frequency.getOrDefault(s, 0) + 1);
}
// Result: {a=3, b=2, c=1}
```

### 3. Sort a Map by values
```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 3);
map.put("B", 1);
map.put("C", 2);

List<Map.Entry<String, Integer>> list = new ArrayList<>(map.entrySet());
list.sort(Map.Entry.comparingByValue());
// Result: [(B, 1), (C, 2), (A, 3)]
```

### 4. Iterate through collections
```java
// For List
for (String s : list) { }
list.forEach(s -> System.out.println(s));

// For Map
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
map.forEach((k, v) -> System.out.println(k + " = " + v));
```

---

## 📚 Remember These Key Points

1. **List** = Ordered, allows duplicates
2. **Set** = Unique elements only
3. **Map** = Key-value pairs
4. **Queue** = FIFO processing

5. **ArrayList** = Fast access, slow insertion
6. **LinkedList** = Fast insertion, slow access
7. **HashSet** = Fast, no order
8. **TreeSet** = Sorted, slower
9. **HashMap** = Fast, no order
10. **TreeMap** = Sorted keys, slower

---

## 🎓 Final Interview Strategy

1. **Start with basics** - explain what collections are
2. **Draw hierarchy** - show you understand structure
3. **Give examples** - real-world use cases
4. **Discuss trade-offs** - time vs space, order vs speed
5. **Mention thread-safety** - show awareness of concurrent programming
6. **Code confidently** - practice common operations

---

**Good luck with your interview! 🚀**