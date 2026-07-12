# Consistent Hashing

Consistent Hashing is a technique used to distribute data across multiple servers so that when a server is added or removed, **only a small amount of data moves**.

## Problem with Normal Hashing

```text
hash(userId) % number_of_servers

4 Servers:
hash(101) % 4 = Server 1
```

If a new server is added:

```text
5 Servers:
hash(101) % 5 = Server 4 ❌
```

👉 Almost all data needs to be moved.

---

## Consistent Hashing Solution

Servers and data are placed on a **hash ring**.

```text
             User-1
               |
               v
        +---------------+
        |               |
 Server A           Server B
    |                   |
    |                   |
 Server D ----------- Server C
```

Rule:

- Move clockwise on the ring.
- Data is stored in the first server encountered.

---

## Example

### Initial Ring

```text
        User1
          |
          v
    [Server A]

                 [Server B]


    [Server D]       [Server C]
```

Assignments:

- User1 → Server A
- User2 → Server B
- User3 → Server C
- User4 → Server D

---

### Add New Server E

```text
        User1
          |
          v
    [Server A]

         [Server E]

                 [Server B]


    [Server D]       [Server C]
```

Only data between **Server A → Server E** moves to Server E.

✅ Other data stays on the same servers.

---

## Why use it?

- Reduces data movement.
- Easy horizontal scaling.
- Better load balancing.
- High availability.

---

## Where is it used?

- Caching systems like Redis clusters
- Distributed databases like Apache Cassandra
- Distributed caches like Memcached

## Interview One-Liner

> "Consistent Hashing minimizes key redistribution when servers are added or removed from the cluster."

# Virtual Nodes (VNodes) in Consistent Hashing

**Virtual Nodes** are multiple positions of the same physical server on the hash ring.

Instead of:

```text
Server A
Server B
Server C
```

We create:

```text
A1, A2, A3
B1, B2, B3
C1, C2, C3
```

---

## Why do we need Virtual Nodes?

### Problem without Virtual Nodes

```text
Hash Ring

A ------------------- B

      C
```

- Server A gets **50%** data 😓
- Server B gets **30%**
- Server C gets **20%**

❌ Uneven load distribution.

---

### Solution with Virtual Nodes

```text
Hash Ring

A1 --- B1 --- C1 --- A2 --- C2 --- B2 --- A3 --- C3 --- B3
```

Now data is distributed more evenly:

✅ Server A ≈ 33%
✅ Server B ≈ 33%
✅ Server C ≈ 33%

---

## Example

### Physical Servers

```text
Server A
Server B
Server C
```

### Virtual Nodes Created

```text
A1 A2 A3
B1 B2 B3
C1 C2 C3
```

If key `User123` hashes near `B2`:

```text
User123 ---> B2 ---> Physical Server B
```

Although data lands on **B2**, it is actually stored on **Server B**.

---

## When a new server D is added

Without VNodes:

```text
Server D may get only 10% data.
```

With VNodes:

```text
D1 D2 D3
```

Data moves from multiple servers:

```text
A2 -> D1
B3 -> D2
C1 -> D3
```

✅ Load is balanced across the cluster.

---

## Simple Diagram

```text
          A1
      /         \
    B1           C1
   /               \
 A2                 B2
 |                   |
 C2                 A3
   \               /
     B3 ------- C3
```

---

## Interview Answer

> "Virtual Nodes are multiple logical representations of a physical server on the consistent hash ring used to achieve better load balancing and reduce hotspots."

![alt text](image-1.png)
