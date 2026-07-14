# Microservices vs Monolith

## 1. Monolith 🏢

A **Monolith** means the entire application is built as **one big project**.

Example:

- Login
- Payments
- Orders
- Notifications

All are inside the **same codebase** and run together.

**Real-world example:**
Think of a **single large shopping mall** where everything is inside one building.

### Diagram

```text
           Users
             |
             v
    +-------------------+
    |   Monolith App    |
    |-------------------|
    | Login Service     |
    | Order Service     |
    | Payment Service   |
    | Notification      |
    +-------------------+
```

---

## 2. Microservices 🧩

A **Microservice** architecture breaks the application into **small independent services**.

Each service:

- Has its own code.
- Can be deployed separately.
- Can be scaled separately.

**Real-world example:**
Think of a **food court**:

- Pizza shop
- Burger shop
- Coffee shop

Each shop works independently.

### Diagram

```text
               Users
                 |
                 v
          +-------------+
          | API Gateway |
          +-------------+
           /    |     \
          v     v      v
    +-------+ +------+ +---------+
    | Login | |Order | | Payment |
    +-------+ +------+ +---------+
                 |
                 v
          +--------------+
          | Notification |
          +--------------+
```

---

## Quick Comparison

| Feature    | Monolith        | Microservices             |
| ---------- | --------------- | ------------------------- |
| Codebase   | Single          | Multiple                  |
| Deployment | One deployment  | Separate deployments      |
| Scaling    | Scale whole app | Scale only needed service |
| Complexity | Simple          | More complex              |
| Best For   | Small projects  | Large applications        |

---

## When to use?

✅ **Monolith**

- Small team
- Startup
- MVP
- Simple application

✅ **Microservices**

- Large team
- Millions of users
- Different teams own different services

**Examples:**

- Monolith → Early startups and small apps.
- Microservices → Netflix, Amazon, and Uber use microservices at scale.

![alt text](image-8.png)

The **Circuit Breaker Pattern** is a design pattern used in **distributed systems and microservices** to prevent one failing service from causing failures across the entire system.

Think of it like the **electrical circuit breaker in your house**:

- If too much current flows → the breaker **trips** and stops electricity.
- After some time, it checks if the problem is fixed.
- If everything is okay → it allows electricity again.

The same idea is used in software.

---

## Example

Imagine:

```
Frontend → Payment Service → Bank API
```

If the **Bank API** becomes slow or goes down:

- Payment Service keeps sending requests.
- Requests start timing out.
- Threads get blocked.
- Eventually, the entire Payment Service can become unavailable.

The Circuit Breaker prevents this.

---

## How it works

### 1. Closed State (Normal)

Everything is working.

```
Client ---> Service B
```

Requests are sent normally.

---

### 2. Open State (Failure detected)

If many requests fail (for example, 5 failures in 30 seconds), the circuit breaker **opens**.

```
Client -X-> Service B
```

Requests are blocked immediately and a fallback response is returned.

Example fallback:

```json
{
  "message": "Payment service temporarily unavailable"
}
```

This avoids waiting for long timeouts.

---

### 3. Half-Open State (Testing recovery)

After a wait period (for example, 30 seconds), the circuit breaker allows a few requests through.

```
Client --> Service B (test request)
```

- If they succeed → circuit closes again.
- If they fail → circuit opens again.

---

## State Diagram

