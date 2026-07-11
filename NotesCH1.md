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
