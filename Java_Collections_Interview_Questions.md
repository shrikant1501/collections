# Java Collections - Complete Interview Questions & Answers

## 📋 Table of Contents
1. [Basic Concepts (20 Questions)](#basic-concepts)
2. [List Interface (25 Questions)](#list-interface)
3. [Set Interface (20 Questions)](#set-interface)
4. [Map Interface (30 Questions)](#map-interface)
5. [Queue & Deque (15 Questions)](#queue-deque)
6. [Comparator & Comparable (10 Questions)](#comparator-comparable)
7. [Iterators & Concurrent Modification (15 Questions)](#iterators)
8. [Performance & Internal Working (20 Questions)](#performance)
9. [Thread Safety & Concurrent Collections (15 Questions)](#thread-safety)
10. [Coding Problems (20 Questions)](#coding-problems)

---

## 🎯 Basic Concepts

### Q1: What is Java Collections Framework?
**Answer:** 
- A unified architecture for representing and manipulating collections of objects
- Provides interfaces (List, Set, Map, Queue) and implementations (ArrayList, HashSet, HashMap, etc.)
- Includes algorithms (sorting, searching) via Collections utility class
- Reduces programming effort and increases performance

### Q2: What is the difference between Collection and Collections?
**Answer:**
- **Collection:** Root interface in the collection hierarchy (extends Iterable)
- **Collections:** Utility class with static methods like sort(), reverse(), synchronizedList()
```java
Collection<String> col = new ArrayList<>();  // Interface
Collections.sort(list);                       // Utility class
```

### Q3: What are the main interfaces in Collections Framework?
**Answer:**
1. **Collection** - Root interface
   - List (ordered, duplicates allowed)
   - Set (unique elements)
   - Queue (FIFO processing)
2. **Map** - Separate hierarchy (key-value pairs)

### Q4: Why Map doesn't extend Collection interface?
**Answer:**
- Map stores key-value pairs, not single elements
- Collection methods like add(E e) don't fit Map's put(K, V) model
- Map has different semantics (keys must be unique)
- Map has its own methods: keySet(), values(), entrySet()

### Q5: What is the difference between Array and ArrayList?
**Answer:**
| Feature | Array | ArrayList |
|---------|-------|-----------|
| Size | Fixed | Dynamic |
| Type | Primitives + Objects | Objects only |
| Performance | Faster | Slightly slower |
| Methods | length property | size() method, add(), remove() |
| Generics | No | Yes |

```java
int[] arr = new int[5];              // Fixed size
ArrayList<Integer> list = new ArrayList<>();  // Dynamic
```

### Q6: What are legacy classes in Collections?
**Answer:**
- **Vector** - Synchronized ArrayList (use ArrayList instead)
- **Stack** - Extends Vector (use Deque instead)
- **Hashtable** - Synchronized HashMap (use ConcurrentHashMap)
- **Dictionary** - Abstract class (use Map)
- **Enumeration** - Iterator predecessor (use Iterator)

### Q7: Can we add null elements to collections?
**Answer:**
- **ArrayList, LinkedList:** Yes, multiple nulls
- **HashSet, LinkedHashSet:** Yes, one null
- **TreeSet:** No (NullPointerException)
- **HashMap:** One null key, multiple null values
- **TreeMap:** No null keys (NPE)
- **Hashtable:** No null keys or values (NPE)

### Q8: What is generics in Collections?
**Answer:**
- Type safety at compile time
- Eliminates need for casting
- Prevents ClassCastException at runtime
```java
// Without generics
List list = new ArrayList();
list.add("String");
String s = (String) list.get(0);  // Casting needed

// With generics
List<String> list = new ArrayList<>();
list.add("String");
String s = list.get(0);  // No casting
```

### Q9: How to convert Array to List?
**Answer:**
```java
// Method 1: Arrays.asList() - Fixed size
String[] arr = {"A", "B", "C"};
List<String> list = Arrays.asList(arr);

// Method 2: New ArrayList - Modifiable
List<String> list = new ArrayList<>(Arrays.asList(arr));

// Method 3: Java 8 Stream
List<String> list = Arrays.stream(arr).collect(Collectors.toList());

// Method 4: Collections.addAll()
List<String> list = new ArrayList<>();
Collections.addAll(list, arr);
```

### Q10: How to make a collection read-only?
**Answer:**
```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B"));
List<String> readOnly = Collections.unmodifiableList(list);
readOnly.add("C");  // UnsupportedOperationException

// Java 9+ - Immutable collections
List<String> immutable = List.of("A", "B", "C");
Set<String> immutable = Set.of("A", "B", "C");
Map<String, Integer> immutable = Map.of("A", 1, "B", 2);
```

---

## 📝 List Interface

### Q11: What is ArrayList?
**Answer:**
- Resizable array implementation
- Fast random access O(1)
- Slow insertion/deletion in middle O(n)
- Not synchronized
- Default capacity: 10
```java
List<String> list = new ArrayList<>();
list.add("A");
list.get(0);  // Fast O(1)
```

### Q12: How does ArrayList grow internally?
**Answer:**
- Initial capacity: 10
- When full, creates new array with 50% more capacity
- Copies elements to new array
```java
// Old capacity: 10
// New capacity: 10 + (10 >> 1) = 10 + 5 = 15
```

### Q13: What is the time complexity of ArrayList operations?
**Answer:**
| Operation | Time Complexity |
|-----------|----------------|
| get(index) | O(1) |
| add(element) | O(1) amortized |
| add(index, element) | O(n) |
| remove(index) | O(n) |
| contains(element) | O(n) |
| size() | O(1) |

### Q14: What is LinkedList?
**Answer:**
- Doubly-linked list implementation
- Implements both List and Deque
- Fast insertion/deletion at ends O(1)
- Slow random access O(n)
- More memory overhead (stores prev/next references)
```java
LinkedList<String> list = new LinkedList<>();
list.addFirst("A");
list.addLast("B");
```

### Q15: ArrayList vs LinkedList - When to use which?
**Answer:**
**Use ArrayList when:**
- Frequent random access (get by index)
- Mostly reading, less modification
- Memory is a concern

**Use LinkedList when:**
- Frequent insertion/deletion at beginning/end
- Implementing Queue/Deque
- No random access needed

### Q16: How to remove duplicates from ArrayList?
**Answer:**
```java
List<Integer> list = Arrays.asList(1, 2, 2, 3, 3, 4);

// Method 1: Using LinkedHashSet (maintains order)
List<Integer> unique = new ArrayList<>(new LinkedHashSet<>(list));

// Method 2: Using Stream
List<Integer> unique = list.stream()
    .distinct()
    .collect(Collectors.toList());
```

### Q17: How to sort a List?
**Answer:**
```java
List<Integer> list = Arrays.asList(5, 2, 8, 1, 9);

// Method 1: Collections.sort()
Collections.sort(list);

// Method 2: List.sort()
list.sort(Comparator.naturalOrder());

// Method 3: Stream
List<Integer> sorted = list.stream()
    .sorted()
    .collect(Collectors.toList());

// Custom sorting
list.sort((a, b) -> b - a);  // Descending
```

### Q18: What is CopyOnWriteArrayList?
**Answer:**
- Thread-safe variant of ArrayList
- Creates copy of array on every modification
- Iterators never throw ConcurrentModificationException
- Best for read-heavy scenarios
```java
List<String> list = new CopyOnWriteArrayList<>();
list.add("A");
// Safe for concurrent reads and writes
```

### Q19: What is subList() method?
**Answer:**
- Returns a view of portion of list
- Changes in sublist reflect in original list
- Structural modifications to original list invalidate sublist
```java
List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));
List<Integer> subList = list.subList(1, 4);  // [2, 3, 4]
subList.set(0, 10);  // list becomes [1, 10, 3, 4, 5]
```

### Q20: How to find frequency of elements in List?
**Answer:**
```java
List<String> list = Arrays.asList("A", "B", "A", "C", "B", "A");

// Method 1: Collections.frequency()
int count = Collections.frequency(list, "A");  // 3

// Method 2: Map
Map<String, Long> frequency = list.stream()
    .collect(Collectors.groupingBy(s -> s, Collectors.counting()));
```

---

## 🔷 Set Interface

### Q21: What is HashSet?
**Answer:**
- Implements Set using HashMap internally
- No ordering guaranteed
- Fast operations O(1) average
- Allows one null element
```java
Set<String> set = new HashSet<>();
set.add("A");
set.add("A");  // Ignored (duplicate)
```

### Q22: How does HashSet check for duplicates?
**Answer:**
1. Calculates hashCode() of object
2. Finds bucket using hash
3. If bucket empty, adds object
4. If bucket has objects, uses equals() to check
5. If equals() returns true, duplicate found
```java
class Person {
    String name;
    
    @Override
    public int hashCode() {
        return name.hashCode();
    }
    
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Person)) return false;
        Person p = (Person) o;
        return name.equals(p.name);
    }
}
```

### Q23: What is LinkedHashSet?
**Answer:**
- Maintains insertion order
- Slightly slower than HashSet
- Uses doubly-linked list + hash table
```java
Set<String> set = new LinkedHashSet<>();
set.add("C");
set.add("A");
set.add("B");
// Output: [C, A, B] - insertion order
```

### Q24: What is TreeSet?
**Answer:**
- Sorted set (natural or custom order)
- Uses Red-Black tree internally
- O(log n) operations
- No null elements
- Elements must be Comparable or use Comparator
```java
Set<Integer> set = new TreeSet<>();
set.add(5);
set.add(1);
set.add(3);
// Output: [1, 3, 5] - sorted
```

### Q25: HashSet vs LinkedHashSet vs TreeSet?
**Answer:**
| Feature | HashSet | LinkedHashSet | TreeSet |
|---------|---------|---------------|---------|
| Order | No | Insertion | Sorted |
| Performance | O(1) | O(1) | O(log n) |
| Null | Yes (1) | Yes (1) | No |
| Memory | Less | More | More |

### Q26: How to find union, intersection, and difference of Sets?
**Answer:**
```java
Set<Integer> set1 = new HashSet<>(Arrays.asList(1, 2, 3, 4));
Set<Integer> set2 = new HashSet<>(Arrays.asList(3, 4, 5, 6));

// Union
Set<Integer> union = new HashSet<>(set1);
union.addAll(set2);  // [1, 2, 3, 4, 5, 6]

// Intersection
Set<Integer> intersection = new HashSet<>(set1);
intersection.retainAll(set2);  // [3, 4]

// Difference (set1 - set2)
Set<Integer> difference = new HashSet<>(set1);
difference.removeAll(set2);  // [1, 2]
```

### Q27: What is NavigableSet?
**Answer:**
- Extension of SortedSet
- Provides navigation methods
- TreeSet implements NavigableSet
```java
NavigableSet<Integer> set = new TreeSet<>(Arrays.asList(1, 3, 5, 7, 9));

set.lower(5);      // 3 (greatest element < 5)
set.floor(5);      // 5 (greatest element <= 5)
set.ceiling(5);    // 5 (smallest element >= 5)
set.higher(5);     // 7 (smallest element > 5)
set.descendingSet(); // [9, 7, 5, 3, 1]
```

---

## 🗺️ Map Interface

### Q28: What is HashMap?
**Answer:**
- Hash table based implementation
- O(1) average time for get/put
- No ordering
- One null key, multiple null values
- Not synchronized
```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);
```

### Q29: How does HashMap work internally?
**Answer:**
1. **Array of buckets** (default 16)
2. **Hash calculation:** `hash = key.hashCode()`
3. **Index calculation:** `index = hash & (n-1)` where n is array length
4. **Collision handling:** 
   - Java 7: Linked list in bucket
   - Java 8+: Linked list converts to Red-Black tree if > 8 elements
5. **Resizing:** When size > capacity × load_factor (0.75)

```java
// Simplified internal structure
class HashMap<K, V> {
    Node<K, V>[] table;  // Array of buckets
    
    static class Node<K, V> {
        final int hash;
        final K key;
        V value;
        Node<K, V> next;  // For collision handling
    }
}
```

### Q30: What is load factor in HashMap?
**Answer:**
- Threshold for resizing: `size > capacity × load_factor`
- Default: 0.75 (75%)
- Lower load factor: More memory, fewer collisions
- Higher load factor: Less memory, more collisions
```java
// Custom load factor
Map<String, Integer> map = new HashMap<>(16, 0.5f);
```

### Q31: What happens when two keys have same hashCode?
**Answer:**
- **Collision** occurs
- Both stored in same bucket
- Uses equals() to distinguish keys
- Java 8+: Converts to tree if too many collisions
```java
class Key {
    String name;
    
    @Override
    public int hashCode() {
        return 1;  // All keys have same hash - bad practice!
    }
    
    @Override
    public boolean equals(Object o) {
        return name.equals(((Key) o).name);
    }
}
```

### Q32: Why is String immutable and good for HashMap keys?
**Answer:**
- **Immutability ensures hashCode() doesn't change**
- If key changes after insertion, can't retrieve value
- String caches hashCode for performance
```java
// Bad practice - mutable key
class MutableKey {
    int value;
    public int hashCode() { return value; }
}

MutableKey key = new MutableKey();
key.value = 1;
map.put(key, "Value");
key.value = 2;  // hashCode changed!
map.get(key);   // Returns null (can't find)
```

### Q33: What is LinkedHashMap?
**Answer:**
- Maintains insertion order
- Uses doubly-linked list + hash table
- Slightly slower than HashMap
- Useful for LRU cache implementation
```java
Map<String, Integer> map = new LinkedHashMap<>();
map.put("C", 3);
map.put("A", 1);
map.put("B", 2);
// Iteration order: C, A, B
```

### Q34: What is TreeMap?
**Answer:**
- Sorted by keys (natural or custom order)
- Uses Red-Black tree
- O(log n) operations
- No null keys
- Keys must be Comparable or use Comparator
```java
Map<String, Integer> map = new TreeMap<>();
map.put("C", 3);
map.put("A", 1);
map.put("B", 2);
// Iteration order: A, B, C (sorted)
```

### Q35: HashMap vs LinkedHashMap vs TreeMap?
**Answer:**
| Feature | HashMap | LinkedHashMap | TreeMap |
|---------|---------|---------------|---------|
| Order | No | Insertion | Sorted |
| Performance | O(1) | O(1) | O(log n) |
| Null keys | 1 | 1 | 0 |
| Memory | Less | More | More |
| Use case | General | Cache | Sorted keys |

### Q36: How to iterate over Map?
**Answer:**
```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);

// Method 1: entrySet()
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}

// Method 2: keySet()
for (String key : map.keySet()) {
    System.out.println(key + " = " + map.get(key));
}

// Method 3: forEach (Java 8)
map.forEach((k, v) -> System.out.println(k + " = " + v));
```

### Q37: How to sort a HashMap?
**Answer:**
```java
Map<String, Integer> map = new HashMap<>();
map.put("C", 3);
map.put("A", 1);
map.put("B", 2);

// Sort by keys
Map<String, Integer> sortedByKey = new TreeMap<>(map);

// Sort by values
Map<String, Integer> sortedByValue = map.entrySet().stream()
    .sorted(Map.Entry.comparingByValue())
    .collect(Collectors.toMap(
        Map.Entry::getKey,
        Map.Entry::getValue,
        (e1, e2) -> e1,
        LinkedHashMap::new
    ));
```

### Q38: What is ConcurrentHashMap?
**Answer:**
- Thread-safe without locking entire map
- Uses segment-based locking (Java 7) or CAS operations (Java 8+)
- Better performance than synchronized HashMap
- No null keys or values
```java
Map<String, Integer> map = new ConcurrentHashMap<>();
map.put("A", 1);  // Thread-safe
```

### Q39: What is computeIfAbsent() and merge()?
**Answer:**
```java
Map<String, Integer> map = new HashMap<>();

// computeIfAbsent - add if key absent
map.computeIfAbsent("A", k -> 1);  // Adds A=1
map.computeIfAbsent("A", k -> 2);  // No change (A exists)

// merge - useful for aggregation
List<String> words = Arrays.asList("a", "b", "a", "c", "b", "a");
Map<String, Integer> frequency = new HashMap<>();
words.forEach(word -> frequency.merge(word, 1, Integer::sum));
// Result: {a=3, b=2, c=1}
```

### Q40: How to merge two Maps?
**Answer:**
```java
Map<String, Integer> map1 = new HashMap<>();
map1.put("A", 1);
map1.put("B", 2);

Map<String, Integer> map2 = new HashMap<>();
map2.put("B", 3);
map2.put("C", 4);

// Method 1: putAll() - overwrites duplicates
Map<String, Integer> merged = new HashMap<>(map1);
merged.putAll(map2);  // {A=1, B=3, C=4}

// Method 2: merge() - custom merge logic
map2.forEach((k, v) -> merged.merge(k, v, Integer::sum));
// {A=1, B=5, C=4}
```

---

## 🚦 Queue & Deque

### Q41: What is Queue interface?
**Answer:**
- FIFO (First In First Out) collection
- Used for holding elements before processing
- Main implementations: LinkedList, PriorityQueue, ArrayDeque

### Q42: What is the difference between offer() and add()?
**Answer:**
```java
Queue<String> queue = new LinkedList<>();

// add() - throws exception if fails
queue.add("A");  // IllegalStateException if capacity restricted

// offer() - returns false if fails
boolean success = queue.offer("A");  // Returns false if fails
```

### Q43: What is PriorityQueue?
**Answer:**
- Elements ordered by priority (natural or custom)
- Uses min-heap internally
- Not thread-safe
- No null elements
```java
Queue<Integer> pq = new PriorityQueue<>();
pq.offer(5);
pq.offer(1);
pq.offer(3);
pq.poll();  // Returns 1 (smallest)
```

### Q44: How to create max heap using PriorityQueue?
**Answer:**
```java
// Method 1: Reverse comparator
Queue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());

// Method 2: Custom comparator
Queue<Integer> maxHeap = new PriorityQueue<>((a, b) -> b - a);

maxHeap.offer(5);
maxHeap.offer(1);
maxHeap.offer(3);
maxHeap.poll();  // Returns 5 (largest)
```

### Q45: What is Deque interface?
**Answer:**
- Double-ended queue
- Can add/remove from both ends
- Can be used as Stack or Queue
```java
Deque<String> deque = new ArrayDeque<>();
deque.addFirst("A");
deque.addLast("B");
deque.removeFirst();
deque.removeLast();
```

---

## ⚖️ Comparator & Comparable

### Q46: What is the difference between Comparable and Comparator?
**Answer:**
| Comparable | Comparator |
|------------|------------|
| Natural ordering | Custom ordering |
| compareTo() method | compare() method |
| Inside class | Outside class |
| Single sorting | Multiple sorting |

```java
// Comparable - natural ordering (inside class)
class Student implements Comparable<Student> {
    int age;
    public int compareTo(Student s) {
        return this.age - s.age;
    }
}

// Comparator - custom ordering (outside class)
Comparator<Student> nameComparator = (s1, s2) -> s1.name.compareTo(s2.name);
Collections.sort(students, nameComparator);
```

### Q47: How to sort in descending order?
**Answer:**
```java
List<Integer> list = Arrays.asList(5, 2, 8, 1, 9);

// Method 1: Comparator.reverseOrder()
Collections.sort(list, Collections.reverseOrder());

// Method 2: Lambda
list.sort((a, b) -> b - a);

// Method 3: Comparator.reversed()
list.sort(Comparator.naturalOrder().reversed());
```

### Q48: How to sort custom objects?
**Answer:**
```java
class Employee {
    String name;
    int salary;
}

List<Employee> employees = new ArrayList<>();

// Sort by salary
employees.sort(Comparator.comparingInt(e -> e.salary));

// Sort by name
employees.sort(Comparator.comparing(e -> e.name));

// Multiple criteria
employees.sort(Comparator.comparing((Employee e) -> e.name)
                         .thenComparingInt(e -> e.salary));
```

---

## 🔄 Iterators & Concurrent Modification

### Q49: What is fail-fast iterator?
**Answer:**
- Throws ConcurrentModificationException if collection modified during iteration
- Used by ArrayList, HashMap, HashSet
```java
List<String> list = new ArrayList<>(Arrays.asList("A", "B", "C"));
for (String s : list) {
    list.remove(s);  // ConcurrentModificationException
}
```

### Q50: What is fail-safe iterator?
**Answer:**
- Works on copy of collection
- No ConcurrentModificationException
- Used by CopyOnWriteArrayList, ConcurrentHashMap
```java
List<String> list = new CopyOnWriteArrayList<>(Arrays.asList("A", "B", "C"));
for (String s : list) {
    list.remove(s);  // No exception
}
```

### Q51: How to remove elements while iterating?
**Answer:**
```java
List<Integer> list = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));

// Method 1: Iterator.remove()
Iterator<Integer> iterator = list.iterator();
while (iterator.hasNext()) {
    if (iterator.next() % 2 == 0) {
        iterator.remove();
    }
}

// Method 2: removeIf()
list.removeIf(n -> n % 2 == 0);
```

---

## ⚡ Performance & Internal Working

### Q52: What is the time complexity of common operations?
**Answer:**
| Collection | Add | Remove | Get | Contains |
|-----------|-----|--------|-----|----------|
| ArrayList | O(1) | O(n) | O(1) | O(n) |
| LinkedList | O(1) | O(1) | O(n) | O(n) |
| HashSet | O(1) | O(1) | N/A | O(1) |
| TreeSet | O(log n) | O(log n) | N/A | O(log n) |
| HashMap | O(1) | O(1) | O(1) | O(1) |
| TreeMap | O(log n) | O(log n) | O(log n) | O(log n) |

### Q53: When does HashMap resize?
**Answer:**
- When `size > capacity × load_factor`
- Default: size > 16 × 0.75 = 12
- New capacity = old capacity × 2
- All entries are rehashed

### Q54: What is the difference between capacity and size?
**Answer:**
- **Capacity:** Total space allocated (internal array size)
- **Size:** Number of elements currently in collection
```java
ArrayList<String> list = new ArrayList<>(20);  // Capacity: 20
list.add("A");  // Size: 1, Capacity: 20
```

---

## 🔒 Thread Safety & Concurrent Collections

### Q55: How to make collections thread-safe?
**Answer:**
```java
// Method 1: Collections.synchronizedXXX()
List<String> syncList = Collections.synchronizedList(new ArrayList<>());
Set<String> syncSet = Collections.synchronizedSet(new HashSet<>());
Map<String, Integer> syncMap = Collections.synchronizedMap(new HashMap<>());

// Method 2: Concurrent collections (better)
List<String> list = new CopyOnWriteArrayList<>();
Set<String> set = new CopyOnWriteArraySet<>();
Map<String, Integer> map = new ConcurrentHashMap<>();
```

### Q56: What is ConcurrentHashMap?
**Answer:**
- Thread-safe Map without locking entire map
- Better performance than Hashtable
- No null keys or values
- Uses CAS (Compare-And-Swap) operations
```java
Map<String, Integer> map = new ConcurrentHashMap<>();
map.put("A", 1);  // Thread-safe
```

### Q57: ConcurrentHashMap vs Hashtable vs synchronized HashMap?
**Answer:**
| Feature | ConcurrentHashMap | Hashtable | Synchronized HashMap |
|---------|------------------|-----------|---------------------|
| Locking | Segment/CAS | Entire map | Entire map |
| Performance | Best | Worst | Poor |
| Null | No | No | Yes |
| Modern | Yes | No (legacy) | No |

---

## 💻 Coding Problems

### Q58: Find first non-repeating character
**Answer:**
```java
String str = "aabbcde";
Map<Character, Integer> map = new LinkedHashMap<>();
for (char c : str.toCharArray()) {
    map.put(c, map.getOrDefault(c, 0) + 1);
}
char result = map.entrySet().stream()
    .filter(e -> e.getValue() == 1)
    .map(Map.Entry::getKey)
    .findFirst()
    .orElse(null);
// Result: 'c'
```

### Q59: Group anagrams together
**Answer:**
```java
List<String> words = Arrays.asList("eat", "tea", "tan", "ate", "nat", "bat");
Map<String, List<String>> groups = words.stream()
    .collect(Collectors.groupingBy(word -> {
        char[] chars = word.toCharArray();
        Arrays.sort(chars);
        return new String(chars);
    }));
// Result: {aet=[eat, tea, ate], ant=[tan, nat], abt=[bat]}
```

### Q60: Find top K frequent elements
**Answer:**
```java
int[] nums = {1, 1, 1, 2, 2, 3};
int k = 2;

Map<Integer, Long> frequency = Arrays.stream(nums)
    .boxed()
    .collect(Collectors.groupingBy(n -> n, Collectors.counting()));

List<Integer> topK = frequency.entrySet().stream()
    .sorted(Map.Entry.<Integer, Long>comparingByValue().reversed())
    .limit(k)
    .map(Map.Entry::getKey)
    .collect(Collectors.toList());
// Result: [1, 2]
```

### Q61: Check if two strings are anagrams
**Answer:**
```java
String s1 = "listen";
String s2 = "silent";

// Method 1: Sort and compare
boolean isAnagram = Arrays.equals(
    s1.chars().sorted().toArray(),
    s2.chars().sorted().toArray()
);

// Method 2: Frequency map
Map<Character, Integer> map1 = new HashMap<>();
for (char c : s1.toCharArray()) {
    map1.put(c, map1.getOrDefault(c, 0) + 1);
}
Map<Character, Integer> map2 = new HashMap<>();
for (char c : s2.toCharArray()) {
    map2.put(c, map2.getOrDefault(c, 0) + 1);
}
boolean isAnagram = map1.equals(map2);
```

### Q62: Find intersection of two arrays
**Answer:**
```java
int[] nums1 = {1, 2, 2, 1};
int[] nums2 = {2, 2};

Set<Integer> set1 = Arrays.stream(nums1).boxed().collect(Collectors.toSet());
Set<Integer> result = Arrays.stream(nums2)
    .boxed()
    .filter(set1::contains)
    .collect(Collectors.toSet());
// Result: [2]
```

### Q63: Implement LRU Cache
**Answer:**
```java
class LRUCache extends LinkedHashMap<Integer, Integer> {
    private int capacity;
    
    public LRUCache(int capacity) {
        super(capacity, 0.75f, true);  // accessOrder = true
        this.capacity = capacity;
    }
    
    @Override
    protected boolean removeEldestEntry(Map.Entry<Integer, Integer> eldest) {
        return size() > capacity;
    }
}
```

### Q64: Find all pairs with given sum
**Answer:**
```java
int[] nums = {1, 2, 3, 4, 5};
int target = 6;

Set<Integer> seen = new HashSet<>();
List<int[]> pairs = new ArrayList<>();

for (int num : nums) {
    int complement = target - num;
    if (seen.contains(complement)) {
        pairs.add(new int[]{complement, num});
    }
    seen.add(num);
}
// Result: [[1,5], [2,4]]
```

### Q65: Remove duplicates maintaining order
**Answer:**
```java
List<Integer> list = Arrays.asList(1, 2, 2, 3, 3, 4, 1);
List<Integer> unique = new ArrayList<>(new LinkedHashSet<>(list));
// Result: [1, 2, 3, 4]
```

---

## 🎓 Key Takeaways

### When to Use Which Collection?

1. **Need fast access by index?** → ArrayList
2. **Frequent add/remove at ends?** → LinkedList or ArrayDeque
3. **Need unique elements?** → HashSet
4. **Need unique + sorted?** → TreeSet
5. **Need unique + insertion order?** → LinkedHashSet
6. **Need key-value pairs?** → HashMap
7. **Need sorted keys?** → TreeMap
8. **Need insertion order in map?** → LinkedHashMap
9. **Need priority-based processing?** → PriorityQueue
10. **Need thread-safety?** → ConcurrentHashMap, CopyOnWriteArrayList

### Common Interview Patterns

1. **Frequency counting** → HashMap
2. **Finding duplicates** → HashSet
3. **Maintaining order** → LinkedHashMap/LinkedHashSet
4. **Sorting** → TreeMap/TreeSet or Collections.sort()
5. **Top K elements** → PriorityQueue
6. **LRU Cache** → LinkedHashMap
7. **Graph adjacency** → Map<Node, List<Node>>
8. **Grouping** → Map<Key, List<Value>>

---

**Good luck with your interview! 🚀**