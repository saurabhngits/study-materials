# System Design Notes

> **Video Reference:** [System Design Video](https://youtu.be/lFeYU31TnQ8)  
> **Source:** `System Design_261128_153700.PDF`

---

## Part 1: Core Building Blocks

### 1. Servers, Public IPs & DNS
- **Virtual Machines (EC2):** Cloud providers like AWS provide virtual machines with a public IP address so any client machine can access the server (called **EC2** in AWS terminology).
- **DNS Server:** A directory that keeps a mapping between an **IP address** and a **domain name** (e.g., `amazon.com`). Any client or user connects to the server through DNS using the **DNS resolution process**.

---

### 2. Scaling: Vertical vs. Horizontal
- **Server Crash:** Happens when a server's physical resources are not enough to handle the incoming load.
- **Vertical Scaling:** Upgrading the server's physical resources — such as adding more RAM or increasing the number of CPUs.
  - **Problem:** Causes **downtime** while upgrading the physical resources of the server.
- **Horizontal Scaling:** Increasing the number of servers (creating replicas of the server) to avoid vertical scaling downtime.
  - **Challenge:** Each new server gets its own **new IP address**.

---

### 3. Load Balancer (LB)
- A **Load Balancer** is a server with its own IP address that sits in front of your application servers, exposing a **single IP address** to the DNS server (you register the LB's IP in DNS).
- **Responsibility:** Distributes incoming traffic/load across the backend servers connected to it.
- **Algorithms:**
  1. **Round Robin:** 1st request goes to Server 1, 2nd to Server 2, 3rd to Server 3, 4th back to Server 1, and so on.
- **Health Checks:** Whenever a new server is added, it boots up its services first; the Load Balancer checks whether it is **healthy and ready to take traffic** before routing requests to it.
- In AWS terminology, this is **ELB (Elastic Load Balancer)**.

---

### 4. Microservices & API Gateway
- In a **microservices architecture**, an application is split into different services (e.g., Auth service, Order service, Payment service, API service).
- To route requests to the appropriate service (e.g., `/auth`, `/orders`), we place a **Routing Server** in front of the service load balancers — also known as an **API Gateway**.
- **API Gateway responsibilities:**
  - Routes incoming requests to the correct Load Balancer based on routing rules.
  - Can handle **Authentication** before forwarding requests to the target Load Balancer.

---

### 5. Queuing (SQS) & Pub/Sub
- **SQS (Simple Queue Service in AWS)** — or simply **queuing** — is used to communicate between two microservices **asynchronously**.
- Also helps with **rate limiting** (controlling how many API calls/tasks are processed in a given time frame, e.g., 10 emails per second).
- **How a queue picks up events:**
  1. **Pull mechanism:** Workers poll/pull events from the queue at a given interval if the queue is not empty.
  2. **Push mechanism:** When the queue receives a message/event, it directly invokes your service or worker.
- **Advantages of Queues:**
  - Provides **acknowledgement** on whether a message was successfully consumed or failed.
  - Failed messages can be handled using a **Dead Letter Queue (DLQ)**.
- **Comparison with Event-Driven Architecture (Pub/Sub):**
  - Unlike queues, in **Event-Driven / Pub-Sub architecture**, an event is triggered and listeners consume it without built-in acknowledgement — so you have to build your own retry mechanism.

---

### 6. Rate Limiting Strategies
- **Leaky Bucket** (e.g., processing at a fixed rate like 5 requests per second)
- **Token Bucket**
- Reference noted: [piyushgarg.pro/cohort](https://piyushgarg.pro/cohort)

---

### 7. Databases: Primary & Read Replicas
- **Primary (Master) Database:** Used for real-time **Read, Insert, Update, and Delete** operations.
- **Read Replicas:** Copies of the master database used for **analytics**, heavy read traffic, or sharing **read-only access** with non-admin users.
  - **Note:** Read replicas have a slight **delay (replication lag)** after an Insert or Update happens on the master database.

---

### 8. Caching & CDN
- **Cache Server:** Stores temporary/frequently accessed data for faster reads of the same data.
- **CDN (Content Delivery Network):**
  - A distributed network of edge machines placed across different geographic regions (e.g., AWS CloudFront) sharing a single IP via **Anycast**.
  - Routes users to the **nearest edge machine**, where accessed data is cached — making data access much faster.

---

## Part 2: System Design in Practice

> **Key Principle:** System design is **not fixed** for every organization — it evolves based on understanding your system's specific **traffic patterns**.

For example, **YouTube**, **Netflix**, and **Hotstar** are all video streaming platforms, yet their system designs differ:

### 1. Netflix (Predictable Traffic)
- Traffic spikes depend on **new movie/show releases**, making spikes **very predictable**.
- **Strategy:**
  - Pre-warm/scale up servers (e.g., `10 → 30` servers, 3× scale) **24 hours before** a release, and scale back down **5–6 days later**.
  - Pre-cache the **first 15 minutes** of a new movie on CDN edge servers before launch.

### 2. YouTube (Unpredictable Traffic)
- Traffic is **not predictable** — a celebrity YouTuber can go live at any time, or a sudden world event (like a market crash) can cause all news channels to go live simultaneously.
- **Strategy:**
  - Keep servers **pre-warmed** at all times and use **Machine Learning** to predict traffic patterns.

### 3. Hotstar (Hybrid: VOD + Live Sports)
- Similar to Netflix for movies and web series.
- Also streams **live cricket**, where traffic can spike or drop rapidly depending on the **toss**, **who is batting**, etc.
- **Strategy:**
  - Plan and scale up live-streaming servers **ahead of the match** while scaling down movie servers.
  - Standard **auto-scaling is not suitable** during live sports because traffic swings are too sudden.

---

## Part 3: Serverless vs. Containerization

### 1. Serverless (AWS Lambda)
- The DevOps/application team doesn't create or maintain servers — you upload your code to **AWS Lambda**, and Amazon handles scaling up and down automatically.
- Called **serverless** because you don't manage CPU, memory/RAM, or scaling yourself.
- **Pros:**
  1. Very cheap at low scale (e.g., **1 million free requests**).
- **Disadvantages:**
  1. **Cold Start:** The first Lambda invocation for a request starts slowly.
  2. **Fixed Execution Duration:** Timeout limits (e.g., cannot run indefinitely or take too long to return a response).
  3. **DDoS / Cost Risk:** Continues scaling up automatically as requests increase, which can lead to huge bills during an attack.
  4. **Vendor Lock-in:** Tightly coupled to the cloud provider.
  5. **Bundled Services Cost:** Often relies on SQS, API Gateway, Route 53, S3, CloudWatch (for log monitoring), which increases vendor lock-in and can become very expensive.
  6. **Limited Configuration:** No low-level server config.
  7. **Stateless:** Lambda instances are ephemeral/destroyed after requests.

---

### 2. Containerization & Kubernetes (K8s)
- **Problem with Traditional Server-Based Scaling:** Spinning up new servers is a heavy process — installing packages and matching exact OS/environment versions (e.g., code built for a specific Ubuntu version failing on a server with a different version).
- **Containerization** (popularized with Google's concepts / Docker): Acts like a **lightweight VM** that packages your code and dependencies together to eliminate environment issues.
  - **Normal VM:** Guest OS (~4 GB) + Packages (~200 MB) + Code (~50 MB)
  - **Lightweight Container:** Shares **Host Machine OS** + Packages (~200 MB) + Code (~50 MB)
- **Advantage:** A single machine can run **multiple replicas**, making scaling fast and easy.
- **Kubernetes (K8s):** An open-source **container orchestration** system that automates the **deployment, scaling, and management** of containerized applications.
