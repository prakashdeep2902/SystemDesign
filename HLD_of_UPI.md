![alt text](image-3.png)

# UPI High Level Design (HLD)

## Simple Flow Diagram

```text
+--------+        +-------------+       +-------------+
| Sender | -----> | UPI App     | ----> | NPCI Switch |
| User A |        | (PhonePe)   |       |             |
+--------+        +-------------+       +-------------+
                                              |
                                              v
                                      +---------------+
                                      | Sender Bank   |
                                      +---------------+
                                              |
                                              v
                                      +---------------+
                                      | Receiver Bank |
                                      +---------------+
                                              |
                                              v
                                      +---------------+
                                      | Receiver User |
                                      | User B        |
                                      +---------------+
```

---

## Components

### 1. UPI App

Examples:

- PhonePe
- Google Pay
- Paytm

Responsibilities:

- Authentication
- Create payment request
- Show transaction status

---

### 2. NPCI Switch

The heart of UPI.

Responsibilities:

- Route payment requests
- Validate UPI IDs
- Communicate with banks
- Handle transaction status

---

### 3. Sender Bank

Responsibilities:

- Verify balance
- Debit money
- Return success/failure response

---

### 4. Receiver Bank

Responsibilities:

- Credit money
- Notify receiver

---

## Payment Flow Example

Example:

```text
Prakash sends ₹500 to Rahul
```

Flow:

```text
Prakash
   ↓
Google Pay
   ↓
NPCI
   ↓
HDFC Bank (Debit ₹500)
   ↓
ICICI Bank (Credit ₹500)
   ↓
Rahul receives ₹500
```

---

## Sequence Diagram

```text
User A
  |
  | Send ₹500
  v
UPI App
  |
  | Payment Request
  v
NPCI
  |
  | Debit Request
  v
Sender Bank
  |
  | Success
  v
NPCI
  |
  | Credit Request
  v
Receiver Bank
  |
  | Success
  v
NPCI
  |
  | Final Status
  v
UPI App
```

---

## Important Services in Real UPI System

```text
                 API Gateway
                      |
      --------------------------------
      |        |        |            |
 Auth Service  Risk     Txn Service  Notification
               Engine
                      |
                   NPCI
```

### Services

- Authentication Service
- Transaction Service
- Fraud Detection Service
- Notification Service
- Ledger Service
- Audit Service

---

## Database Design

### User Table

```text
user_id
phone_number
upi_id
bank_account
```

### Transaction Table

```text
txn_id
sender_upi
receiver_upi
amount
status
timestamp
```

---

## Scalability Components

```text
Load Balancer
     ↓
API Servers
     ↓
Redis Cache
     ↓
Database Cluster
     ↓
Message Queue (Kafka)
```

Uses:

- Redis → caching
- Kafka → async notifications
- Database Replication → high availability

---

## Interview One-Liner

> UPI works as a central switching system where NPCI routes payment requests between sender and receiver banks and guarantees secure real-time money transfer.