![Image](https://images.openai.com/static-rsc-4/2tXbe_E_0JQ0Pp2hJdDUWrbNZXdKdVPwvUIPymf5LYjl50LWUxeoOu2JXaMA9vf8QhKO2xCHoqTI99D02iiwmxlc3btl0Lu06D-knOyjBkp88lvKvY6K91U2TA7jTsx7wzVhEgJ7TQCf64cEibZTpHH3H4AymX416IFIUyeF70geCL8_wkr1Z5LirXLCfjW0?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/oYXXbqxDMRl0I7WyynmAUoqH_fSRgTUeL25Ic4Gh1628Hzq2zE86iA4GzsYZPJtmdfSGH6LoUL_9c8LLQAnJEnDAuNF_WRMJ8j8BXLgu7Mh9ebp_9bBKVIqljPA7PeuFJBwOD-hrcQlK1_8RO8g6f-qmlJI7Z0HXHBChG3E7OTLJCBks_7J5NGM5Kjv208tE?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/Cbukl-2BU13uQqij32epECVhBFeaK2xNd6O-AZNzLP3DurnFGrFzhfN5KimNm03fsGHFUxZcvBs-A08dFuCJRwuOJtj2hFZ7ICfeoyxcXs10KT1xBkYKhaSgxJooP7k3gaDp7jFjpFRSGwSaY9Rfz4LwlHBkbEpsYVyg6P7E0LUMcvjpMRpIhZcSNsCBgtCP?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/nkFZzF2tFvp2W_Ya8xSuT6SUBcBBkrYsBH9Y5ff4FAFl2awltoEiB9_LwcpIlvQtQ67SPnysJ-qdhh45APwzzfcz4fi5uVdgiqFAePL7Y3L6zif_ER74pPgFDH9QuFSq62NxBaZMMZ8UiZWgxxJd7sihdy2vsqs9Ppvhqijs0Yjf741KJBI1Vh-IsJ1rzYcl?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/93cO7exOA-7WEpaDGwnqPhlI5BNHRAZemXYJchFicrxqBrX_QDbOExw5uR-io6yCpQvQ687OZd_Qwy5jAQ8IPh_9V40sWqnWZd87bpn0bmQteixJ_rEP7_IUuZAtNfehYzH65UL7XF16tINd0rWqS3cCWNgHrDyskPih3oj9yrUwKc59Nef8bqbvtGyiawNR?purpose=fullsize)

```
         Failure Threshold Reached
Closed --------------------------> Open
  ^                                  |
  |                                  |
  | Success                          | Wait Time Passed
  |                                  v
  +----------- Half Open <-----------+
                |
                | Success
                v
              Closed
```

---

## Why use it?

### Without Circuit Breaker

```
User -> Service A -> Service B (down)
                      ↓
                  timeout
                      ↓
               threads blocked
                      ↓
               Service A crashes
```

### With Circuit Breaker

```
User -> Service A -> Circuit Breaker -> Service B
                              |
                              └── fallback response
```

Service A stays healthy even if Service B is down.

---

## Real-world examples

- Calling a payment gateway
- Calling a third-party API
- Database temporarily unavailable
- Microservice-to-microservice communication

---

## Popular libraries

### Java

- [Resilience4j](https://resilience4j.readme.io?utm_source=chatgpt.com)
- [Netflix Hystrix (maintenance mode)](https://github.com/Netflix/Hystrix?utm_source=chatgpt.com)

### Node.js

- [Opossum](https://nodeshift.dev/opossum/?utm_source=chatgpt.com)

### .NET

- [Polly](https://www.thepollyproject.org/?utm_source=chatgpt.com)

---

## Interview Definition

> **Circuit Breaker Pattern is a fault tolerance pattern that stops requests from reaching a failing service after a failure threshold is exceeded, allowing the service time to recover and preventing cascading failures in the system.**

### One-line version:

**"Circuit Breaker protects your system from repeatedly calling a failing service."**

**Event Sourcing** is a design pattern where you **store every change to data as an event**, instead of storing only the latest state.

---

## Traditional Approach

Suppose a bank account has ₹1000.

User deposits ₹500.

Database stores:

```text
Balance = ₹1500
```

The old value (`₹1000`) is lost.

---

## Event Sourcing Approach

Instead of storing only the latest balance, we store every event:

```text
AccountCreated     ₹1000
MoneyDeposited     ₹500
MoneyWithdrawn     ₹200
MoneyDeposited     ₹300
```

To calculate the current balance:

```text
1000 + 500 - 200 + 300 = ₹1600
```

The current state is **rebuilt by replaying all events**.

---

## Example

### Traditional Database

```text
Accounts Table
-------------------
AccountId | Balance
1         | 1600
```

### Event Store

```text
EventId | EventType        | Amount
------------------------------------
1       | AccountCreated   | 1000
2       | MoneyDeposited   | 500
3       | MoneyWithdrawn   | 200
4       | MoneyDeposited   | 300
```

---

## How it works

![Image](https://images.openai.com/static-rsc-4/RauAXFiNnAgtyGQI1fWpxIkZpfCJXxSuP4fq_BtnS70Piz8V_hEnLOMx0-bk123f226ydCpvUHz_nWufuW_TmP-BhLoMT15DdTxtYDSnpzUMTEAPu9I4T5E9k8Oz6Aw_aclB9EtvkyNPsJ1BiOAt-UeCWZNAZGr864b3rRzAfJrpB4dd3viNoclOYhWBqJsw?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/XjANEdRky8ulWwlAtbMO5LcHHoVAMHoOGqpSEJvLu1n42ooQXKs4JYqANf1vjuf5Lp6ZgRm0H3tqU-VTvBLa8Ll3Edi2jWLO_QWE61trp6mFk8L073iJfv0kp8rVntwHgdUnDcf_Rdw-fK-TkCSvpAPiWAC20E-jKwWXvASFQFpzcyoX5djhN3zHSHa0tQRt?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/CyBEEIRbBA3NpEGHMm4awm69lV1y7ospmjF5XcJO9GNBHV5N-yoy-BffPQVnt-nEbVoWVUlfIHo3WiWkuaTTQUGlWpC-sp922wu6UA_v_7--bZOORGnEdMq7pTApco876V_601Z_xXoIX3Mpxu3Nnmzmka1MRDXrGotFwkodIWqCtbO54PK9Nzndrd4sMnbq?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/u9cpuQpY6x8agBYxDhw7UUETkcx0rAcWjmfdF9BYPcPrKhzh5LIZ062WRmyRa8QB9y2s2bHzgFUoBcjDk4fAlWgw5XXNvsiIwmAwPqgCMOzYb9bKDPQJyLBmi0o7XEKhsXY5S_Z9hecSDS6QBS3vC-N3ETP2m9sAzWaSI4gTUatYp_xMCP_vGPDQTqae1WaG?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/cMI-YsstBmnVU86Zq06n00VMWYd9LV6NfWdZHbBNPPsCCrTzFTnW2psA_JsnfP0aHFHD-BGfE9xPgNCfcg7j01NnPI_CqRkRgkbI8RIULK_xtFCMVdP6tdE4ZMwCxOtVSJghicOAbSUEh0GsWFAp4kyaCDGkgcjhiMxnJ-nALWRn0VTLEg79MKFfTXeylebn?purpose=fullsize)

```text
User Action
    ↓
Command
    ↓
Generate Event
    ↓
Store Event in Event Store
    ↓
Update Read Model / Projection
    ↓
Return Response
```

Example:

```text
Command: DepositMoney(500)
            ↓
Event: MoneyDeposited(500)
            ↓
Saved to Event Store
            ↓
Balance Projection Updated
```

---

## Benefits

### 1. Complete Audit History

You know exactly what happened and when.

```text
10:00 Account Created
10:05 Deposit ₹500
10:10 Withdraw ₹200
```

This is very useful for:

- Banking systems
- Payment systems
- Financial applications

---

### 2. Easy Debugging

You can replay events and reproduce bugs.

```text
Replay all events from yesterday
```

---

### 3. Build Multiple Views

From the same events you can create:

- Current balance
- Monthly reports
- Transaction history
- Analytics dashboard

---

### 4. Time Travel

You can rebuild state at any point in time.

Example:

```text
What was the balance at 2 PM yesterday?
```

Replay events only up to 2 PM.

---

## Drawbacks

### 1. More Complex

Reading data becomes harder because state must be rebuilt from events.

---

### 2. Event Schema Changes

Changing event structure later can be difficult.

---

### 3. Large Event Streams

Millions of events can make rebuilding slow.

Solution:

```text
Snapshots
```

Example:

```text
Snapshot Balance = ₹10,000
+
Replay only recent events
```

---

## Event Sourcing vs Traditional Storage

| Traditional DB        | Event Sourcing            |
| --------------------- | ------------------------- |
| Stores current state  | Stores every change       |
| No history by default | Full history available    |
| Simple queries        | More complex queries      |
| Easy to implement     | More complex architecture |
| Difficult auditing    | Excellent auditing        |

---

## Event Sourcing vs CQRS

Many people confuse these.

- **Event Sourcing** → Stores data as events.
- **CQRS (Command Query Responsibility Segregation)** → Separates write operations from read operations.

They are often used together:

```text
Commands
   ↓
Event Store
   ↓
Events
   ↓
Read Database (Projection)
```

But you can use:

- CQRS without Event Sourcing
- Event Sourcing without CQRS

---

## Real-world usage

Companies and systems that commonly use Event Sourcing concepts include:

- Uber
- Stripe
- Klarna
- Trading platforms
- Banking systems
- Order management systems

---

## Interview Definition

> **Event Sourcing is a pattern where all changes to application state are stored as a sequence of immutable events, and the current state is reconstructed by replaying those events.**

### One-line version

**"Instead of storing the latest state, Event Sourcing stores the history of changes that created that state."**
