# System Design


## Topics

1. Fundamentals

These build the foundation for understanding system design.
	•	What is System Design?
	•	Scalability vs Availability vs Performance
	•	Latency vs Throughput
	•	Vertical vs Horizontal Scaling
	•	Load Balancing Basics
	•	Caching Basics
	•	Database Basics (SQL vs NoSQL)

⸻

2. Core Concepts

Deep dive into components used to build systems.

Load Balancing
	•	Round Robin, Least Connections, IP Hashing
	•	Global Load Balancers (GSLB)
	•	L4 vs L7 Load Balancing

Caching
	•	Client-side / Server-side / CDN caching
	•	Cache Invalidation (LRU, LFU, TTL)
	•	Cache Strategies (Write-through, Write-around, Write-back)

Databases
	•	SQL vs NoSQL
	•	CAP Theorem
	•	Sharding, Replication
	•	Indexing
	•	Database Partitioning
	•	Read Replicas, Master-Slave setup

API Design
	•	REST vs GraphQL vs gRPC
	•	Rate Limiting / Throttling
	•	Authentication & Authorization (OAuth2, JWT)
	•	API Gateway

⸻

3. Scalability and Reliability

Systems need to scale and stay available.
	•	Horizontal vs Vertical Scaling
	•	CDNs (Akamai, Cloudflare)
	•	Replication & Redundancy
	•	Failover & Disaster Recovery
	•	Circuit Breaker, Retry Logic
	•	Health Checks and Heartbeats
	•	Auto Scaling (Kubernetes, AWS ASG)

⸻

4. Asynchronous Communication

For microservices and high-performance systems.
	•	Message Queues (Kafka, RabbitMQ, SQS)
	•	Event-Driven Architecture
	•	Pub/Sub Systems
	•	Task Queues
	•	Streaming Systems (Kafka, Flink, Spark Streaming)

⸻

5. Storage Systems

Data storage and retrieval at scale.
	•	File Storage (S3, Blob)
	•	Block vs Object Storage
	•	Relational DB (PostgreSQL, MySQL)
	•	NoSQL DB (MongoDB, Cassandra, DynamoDB)
	•	Search Engines (Elasticsearch, Solr)

⸻

6. System Observability

Debugging and monitoring systems.
	•	Logging (ELK Stack, Graylog)
	•	Monitoring (Prometheus, Grafana, Datadog)
	•	Tracing (OpenTelemetry, Zipkin, Jaeger)
	•	Metrics Collection

⸻

 7. Security

Keeping systems safe.
	•	HTTPS / TLS / SSL
	•	Authentication (JWT, OAuth2, SSO)
	•	Authorization (RBAC, ABAC)
	•	Input Validation / Sanitization
	•	Rate Limiting, DoS Protection
	•	Encryption at rest / in transit

⸻

 8. Microservices Architecture

Designing modular systems.
	•	Monolith vs Microservices
	•	Service Discovery (Eureka, Consul)
	•	API Gateway
	•	Service Mesh (Istio, Linkerd)
	•	Inter-Service Communication (REST/gRPC/Event-based)

⸻

9. Cloud & DevOps Integration

Modern infrastructure design.
	•	Cloud Providers (AWS, GCP, Azure)
	•	Containers (Docker)
	•	Orchestration (Kubernetes)
	•	CI/CD (Jenkins, GitHub Actions)
	•	Infrastructure as Code (Terraform, CloudFormation)

⸻

10. Advanced Design Patterns

Useful for large-scale system designs.
	•	Rate Limiter
	•	Token Bucket / Leaky Bucket Algorithm
	•	Bulkhead / Circuit Breaker
	•	Idempotency
	•	Design for Failure
	•	Backpressure Handling

⸻

11. Real-world System Design Examples

Practice is key. Try designing:
	•	URL Shortener (like bit.ly)
	•	Messaging System (like WhatsApp)
	•	Social Network Feed (like Facebook)
	•	Ride-Sharing App (like Uber)
	•	File Storage (like Dropbox, Google Drive)
	•	Search Engine
	•	E-commerce Platform
	•	Video Streaming Service (like YouTube, Netflix)
	•	Online IDE or Compiler
	•	Real-time Collaboration Tool (like Google Docs)

———

12. Data Consistency Patterns

Especially in distributed systems:
	•	Eventual Consistency
	•	Strong vs Weak Consistency
	•	Read-After-Write / Read-Your-Own-Write
	•	Distributed Transactions (2PC, SAGA Pattern)

⸻

13. Time & Ordering Challenges

Critical in real-time systems:
	•	Clock Skew
	•	Vector Clocks / Lamport Timestamps
	•	Global ID Generation (Snowflake IDs, UUIDs)

⸻

14. Data Modeling
	•	Document vs Key-Value vs Column-family vs Graph DBs
	•	Schema Design in SQL/NoSQL
	•	Denormalization in NoSQL
	•	Data Versioning

⸻

 15. Search & Indexing
	•	Full-text search (Elasticsearch, Lucene)
	•	Autocomplete systems
	•	Faceted Search
	•	Inverted Index

⸻

16. Geographic Distribution
	•	Multi-region Deployment
	•	Geo-Replication
	•	Latency-based Routing
	•	Data Sovereignty / GDPR compliance

⸻

 17. Machine Learning & AI Integration

If you’re working on AI-enabled systems:
	•	Model Serving (TensorFlow Serving, TorchServe)
	•	Model Versioning
	•	Feature Stores
	•	A/B Testing for models

⸻

18. IoT / Edge Design

If applicable to your domain:
	•	Edge computing vs cloud
	•	Device registry and shadowing
	•	Telemetry pipelines
	•	Data compression strategies

⸻

19. Cost Optimization

Important for real-world deployments:
	•	Compute & Storage cost trade-offs
	•	Spot Instances, Serverless (Lambda, Cloud Functions)
	•	Cold vs Hot data

⸻

20. Dev Experience & Internal Tools

Often overlooked:
	•	Internal Dashboards
	•	Feature Flag Management
	•	Developer Portals
	•	Self-service Infra Tools
