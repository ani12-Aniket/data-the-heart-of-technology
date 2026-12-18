# Data: The Heart of Technology

> **A quick interview pocket guide to 26 connected areas of technology**
>
> Follow data from the device that creates it, through software and infrastructure
> that process it, to the products and decisions it enables. Use the questions for
> revision, interview practice, or as prompts for a deeper system-design discussion.

**Application examples used throughout:** Amazon (commerce), YouTube (video),
GitHub (developer collaboration), Google Maps (location and routing), Netflix
(streaming), and wearable technology (personal sensors and health/fitness data).
Product internals below are illustrative industry patterns, not claims about any
company's private implementation.

## How to use this guide

1. Pick a topic from the [index](#index).
2. Try answering each question aloud before reading its concise answer.
3. Use the application examples to explain *why* a technology matters.
4. For a system-design interview, trace a user action through the [data lifecycle](#the-data-lifecycle) and [reference architecture](#application-architecture-at-a-glance).

## Index

| # | Topic | # | Topic |
|---:|---|---:|---|
| 1 | [Devices and hardware](#1-devices-and-hardware) | 14 | [Data engineering](#14-data-engineering) |
| 2 | [Operating systems](#2-operating-systems) | 15 | [Analytics and business intelligence](#15-analytics-and-business-intelligence) |
| 3 | [Application ecosystem](#3-application-ecosystem) | 16 | [Multimedia and digital content](#16-multimedia-and-digital-content) |
| 4 | [Frontend engineering](#4-frontend-engineering) | 17 | [Software testing and quality](#17-software-testing-and-quality) |
| 5 | [Backend engineering](#5-backend-engineering) | 18 | [Observability and monitoring](#18-observability-and-monitoring) |
| 6 | [Databases and storage](#6-databases-and-storage) | 19 | [Distributed systems](#19-distributed-systems) |
| 7 | [Infrastructure](#7-infrastructure) | 20 | [Software architecture](#20-software-architecture) |
| 8 | [Cloud computing](#8-cloud-computing) | 21 | [Automation and robotics](#21-automation-and-robotics) |
| 9 | [AI and machine learning](#9-ai-and-machine-learning) | 22 | [Blockchain and Web3](#22-blockchain-and-web3) |
| 10 | [Quantum computing](#10-quantum-computing) | 23 | [Digital business and e-commerce](#23-digital-business-and-e-commerce) |
| 11 | [DevOps and platform engineering](#11-devops-and-platform-engineering) | 24 | [Research and emerging technology](#24-research-and-emerging-technology) |
| 12 | [Cybersecurity and privacy](#12-cybersecurity-and-privacy) | 25 | [Healthcare](#25-healthcare) |
| 13 | [Networking and communication](#13-networking-and-communication) | 26 | [Banking and finance](#26-banking-and-finance) |

## The data lifecycle

Data creates value when it can be collected for a clear purpose, moved reliably,
transformed correctly, stored appropriately, protected, and used to improve a
service or decision. Each stage has its own quality, cost, privacy, and reliability
requirements.

```mermaid
flowchart LR
    A[Create: devices, users, services] --> B[Transmit: networks and APIs]
    B --> C[Process: application and data pipelines]
    C --> D[Store: databases, object stores, warehouses]
    D --> E[Secure: identity, policy, encryption]
    E --> F[Use: products, analytics, automation]
    F --> G[Learn: feedback and measurement]
    G --> A
```

### Application architecture at a glance

This conceptual architecture applies to an online store, video service, code-hosting
platform, maps product, streaming service, or wearable companion app. Real systems
vary; select components based on requirements rather than copying the whole diagram.

```mermaid
flowchart TB
    U[Customer, creator, developer, or wearer] --> C[Web, mobile, device client]
    C --> E[Edge: DNS, CDN, TLS, rate limits]
    E --> G[API gateway or backend-for-frontend]
    G --> S[Domain services]
    S --> DB[(Operational databases)]
    S --> O[(Object and media storage)]
    S --> Q[Event queue or stream]
    Q --> P[Validated data pipelines]
    P --> W[(Warehouse or lake)]
    W --> A[Analytics, recommendations, reporting]
    A --> S
    I[Identity, authorization, privacy controls] -. policy .-> G
    I -. policy .-> S
    M[Logs, metrics, traces, alerts] -. observe .-> E
    M -. observe .-> G
    M -. observe .-> S
```

**Example traces:** an Amazon-style purchase records an order and payment outcome;
a YouTube/Netflix-style play request resolves metadata and streams media via a CDN;
a GitHub-style push stores repository objects and emits workflow events; a Maps-style
route request combines location, map, and traffic data; a wearable batches sensor
readings and syncs them with user consent.

### Small practical snippets

**A typed event contract** makes tracking events easier to validate and evolve:

```ts
type AppEvent =
  | { type: "product_viewed"; itemId: string; occurredAt: string }
  | { type: "video_started"; videoId: string; occurredAt: string }
  | { type: "route_requested"; originCell: string; occurredAt: string };

function publish(event: AppEvent): void {
  // Validate consent and schema before sending to an authenticated event endpoint.
  console.log("event queued", event.type, event.occurredAt);
}
```

**A simple analytics query** measures daily successful checkout events without
selecting personal identifiers:

```sql
SELECT DATE(occurred_at) AS event_day, COUNT(*) AS completed_checkouts
FROM app_events
WHERE event_name = 'checkout_completed'
  AND occurred_at >= CURRENT_DATE - INTERVAL '7' DAY
GROUP BY DATE(occurred_at)
ORDER BY event_day;
```

> Adapt date arithmetic and event names to your database and schema. In production,
> define the metric, deduplicate events, validate data quality, and enforce access
> and retention policies.

---

## 1. Devices and hardware

**In practice:** phones and computers power Amazon, YouTube, GitHub, Netflix, and
Maps clients; wearable sensors generate readings that a paired phone may sync.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is hardware? | The physical components that compute, sense, store, or communicate data. |
| 2 | How do CPU and RAM differ? | CPU executes instructions; RAM holds active working data temporarily. |
| 3 | What is a sensor? | A component that converts a physical condition—such as motion or temperature—into a signal. |
| 4 | What makes an embedded device different? | It is designed for a focused role, often with constrained memory, power, and interfaces. |
| 5 | Why does a wearable need power management? | Battery capacity is limited, so sampling and radio use must be balanced with useful measurements. |
| 6 | What is firmware? | Software close to the hardware that initializes and controls a device's components. |
| 7 | How do edge devices help? | They can filter, summarize, or act on data near where it is produced, reducing delay and network use. |
| 8 | What is a hardware interface? | A defined way for components to exchange data, such as USB, Bluetooth, or a sensor bus. |
| 9 | What should be considered when collecting sensor data? | Calibration, sampling rate, missing readings, clock accuracy, consent, and safe storage. |
| 10 | How would you troubleshoot a wearable that stops syncing? | Check battery, pairing, permissions, timestamps, connectivity, app logs, and retry behavior in that order. |

## 2. Operating systems

**In practice:** operating systems schedule app work, isolate processes, and expose
network, file, and sensor APIs on servers, phones, and wearable devices.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What does an operating system do? | It manages hardware resources and provides services and abstractions to applications. |
| 2 | What is a process? | An executing program with its own address space and operating-system resources. |
| 3 | What is a thread? | A schedulable execution path within a process that usually shares that process's memory. |
| 4 | What is virtual memory? | An abstraction that gives processes protected address spaces backed by physical memory and storage. |
| 5 | Why use a real-time operating system? | It provides predictable response timing for workloads with deadlines, such as some device-control tasks. |
| 6 | What is a system call? | A controlled request from an application to an operating-system service. |
| 7 | How does an OS isolate applications? | Through process boundaries, permissions, memory protection, and resource controls. |
| 8 | Why do mobile apps need permissions? | Access to sensitive capabilities—such as location or motion sensors—must be controlled and visible to users. |
| 9 | What is a container compared with a virtual machine? | A container shares the host kernel; a VM runs a guest OS on virtualized hardware. |
| 10 | What would you inspect when a server app is slow? | CPU, memory pressure, disk and network I/O, process/thread health, and OS-level logs. |

## 3. Application ecosystem

**In practice:** e-commerce, video, maps, code collaboration, and wearable companion
apps combine clients, APIs, identity, data stores, and integrations.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is an application ecosystem? | The connected clients, services, data, platforms, and partners that deliver a product experience. |
| 2 | How does SaaS differ from desktop software? | SaaS is typically hosted and accessed as a service; desktop software runs primarily on a user's computer. |
| 3 | What is a mobile application? | Software designed for a mobile operating system and its device capabilities and constraints. |
| 4 | Why expose an API? | An API gives clients or partners a stable, controlled contract to use product capabilities. |
| 5 | What is a third-party integration? | A connection to an external service, requiring clear contracts, permissions, and failure handling. |
| 6 | How can an app support multiple clients? | Share domain APIs while tailoring presentation and device-specific behavior to each client. |
| 7 | What is a user journey? | The sequence of user interactions that accomplishes a goal, such as finding and purchasing an item. |
| 8 | How would you improve a video app's experience? | Measure startup time, playback failures, search success, accessibility, and user feedback. |
| 9 | What is a product event? | A structured record of a meaningful action, such as a route request or completed checkout. |
| 10 | How do you evolve an application safely? | Version contracts, preserve compatibility where needed, test migrations, and monitor adoption and failures. |

## 4. Frontend engineering

**In practice:** frontend code renders product pages, video controls, route views,
repository screens, and wearable dashboards while managing user input accessibly.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What does frontend engineering cover? | The client-side interface, interaction, accessibility, and communication with backend services. |
| 2 | What is semantic HTML? | Markup that expresses the meaning and structure of content, helping browsers and assistive technology. |
| 3 | What is responsive design? | Layout and interaction that adapt to different screen sizes and input modes. |
| 4 | Why is accessibility important? | It makes the product usable by people with different abilities and often improves usability for everyone. |
| 5 | What is client-side state? | Data needed to render or interact with the current UI, such as selected filters or playback state. |
| 6 | How should a frontend handle API errors? | Show an understandable state, preserve recoverable input, and offer a safe retry where appropriate. |
| 7 | What is lazy loading? | Deferring nonessential resources until they are needed, reducing initial load work. |
| 8 | How can a map UI remain usable on mobile? | Optimize touch targets, progressive detail, loading states, and alternatives to color-only cues. |
| 9 | What are XSS and a key defense? | Cross-site scripting injects executable content; context-aware output encoding and safe rendering reduce risk. |
| 10 | How do you measure frontend performance? | Track user-centric loading and interaction metrics, then test on representative devices and networks. |

## 5. Backend engineering

**In practice:** backend services validate orders, serve video metadata, coordinate
repository operations, calculate routes, and synchronize wearable readings.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What does a backend do? | Implements server-side business rules, data access, integrations, and APIs. |
| 2 | What makes an API RESTful? | It uses resource-oriented representations and standard HTTP semantics; real APIs may apply the style selectively. |
| 3 | What is input validation? | Checking that incoming values match expected shape, range, and business rules before processing. |
| 4 | What is idempotency? | Repeating an operation with the same key or request does not create unintended duplicate effects. |
| 5 | Why use a queue in a backend? | It decouples work, absorbs bursts, and enables asynchronous processing with retry and failure handling. |
| 6 | What is a service boundary? | A defined responsibility and interface separating one part of a system from another. |
| 7 | How should a checkout avoid duplicate charges? | Use idempotency keys, durable order state, and reconciliation with the payment provider. |
| 8 | What is authentication versus authorization? | Authentication establishes identity; authorization decides what that identity may do. |
| 9 | Why set timeouts on dependencies? | To prevent stalled calls from consuming resources indefinitely and worsening an outage. |
| 10 | How do you handle partial failure? | Define timeouts, retries with limits, fallback or compensation, and observable error states. |

## 6. Databases and storage

**In practice:** an application may store orders or repository metadata in a database,
large media in object storage, and frequently reused results in a cache.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | When is a relational database a good fit? | For structured records and relationships that benefit from constraints and transactional queries. |
| 2 | When might a NoSQL store help? | When access patterns, scale, or flexible data shape favor a specialized nonrelational model. |
| 3 | What is a database index? | An auxiliary structure that speeds selected queries at the cost of storage and write work. |
| 4 | What does ACID mean? | Atomicity, consistency, isolation, and durability—properties associated with reliable transactions. |
| 5 | What is a cache? | A faster, usually derived copy of data; its invalidation and staleness policy must be explicit. |
| 6 | What is object storage suited for? | Large unstructured objects such as images, video segments, and backups. |
| 7 | What is a data warehouse? | A store optimized for curated analytical queries across integrated datasets. |
| 8 | How do backups differ from replication? | Backups support recovery from historical states; replication improves availability but can copy mistakes too. |
| 9 | How should personal data be retained? | Keep only what is needed for a defined purpose and period, with deletion and access controls. |
| 10 | How would you choose storage for video playback? | Store media as durable objects, deliver cached segments through a CDN, and keep metadata separately queryable. |

## 7. Infrastructure

**In practice:** compute, memory, storage, networking, and facilities support every
application, from code hosting to a sensor-sync service.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is infrastructure? | The compute, network, storage, and operational foundation on which software runs. |
| 2 | What is virtualization? | Abstracting physical resources into logical compute, storage, or network resources. |
| 3 | What is a container? | A packaged process with its dependencies and isolated resource view, sharing the host kernel. |
| 4 | What is capacity planning? | Estimating resource needs from demand, growth, redundancy, and performance targets. |
| 5 | Why use load balancing? | To distribute requests across healthy instances and improve capacity and availability. |
| 6 | What is high availability? | Designing to keep a service usable despite specified component or location failures. |
| 7 | How do latency and throughput differ? | Latency is time per operation; throughput is completed work per unit time. |
| 8 | What is a data center's role? | It provides physical facilities, power, cooling, connectivity, and hardware for compute services. |
| 9 | Why separate environments? | Development, test, and production separation reduces accidental impact and supports controlled releases. |
| 10 | What should infrastructure monitoring show? | Utilization, saturation, errors, availability, capacity trends, and service-level outcomes. |

## 8. Cloud computing

**In practice:** cloud services can host APIs and managed databases, while object
storage and CDNs deliver media or map assets to users around the world.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is cloud computing? | On-demand access to configurable computing resources, commonly billed by use. |
| 2 | What is the shared-responsibility model? | The provider secures the cloud infrastructure; customers remain responsible for their configuration, data, and identities. |
| 3 | What is serverless? | A cloud execution model where the provider manages much of the server provisioning and scaling. |
| 4 | What is a managed database? | A provider-operated database service that automates some maintenance while leaving data and configuration decisions to the customer. |
| 5 | What is a hybrid cloud? | An architecture spanning private/on-premises infrastructure and public cloud services. |
| 6 | How can cloud costs be controlled? | Tag resources, set budgets, right-size capacity, remove unused resources, and review data-transfer and storage costs. |
| 7 | Why use multiple availability zones? | To reduce dependence on a single failure domain within a cloud region. |
| 8 | What is a CDN? | A distributed cache and delivery network that serves content closer to users. |
| 9 | What is infrastructure as code? | Version-controlled definitions used to create and change infrastructure repeatably. |
| 10 | What should guide cloud-provider selection? | Workload needs, security, reliability, compliance, skills, integration, portability, and total cost. |

## 9. AI and machine learning

**In practice:** recommendation, search ranking, fraud detection, traffic estimates,
video discovery, and wearable trend analysis are possible ML use cases—not guarantees
about any named product's internal systems.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is machine learning? | Methods that learn patterns from data to make predictions or decisions. |
| 2 | How do supervised and unsupervised learning differ? | Supervised methods learn from labeled examples; unsupervised methods find structure without target labels. |
| 3 | What is a feature? | An input representation used by a model, such as recent viewing activity or road conditions. |
| 4 | What is overfitting? | A model fits training examples too closely and performs poorly on unseen data. |
| 5 | Why separate training and test data? | To estimate generalization on data not used to fit the model. |
| 6 | What is a recommendation system? | A system that ranks or suggests items using signals such as user context and item properties. |
| 7 | What is model drift? | A change in data or relationships that makes deployed model performance degrade over time. |
| 8 | How can an ML system be evaluated? | Choose task-appropriate offline metrics and validate real-world outcomes, safety, and subgroup performance. |
| 9 | What are LLM risks in an application? | Hallucination, prompt injection, privacy leakage, bias, and unpredictable cost or latency. |
| 10 | How could wearable data support ML responsibly? | Use explicit consent, minimize data, validate sensor quality, assess bias, and keep outputs appropriately cautious. |

## 10. Quantum computing

**In practice:** quantum computing is an emerging field, not a drop-in replacement
for conventional databases, web backends, or recommendation services.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is a qubit? | A quantum information unit whose state can be a superposition of basis states. |
| 2 | How does a qubit differ from a classical bit? | A classical bit is 0 or 1; a qubit's state follows quantum mechanics and measurement yields a result. |
| 3 | What is superposition? | A quantum state can combine basis states, with amplitudes that affect measurement probabilities. |
| 4 | What is entanglement? | A joint quantum state with correlations that cannot be described as independent states of its parts. |
| 5 | What is a quantum gate? | An operation that transforms one or more qubit states. |
| 6 | What is decoherence? | Loss of quantum-state behavior through interaction with the environment. |
| 7 | Does quantum computing make every workload faster? | No; useful speedups are problem-specific and often require fault-tolerant hardware not yet broadly available. |
| 8 | What is a quantum algorithm? | A procedure designed to use quantum operations for a particular computational task. |
| 9 | What is quantum simulation? | Using a controllable quantum system to model aspects of another quantum system. |
| 10 | What practical concern should software teams track? | Cryptographic transition planning, especially migration to standardized post-quantum cryptography where required. |

## 11. DevOps and platform engineering

**In practice:** teams can automate tests and deployment for a GitHub-hosted service,
or provide reusable pipelines and templates for commerce and streaming teams.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is DevOps? | A set of practices that improves collaboration and feedback between software development and operations. |
| 2 | What is CI? | Continuous integration frequently validates changes through automated builds and tests. |
| 3 | What is CD? | Continuous delivery/deployment automates preparing or releasing tested changes. |
| 4 | What is version control? | A system for recording, comparing, and collaborating on changes to files and source code. |
| 5 | What is a deployment pipeline? | A sequence of automated checks and promotion steps from change to release. |
| 6 | What is Kubernetes used for? | Orchestrating containerized workloads, including scheduling, service discovery, and health management. |
| 7 | What is platform engineering? | Building internal tools and supported paths that make product teams more effective and consistent. |
| 8 | Why use deployment rollbacks? | To restore a known-good version quickly when a release causes unacceptable problems. |
| 9 | What is a feature flag? | A runtime control that selectively enables behavior without requiring a new deployment. |
| 10 | How do you assess a delivery process? | Track lead time, deployment frequency, change failure rate, and recovery time alongside product outcomes. |

## 12. Cybersecurity and privacy

**In practice:** protect account credentials, purchase data, code, location history,
viewing activity, and sensitive wearable readings through layered controls.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is the CIA triad? | Confidentiality, integrity, and availability: three core information-security objectives. |
| 2 | What is encryption at rest and in transit? | At-rest encryption protects stored data; in-transit encryption protects data moving between endpoints. |
| 3 | What is least privilege? | Give each identity only the minimum permissions needed for its task and duration. |
| 4 | How do authentication and authorization differ? | Authentication verifies identity; authorization evaluates permitted actions on resources. |
| 5 | What is multi-factor authentication? | Verifying identity with more than one factor, such as a password and a security key. |
| 6 | What is threat modeling? | Identifying assets, trust boundaries, threats, and mitigations before or during design. |
| 7 | What is data minimization? | Collecting and retaining only the data necessary for a stated purpose. |
| 8 | How should a location feature protect privacy? | Explain use, request permission, minimize precision and retention, and provide user controls. |
| 9 | What is a security incident response plan? | A prepared process to detect, contain, investigate, recover, and learn from security events. |
| 10 | How do you secure an API? | Authenticate callers, authorize each resource action, validate input, rate-limit, log safely, and manage secrets securely. |

## 13. Networking and communication

**In practice:** networking moves a purchase request, video segment, repository
update, map tile, or wearable sync between devices and services.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is DNS? | A distributed naming system that resolves domain names to network records such as IP addresses. |
| 2 | What does TCP provide? | A reliable, ordered byte stream between endpoints, with congestion control. |
| 3 | What is IP responsible for? | Addressing and forwarding packets across interconnected networks. |
| 4 | What is HTTP? | An application-layer request/response protocol used by web clients and services. |
| 5 | Why use HTTPS? | It protects HTTP traffic with TLS, providing encryption and server authentication. |
| 6 | What is a WebSocket useful for? | Long-lived, bidirectional communication when an application needs interactive updates. |
| 7 | What is latency? | The time taken for data or a request to travel and be processed. |
| 8 | What is a network timeout? | A limit after which a caller stops waiting for a response. |
| 9 | How does a CDN improve video delivery? | It caches content near viewers, reducing origin load and often improving delivery time. |
| 10 | How can a wearable sync reliably on intermittent networks? | Queue bounded data locally, use secure resumable uploads, deduplicate, and expose sync status. |

## 14. Data engineering

**In practice:** data pipelines can validate commerce events, process video engagement,
index repository activity, aggregate traffic signals, or sync opted-in device readings.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is ETL? | Extract, transform, load: transform data before loading it to its destination. |
| 2 | What is ELT? | Extract, load, transform: load raw data first and transform it in the target platform. |
| 3 | What is a data pipeline? | A repeatable flow that collects, validates, transforms, and delivers data. |
| 4 | Batch versus streaming: when choose each? | Batch suits bounded periodic work; streaming suits continuously arriving data and low-latency needs. |
| 5 | What is data quality? | Fitness for use across dimensions such as completeness, accuracy, consistency, and timeliness. |
| 6 | What is schema evolution? | Changing a data contract while managing compatibility between producers and consumers. |
| 7 | Why use a message broker? | It buffers and distributes events between producers and consumers with decoupling and replay options. |
| 8 | What is idempotent pipeline processing? | Reprocessing the same input produces the same intended result without duplicated side effects. |
| 9 | How do you handle late-arriving events? | Define event-time windows, allowed lateness, correction strategy, and downstream reprocessing behavior. |
| 10 | How do you protect sensitive pipeline data? | Classify it, minimize fields, restrict access, encrypt transfers/storage, and define retention and deletion. |

## 15. Analytics and business intelligence

**In practice:** teams may study checkout completion, playback quality, code-review
time, route accuracy, or opt-in activity trends to improve a product.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is business intelligence? | Methods and tools that turn trusted data into reports and decision support. |
| 2 | What is a KPI? | A defined measure linked to an important objective, with an owner and interpretation. |
| 3 | What is a dashboard? | A focused visual view of metrics and trends for a particular audience or decision. |
| 4 | Why define metrics carefully? | Ambiguous definitions create inconsistent reporting and can reward the wrong behavior. |
| 5 | What is a cohort? | A group sharing a characteristic or starting event, analyzed over time. |
| 6 | What is an A/B test? | A controlled comparison of variants, ideally with random assignment and a predefined outcome. |
| 7 | Correlation versus causation? | Correlation is association; causation requires evidence that a change produced the outcome. |
| 8 | How can a metric be gamed? | Optimizing a proxy—such as clicks—can harm real user value unless balanced with guardrails. |
| 9 | What makes a chart effective? | It matches the question and data, labels units clearly, and avoids misleading scales. |
| 10 | What checks belong before publishing a report? | Validate lineage, freshness, definitions, access, anomalies, and the intended audience. |

## 16. Multimedia and digital content

**In practice:** YouTube and Netflix-like experiences process video and audio; maps
use images and tiles; a wearable app may visualize sensor data.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is a codec? | An algorithm for encoding and decoding media, often balancing quality, size, and compute. |
| 2 | What is transcoding? | Converting media into another format, bitrate, resolution, or codec. |
| 3 | Why use adaptive bitrate streaming? | The client can select among media variants as bandwidth and device conditions change. |
| 4 | What is a media container? | A file format that packages streams and metadata, such as audio, video, and subtitles. |
| 5 | Why generate thumbnails? | They provide visual previews and can improve browsing when selected and delivered efficiently. |
| 6 | What is a content delivery network's role? | Cache and deliver media and static assets closer to users. |
| 7 | How can captions improve a video product? | Captions support deaf and hard-of-hearing users, noisy settings, and comprehension. |
| 8 | What is metadata in a media system? | Descriptive and technical fields used to identify, search, organize, and deliver content. |
| 9 | How do you protect uploaded media? | Validate type and size, scan where appropriate, control access, and process in isolated services. |
| 10 | What should a streaming quality metric include? | Startup delay, rebuffering, playback failures, resolution changes, and user/device context. |

## 17. Software testing and quality

**In practice:** test a checkout flow, video playback, repository permissions, route
planning, or sensor-sync behavior at the right level and under realistic failures.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is a unit test? | A focused check of a small unit in isolation, typically fast and deterministic. |
| 2 | What is an integration test? | A check that multiple components work together across a boundary. |
| 3 | What is an end-to-end test? | A test of a user-visible flow through most or all of the application stack. |
| 4 | What is regression testing? | Rechecking existing behavior to catch unintended breakage from changes. |
| 5 | What is a test pyramid? | A strategy favoring many fast lower-level tests and fewer broad, slower tests. |
| 6 | Why test failure paths? | Timeouts, invalid input, and dependency failures often reveal bugs happy-path tests miss. |
| 7 | What is performance testing? | Measuring behavior under expected or stressed load, including latency and resource use. |
| 8 | What is a flaky test? | A test that produces inconsistent results without relevant code changes, undermining trust. |
| 9 | How do you test wearable sensor features? | Use known fixtures, missing/noisy samples, device variations, permissions, and sync interruptions. |
| 10 | What does a quality gate do? | Blocks promotion when agreed checks—such as tests, policy, or vulnerability scans—fail. |

## 18. Observability and monitoring

**In practice:** operators need to see whether checkout, playback, code operations,
route responses, and device synchronization are healthy for users.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is observability? | The ability to infer system behavior from its emitted telemetry. |
| 2 | What are the three common telemetry signals? | Logs, metrics, and traces; each helps answer different diagnostic questions. |
| 3 | What is a metric? | A numeric measurement recorded over time, such as request latency or error rate. |
| 4 | What is a distributed trace? | A linked view of work across services for one request or operation. |
| 5 | What makes a useful alert? | It signals actionable user or service impact, with an owner and response guidance. |
| 6 | What is an SLI? | A service-level indicator: a measured reliability or performance outcome. |
| 7 | What is an SLO? | A target for an SLI over a defined period. |
| 8 | Why avoid high-cardinality metric labels? | Too many unique label combinations increase cost and can overwhelm monitoring systems. |
| 9 | How should telemetry handle personal data? | Exclude or redact sensitive values, restrict access, and set retention deliberately. |
| 10 | What belongs in a post-incident review? | Impact, timeline, contributing conditions, detection gaps, and owned follow-up actions without blame. |

## 19. Distributed systems

**In practice:** large commerce, media, code-hosting, and maps products may distribute
work across services, regions, queues, and storage systems.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is a distributed system? | Multiple networked components cooperate to provide a service. |
| 2 | What is eventual consistency? | Replicas may temporarily differ but are expected to converge if updates stop. |
| 3 | What is a partition? | A communication failure that prevents parts of a distributed system from exchanging messages. |
| 4 | Why are retries risky? | They can amplify overload or repeat non-idempotent actions; use limits, backoff, and idempotency. |
| 5 | What is a message queue? | A buffer that enables asynchronous producer-consumer communication. |
| 6 | What is a saga? | A sequence of local transactions coordinated with compensating actions for distributed workflows. |
| 7 | What is a circuit breaker? | A control that temporarily stops calls to a failing dependency to limit cascading failure. |
| 8 | Why is exactly-once processing difficult? | Failures between processing and acknowledgment can cause replay; practical systems use deduplication and idempotent effects. |
| 9 | How do you make a service resilient? | Use redundancy, bounded timeouts, controlled retries, isolation, graceful degradation, and recovery tests. |
| 10 | How would you handle a failed payment event? | Persist the state, retry safely, reconcile with the provider, and expose a clear unresolved status. |

## 20. Software architecture

**In practice:** architecture decides boundaries and trade-offs for serving a map
route, a video stream, a repository push, or a transaction safely at scale.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is software architecture? | The important structures, boundaries, and decisions that shape a system and its evolution. |
| 2 | What is a monolith? | An application deployed as a cohesive unit; it can still have well-defined internal modules. |
| 3 | What is a microservice? | A separately deployable service organized around a bounded responsibility, with added operational complexity. |
| 4 | When should you choose microservices? | When independent ownership, deployment, or scaling benefits justify distributed-system costs. |
| 5 | What is domain-driven design? | An approach that uses domain models and boundaries to align software with business concepts. |
| 6 | What is separation of concerns? | Keeping distinct responsibilities apart to make change and reasoning more manageable. |
| 7 | How do you design for scale? | Measure bottlenecks, define load and SLOs, then scale the constrained tier and data path. |
| 8 | What is graceful degradation? | Preserving core functionality when optional components or dependencies are unavailable. |
| 9 | How should architecture decisions be documented? | Record context, options, trade-offs, decision, and conditions that would trigger reconsideration. |
| 10 | What is a good starting point for system design? | Clarify users, functional scope, scale, constraints, data, failure modes, and success measures. |

## 21. Automation and robotics

**In practice:** automation can handle warehouse movement, manufacturing, repetitive
business workflows, or permitted device-side responses to sensor conditions.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is automation? | Using software or machines to perform tasks with reduced manual intervention. |
| 2 | What is robotics? | Engineering machines that sense, compute, and act in a physical environment. |
| 3 | What is a control loop? | A cycle that measures system state, compares it with a target, and adjusts an action. |
| 4 | What is robotic process automation? | Software bots that automate repetitive, rule-based interactions with digital systems. |
| 5 | Why is sensor calibration important? | Incorrect measurements can lead to incorrect decisions or unsafe actions. |
| 6 | What is a digital twin? | A digital representation connected to a physical asset or process for analysis or operation. |
| 7 | What should a robot do when a sensor fails? | Move to a defined safe state, report the fault, and avoid unverified actions. |
| 8 | How can automation be monitored? | Track task success, exceptions, latency, safety interlocks, and human override events. |
| 9 | What makes industrial automation challenging? | Real-time constraints, physical hazards, legacy integration, and the need for high availability. |
| 10 | How should people remain in the loop? | Define decision authority, escalation conditions, override controls, and auditable actions. |

## 22. Blockchain and Web3

**In practice:** blockchain is a specialized design choice for shared records among
parties; it is not automatically suitable for ordinary commerce, media, or health data.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is a blockchain? | A replicated ledger where blocks of records are linked using cryptographic hashes and a consensus protocol. |
| 2 | What is a smart contract? | Program logic deployed to and executed by a blockchain platform. |
| 3 | What is consensus? | A protocol that helps participants agree on ledger state under defined assumptions. |
| 4 | What is a decentralized application? | An application that uses decentralized infrastructure for some data or execution functions. |
| 5 | Why are transactions sometimes irreversible? | Finality rules and distributed replication can make reversal difficult; application recovery must be planned. |
| 6 | What is a wallet? | Software or hardware that manages cryptographic keys used to authorize transactions. |
| 7 | Why should private data usually stay off-chain? | Public or replicated records are difficult to erase and may expose sensitive information permanently. |
| 8 | What are smart-contract risks? | Logic defects, key compromise, unsafe assumptions, and costly or difficult upgrades. |
| 9 | When might a shared ledger be useful? | When multiple parties need a common auditable state and do not rely on one trusted operator. |
| 10 | What should be compared before choosing blockchain? | Governance, privacy, throughput, cost, recovery, trust model, and a conventional database alternative. |

## 23. Digital business and e-commerce

**In practice:** Amazon-style commerce illustrates catalog, search, cart, checkout,
payment, inventory, fulfillment, delivery, and customer-support data flows.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What are core e-commerce components? | Product catalog, discovery, cart, checkout, payment, inventory, fulfillment, and support. |
| 2 | How should a cart be modeled? | As durable user-associated state with clear pricing, availability, and expiration behavior. |
| 3 | Why separate order and payment states? | A payment can be pending or fail while the order workflow still needs a durable status. |
| 4 | How do you prevent overselling? | Reserve inventory atomically or with a well-defined allocation and reconciliation process. |
| 5 | What is a payment gateway? | A service that securely coordinates payment authorization or processing with payment networks. |
| 6 | What data helps improve product discovery? | Catalog quality, relevant search terms, availability, and consented interaction signals. |
| 7 | What is a supply chain? | The connected processes and organizations that source, move, store, and deliver goods. |
| 8 | How can a retailer handle checkout retries? | Use idempotent operations, durable state, and reconciliation so retries do not duplicate orders or charges. |
| 9 | Which metrics help assess checkout? | Conversion, payment success, latency, abandonment, fulfillment accuracy, and refund or cancellation rates. |
| 10 | How should e-commerce protect customer trust? | Secure accounts and payments, explain data use, honor preferences, and resolve failures transparently. |

## 24. Research and emerging technology

**In practice:** edge computing, digital twins, spatial computing, and bioinformatics
can extend applications but need evidence-based use cases and careful data handling.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is edge computing? | Processing data near its source to reduce latency, bandwidth use, or dependence on a remote service. |
| 2 | What is a digital twin? | A digital model linked to a real asset or process, updated for analysis or operational insight. |
| 3 | What is spatial computing? | Computing that interprets or presents information in relation to physical space. |
| 4 | What is bioinformatics? | Applying computational methods to biological data, such as genomic sequences. |
| 5 | Why prototype emerging technology? | To test feasibility, user value, risks, cost, and operational assumptions before broad investment. |
| 6 | How should a research result be evaluated? | Examine methodology, dataset, baselines, reproducibility, uncertainty, and independent validation. |
| 7 | What is a proof of concept? | A small experiment that tests whether a specific technical premise is feasible. |
| 8 | What makes edge processing useful for wearables? | Local summaries can reduce transmission and latency, while consent and device limits remain important. |
| 9 | What risks accompany spatial data? | It can reveal sensitive locations or surroundings, so collection and retention need strong safeguards. |
| 10 | How do you decide whether to adopt a new technology? | Compare demonstrated value and maturity against integration, skill, security, compliance, and lifecycle costs. |

## 25. Healthcare

**In practice:** healthcare systems handle electronic records, images, prescriptions,
and possibly patient-authorized wearable measurements; safety and confidentiality are
central design requirements.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is an electronic health record? | A digital system for managing a person's clinical information across care workflows. |
| 2 | Why is healthcare interoperability important? | Authorized providers need to exchange understandable, accurate information across systems. |
| 3 | What is clinical data privacy? | Protecting health information through lawful purpose, access controls, minimization, and appropriate handling. |
| 4 | How should medical images be stored? | Preserve image fidelity and associated metadata with controlled access, backup, and interoperable formats. |
| 5 | What is a clinical decision-support system? | Software that presents relevant information or recommendations to support—not silently replace—clinical judgment. |
| 6 | What should be considered for wearable health data? | Measurement limitations, consent, security, accuracy, clinical context, and clear non-diagnostic messaging where appropriate. |
| 7 | Why is data provenance important in healthcare? | Clinicians need to understand where data came from, when it was recorded, and how it changed. |
| 8 | What is an audit trail? | A record of access or changes that supports accountability and investigation. |
| 9 | How should healthcare data be shared? | Use authorized, purpose-limited exchange with identity verification and appropriate safeguards. |
| 10 | How do you test a healthcare workflow? | Validate safety-critical paths, permissions, edge cases, accessibility, interoperability, and recovery with representative test data. |

## 26. Banking and finance

**In practice:** financial systems process accounts, transfers, card payments, credit
decisions, and ledger entries while balancing security, auditability, and availability.

| # | Interview question | Concise answer |
|---:|---|---|
| 1 | What is a financial ledger? | A record of financial entries designed to preserve balances and transaction history. |
| 2 | Why are financial transactions auditable? | A traceable history supports reconciliation, accountability, operations, and regulatory obligations. |
| 3 | What is transaction reconciliation? | Comparing records across systems to identify and resolve mismatches. |
| 4 | How can a transfer avoid duplicate execution? | Use unique idempotency identifiers, durable state transitions, and reconciliation. |
| 5 | What is a credit score? | A model-based measure of credit risk derived from permitted financial information. |
| 6 | What is fraud detection? | Identifying suspicious patterns for review or intervention while managing false positives and fairness. |
| 7 | Why use strong authentication for banking? | Financial actions have high impact, so identity assurance and risk-based controls are essential. |
| 8 | What is least privilege in financial systems? | Limit staff and service access to the minimum data and actions required for their role. |
| 9 | How should a payment outage be handled? | Preserve transaction state, avoid unsafe retries, communicate status, and reconcile once dependencies recover. |
| 10 | What qualities matter most in a financial system? | Correctness, confidentiality, integrity, availability, auditability, and clear recovery procedures. |

---

## Cross-topic interview checklist

When asked to design or explain any of these systems, structure your answer:

1. **Users and goals:** Who uses it, and what outcome matters?
2. **Requirements:** What is functional, and what are the latency, scale, privacy, and availability targets?
3. **Data:** What is created, where is it authoritative, and how is quality maintained?
4. **Architecture:** What are the client, API, service, storage, and event boundaries?
5. **Failure modes:** What happens on timeout, duplicate request, stale data, or partial outage?
6. **Security:** Who can access which data, for what purpose, and for how long?
7. **Operations:** How will teams deploy, observe, recover, and control cost?
8. **Trade-offs:** State what you chose, what you gave up, and what new evidence could change the decision.

## Further reading

These public references are useful starting points; apply the version and regulations
relevant to your project.

- [MDN Web Docs](https://developer.mozilla.org/) — web platform, HTTP, HTML, CSS, and JavaScript.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — common web application security risks.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — cybersecurity risk management guidance.
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework) — privacy risk management guidance.
- [Cloud Adoption Framework (AWS)](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html) — cloud concepts and service overview.
- [Google SRE Book](https://sre.google/sre-book/table-of-contents/) — reliability engineering and operations.
- [Kubernetes Documentation](https://kubernetes.io/docs/home/) — container orchestration concepts and references.
- [PostgreSQL Documentation](https://www.postgresql.org/docs/) — relational database concepts and SQL reference.
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/) — event streaming concepts.
- [W3C Web Accessibility Initiative](https://www.w3.org/WAI/) — accessibility standards and resources.
- [HL7 FHIR](https://www.hl7.org/fhir/) — healthcare data exchange standard.
- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography) — standardization information.
- [CISA Secure by Design](https://www.cisa.gov/securebydesign) — guidance for building safer technology products.

## Key takeaway

**Everything connects to data.** Devices create it; networks move it; software
transforms it; databases and storage preserve it; security and privacy protect it;
and useful products turn it into value. Good engineering makes every step
understandable, reliable, and appropriate for the people whose data is involved.
