## Reverse Proxy

![Image](https://images.openai.com/static-rsc-4/js75EeXThyKDIQhw6ubuQKhLEdS1eRcIczOSmOi9AaV716sJJyQHLOtM_56p_c1QbJV0_tH1-5cvdIPWxtQFlVjUR_j0o9g0FIzZ51wvD1S1aFJ8bpMMp3LY3MqVx2GaWh0y3gtF2mTt3HiqZ-AQpYCU6uXrCwgYF4R3kpyzQtkBZTkrsRbTvWoi_BfOGzYk?purpose=fullsize)

**Definition:**
A **Reverse Proxy** is a server that sits **between users and backend servers** and forwards requests to the appropriate server.

### Example:

```text
Users
  ↓
Reverse Proxy (NGINX)
  ↓
Web Server 1
Web Server 2
Web Server 3
```

Users send requests to the **Reverse Proxy**, not directly to the backend servers.

The reverse proxy forwards the request to one of the servers and returns the response back to the user.

### Why use it?

✅ Hide backend servers from users
✅ Load balancing
✅ SSL/TLS termination (HTTPS handling)
✅ Caching
✅ Security

### Popular Tools:

- [NGINX](https://nginx.org?utm_source=chatgpt.com)
- [HAProxy](https://www.haproxy.org?utm_source=chatgpt.com)
- [Traefik](https://traefik.io/traefik/?utm_source=chatgpt.com)

### Interview Definition:

> A reverse proxy is a server that receives client requests and forwards them to backend servers, improving security, performance, and scalability.

## Hydration in Event-Driven Architecture

![Image](https://images.openai.com/static-rsc-4/TfFPztCVL-TEavppJRrnR4qX-HFXtwVGrX2BLzwnSusFaJWzZ1mvn2PxeDc26zqTosRdDDNsRvb_Jm06KVUsjzfPGzObyHAvvGS0YIGuko5syhzbFHyPLcY-rZoe_3ZOZklzTMvuPp-vf-3l_WZvPGasHbVQblVSM0Sx_e6RDOzH8G3afFM-LFHjUlAChUnN?purpose=fullsize)

**Definition:**
**Hydration** means **rebuilding the current state of an object by replaying its past events**.

It is commonly used with **Event Sourcing**.

### Example:

Suppose a bank account has these events:

```text
Account Created → Balance = 0
Money Deposited +100
Money Withdrawn -30
Money Deposited +50
```

To know the current balance, the system replays all events:

```text
0 + 100 - 30 + 50 = 120
```

The process of rebuilding the account state (`Balance = 120`) from events is called **Hydration**.

### Why use it?

✅ Reconstruct current state anytime.
✅ Supports auditing and history tracking.
✅ Common in Event Sourcing systems.

### Interview Definition:

> Hydration is the process of reconstructing the current state of an entity by replaying its historical events stored in an event store.

**Remember:**

```text
Events → Replay → Current State
         ↑
     Hydration
```

## Event Sourcing Architecture

![Image](https://images.openai.com/static-rsc-4/gc6mngmuzc3jJ89m9AHHAGowjiGFy1-isiANcXNl-6MHV-qKeqWoP4P8sY-CquZL9P1XVhSe7w21T-ef5cQjrU8npE3pNWH0DQ4S7BLaT8RGKtktS7xccjdS_x7yiPyVlVOxTSTdcOoriA6Ls8z41WfrILTX9jvnI-ruKnls0vbQ8pj20gn3EOowItSQA0gI?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/EKjbvXXIJ7eYj4ZphmZ975WOr5oEK1ev8h5IgENtklYcA3YewuoN4QKqKmJipsMiROv_Z5MqgAQD1G192f5OG4UNcEdYvrKiNqzcIyjZp3TigWPvOlS6Xbb6A5QiKMc4E7eclFhw4b3uik391-uAAF9mCm00iwDhl-D0a9AgW1HlGDb_dhQdt-xIHU-9kdNc?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/--1sMyXfxlm1rW__zApei14u3_WgGbaa-prJh3rqXIvU66ycsaMDMWx9NFUkOQX1X3ccZAWvgHE8J4f50joihPnkrdxSz1kDjiFfdMYoLjifeKSHtsiCbAVXEHM1QnwSSy9idWl7qh--A-wIF1smIrTj33IjRWIXj1DpRw4bB2Us1tWsOPw5izEvhClSIjzM?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/Gdr2MD7vBQElUKOLtU1r0WyKCbMdNfvkfJC_gP-apbWZ1ffohBV2LMW9E9dJiTyvsJCyhYNnrXv2PG9wh-vh43oZhf5VzdpD1EKq9z28GBg-a7MS0i8E1GwauU9xMTPdStx6Y5B_bNqjD8BftTfa4B7xpLS4erkztqoDhy4y4KLN44ZeMl9uq13qheW_OGtI?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/POmo3lhqqRO1PtvIt39wEBus9zBfzF3hZffkMcTMsyifuC9fev5W4cddrYuI3Ng5I3YsgxJNbUFHOprpQOVE_9Llt9sMa87HKNLRopWIMjETcNaJKGz3299yoKSGAVMQtuMmy95g3V-tLnd4mFCgbaa4q4ZKuHe7QjbM5pSWZm3e6EUstJPvHfgEOcgQSVfS?purpose=fullsize)

**Definition:**
In **Event Sourcing**, instead of storing the **current state**, we store **every change (event)** that happened in the system.

### Example:

Instead of storing:

```text id="1"
Bank Account Balance = 120
```

We store all events:

```text id="2"
Account Created
Money Deposited +100
Money Withdrawn -30
Money Deposited +50
```

The current balance (`120`) can be rebuilt by replaying these events.

### Architecture:

```text id="3"
User Request
    ↓
Command Service
    ↓
Event Store
    ↓
Projections / Read Model
    ↓
API Response
```

- **Command Service** receives actions (`Deposit Money`).
- **Event Store** saves events (`Money Deposited +100`).
- **Read Model** is built from these events for fast queries.

### Why use Event Sourcing?

✅ Complete history of all changes.
✅ Easy auditing and debugging.
✅ Can rebuild the system state anytime.

### Where is it used?

- Banking systems
- Financial applications
- Audit systems
- Order tracking systems

### Interview Definition:

> Event Sourcing is an architectural pattern where every state change is stored as an immutable event, and the current state is derived by replaying those events.
