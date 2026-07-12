## Rate Limiter

A **Rate Limiter** controls how many requests a user/client can make in a specific time period.

### Example

- Allow **100 requests per minute** per user.
- If user sends **101st request**, server returns **429 Too Many Requests**.

### Why use it?

- Prevent API abuse.
- Protect servers from overload.
- Stop brute-force attacks.
- Ensure fair usage for all users.

### Simple Diagram

```text
Client Requests
      │
      ▼
+---------------+
| Rate Limiter  |
+---------------+
   │         │
 Allowed   Blocked
   │         │
   ▼         ▼
Server     429 Error
```

## Types of Rate Limiting Algorithms

![alt text](image.png)

### 1. Fixed Window Counter

- Count requests in fixed time windows.
- Example: 100 requests per minute.
- Easy to implement.
- Problem: user can burst at window boundaries.

```text
00:00 - 00:59 -> 100 requests ✅
01:00 - 01:59 -> 100 requests ✅
```

---

### 2. Sliding Window Log

- Store timestamp of every request.
- Remove old timestamps outside the window.
- More accurate.
- Uses more memory.

---

### 3. Sliding Window Counter

- Combination of Fixed Window + Sliding Window Log.
- More accurate than fixed window.
- Uses less memory than log method.

---

### 4. Token Bucket ⭐ (Most Popular)

- Bucket contains tokens.
- Each request consumes one token.
- Tokens refill over time.

```text
Bucket: [🪙🪙🪙🪙🪙]

Request -> remove 1 token
No token -> reject request
```

**Best for:** APIs that allow short bursts.

---

### 5. Leaky Bucket

- Requests enter bucket.
- Requests leave at constant speed.

```text
Requests ---> [Bucket] ---> Server
                 |
              Constant Rate
```

**Best for:** Smooth traffic flow.

---

## Interview Answer

| Algorithm       | Burst Traffic | Memory Usage |
| --------------- | ------------- | ------------ |
| Fixed Window    | ❌            | Low          |
| Sliding Log     | ✅            | High         |
| Sliding Counter | ✅            | Medium       |
| Token Bucket    | ✅            | Low          |
| Leaky Bucket    | ❌            | Low          |

### Most commonly used:

- **Token Bucket**
- **Sliding Window Counter**
