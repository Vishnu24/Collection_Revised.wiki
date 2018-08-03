
## Load Factor and Initial Capacity 
Here I am explaining about load factor and initial capacity in set and map collections.

### Load Factor
hen the total number of items in hashmap goes on increasing keeping the default initial capacity of hashmap 16, At one point of time, hashmap performance will start degrading and need to increase buckets for improving performance.
Load Factor is a measure, which decides when exactly to increase the hashmap capacity(buckets) to maintain get and put operation complexity of O(1). 
> **Default load factor of Hashmap is 0.75f (i.e 75% of current map size).**
> **Default capacity of Hashmap is 2^4 = 16 buckets.**

Key Points
* Let say we have well implemented hashcode() method, which make sure that key-value pair will be well distributed across 16 buckets equally.
* So, If there are 16 items in hashmap, then good hashcode method will distribute 1 item in each bucket. Searching for any item in this case will take only 1 look up.
* Now, If there are 32 items in hashmap, then good hashcode method will distribute 2 item in each bucket. Searching for any item in this case will take maximum 2 look up, ans so on...

So If the amount of item keeps on increasing and the number of buckets are fixed(16) then at one time, performance of hashmap will start degrading due to large number of items in each bucket. 

**So what is the solution for this????** 
* Initially we was doing good, when bucket size was more(16) and total items was less. When total items keep growing, at one point, our performance start degrading due to much items present in each bucket. So what do you think problem is???

* Problem is, keeping bucket size fixed(16), we kept on increasing the total number of items in map and that disturbed time complexity.

* If we increase the total number of buckets, when total items in each bucket starts increasing, then we will be able to keep constant number of items in each bucket and maintain the time complexity of O(1) for get and put operation. 

* The decision of "When to increase the number of buckets" is decided by Load Factor. 

* Load Factor is a measure which decides when exactly to increase the hashmap capacity or you can say bucket capacity, so that get and put operation can still have O(1) complexity. 

So initial size of hashmap increased by formula
`**initial capacity of hashmap * Load factor of hashmap =  16 * 0.75 = 12.**` 
This represents that uptil 12th key-value pair hashmap will keep its size to 16 and as soon as 13th item(key-value pair) will come into the Hashmap,  it will increase its size from default 2^4 = 16 buckets to 2^5 = 32 buckets.

### Rehasing
Rehashing is the process of re-calculating the hashcode of already stored entries (Key-Value pairs), to move them to another bigger size hashmap when Load factor threshold is reached.
Why Rehashing is required? 

So for each existing key-value pairs, hashcode is calculated again with increased hashmap capacity as a parameter, which results in either placing the item in same bucket or in different bucket. 
Rehashing is done to distribute items across the new length hashmap, so that get and put operation time complexity remains O(1).

**Correlation between performance , hash collision & loading factor ?**
`Lower load factor = more free buckets = less chances of collision = high performance = high space requirement.`
References
* http://javabypatel.blogspot.com/2015/10/what-is-load-factor-and-rehashing-in-hashmap.html