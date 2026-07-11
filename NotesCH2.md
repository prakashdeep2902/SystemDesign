## Serverless

![Image](https://images.openai.com/static-rsc-4/_v3MFezZ35OGkCYVFjAbYTCQ3gv1X-Z4aSczOOmDNOeyYoPW1bvnSYpWbkfG68YBOQPTzIscKr3JYqz8Endp9eJOOKVdoUshQpz9sVhTwhMs7BtxUnGy0Yh_QQioL4_GppISZpvaTzlS1Cz5NSrVCiEncoqWLqzZcK8G-I9LvI1qjdR6F7V0FMz_DhJIRF3V?purpose=fullsize)

**Definition:**
**Serverless** means you **write code without managing servers**. The cloud provider automatically handles servers, scaling, and infrastructure.

### Example:

```text id="svr123"
User
 ↓
API Gateway
 ↓
Serverless Function
 ↓
Database
```

When a user uploads a file:

1. The request reaches the API Gateway.
2. A serverless function runs your code.
3. The function stores data in the database.
4. The function stops running after the work is done.

You don't manage any servers.

### Popular Serverless Services:

- [AWS Lambda](https://aws.amazon.com/lambda/?utm_source=chatgpt.com)
- [Google Cloud Functions](https://cloud.google.com/functions?utm_source=chatgpt.com)
- [Azure Functions](https://azure.microsoft.com/en-us/products/functions?utm_source=chatgpt.com)

### Why use Serverless?

✅ No server management
✅ Automatic scaling
✅ Pay only for execution time

**Interview Definition:**

> Serverless is a cloud computing model where developers run code without managing servers, and the cloud provider automatically handles infrastructure and scaling.

![Image](https://images.openai.com/static-rsc-4/amtFvvbCeoGTCn3oC9IQFaJjGtz-OuIY_UbULMpOxT_psCeHoIuKNQUX5htbN0eKxgYd3B1MrEXZS0Fi15MiBUtuAuYueRV-Xm1Kt3txCIE8PrGtm3NuVDJ9vbS9USsuPzHKOEaGuMUhQoSosmTfLs69H7Pi5hHuosEltadkg1ZauOcb7UPhsfQGkBSdG75z?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/-iWP3GYE77p54enyk1OzaovdAhh5wWXFOeCKAK3ccONjEFodwifE9za4VvJTEsvzRSVX4QDRWqAo642gzyWdZr4gbfv7xOWMPUr8YQYGq3ZSC6OlhEuGhDivw0Aj69YwaX2Sjtt7q3qQRBfcLRm_a3kNu6nwBQRTRtHBlA8qEVcgw_jyIz7lcyszlO6G-nWo?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/6sMcOzIEc1L_uElKbbS0BQJNz3qeXGiMawL-TpEJ6bzPdcLBZBstqbhvkPAyxY3jV9txgX048ZPVg49PXKVnZJesWO3V_MBVTVaEcW4cJniHIWYqsGYcSp-zjxTQ_XwWZHiqe2Eaa8yUZAOjqA1vXK5PDtaYn8ccCZCJ1a708TP2tyx1pGEjj74EQrMFvtHC?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/sji06fOQI9qy3tb4SgKnRWrvJmM6ONVz2sjK2rPp_Ez1mhHZwm9z-yhnwt0p-xZIBNBUgn3j6wWGPui17SSNypaQHwOnORAeuHtdptnB4RV0NebyWKGbTfL-MCzeAYYJUYC7Y1qFSJBKI_rF1wOvJdgHEREiO34X_qASl9MDYG3CK621uK6_7uceLbVUCPhd?purpose=fullsize)

## Containerization

**Definition:**
**Containerization** is the process of packaging an application along with all its dependencies (libraries, runtime, configurations) into a **container**.

This ensures the application runs the same way everywhere.

### Example:

```text
Application
+ Node.js
+ Dependencies
+ Config Files
↓
Docker Container
↓
Runs on any server
```

Suppose your Node.js app works on your laptop but fails on the production server because of a different Node version.

By using a **container**, the same environment is packaged with the app, so it works identically on:

- Your laptop
- Testing server
- Production server

### Popular Tools:

- [Docker](https://www.docker.com?utm_source=chatgpt.com)
- [Kubernetes](https://kubernetes.io?utm_source=chatgpt.com) (used to manage many containers)

**Interview Definition:**

> Containerization is the process of packaging an application and its dependencies into a lightweight, portable container that can run consistently across different environments.

![Image](https://images.openai.com/static-rsc-4/hxSNiyrnPoFgesdYa3kueFK_VSqDfQwJBy2T0RY5LxQBCVR90u7461K2UAEhnUaqN0DLgTZrfX3UwCFGyBf7XFVvDf7ZNkXSmqGLiL5GjdGY02nylJFPyxkVl9M1MyuxL55m5yMt3zP0ocY-lY9o8ri0N5FKxPajxursX8NQBeWJZykp0X3ONNwAi1aFv1oA?purpose=fullsize)

## Kubernetes (K8s)

**Definition:**
**Kubernetes** is a tool used to **manage and orchestrate containers** automatically.

If Docker creates containers, **Kubernetes manages them**.

### Example:

```text
Users
  ↓
Load Balancer
  ↓
Kubernetes Cluster
 ├── Container 1
 ├── Container 2
 └── Container 3
```

If **Container 2 crashes**, Kubernetes automatically creates a new one.

If traffic increases:

- Kubernetes creates more containers (**scaling**).

If traffic decreases:

- Kubernetes removes extra containers.

### What Kubernetes does:

✅ Auto Scaling
✅ Auto Healing (restart failed containers)
✅ Load Balancing
✅ Deployment Management

### Interview Definition:

> Kubernetes is a container orchestration platform that automates deployment, scaling, and management of containers.

### Remember:

```text
Docker      → Creates Containers
Kubernetes  → Manages Containers
```
