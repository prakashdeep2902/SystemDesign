![Image](https://images.openai.com/static-rsc-4/F4YMw3ZlIIyLtvA7328TtpsdlS3Pxm5a1KIBMKWi5eMlNjoOASZWw6dYxu65Gcuhfb9uTglxTkpSKBnOm2_qNPuJi_-sDbzgAVeawHUdhDwNY1zMCaljowuC3uSDmL_etoA_UanyODC2n42LYyFt6XlW0Kj0zQJkcKFBb-OTvuEkeSS9yRn_Z8In8O1qcnoe?purpose=fullsize)

## DNS Server

**Definition:**
A **DNS (Domain Name System) Server** converts a **domain name** into an **IP address**.

Think of it as the **phonebook of the internet**.

### Flow:

```
google.com
    ↓
DNS Server
    ↓
142.250.x.x (IP Address)
    ↓
Google Server
```

**Key Point:**
Humans remember **domain names** like `google.com`, but computers communicate using **IP addresses**. DNS bridges the gap between them.

![Image](https://images.openai.com/static-rsc-4/pz4ljU70yNhm6GbY_GlwYtNlK6piFHjGUAWPL1hX6Tl9DkZJlr7CQVomDCPOfUfCmUU7ithlgMzXiL5syGpRSEumTTHGMCzqZEfiN_1Eb8B8TrX6kla7qUky31RqIwNSEorNFFB90sPWJLeYOlS4iuYqrCb7-eatbstdsI3IjGYnC8fE5J6i90mZGsAqX2vI?purpose=fullsize)

## Vertical Scaling (Scale Up)

**Definition:**
Vertical Scaling means **increasing the resources of a single server**, such as adding more **CPU, RAM, or storage**.

**Example:**
Your application is running on a server with:

- **4 CPU cores**
- **8 GB RAM**

As traffic grows, you upgrade it to:

- **16 CPU cores**
- **32 GB RAM**

This is **Vertical Scaling**.

**Key Point:**

- ✅ Simple to implement.
- ❌ Has a limit because a single server cannot be upgraded forever.

## Horizontal Scaling (Scale Out)

![Image](https://images.openai.com/static-rsc-4/SxI_-EjSSbqn-f4bA7W4V635lszPeDQmzRMoNtihj-F4R5QfkvOA7IPbYUMAuysrX5pYBTnak6hjxlJBR5Qsg02BbOqDneDuBW9_HodBd5vyMr2miXdT8nn1gUmTixXqU6OHo2oY8CUTb-ndwjWA2AE11HZRUKqpltSW7sHll25o2Ek6It0y5cCowf81ZUhc?purpose=fullsize)

**Definition:**
Horizontal Scaling means **adding more servers** instead of making one server bigger.

**Example:**
Initially, your application runs on:

- Server 1 → handles all users

When traffic increases, you add more servers:

- Server 1
- Server 2
- Server 3

A **Load Balancer** distributes requests among these servers.

**Key Point:**

- ✅ Can handle very large traffic.
- ✅ No practical limit to adding more servers.
- ❌ More complex than vertical scaling because data and state must be synchronized across servers.

**Simple Formula:**

```text
Vertical Scaling   = Bigger Server
Horizontal Scaling = More Servers
```

## Load Balancer

![Image](https://images.openai.com/static-rsc-4/qyCW3dz99uNtCr8wS0Utwsb1jsRBmITBvEzBCkkRBLCVKOI8i7R4xWlfnjpv9RsiaT8LOcidxqyYMNyAkNYwvWFYBbiiSs-sbbvYM8scosWrlIN4SYJp9tsScEF-eYbX2Q8hkMk7WvbB3tB0d1PjzwKCDIH2MJV5bKTEMYdwWypfYzFVyVJrmAyhIKy5tBJM?purpose=fullsize)

**Definition:**
A **Load Balancer** is a component that **distributes incoming user requests across multiple servers** so that no single server gets overloaded.

**Example:**
If **3,000 users** visit a website at the same time:

- User requests are sent to the **Load Balancer**.
- The Load Balancer sends some requests to **Server 1**, some to **Server 2**, and some to **Server 3**.

```text
Users → Load Balancer → Server 1
                      → Server 2
                      → Server 3
```

**Key Point:**
✅ Improves **performance**, **scalability**, and **availability** of the system.

## API Gateway

![Image](https://images.openai.com/static-rsc-4/wdZqfqg6HoyjctyfI4BFnM-D0kVLHUgC6O-ApPy3YPZnFi_6DHt7riGOoCjBIcgBcN4aNcx_NR8CGH3eDTPKXZMZpKp3f693v4lfScyOd9jCuMUAyM0mEzveq0wPp1afZjNrerFWmmsYr-guIwA3N0sn5uWaqDsrH5r33SMAEtMqXN-vbrAifZjrA5lsjSI4?purpose=fullsize)

**Definition:**
An **API Gateway** is a **single entry point** for all client requests in a microservices architecture.

It receives requests from clients and forwards them to the correct service.

**Example:**

```text
Mobile App / Web App
          ↓
      API Gateway
      ↙    ↓    ↘
 User   Order   Payment
Service Service Service
```

If a user requests `/orders`, the API Gateway sends the request to the **Order Service**.

**Key Point:**

- **Load Balancer** → distributes traffic among **same type of servers**.
- **API Gateway** → routes requests to **different services** and can also handle authentication, rate limiting, and logging.

## EC2 Machine

![Image](https://images.openai.com/static-rsc-4/MGEL0qS1sCcwtm0Fg0mJFp_25UTdWovxl_NPi7pahwYvFK_ckakI40H04GzMIyHDg2atmNeOuZXlKAGFXsobObEsgFkCgbHfN7eylMQ9XLil6lua6oSkwbSZwvjZiJSIa4jCiJzv2uLkjHMeoHv_JfePXraqiP89xY-LFdoyuZALQzp5o4YrLPfeGP8xqYhQ?purpose=fullsize)

**Definition:**
An **EC2 (Elastic Compute Cloud) instance** is a **virtual server in the cloud** provided by [Amazon Web Services (AWS)](https://aws.amazon.com?utm_source=chatgpt.com).

You can install your application on it and run it just like a normal computer or server.

**Example:**

Instead of buying a physical server:

```text
Your Laptop
    ↓ Deploy Code
EC2 Instance (Cloud Server)
    ↓
Users access your application
```

For example, you deploy your **Node.js application** on an EC2 machine, and users access it through the internet.

**Key Point:**

- **EC2 = Virtual Machine (VM) in the cloud**
- You can choose its **CPU, RAM, Storage, and OS** (Linux or Windows).
- In interviews, you can simply say:

> **"EC2 is a virtual server provided by AWS to run applications in the cloud."**

## Queue System in Microservices

![Image](https://images.openai.com/static-rsc-4/8oGhIWpkAS1JUmoFwc-EoA2WSSOzoATWbIDifYjA-9GdTy4B9fEkqvHLo-MZAIVvjbxLhkaZWg75rnnjqoBn7TLW1izo-_wO9m5G_KlA9W1scVJlFVRrrIRBwZBaA_OO2XIw3BWG63wqcCRpo0aYIfu-T0QNYtido0u5jB9rbRlwtK848QVO9A0fBmN6RWo-?purpose=fullsize)

**Definition:**
A **Queue** allows one microservice to send messages to another **asynchronously** without waiting for an immediate response.

### Example:

Suppose you have:

1. **Order Service**
2. **Email Service**

When a user places an order:

```text
User
  ↓
Order Service
  ↓
Message Queue
  ↓
Email Service
```

- **Order Service** creates the order.
- It sends a message like **"Send order confirmation email to user"** to the queue.
- **Email Service** reads the message from the queue and sends the email.

The **Order Service does not wait** for the email to be sent.

### Why use a Queue?

✅ Services become independent (loosely coupled).
✅ Handles traffic spikes better.
✅ If Email Service is down, messages stay in the queue and are processed later.

### Popular Queue Tools:

- [RabbitMQ](https://www.rabbitmq.com?utm_source=chatgpt.com)
- [Apache Kafka](https://kafka.apache.org?utm_source=chatgpt.com)
- [Amazon SQS](https://aws.amazon.com/sqs/?utm_source=chatgpt.com)

**Interview Definition:**

> A queue enables asynchronous communication between microservices by storing messages until the receiving service processes them.

## Pub/Sub (Publish-Subscribe) Model

![Image](https://images.openai.com/static-rsc-4/J6Ss7oU8jVTsMKfKFmKy2kGu40A13oCJKFoMzBgHWgA5KtiTo1e0qZxoe-rc1WXqKqmaczr_q9uRT1HOkHy-S-yiHnTRv9nndUr4areZWDYBdvnw4TFU_f9-23EbmUgsoF3hELfA0laxaUB8f6NWiReyzmpWHa-6DIRsbuWr9b75uBici5kgq2FTc7BnjMKl?purpose=fullsize)

**Definition:**
In the **Pub/Sub model**, a service publishes a message to a **Topic**, and **all subscribed services** receive that message.

### Example:

```text
Order Service
      ↓ Publish
   Order Topic
   ↙    ↓    ↘
Email  Analytics Notification
Service Service   Service
```

When an order is created:

- **Email Service** sends a confirmation email.
- **Analytics Service** updates reports.
- **Notification Service** sends a push notification.

The **Order Service doesn't know who receives the message**.

### Difference from Queue

| Queue                          | Pub/Sub                                           |
| ------------------------------ | ------------------------------------------------- |
| One message → One consumer     | One message → Many consumers                      |
| Example: Order → Email Service | Example: Order → Email + Analytics + Notification |

### Where is Pub/Sub used?

- Sending notifications
- Real-time analytics
- Event-driven architectures
- Microservices communication
- Logging and monitoring systems

### Famous Pub/Sub Tools

- [Apache Kafka](https://kafka.apache.org?utm_source=chatgpt.com)
- [Google Cloud Pub/Sub](https://cloud.google.com/pubsub?utm_source=chatgpt.com)
- [Redis Pub/Sub](https://redis.io/docs/latest/develop/interact/pubsub/?utm_source=chatgpt.com)
- [Amazon SNS](https://aws.amazon.com/sns/?utm_source=chatgpt.com)
- [Apache Pulsar](https://pulsar.apache.org?utm_source=chatgpt.com)

**Interview Definition:**

> Pub/Sub is a messaging pattern where publishers send messages to a topic, and all subscribers to that topic receive the message.

## Dead Letter Queue (DLQ)

![Image](https://images.openai.com/static-rsc-4/Rh54BOX-MLL_xdatmguQRnObiisJUaoMDj1VDu00RVVAN6n30Ccy76zfp6fpndzl3FriKvrfvhFtTtwES5McG7RrJbLt06tQ-GfE1sxEOCpGNnfeUTUI6ZVO_tSGIycMmMXhB9m_yIKjcVP9h21FDzwDYhlsMNfn29Zxdcoo6YcDWGc5LyDW-2XlALkn7Swo?purpose=fullsize)

**Definition:**
A **Dead Letter Queue (DLQ)** is a special queue that stores **messages that could not be processed successfully**.

### Example:

```text id="w1a8vz"
Order Queue
    ↓
Payment Service
    ❌ Processing Failed 3 times
    ↓
Dead Letter Queue (DLQ)
```

Suppose the **Payment Service** fails to process a payment message because of invalid data or a bug.

After several retry attempts, the message is moved to the **DLQ** instead of blocking the main queue.

### Why use a DLQ?

✅ Prevents bad messages from blocking other messages.
✅ Helps developers investigate failures later.
✅ Improves system reliability.

### Common Tools Supporting DLQ:

- [RabbitMQ](https://www.rabbitmq.com?utm_source=chatgpt.com)
- [Apache Kafka](https://kafka.apache.org?utm_source=chatgpt.com)
- [Amazon SQS](https://aws.amazon.com/sqs/?utm_source=chatgpt.com)

**Interview Definition:**

> A Dead Letter Queue stores messages that failed processing after multiple retries so they can be analyzed and fixed later.

## Fan-Out Architecture

![Image](https://images.openai.com/static-rsc-4/03soH4jywxU9LzKqEKL-iuZS3A3wEziF1xEa5kqm0bbpAHvZJnu2k7B0uwAonIHUraGK1aJ5VYA0khfNuyolMDETxs-7xVttiG4fllYg_OwH500T8Pjnlm1292XqxJbis6tl9FRMMxHgSGPB_6I9XxpfnvdJSeid9yl9MFeqeKvYzfzaNi154HfUY2RpkLti?purpose=fullsize)

**Definition:**
**Fan-Out** means **one message is sent to multiple services at the same time**.

### Example:

When a user places an order:

```text id="f4w1x8"
Order Service
      ↓
 Message Broker
 ↙     ↓      ↘
Email Inventory Analytics
Service Service  Service
```

The same **"Order Created"** event is sent to:

- **Email Service** → sends confirmation email.
- **Inventory Service** → updates stock.
- **Analytics Service** → updates reports.

### Where is it used?

- Event-driven systems
- Notifications
- Microservices architectures

### Popular Tools:

- [Apache Kafka](https://kafka.apache.org?utm_source=chatgpt.com)
- [RabbitMQ](https://www.rabbitmq.com?utm_source=chatgpt.com)
- [Amazon SNS](https://aws.amazon.com/sns/?utm_source=chatgpt.com)

**Key Point:**
✅ **Fan-Out = One Producer → Multiple Consumers**

It is essentially a common implementation of the **Pub/Sub model** in distributed systems.

## Rate Limiting

![Image](https://images.openai.com/static-rsc-4/xm2M1bDd6yZsvEvX9PwGkpy9wj_Wrh-VhXV1SMCM7nnJhNza08vVi7hbu7pXmf2_og1LNCv4axUQX44ipPbz6LYbsl7SZ_YC8Kiz19eMAgI49VSNj7dkFRMWUpxBdb5-Kj6qmGe53_WCroxn-NY0nQ_9qYKwuin3bO2Lf4l_K1cTo2IrO5ufY9LUWzTuM-Y1?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/eOWydLeqcdG1hmHJSx_0p54JukWz9ESmHW3fzsbtl2oQO_PDxIAM9ma21G6Wq800ubJKjn7lG4kkUuIls9PxgHT8yysTxqfJqwqJrsGNIYjlm8l7Vj0CCYvjrsJqpW2ehykPPGNg_ziRQ3Mb6hVj91b9J8Xx39a5tbDu9eVL3GqyI6IvW7-Jl5kwQEM1xkKh?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/6Nlvv1IpDQVq0V8TnkkKW11jwxbtpBpPomURug6Y_iJFwcpDQZ8Uge2ZV8EgMf85iOOxgajKCCYgjI5j_0OGvVSY7IQHUtHPXnkxQi-24IZigZfSmD2N45CPDaTr1sAXBk0MjSBV-iCZmIfRWKJ6tDG1pvOpAKRKGSsraPlxc5L8Ym-wyWyomXYztwrdp9eM?purpose=fullsize)

**Definition:**
Rate Limiting controls **how many requests a user can make in a given time period**.

### Example:

```text
100 requests / minute per user
```

If a user sends **101 requests**, the extra request is rejected with **HTTP 429 (Too Many Requests)**.

---

## 1. Leaky Bucket Algorithm

Think of a **bucket with a small hole at the bottom**.

- Requests enter the bucket quickly.
- Requests leave the bucket at a **fixed speed**.
- If the bucket becomes full, new requests are **dropped**.

### Example:

```text
Incoming: 100 req/sec
Outgoing: 10 req/sec
```

The system processes only **10 requests/sec** steadily.

✅ Produces smooth traffic.
❌ Sudden bursts are not allowed.

---

## 2. Token Bucket Algorithm

Think of a bucket filled with **tokens**.

- Tokens are added continuously (e.g., 10 tokens/sec).
- Each request consumes **1 token**.
- If tokens are available → request is allowed.
- If no tokens remain → request is rejected.

### Example:

```text
Bucket size = 100 tokens
Refill rate = 10 tokens/sec
```

If the user sends **50 requests at once**, they succeed if 50 tokens are available.

✅ Allows traffic bursts.
✅ Most commonly used in APIs.

---

## Interview Summary

| Algorithm    | Burst Traffic | Request Flow |
| ------------ | ------------- | ------------ |
| Leaky Bucket | ❌ No         | Fixed Rate   |
| Token Bucket | ✅ Yes        | Flexible     |

### Most companies use:

- **Token Bucket** for API rate limiting.
- Examples: [NGINX](https://nginx.org?utm_source=chatgpt.com), [Amazon API Gateway](https://aws.amazon.com/api-gateway/?utm_source=chatgpt.com), and [Envoy Proxy](https://www.envoyproxy.io?utm_source=chatgpt.com) use token-bucket style rate limiting.

## Database Replica (Read Replica)

![Image](https://images.openai.com/static-rsc-4/JUvmsv_Exvw_5O7s1N-esoRCXd9GMlZkpordzzghIOcGj3zzTQLCd4kBDOnIdlYy0y6I0pAZSQ_-YzdNCADvvcyQRGDK3xY6kUMiomtmOzJwa7uE4eIaBrb7Gpu2HAlYKMuAv-wq9zIs0tRdgoIL0e5luaHD045G8XMwAMU18cY2IDXpPtPGCf1zzIIjwW5t?purpose=fullsize)

**Definition:**
A **Database Replica** is a **copy of the main database** that stays synchronized with it.

### Example:

```text
Application
   ↓ Write
Primary Database
   ↓ Replication
Replica 1    Replica 2
(Read)       (Read)
```

- **Writes (INSERT, UPDATE, DELETE)** go to the **Primary Database**.
- **Reads (SELECT)** can go to the **Replicas**.

### Why use replicas?

✅ Handles more read traffic.
✅ Improves performance.
✅ Provides backup if the primary database fails.

### Real Example:

For a social media app:

- User creates a post → write to **Primary DB**.
- Millions of users read the post → reads come from **Replicas**.

**Interview Definition:**

> A database replica is a synchronized copy of the primary database, mainly used to scale read operations and improve availability.

## Caching Layer

![Image](https://images.openai.com/static-rsc-4/f0Mq3gDBjlDLS1NeXz2B65OiNlvu1SsHkYCRF0dnGq8AWIr7KCyNaxhWNv694s98V3jgt0V6jYfr4eaLhJoa_GoukUwio8qj7EgUYYgDA-addTT16eCl1SoC101sGiq8nLreR02FaUmcz2VDZJsPtLB3li1tastqlcGGCMzhX2Wea-KNDUVQJz_uVHOMtAMO?purpose=fullsize)

**Definition:**
A **Caching Layer** stores **frequently accessed data in memory** so the application doesn't need to query the database every time.

### Example:

```text id="b4h6kj"
User Request
     ↓
Cache (Redis)
   ↙      ↘
Hit      Miss
 ↓         ↓
Return   Database
Data       ↓
         Store in Cache
```

Suppose a user's profile is requested:

- If the data exists in **Redis Cache** → return it immediately (**Cache Hit**).
- If not → fetch from the **Database**, return it, and save it in the cache (**Cache Miss**).

### Why use a cache?

✅ Faster response times
✅ Reduces database load
✅ Handles more users

### Popular Cache Tools:

- [Redis](https://redis.io?utm_source=chatgpt.com)
- [Memcached](https://memcached.org?utm_source=chatgpt.com)

**Interview Definition:**

> A caching layer stores frequently used data in memory to reduce database queries and improve application performance.

![Image](https://images.openai.com/static-rsc-4/pqpoByIG2aAMxTM2dkAjD3CejmQ8m_lddUvXRHPqVu7U5aLFMjiXIcCn2jbVTnIzlx68xjWYNhm4U_spAqPnyxaGX4zXGCHIbqhZSykrD8jdp1vKyGNnvQL4SXtxsjPSAXuHHBx6YUwEkpClH-0dLyHEk_WuyNdNlVZ3dtMeNazahq281APPI71wGAUCoLX5?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/jE832hm6l6lhK6Av9eKETnLErdsbVD9QNE9g6IRKM0HL3ZRnvT3x_y06Uo6mI45yxlTidhnn5ZZjzbDOvNbp4FXtaeblwa4kVuvDVTwDWIWBs5sNdTfcHzsMOQwMQRzHd73VyEuwwdKbLnyXuNK4lEBjqncHAKoGfSORbq7NigP4XGe1HTSrZK9QHcQ_M0JN?purpose=fullsize)

## Content Delivery Network (CDN)

**Definition:**
A **CDN** is a network of servers distributed across different locations that stores copies of static content closer to users.

### Example:

```text id="cdn123"
User (India)  → CDN Server (India)
User (USA)    → CDN Server (USA)
User (Japan)  → CDN Server (Japan)
```

Instead of every user downloading images from the main server, they get them from the **nearest CDN server**, which is faster.

### What is stored in a CDN?

- Images
- Videos
- CSS files
- JavaScript files
- PDFs

### Why use a CDN?

✅ Faster loading times
✅ Reduces load on the main server
✅ Improves user experience worldwide

### Popular CDN Providers:

- [Cloudflare](https://www.cloudflare.com?utm_source=chatgpt.com)
- [Amazon CloudFront](https://aws.amazon.com/cloudfront/?utm_source=chatgpt.com)
- [Akamai](https://www.akamai.com?utm_source=chatgpt.com)

**Interview Definition:**

> A CDN is a globally distributed network of servers that delivers content from the server closest to the user to reduce latency and improve performance.
