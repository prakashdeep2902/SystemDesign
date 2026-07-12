![Image](https://images.openai.com/static-rsc-4/4wQ7jcsiyYcTRGJWSBOQbqj-8cAb7bymqxhMrSJvFeDPzytt2zfV0p_Ra4ljqahi724mgXDI5anTAA_sw8yYVVB8BAJfS60tTqUanWZW9WVAe0E1uWgVi8aA_tu2TCggpVV_fub9d-FnQX0ySCuU6OrjdPYeF-YTrvsf-q5U9AvSXawSQOwANi2fK9U2LuSu?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/Ut-qovw6RSlquYCM79sZ2kMqNtZuaNbuTSFci0b-p_Gf_imVXzr9mrGL6Vp4DMHP0XKNDzZIoYhLEc9UfhYWITBZynzOAgPtqeb9Eph5rOpwXS7MqzHDeNfD0nVyv3a0x6BFhXzkyPFId3P0aL6Q8l19hzQtSOAWX-Tp0cfBXCuOU0rSdPofR7NtVmw4Itba?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/ZaQZNjVC_L-YhabyiaS7XwZUA3eZVUPaoDKafm_VUdunVTcGDljVkTBTk1WWI_HMiJK8MsDh95D4wemM0vfTvAyBDU31igJEa2WOAxC4qAKRfWZo8b28JWEohJDKOxOzpBhpLZIl-aVLB3aD_vkpIqnDYxmmieGossdZ25DM3yqPYJCYSMR_YkiKgftMk3wg?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/I1j2EjS-fzDRoPE-ji9iXuUQQ8RF-H6zzS-6-W0aJr7M--amQtysxr1_lf559CLI83bWKqo_5JMC8oN4Fpyu3_sIQU9D4zeUeK72lUpv18hEHFA3TS9SAYSHOxr7kbs53hlZF9Xr3vk0RDaQApD86XA4OMq3MxGMg88y4YmLugrSbzSEc8L6P1nwXo6lMkqH?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/D1yTvJIi_iz2Jsvv2X4zSiMlzPwruWQVA7WMnqJosIzWn6FytS5RAMGUZl5HfqjebGfJlZhmArvhszQVMC4Y3FHcOW7I4_1-AOV3Jec6QjdYRJvDrApwFpXr1K7HXU1K9-jGicIqa_vPyaP8TcP9zha3TLPWwpec-QXmDNWo0xHsEYeAEf9NhvVJ6ocp4ID2?purpose=fullsize)

# CQRS (Command Query Responsibility Segregation)

## Definition

CQRS is an architectural pattern that **separates the write operations (Commands) from the read operations (Queries)** into different models, services, or databases.

The main idea is:

> **Commands change data, Queries only read data.**

---

## Traditional Architecture

In a traditional application:

```text
User
 ↓
Application Server
 ↓
Single Database
```

The same database handles:

- Create User
- Update User
- Delete User
- Get User
- Get User List

As traffic grows, read operations usually become much larger than writes.

Example:

- 1,000 orders created per minute.
- 100,000 order views per minute.

The database becomes overloaded with reads.

---

## CQRS Architecture

```text
                    WRITE SIDE
User
 ↓
Command API
 ↓
Command Service
 ↓
Write Database
 ↓
Event Bus / Queue
 ↓
Read Model Updater
 ↓
Read Database

                    READ SIDE
User
 ↓
Query API
 ↓
Query Service
 ↓
Read Database
```

---

## Command Side (Write Side)

The command side handles operations that modify data:

Examples:

- Create Order
- Update Product
- Cancel Order
- Delete User

Example:

```text
Create Order
    ↓
Command Service
    ↓
Write Database
```

The command side focuses on:

- Validation
- Business rules
- Transactions

---

## Query Side (Read Side)

The query side handles only reading data.

Examples:

- Get Order Details
- Get User Profile
- Get Product List

```text
Get Orders
    ↓
Query Service
    ↓
Read Database
```

The read database can be optimized for fast reads.

---

## Why separate them?

### Example: Amazon

For every order:

**Writes**

- Create Order
- Update Payment Status
- Update Inventory

**Reads**

- View Product Page
- Search Products
- View Order History
- Recommendations

Read traffic can be **100 times larger** than write traffic.

CQRS allows:

- Small write database
- Large read database with many replicas

---

## Example Interview Answer

Suppose an order is created:

### Step 1: Command

```text
Create Order Request
      ↓
Command Service
      ↓
Write Database
```

---

### Step 2: Event

```text
Order Created Event
      ↓
Kafka / RabbitMQ
```

---

### Step 3: Update Read Database

```text
Read Model Service
      ↓
Read Database Updated
```

---

### Step 4: Query

```text
Get Order History
      ↓
Query Service
      ↓
Read Database
```

---

## Benefits

✅ Independent scaling of reads and writes
✅ Faster read performance
✅ Better performance for large systems
✅ Works well with Event Sourcing

---

## Drawbacks

❌ More complex architecture
❌ Data may be slightly outdated on the read side (eventual consistency)
❌ Requires synchronization between read and write databases

---

## Relationship with Event Sourcing

Very often they are used together:

```text
Command
   ↓
Event Store
   ↓
Events
   ↓
Read Model
   ↓
Queries
```

- **Event Sourcing** stores events.
- **CQRS** separates reads and writes.

---

## One-line Interview Definition

> CQRS is an architectural pattern that separates command (write) operations from query (read) operations, allowing each side to be optimized and scaled independently.

---

## Easy way to remember

```text
Traditional System:
Read + Write → Same Database

CQRS:
Write → Write Database
Read  → Read Database
```

### Interview Tip:

If an interviewer asks **"When would you use CQRS?"**, answer:

> "I would use CQRS in systems with very high read traffic compared to write traffic, such as e-commerce platforms, banking systems, and social media applications."
