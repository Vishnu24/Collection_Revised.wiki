# LinkedHashMap

LinkedHashMap is the Hashtable (synchronized HashMap) and linkedlist implementation of the Map interface , with predictable iteration order.

Interviewer :Why do we need LinkedHashMap when we already had TreeMap and HashMap ?

TreeMap and HashMap classes were added in java 1.2 , while LinkedHashMap was added to jdk in java version 1.4  .
HashMap provides constant time performance for basic operations like (add, remove and contains) method but elements are unordered.  In TreeMap elements are naturally sorted but there is increased cost associated with it. Performance of the basic operations (get, remove or put)  in TreeMap is slower in comparison i.e log(n) time.
So, LinkedHashMap addition removes the chaotic ordering provided by HashMap, without incurring the increased cost associated with TreeMap. 

How LinkedHashMap insertion order is maintained ?

The order is maintained based on the keys were inserted into the map .

What happens if we insert a key which is already present in the LinkedHashMap ? Does the order change ?

Insertion order of the LinkedHashMap does not get affected if a key is re-inserted into the LinkedHashMap object.
It first checks containsKey() method  before invoking put() method . If containsKey(K) returns true then the key is not added to the LinkedHashMap.

Interviewer : What is the time complexity of the add , remove and contains operations in LinkedHashMap ?


LinkedHashMap internal working in Java with example

Time complexity of the add, remove and contains operations is constant time i.e O(1) .

Does LinkedHashMap Iterator behaves  like fail fast iterator or fail-safe iterator ?

LinkedHashMap iterator behaves like fail-fast iterator. As expected it will  throw ConcurrentModificationException. We have already shared fail safe and fail fast iterator explanation.

Refrence
http://www.thejavageek.com/2016/06/05/working-linkedhashmap-java/