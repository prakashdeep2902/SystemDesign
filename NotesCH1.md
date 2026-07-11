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
