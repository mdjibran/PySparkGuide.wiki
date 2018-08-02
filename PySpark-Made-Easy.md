# Index
Transformations
   * map()
   * filter()
   * flatMap()
   * intersection()
   * distinct()
   * groupByKey()
   * reduceByKey()
   * aggregateByKey()
   * sortByKey()
   * join()
   * cogroup()
   * cartesian()
   * pipe()
   * coalesce()
   * repartition()
   * repartitionAndSortWithinPartitions()
   * mapPartitions()
   * mapPartitionsWithIndex()
   * sample()
   * union()

Actions
   * reduce()
   * count()
   * first()
   * take()
   * takeSample()
   * takeOrdered()
   * saveAsTextFile()
   * saveAsSequenceFile()
   * saveAsObjectFile()
   * countByKey()
   * foreach()
   * collect()


***
# Content
## Transformations
### 1. map()

**Purpose:**

**Syntax:** 

**Input/Output:** 

**USE when:** 

**NOT to USE when:**

**Example:**
```python
text = sc.textFile('/data/sample.csv')
text.first()
```

### 2. filter()

**Purpose:** To obtain a subset of records from a RDD

**Syntax:** 
` RDD.filter(lambda i: condition) `
` RDD.filter(func) `

**Input/Output:** Condition or function/RDD

**USE when:** A large dataset is to be filtered into smaller chunks based on certain criteria

**NOT to USE when:**

**Example:**
```python
# 1
nums = sc.parallelize([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
RDD = nums.filter(lambda x: x % 2 == 0)
RDD.take(2)

# 2
def Func(x):
  if x%2 == 0:
    return true
  else
    return false

nums = sc.parallelize([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
RDD = nums.filter(Func)
RDD.take(2)
```

## Actions
### 1. reduce()

**Purpose:**

**Syntax:** 

**Input/Output:** 

**USE when:** 

**NOT to USE when:**

**Example:**
```python
text = sc.textFile('/data/sample.csv')
text.first()
```

### 2. count()

**Purpose:** To get the total number of elements in RDD

**Syntax:** `RDD.count()`

**Input/Output:** -/int

**USE when:** Need to get total elements

**NOT to USE when:** 

**Example:**
```python
text = sc.textFile('/data/sample.csv')
text.count()
```

### 3. first()

**Purpose:** To get first element of the RDD

**Syntax:** `RDD.first()`

**Input/Output:** -/RDD[0]

**USE when:** Get only one element from RDD

**NOT to USE when:**

**Example:**
```python
text = sc.textFile('/data/sample.csv')
text.first()
```

### 4. take()

**Purpose:** Returns n records from RDD

**Syntax:** `RDD.take(n)`,  where n is the number of records

**Input/Output:** int/int

**USE when:** 
  * Dataset is large
  * Only a fraction of data is required

**NOT to USE when:**

**Example:**
```python
text = sc.textFile('/data/sample.csv')
for i in text.take(10): print i
```