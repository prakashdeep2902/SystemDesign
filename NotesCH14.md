# Multi-Conference Video Calls: WebRTC vs SFU vs MCU

![alt text](image-5.png)

## 1. WebRTC

**Definition:**
WebRTC (**Web Real-Time Communication**) is a technology that allows browsers and apps to send **video, audio, and screen sharing** in real time.

**Used in:** Zoom, Google Meet, Microsoft Teams.

---

## 2. SFU (Selective Forwarding Unit)

**Definition:**
An SFU is a server that receives video streams from users and **forwards them** to other participants without changing them.

### Example:

```text
A ----\
B ----- SFU ----> Everyone
C ----/
```

### Advantages:

- Low latency
- Low server cost
- Scales to many users

**Used by:** Most modern video call applications.

---

## 3. MCU (Multipoint Control Unit)

**Definition:**
An MCU receives all video streams, **combines them into one video**, and sends the mixed video back to users.

### Example:

```text
A ----\
B ----- MCU ----> Mixed Video ----> Everyone
C ----/
```

### Advantages:

- Users download only one stream.
- Good for webinars and broadcasting.

### Disadvantages:

- High server CPU usage
- Higher latency

---

## Quick Comparison

| Feature            | SFU    | MCU    |
| ------------------ | ------ | ------ |
| Server Load        | Low    | High   |
| Latency            | Low    | Higher |
| Scalability        | High   | Medium |
| Download Bandwidth | Higher | Lower  |

---

## Interview One-Liner

- **WebRTC:** Technology for real-time audio and video communication.
- **SFU:** Server forwards video streams to participants.
- **MCU:** Server mixes all video streams into a single stream and sends it back.

### Easy to Remember:

- **SFU = Forward**
- **MCU = Mix**
