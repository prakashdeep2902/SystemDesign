![alt text](image-7.png)

# Queues in System Design

A **Queue** is a temporary storage where one service puts work and another service processes it later.

Think of it like:

```text
Customer places order
        ↓
Order goes into queue
        ↓
Worker picks order and processes it
```

---

## Basic Components

### 1. Producer

Sends messages to queue.

Example:

- API Server
- Payment Service
- Order Service

```text
Producer → Queue
```

---

### 2. Queue

Stores messages temporarily.

```text
[Msg1] [Msg2] [Msg3]
```

Usually works as:

```text
FIFO (First In First Out)
```

---

### 3. Consumer

Reads messages and processes them.

```text
Queue → Consumer
```

Examples:

- Email Service
- Notification Service
- Invoice Generator

---

# High Level Diagram

```text
User Request
     |
     v
API Server (Producer)
     |
     v
+-------------+
|    Queue    |
+-------------+
     |
     v
Worker Service (Consumer)
     |
     v
Email Sent
```

---

# Why use Queues?

## 1. Async Processing

Without Queue:

```text
User
 ↓
API
 ↓
Send Email
 ↓
Generate PDF
 ↓
Send SMS
```

Response takes **5-10 seconds** ❌

---

With Queue:

```text
User
 ↓
API
 ↓
Queue
 ↓
Return Success Immediately ✅
```

Background workers process tasks later.

---

## 2. Handle Traffic Spikes

Example:

```text
Flash Sale:
100 requests/sec normally
100,000 requests/sec during sale
```

Queue stores extra requests.

Workers process them gradually.

---

## 3. Decoupling Services

Without Queue:

```text
Order Service
    ↓
Email Service
```

If Email Service crashes:

```text
Order Creation fails ❌
```

With Queue:

```text
Order Service
    ↓
Queue
    ↓
Email Service
```

Order succeeds even if email service is down.

---

# Example: Food Delivery App

Customer places order:

```text
Order Service
    ↓
Queue
```

Multiple consumers process tasks:

```text
Queue
 ├── Payment Worker
 ├── Notification Worker
 ├── Invoice Worker
 └── Analytics Worker
```

---

# Delivery Guarantees

## At Most Once

- Message processed once or lost.
- No duplicates.

## At Least Once ⭐

- Message never lost.
- Duplicate processing possible.

Most systems use this.

---

## Exactly Once

- Processed only once.
- Very expensive and difficult.

Used in:

- Banking
- Payments

---

# Dead Letter Queue (DLQ)

Failed messages go here.

```text
Queue
  ↓
Retry 3 times
  ↓
Still failed
  ↓
DLQ
```

Example:

- Invalid email address
- Payment timeout

---

# Popular Queue Systems

- Apache Kafka
- RabbitMQ
- Amazon SQS
- Google Cloud Pub/Sub

---

# Queue vs Pub/Sub

## Queue

One consumer receives the message.

```text
Producer
   ↓
 Queue
   ↓
Consumer A
```

---

## Pub/Sub

Multiple consumers receive the same message.

```text
Producer
   ↓
 Topic
 ├── Email Service
 ├── Analytics Service
 └── Notification Service
```

---

# Interview Answer

> A Queue is an asynchronous communication mechanism used to decouple services, absorb traffic spikes, and process background jobs reliably.

---

# One-line Memory Trick

```text
Restaurant Order Counter
        =
Queue
```

You place an order, take a token, and wait.

Kitchen workers process orders one by one in the background.

# Push vs Pull Mechanism

## 1. Push-Based Mechanism

In **Push**, the producer sends data directly to consumers whenever new data arrives.

### Diagram

```text
Producer
   |
   | Push Data
   v
Consumer
```

### Example

- Push Notifications
- WebSocket updates
- Kafka Consumer Groups (broker pushes available data notifications)
- WhatsApp message delivery

Example:

```text
New Message Arrives
       ↓
Server immediately sends it to your phone
```

✅ Low latency
✅ Real-time updates
❌ Consumer can get overwhelmed if data comes too fast.

---

## 2. Pull-Based Mechanism

In **Pull**, the consumer asks for data periodically.

### Diagram

```text
Consumer
   |
   | Request Data
   v
Producer / Queue
   |
   | Return Data
   v
Consumer
```

### Example

- Email refresh
- Database polling
- Queue workers polling messages
- Kafka consumers fetching records

Example:

```text
Worker: "Do you have messages?"
Queue:  "Yes, here are 10 messages."
```

✅ Consumer controls speed
✅ Better backpressure handling
❌ Higher latency because of polling.

---

## Queue Example

### Push Queue

```text
Producer
   ↓
Queue
   ↓ Push
Worker
```

Queue sends messages automatically.

---

### Pull Queue

```text
Producer
   ↓
Queue
   ↑
Worker asks every second:
"Any messages?"
```

Worker fetches messages when ready.

---

## Comparison

| Feature                   | Push      | Pull     |
| ------------------------- | --------- | -------- |
| Who starts communication? | Producer  | Consumer |
| Latency                   | Low       | Higher   |
| Consumer controls speed   | No        | Yes      |
| Real-time updates         | Excellent | Good     |
| Backpressure handling     | Harder    | Easier   |

---

## Real Systems

### Push

- WebSockets
- Push Notifications
- Live Chat Apps

### Pull

- Queue Workers
- Kafka Consumers
- Cron Jobs

---

## Interview One-Liner

> **Push:** Producer sends data to consumers automatically.
> **Pull:** Consumers request data when they are ready to process it.
