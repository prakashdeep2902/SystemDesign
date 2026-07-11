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
