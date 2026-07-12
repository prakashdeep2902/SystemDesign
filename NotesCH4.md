## CQRS (Command Query Responsibility Segregation)

![Image](https://images.openai.com/static-rsc-4/_zGthvGjLBvpOPCWjtRkOIok2DLn3cC9NBV4upgQbvZlEPccFuaBBGQYwl3rLwTfnP42ZX88JbMh-rzRHx_cE074HOIw5K4rEmFyBcPHOl5vjD4tp7u6BoX61xYg-5X6fK7npHHvJ8PWDYH3l5moCovCzjImpLbBfqC2CoRY9r9XirCpjAJ0P0aR9ZHDj9kR?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/XjPUZNiodRKXjXDhE5Em3_EntpHXaY0nxWDcD5mb9dJMffKMi32bYKSHWivH_sGHlkopciCE1dY4T6L9xWu5sR6nJceuI-TTuAgy1tp2D07pyYYBmXJzBOmfg5NxzIatMRiW973GOPUEcGFFuW4idYeYagplRntizOSCh2aBULmJmVecf-wdSmdbI6b6pnJq?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/Ujx6JKRH__PnA6IPnnqSt6PSLDxt0ZuSDl014uisPAJIRbVXdJME8dSEZaNkhb1lGqg9VA6ZSiFDvHLQY_7DibGjSKh4mm6KvqACrorhFIl34WbKeacO64xcqhqworTm1PjBFTOSRkbu8AyiCZOBWBWxmx0rkUjCUno9ZOR702hGyybg5PmY6Co_O_tSQoQm?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/Z40s57_JPamnWIDcOtBppEdfwTJmPrKiJxSuiC2kXwQXn46AnDXt2lVQFmkqBPKnapsA2RfkCSE38Mw2vOme01bIF5WP5bB4DnLophXrBb3J2C9mkTFGHNicR63gCz4dQT3mZ2pha4xlHQHq3T309hxIxj0bekzZ_37dhcOIfNnVspxbsX-kH92tCDVSCyLL?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/zkqGq9L-_C11yEiTiBvmZJaMAJycry5iToJDIq6T2jCaydVv8WZGx59cx71pTdDNcmun4s_BtWVtCVymHS49GZvqdXdqkMEyIrv3OgNemG-82imXzTWk8iw7QdFlTtgQjDtYAETwZCmy3wyCmej4OkZ-tenVQTQOJX8hHlORh1NnATyKOZq2NJknpgrZ0Kxx?purpose=fullsize)

**Definition:**
CQRS is a pattern where **Read operations and Write operations are handled separately**.

- **Command** → Write data (`INSERT`, `UPDATE`, `DELETE`)
- **Query** → Read data (`SELECT`)

### Example:

```text
User
 ↓
Write Request (Create Order)
 ↓
Command Service
 ↓
Write Database

User
 ↓
Read Request (Get Orders)
 ↓
Query Service
 ↓
Read Database
```

### Why use CQRS?

✅ Read and write workloads can scale independently.
✅ Faster reads using optimized read databases.
✅ Works very well with Event Sourcing.

### Real Example:

For an e-commerce application:

- **Create Order** → Command Side
- **View Order History** → Query Side

### Interview Definition:

> CQRS is an architectural pattern that separates read operations from write operations so they can be optimized and scaled independently.

### Remember:

```text
Command → Write
Query   → Read
CQRS    → Separate Read and Write
```
