![alt text](image-4.png)

# What is a Bloom Filter?

A **Bloom Filter** is a **fast and memory-efficient data structure** used to answer one question:

> **"Is this item possibly present?"**

It gives two answers:

- ✅ **Definitely NOT present**
- 🤔 **Possibly present**

It can never say:

- ❌ "Definitely present"

---

# Real Life Example

Imagine a club with **1 million members**.

Without Bloom Filter:

```text
Check database:
SELECT * FROM users WHERE email='abc@gmail.com'
```

Database lookup happens every time ❌

---

With Bloom Filter:

```text
User Request
    ↓
Bloom Filter
    ↓
Not Present → Return immediately ✅
Possibly Present → Check DB
```

Most invalid requests never hit the database.

---

# Why was Bloom Filter created?

Suppose:

- Database has 100 million users.
- 90% of requests are for users that don't exist.

Without Bloom Filter:

```text
Request
  ↓
Database
```

Database gets overloaded.

With Bloom Filter:

```text
Request
   ↓
Bloom Filter
   ↓
Not Present ❌
```

Database is protected.

---

# How does Bloom Filter work?

Instead of storing values:

```text
["John", "Alice", "Bob"]
```

Bloom Filter stores only bits:

```text
0 0 0 0 0 0 0 0 0 0
```

---

## Add "John"

Assume we have 3 hash functions:

```text
hash1("John") = 2
hash2("John") = 5
hash3("John") = 8
```

Set those positions to 1:

```text
0 0 1 0 0 1 0 0 1 0
```

---

## Add "Alice"

```text
hash1("Alice") = 1
hash2("Alice") = 5
hash3("Alice") = 7
```

Set those bits:

```text
0 1 1 0 0 1 0 1 1 0
```

---

## Check "Bob"

```text
hash1("Bob") = 1
hash2("Bob") = 4
hash3("Bob") = 7
```

Check bits:

```text
bit[1] = 1
bit[4] = 0
bit[7] = 1
```

Since one bit is 0:

```text
Bob definitely does NOT exist.
```

No DB query needed.

---

## Check "David"

```text
hash1("David") = 1
hash2("David") = 5
hash3("David") = 7
```

Check:

```text
1 1 1
```

Bloom Filter says:

```text
Possibly present
```

Now check database.

---

# False Positive

This is the biggest concept in Bloom Filters.

## Example

Suppose:

```text
John -> bits 2,5,8
Alice -> bits 1,5,7
```

Now David hashes to:

```text
1,5,7
```

Those bits are already set by Alice.

Bloom Filter says:

```text
David exists ✅
```

But actually:

```text
David does NOT exist ❌
```

This is called a **False Positive**.

---

## Can Bloom Filter have False Negatives?

No.

If Bloom Filter says:

```text
Definitely Not Present
```

It is always correct.

---

# Where is Bloom Filter used?

## 1. Databases

Example:

- Check if key exists before hitting DB.

Used in:

- Apache Cassandra
- Apache HBase

---

## 2. Cache Systems

Example:

```text
Request Product 1001
        ↓
Bloom Filter
        ↓
Not Present
        ↓
Skip Redis + DB lookup
```

Prevents cache penetration attacks.

---

## 3. Web Crawlers

Example:

```text
Already visited google.com ?
```

Used by search engines to avoid crawling same page again.

---

## 4. URL Shorteners

Example:

```text
Does short URL abc123 exist?
```

Check Bloom Filter before database lookup.

---

## 5. Spam Detection

Example:

```text
Is this email in spam list?
```

---

# Coding Example (JavaScript)

## Simple Bloom Filter

```javascript
class BloomFilter {
  constructor(size = 100) {
    this.bits = new Array(size).fill(false);
    this.size = size;
  }

  hash1(value) {
    return value.length % this.size;
  }

  hash2(value) {
    return value.charCodeAt(0) % this.size;
  }

  add(value) {
    this.bits[this.hash1(value)] = true;
    this.bits[this.hash2(value)] = true;
  }

  contains(value) {
    return this.bits[this.hash1(value)] && this.bits[this.hash2(value)];
  }
}

const bloom = new BloomFilter();

bloom.add("john");
bloom.add("alice");

console.log(bloom.contains("john")); // true
console.log(bloom.contains("bob")); // false
```

---

## Production Example using RedisBloom

```javascript
await client.bf.add("users", "john@gmail.com");

const exists = await client.bf.exists("users", "john@gmail.com");

console.log(exists);
```

---

# Time Complexity

| Operation | Complexity |
| --------- | ---------- |
| Add       | O(k)       |
| Search    | O(k)       |
| Space     | Very Low   |

`k` = number of hash functions.

---

# Interview Answer

> Bloom Filter is a probabilistic data structure used to check whether an element is possibly present or definitely absent while using very little memory. It may return false positives but never false negatives.

---

# One-line memory trick

```text
HashMap:
100% accurate but uses more memory

Bloom Filter:
Uses less memory but may lie sometimes
```

That single sentence explains the entire idea in interviews.
