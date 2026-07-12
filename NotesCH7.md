![alt text](image-2.png)

# How Video Streaming Works at Scale

## 1. User uploads video

```text
Creator
   |
   v
Upload Service
```

Example:

- Creator uploads **4K video (10 GB)**.

---

## 2. Transcoding Service

The video is converted into multiple qualities.

```text
Original 4K Video
        |
        ├── 1080p → 5 Mbps
        ├── 720p  → 2.5 Mbps
        ├── 480p  → 1 Mbps
        └── 360p  → 500 Kbps
```

### Why?

Different users have different internet speeds.

---

## 3. Video Segmentation

Large video is split into small chunks.

```text
2 Hour Movie
    ↓
chunk1.ts (2 sec)
chunk2.ts (2 sec)
chunk3.ts (2 sec)
...
```

Typically:

- Each chunk = **2 to 6 seconds**

---

## 4. Store in Object Storage

```text
Transcoder
    ↓
S3 / Blob Storage
```

Stores:

- Video chunks
- Manifest file (`m3u8` or `mpd`)

---

## 5. CDN Distribution

```text
Storage
   ↓
CDN Edge Servers
   ↓
Users
```

Without CDN:

```text
India User → US Server ❌
```

With CDN:

```text
India User → Mumbai CDN ✅
```

Benefits:

- Lower latency
- Reduced origin load
- Faster startup time

---

## 6. Video Player Starts Playback

Player first downloads:

```text
master.m3u8
```

Example:

```text
1080p -> 5000 kbps
720p  -> 2500 kbps
480p  -> 1000 kbps
360p  -> 500 kbps
```

The player decides which version to play.

---

# Adaptive Bitrate Streaming (ABR)

ABR means:

> Player automatically changes video quality according to internet speed.

---

## Example

### Initial Network Speed = 8 Mbps

```text
Available bandwidth = 8 Mbps
Selected quality = 1080p (5 Mbps)
```

User watches in Full HD.

---

### Suddenly network drops to 1 Mbps

```text
Bandwidth = 1 Mbps
1080p requires = 5 Mbps ❌
```

Player switches:

```text
1080p → 720p → 480p
```

Video continues playing without buffering.

---

### Internet becomes fast again

```text
Bandwidth = 10 Mbps
```

Player upgrades:

```text
480p → 720p → 1080p
```

---

# Real Example

Imagine you're watching Netflix while travelling.

```text
Home WiFi (100 Mbps)
      ↓
1080p or 4K
```

You leave home and switch to mobile data:

```text
4G Network (2 Mbps)
      ↓
480p
```

You enter an area with weak signal:

```text
1 Mbps
     ↓
360p
```

Signal improves:

```text
5 Mbps
     ↓
720p
```

This happens automatically.

---

# How Player Decides Quality

The player continuously measures:

- Current bandwidth
- Download speed of previous chunks
- Buffer size
- Device capability

Example:

```text
Bandwidth = 3 Mbps
Buffer = 20 sec

Choose 720p (2.5 Mbps)
```

---

# High-Level Architecture

```text
Uploader
   ↓
Upload Service
   ↓
Transcoder
   ↓
Chunk Generator
   ↓
Object Storage (S3)
   ↓
CDN
   ↓
Video Player
```

---

# Common Protocols

| Protocol  | Used By           |
| --------- | ----------------- |
| HLS       | Apple, Netflix    |
| MPEG-DASH | YouTube           |
| WebRTC    | Zoom, Google Meet |

---

# Interview Answer

> Upload video → Transcode into multiple bitrates → Split into chunks → Store in object storage → Serve through CDN → Player uses Adaptive Bitrate Streaming to switch quality dynamically based on network conditions.

---

# One-line definition of ABR

> Adaptive Bitrate Streaming dynamically switches video quality based on available network bandwidth to minimize buffering and maximize playback quality.
