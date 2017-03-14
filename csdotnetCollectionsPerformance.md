# .NET collections performance

| Collection | Ordering | Contiguous Storage? | Direct Access? | Lookup Efficiency  | Manipulate Efficiency | Based On | Notes |
|------------------|------------------------------------------------|---------------------|----------------|-------------------------|-----------------------|-------------|---------------------------------------------------------------------------------------|
| Dictionary | Unordered | Yes | Via Key | Key: O(1) | O(1) | hash table | high perf; Fastest; GetHashCode Equals, IEqualityComparer; O(1); unordered |
| SortedDictionary | Sorted | No | Via Key | Key: O(log n) | O(log n) | BST | Compromise; perf vs order; log; TKey comparable |
| SortedList | Sorted | Yes | Via Key | Key: O(log n) | O(n) | array | sorted array; ins + del linear; use on rare Ins Del |
| List | User has precise control over element ordering | Yes | Via Index | Index: O(1) Value: O(n) | O(n) | DA | capacity; direct access, no sort; INS DEL,middle expensive; ins del end ct.; vs array |
| LinkedList | User has precise control over element ordering | No | No | Value: O(n) | O(1) | 2lcl | middle ops & no direct access; double lnkd; use; refsrc |
| HashSet | Unordered | Yes | Via Key | Key: O(1) | O(1) | Hash table? | unique items; use; merge key value Dict; getHashCode; slots + buckets, refsrc |
| SortedSet | Sorted | No | Via Key | Key: O(log n) | O(log n) | BT | SortedSet / HashSet similar SortedDict/Dict; Unique sorted collection; T comp |
| Stack | LIFO | Yes | Only Top | Top: O(1) | O(1)* | array | LIFO; undo |
| Queue | FIFO | Yes | Only Front | Front: O(1) | O(1) | Array? | FIFO; waiting line |

> From <http://geekswithblogs.net/BlackRabbitCoder/archive/2011/06/16/c.net-fundamentals-choosing-the-right-collection-class.aspx>

1) {@ Dictionary<TKey, TValue> } Best for **high performance lookups**.
2) {@ Dictionary<TKey, TValue> } **Fastest** class for _associative lookups/inserts/deletes_ because it uses a hash table under the covers
3) {@ Dictionary<TKey, TValue> } Because the keys are hashed, the key type _should correctly implement_ `GetHashCode()` and `Equals()` appropriately or you should provide an external `IEqualityComparer` to the dictionary on construction
4) {@ Dictionary<TKey, TValue> } The insert/delete/lookup time of items in the dictionary is **amortized constant time** - O(1) - which means no matter how big the dictionary gets, the time it takes to find something remains relatively constant. 
5) {@ Dictionary<TKey, TValue> } The _only downside_ is that the dictionary, by nature of using a hash table, is **unordered**, so you cannot easily traverse the items in a Dictionary in order.
6) {@ SortedDictionary<TKey,TValue>} **keeps items in order by the key**,  `TKey` _must implement_ `IComparable<TKey>`
7) {@ SortedDictionary<TKey,TValue>} trades lookup time for order
8) {@ SortedDictionary<TKey,TValue>} insert, delete, lookup is _logarithmic_
9) {@ SortedDictionary<TKey,TValue>} use it when perf is not main issue, and must maintain key ordering
10) {@ SortedDictionary<TKey,TValue>} Compromise of Dictionary speed and ordering, uses BST, **binary search tree**.
11) {@ SortedDictionary<TKey,TValue>} `TreeSet` <http://referencesource.microsoft.com/#System/compmod/system/collections/generic/sorteddictionary.cs,1a01ea5555bded49>. `TreeSet` extends a `SortedSet`. Reference to parent node. Node is red black.
12) {@ SortedList<TKey,TValue>} Very similar to SortedDictionary, except tree is implemented in an array, so has faster lookup on preloaded data, but slower loads.
13) {@ SortedList<TKey,TValue>} insertions and deletions are linear - O(n) - because deleting or adding an item may involve shifting all items up or down in the list.
14) {@ List<T>} Vector, dynamic array
15) {@ SortedList<TKey,TValue>} use when insertions and deletions are rare
16) {@ List<T>} Essentially it is an contiguous array of items that grow once its current capacity is exceeded
17) {@ List<T>} Best for smaller lists where direct access required and no sorting.
18) {@List<T>} inserting and removing in the beginning or middle of the List<T> are very costly because you must shift all the items up or down as you delete or insert respectively
19) adding and removing at the end of a List<T> is an amortized constant operation - O(1)
20) {@List<T>} prefer array only when you know size fixed
21) {@ LinkedList<T>} Best for lists where inserting/deleting in middle is common and no direct access required.
22) {@ LinkedList<T>} basic implementation of a doubly-linked circular list.
23) {@ LinkedList<T>} use when a lot of adding and removing (over list), no indexer 
24) http://referencesource.microsoft.com/#System/compmod/system/collections/generic/linkedlist.cs,df5a6c7b6b60da4f
25) {@ HashSet<T>} unordered collection of unique items, no duplicates
26) {@ HashSet<T>} useful for super-quick lookups where order is not important
27) {@ HashSet<T>} Unique unordered collection, like a Dictionary except key and value are same object.
28) {@ HashSet<T>}  the type T should have a valid implementation of GetHashCode() and Equals(), or you should provide an appropriate IEqualityComparer<T> to the HashSet<T> on construction.
29) {@ SortedSet<T>} is to HashSet<T> what the SortedDictionary<TKey,TValue> is to Dictionary<TKey,TValue>.
30) {@ SortedSet<T>} Unique sorted collection, like SortedDictionary except key and value are same object.
31) {@ SortedSet<T>} type T must implement IComparable<T> or you need to supply an external IComparer<T>.
32) {@ HashSet} http://referencesource.microsoft.com/#System.Core/System/Collections/Generic/HashSet.cs,d0822f25708256c5
33) Essentially same as List<T> except only process as LIFO
34) Essentially same as List<T> except only process as FIFO
35) {@ Stack<T>} http://referencesource.microsoft.com/#System/compmod/system/collections/generic/stack.cs,c5371bef044c6ab6
{@ LinkedList<T>} is a general-purpose linked list. It supports enumerators and implements the ICollection interface, consistent with other collection classes in the .NET Framework. LinkedList<T> provides separate nodes of type LinkedListNode<T>, so insertion and removal are O(1) operations. You can remove nodes and reinsert them, either in the same list or in another list, which results in no additional objects allocated on the heap. Because the list also maintains an internal count, getting the Count property is an O(1) operation. Each node in a LinkedList<T> object is of the type LinkedListNode<T>. Because the LinkedList<T> is doubly linked, each node points forward to the Next node and backward to the Previous node. Lists that contain reference types perform better when a node and its value are created at the same time. LinkedList<T> accepts null as a valid Value property for reference types and allows duplicate values. If the LinkedList<T> is empty, the First and Last properties contain null. The LinkedList<T> class does not support chaining, splitting, cycles, or other features that can leave the list in an inconsistent state. The list remains consistent on a single thread. The only multithreaded scenario supported by LinkedList<T> is multithreaded read operations. 