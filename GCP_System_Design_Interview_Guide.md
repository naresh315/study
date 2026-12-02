# Google Cloud System Design Interview Guide

36 principal-level scenarios for an architect with 19+ years in enterprise technology and roughly six years on Google Cloud. The examples draw on automotive telemetry, supplier risk, retail inventory, and insurance workflows. They are practice designs. Where a scenario uses your documented telemetry scale, other figures and design choices are interview assumptions. In spoken answers, use “I would” for hypothetical decisions and “I did” for work you can substantiate.

Each topic has a design, trade-off, and troubleshooting question. Use the spoken answers as 60–90 second outlines. Pause to draw one request path, name the bottleneck, and say how you would measure success. Targets in the scenarios are exercise inputs rather than Google Cloud guarantees. Source links appear with the relevant topic.

## 1. Requirements, sizing, and architecture decisions

### 1. Design a supplier inventory API to survive a traffic surge

**Scenario.** A supplier portal expects 1,200 requests/sec at peak, 80% reads, p95 below 250 ms, and 99.9% monthly availability. Inventory updates must prevent overselling. What design would you propose?

**Ask.** How long does peak traffic last? How stale can displayed inventory be? What operation reserves stock? Which failures count against availability?

**Say it aloud.** “I’d separate inventory visibility from reservation. For the read path I’d start with a Spring Boot API on Cloud Run behind a load balancer and add caching only where product owners accept stale results. For reservations I’d use a transactional database and a conditional stock update with an idempotency key. I’d write the reservation and an outbox event in the same transaction so downstream updates can recover independently. At 1,200 requests per second and a measured mean duration of 150 milliseconds, I’d expect about 180 concurrent requests across the service. That gives me an initial load-test target. I’d raise traffic while measuring database saturation and latency, then set scaling and admission limits based on what the database safely sustains.”

**Walkthrough.** Browser → load balancer → API → relational store. Outbox → relay → Pub/Sub → inventory read model. At 80% reads, peak input is 960 reads and 240 writes/sec before cache hits or retries. In a 30-day window, a time-based 99.9% objective allows about 43.2 minutes of unavailability. For a request-based SLO, calculate the budget from eligible requests instead. Use Cloud SQL initially if tests support it. Consider Spanner when write distribution, consistency, or regional availability requirements justify it. Validate concurrent reservations, duplicate requests, database failover, and p95 under burst traffic. Authorize reservations separately from browsing.

**Follow-ups**

- **What if reads are allowed to lag by 30 seconds?** Cache or materialize reads with a freshness timestamp. Evaluate the reservation against authoritative stock and notify the UI if the request can no longer be fulfilled.
- **What if arrivals double and mean duration triples?** Approximate concurrency becomes 2,400 × 0.45 = 1,080. Shed low-priority traffic, cap costly concurrency, and load-test the write path before increasing instance counts.

### 2. Choose an availability target for two customer journeys

**Scenario.** An insurer wants 99.99% availability for policy lookups and document export, with a fixed platform budget. What would you negotiate?

**Ask.** Which journey is customer-critical? Is the SLO measured per request or per unit of time? Can exports complete later? What outages and dependencies count?

**Say it aloud.** “I’d define separate service-level indicators for the two journeys. A lookup is successful when a valid, authorized request returns the right policy within the latency target. An export has two milestones: accepting the request durably and delivering a usable document before its deadline. That lets the UI acknowledge an export even if the workers need time to catch up. I’d attach a cost and failure-mode comparison to each design. If customers truly need lookups during a regional outage, I’d fund a tested regional failover path for those dependencies. For exports, I’d provision recovery capacity and watch age of the oldest pending job. I’d bring those trade-offs back to product and get agreement on the user-visible objectives.”

**Walkthrough.** Lookup → authenticated API → policy store. Export → durable request record → queue → worker → access-controlled object storage. A 99.99% time-based target corresponds to roughly 4.32 minutes in 30 days. A single dependency can consume that budget. Active-active lookup cuts failover delay at the cost of data placement, operational complexity, and spend. Test with synthetic journeys and measure export completion independently of API success. Keep output URLs scoped and short-lived.

**Follow-ups**

- **How do you treat legitimate 404 responses?** Count correct, timely outcomes as good when absence is valid. Track unexpected missing policies separately as correctness failures.
- **When would exports get multi-region workers?** When outage scenarios or observed recovery rates threaten the completion deadline. Prove the surviving workers can drain backlog while serving normal arrivals.

### 3. Investigate a supplier slowdown with normal CPU

**Scenario.** Portal p99 doubles during supplier uploads, but average API CPU is flat. What would you do?

**Ask.** Is the spike on a route, tenant, zone, or revision? What changed? Can uploads wait? How are APIs and uploads sharing downstream resources?

**Say it aloud.** “I’d compare slow and healthy requests using traces and break the time into queueing, connection acquisition, SQL, and external calls. An average CPU chart can hide a saturated executor or database connection pool. I’d correlate the slowdown with upload concurrency and check whether batch upserts compete with interactive traffic. For immediate relief, I’d pause or rate-limit the upload lane and confirm that portal latency recovers. If the evidence points to contention, I’d move the import into an asynchronous worker with its own concurrency and database budget. I’d validate the fix with a mixed load test where portal traffic and uploads peak together, and monitor both user latency and how long uploads wait.”

**Walkthrough.** Current flow: API and imports → shared pool or lock domain. Proposed flow: upload → Cloud Storage → queue → bounded worker → staging database → validated merge. Correlate request traces with pool waits, lock waits, and batch sizes. A dedicated writer datastore is an alternative if separate pools cannot isolate locking. Restrict upload access and keep file contents out of logs.

**Follow-ups**

- **Why not add API instances immediately?** More instances may multiply connection pressure. Increase capacity only after identifying a resource that can absorb it.
- **How do you set the importer concurrency?** Load-test several levels, reserve headroom for peak interactive traffic, and reduce batch size if lock hold time dominates.

[Google Cloud guidance on Cloud Run concurrency](https://docs.cloud.google.com/run/docs/about-concurrency) · [About maximum instances](https://docs.cloud.google.com/run/docs/configuring/max-instances-limits)

## 2. Full-stack applications and microservices

### 4. Design an Angular and Spring Boot supplier portal

**Scenario.** Suppliers browse orders, submit acknowledgments, and receive status updates. The design must isolate supplier data and handle asynchronous ERP updates.

**Ask.** What identity provider do suppliers use? Which commands require immediate confirmation? What is the ERP availability target? Can a user belong to several suppliers?

**Say it aloud.** “I’d serve the Angular app as static content and use a global application load balancer to route API traffic through the approved API management path. Spring Boot services on Cloud Run would validate identity and enforce supplier-level authorization for every resource. For a submitted acknowledgment I’d persist the command and an outbox entry together, return a durable reference, and let an ERP integration worker handle delivery and retries. The portal can query status by that reference, with a clear distinction between accepted and completed. I’d start with a backend-for-frontend only if the UI needs tailored aggregation or session handling. I’d test tenant isolation, duplicate submissions, and an ERP outage before rollout.”

**Walkthrough.** Angular → HTTPS/API ingress → BFF if needed → order service → Cloud SQL or Spanner. Order service → outbox → Pub/Sub → ERP worker. Use OIDC for users and workload identity for backend calls. Verify that the chosen Apigee networking pattern works with the front door, and constrain direct backend ingress to prevent bypass. Polling is simpler for occasional status updates. Consider server-sent events when timeliness materially improves the journey, and budget long-lived connections.

**Follow-ups**

- **Where does Apigee fit?** Use it for managed API policies, quotas, partner contracts, and API lifecycle. Keep object-level authorization in the service that owns the resource.
- **How do you handle an ERP timeout after sending a write?** Treat the outcome as unknown. Query the ERP by correlation ID or retry with a supported idempotency key. Record the final result durably.

### 5. Choose Cloud Run, GKE, or Compute Engine

**Scenario.** You need to host bursty REST APIs, long-running Kafka consumers, and a vendor integration requiring an OS agent.

**Ask.** Can each workload run in a container? Does it need continuous polling? What OS or network privileges are required? Who operates the platform?

**Say it aloud.** “I’d assign platforms by execution model. The stateless REST API is a good Cloud Run candidate because it scales with requests and the team can focus on the service. For continuously running Kafka consumers, I’d start by comparing GKE with a supported managed worker option. I’d choose based on lifecycle control, scaling signals, and how the team handles rebalances. If the vendor agent requires OS access that our managed container options don’t provide, I’d isolate it on a Compute Engine VM. Across these environments I’d standardize images where applicable, telemetry, identity, release practices, and contracts so teams can operate services consistently. I’d check measured latency, cost at sustained load, and operating effort before standardizing.”

**Walkthrough.** Cloud Run request path → database. GKE workers → Kafka and downstream services. VM → vendor endpoint through limited egress. Test consumer drain and session shutdown during pod replacement. Consider consolidating on GKE if a mature platform team can absorb the extra operations and shared scheduling materially improves utilization.

**Follow-ups**

- **How would you scale Kafka consumers?** Use partition lag and record age with safeguards against rebalance churn. Effective parallelism for a single group and topic is bounded by available partitions.
- **What would move the API to GKE?** A concrete need for scheduling, networking, or runtime control that Cloud Run cannot meet, or a demonstrated operating advantage at sustained load.

### 6. Keep retries from causing cascading failures

**Scenario.** After a service rollout, a supplier API times out and three upstream services retry. Downstream traffic triples.

**Ask.** Which layer first times out? What timeout budget is passed end to end? Which operations have side effects? How much traffic is healthy?

**Say it aloud.** “I’d trace a request through all services and count attempts per dependency. If multiple layers retry, each layer can multiply traffic during an outage. I’d stop the amplification immediately by limiting retries and isolating the affected dependency, then decide which layer should own retries. Each attempt needs a deadline that fits inside the caller’s remaining budget. For writes, I’d only retry when the operation has an idempotency contract. If completion can happen later, I’d accept the command durably and process it asynchronously. I’d test the result by injecting downstream timeouts during peak load and checking that healthy routes stay within their SLO while queued work can still recover.”

**Walkthrough.** API → backend → supplier service. Two nested layers with three attempts each can cause up to nine downstream attempts for a single logical request. Use per-dependency budgets, jitter, circuit breaking, bounded queues, and error classification. A cached or degraded response is an alternative when the business accepts stale data. Instrument logical request IDs and attempt counts. Protect per-tenant quotas during degradation.

**Follow-ups**

- **Where do you apply a circuit breaker?** At the caller of the failing dependency. Separate health decisions by dependency or route to avoid disabling unrelated traffic.
- **When would you return HTTP 202?** After the request is durably accepted and can be tracked. Publish a status contract for pending, completed, and terminal failure.

[Cloud Run documentation](https://docs.cloud.google.com/run/docs/overview/what-is-cloud-run) · [Apigee documentation](https://docs.cloud.google.com/apigee/docs) · [Apache Kafka documentation](https://kafka.apache.org/documentation/)

## 3. Networking and hybrid connectivity

### 7. Trace a public request to a private backend

**Scenario.** A global customer portal needs a public frontend, protected APIs, and private database access. Draw the request path.

**Ask.** Which clients are public? Where should TLS terminate? Do partners use the same entry point? Where may application data be processed?

**Say it aloud.** “I’d publish the portal hostname through Cloud DNS and terminate HTTPS at an external Application Load Balancer. Static assets can use Cloud CDN, with Cloud Armor policies at the supported external entry point. API requests go through our chosen gateway path into Cloud Run or GKE. I’d restrict service ingress so clients can’t bypass the load balancer or gateway, and I’d enforce application authorization for every protected route. The backend would reach the database privately from a Shared VPC service project using the appropriate connector or direct networking. I’d draw outbound traffic separately and show where internet egress uses Cloud NAT. For validation I’d test both the approved path and attempted access through alternate hostnames and direct endpoints.”

**Walkthrough.** DNS resolves a name. Load balancer handles TLS and routes requests. Cloud Armor applies supported edge policies. Approved gateway → application → private database. Cloud NAT provides outbound network address translation for eligible egress paths. Consider an internal load balancer for an employee-only portal. Verify identity, TLS, subnet routes, firewall rules, and flow visibility.

**Follow-ups**

- **Should personal data be cached by the CDN?** Give authenticated responses explicit cache protections. Cache immutable public assets with versioned paths.
- **How do you prove the edge cannot be bypassed?** Probe backend URLs from public and private clients, validate ingress settings and IAM, and compare access logs to the intended route.

### 8. Give a partner private access to one inventory API

**Scenario.** The partner needs one API privately and must remain isolated from the rest of your network.

**Ask.** Can the partner consume from a VPC? Are CIDRs overlapping? Who owns DNS? What identity, traffic limits, and revocation rules apply?

**Say it aloud.** “I’d publish a private API through Private Service Connect if the producer load-balancer configuration supports it. The producer exposes a service attachment for the inventory API and approves the partner. The partner creates an endpoint in its own VPC, and we agree on DNS and certificate names. That gives the partner a path to the published service. The API still authenticates the partner and authorizes the exact inventory resources it can read. I’d test the endpoint from the partner network and verify that unrelated services remain inaccessible. If the partner is on premises, I’d first validate the supported reachability from their hybrid-connected VPC, including routing and DNS.”

**Walkthrough.** Partner app → consumer PSC endpoint → producer service attachment → supported producer load balancer → inventory API. Track endpoint acceptance, API latency, partner identity, and revocation. A dedicated private gateway reached over restricted hybrid connectivity is an alternative when consumer endpoint requirements cannot be satisfied. Confirm the supported producer target and region topology before committing.

**Follow-ups**

- **What if CIDRs overlap?** PSC uses an endpoint in the consumer network and producer-side translation for published service traffic. Validate the supported configuration and any source-address visibility requirements.
- **How would you terminate access?** Disable the application credential or entitlement and revoke the permitted connection. Test both actions and document which control takes effect when.

### 9. Diagnose intermittent on-premises connectivity

**Scenario.** Dataflow workers reach an on-premises IBM MQ endpoint from one subnet, but not another, after a rollout.

**Ask.** Which worker subnets and source IPs are used? Does name resolution differ? Are routes advertised in both directions? Are failures DNS, TCP, TLS, or MQ authentication?

**Say it aloud.** “I’d compare a successful worker with a failing worker and isolate the first layer that differs. First I’d resolve the MQ hostname from each subnet, then test TCP reachability and TLS negotiation using approved diagnostics. If DNS and TLS are healthy on one path only, I’d compare firewall policies, return routes on premises, and Cloud Router advertisements. A changed worker subnet can introduce a source range that the data center firewall or routing policy doesn’t recognize. I’d use a known-good subnet as a contained mitigation if the architecture allows it, then correct the route or policy and verify sustained MQ processing from both paths. I’d also confirm the pipeline can recover from a link failure without losing acknowledged work.”

**Walkthrough.** Worker subnet → VPC route → VPN or Interconnect → on-prem firewall → MQ listener. Trace the return route and DNS forwarding separately. Use flow logs and route diagnostics within enabled coverage. Consider redundant hybrid paths with diverse dependencies. Validate throughput, reconnection, and lag during a failover test.

**Follow-ups**

- **TCP works but TLS fails. What next?** Compare SNI or hostname, certificate chain, truststore, client certificate, protocol policy, and certificate expiry. Keep identities and material scoped.
- **Why switch from VPN to Interconnect?** When sustained bandwidth or network predictability justifies it. Model redundancy and encryption requirements independently.

[Publish services with Private Service Connect](https://docs.cloud.google.com/vpc/docs/configure-private-service-connect-producer) · [Create and access private endpoints](https://docs.cloud.google.com/vpc/docs/create-access-private-service-connect-service) · [Hybrid and multicloud connectivity](https://docs.cloud.google.com/network-connectivity/docs)

## 4. Databases, caching, and consistency

### 10. Design inventory reservations and reporting

**Scenario.** Retail stores need correct reservations, quick availability reads, and a warehouse view of inventory movement for analysts.

**Ask.** What is the contention per SKU and store? Must writes span regions? Can the display be stale? What historical queries do analysts run?

**Say it aloud.** “I’d model the authoritative reservation as a relational transaction. I’d start with PostgreSQL on Cloud SQL if the workload fits a single writer and its recovery requirements. I’d evaluate Spanner if sustained scale or cross-region consistency justifies changing the data model and deployment. A reservation would use a conditional stock update and a unique idempotency key so retries can return the existing result. The same transaction would record an outbox event. Downstream, I’d maintain a cache or a read model for browse traffic with a clear freshness policy and send events to BigQuery for reporting. The key correctness test is whether simultaneous requests can oversell or create duplicate reservations.”

**Walkthrough.** Use SKU plus store as a business key, with a separate durable command identity. Validate row lock contention on popular items and test inventory reconciliation against source events. A write-behind cache introduces a durability and conflict problem. If a cache is unavailable, protect the operational database from stampedes with bounded fallbacks. Scope read access by store and tenant.

**Follow-ups**

- **What if a single SKU gets 25% of writes?** Measure contention before sharding the stock record. Consider quotas, backpressure, or business-approved inventory allocation across pools. Strict atomic stock accounting limits how independently shards can operate.
- **When do you need Spanner?** When transactional workload shape or availability requirements exceed the simpler option and benchmark results confirm that an appropriate schema and instance configuration can meet them.

### 11. Pick stores for seven access patterns

**Scenario.** A platform stores order transactions, document-shaped preferences, high-volume device reads, and analytical history. The team wants one database.

**Ask.** Which reads are key lookups versus scans? Which writes require multi-record transactions? What are latency and regional requirements? Who maintains each data product?

**Say it aloud.** “I’d start with access patterns and identify which system owns each record. Cloud SQL is my default for familiar relational transactional workloads. I’d consider AlloyDB when we need PostgreSQL compatibility and a benchmark supports its performance or read scaling advantages. Spanner is a candidate for horizontally scaled relational transactions or topology requirements that justify it. Firestore fits document-centric applications with predictable queries. Bigtable fits high-volume key or range access, such as a device’s recent readings, and BigQuery fits analytical SQL over history. Memorystore gives me a cache when measured reuse warrants it. I’d minimize the number of systems and add a new store only when a concrete access pattern needs it.”

**Walkthrough.** Orders → relational store and CDC/outbox → BigQuery. Preferences → Firestore where appropriate. Device lookup → Bigtable with row keys that support tested scans. Optional cache → Memorystore. A single relational platform is viable at modest scale. Compare correctness, operational overhead, retention, and query cost before splitting data products.

**Follow-ups**

- **How do you choose a Bigtable row key?** Start from the query prefix and range, then test for skew. Avoid a globally increasing leading timestamp under heavy writes. Choose salting only when the resulting fan-out is acceptable.
- **Why does a cache need a freshness budget?** A fast stale answer can violate product rules. Set an acceptable age and decide how to behave on invalidation failure or cache unavailability.

### 12. Troubleshoot Cloud Run p99 latency and Spanner CPU spikes

**Scenario.** A Java/Spring Boot listing endpoint slows after a join change. Application instances scale up while Spanner CPU intermittently reaches saturation.

**Ask.** Is the CPU spike localized or broad? Which SQL fingerprint and revision changed? Is time spent acquiring connections, executing SQL, or waiting for locks? What is the rollback path?

**Say it aloud.** “I’d compare traces from slow and normal requests and instrument the Java pool so I can tell connection acquisition from SQL execution. Then I’d correlate the rollout with Spanner query statistics, execution plans, lock signals, and key distribution. If a new join scans far more rows, I’d roll back or disable that path and temporarily cap application concurrency to protect the database. I’d consider extra Spanner capacity if we need short-term headroom while fixing the query. The durable fix would follow the evidence, such as reducing rows before the join, changing an index, or using keyset pagination. I’d replay realistic traffic and check p99, rows scanned, CPU, and write overhead.”

**Walkthrough.** Load balancer → Cloud Run revision → Spring Boot/JDBC pool → Spanner. Measure with trace, app pool metrics, Query Insights, and Key Visualizer where applicable. Estimate an application-side ceiling from maximum instances × per-instance pool size, then examine the driver’s actual session behavior separately. Treat increasing pool size as an experiment with a strict database budget. Validate skew, cold starts, index write amplification, and rollback.

**Follow-ups**

- **What if query time is normal but acquisition is slow?** Check active versus idle connections, pool timeouts, connection hold time, and transaction boundaries. Profile blocked or leaky requests before adjusting pool limits.
- **What if an index helps filtering but slows writes?** Benchmark mixed traffic and index maintenance cost. Consider a narrower or covering index where appropriate, or a precomputed read model if freshness tolerates it.

[Spanner schema design and hotspots](https://docs.cloud.google.com/spanner/docs/schema-design) · [Spanner Query Insights](https://docs.cloud.google.com/spanner/docs/query-insights) · [Google Cloud database products](https://cloud.google.com/products/databases)

## 5. Event-driven architecture and enterprise integration

### 13. Design an IBM MQ to BigQuery bridge with verifiable delivery

**Scenario.** An on-premises producer says it sent 100 order events through IBM MQ. Analytics shows 97. Design a bridge that can explain the difference and recover safely.

**Ask.** Does each event have a stable business ID? How long is a replay copy retained? Which MQ acknowledgment mode is used? What data may leave on premises?

**Say it aloud.** “I’d start with a stable event identity and a producer record of accepted messages. I’d connect the MQ consumer over private connectivity and make the handoff durable before treating upstream work as complete. The exact acknowledgment boundary depends on the MQ client and Beam JMS connector behavior, so I’d test worker termination around read, acknowledgment, and downstream persistence. I’d keep a raw archive or replayable landing stream and carry the same event ID through validation and load. If the producer reports 100 and analytics shows 97, I’d reconcile IDs across source, bridge, quarantine, and BigQuery. That tells me which stage needs repair. I’d replay the affected IDs using idempotent writes and prove the final counts against the source ledger.”

**Walkthrough.** On-prem MQ → private VPN/Interconnect → Beam JMS or controlled bridge → durable landing/processing → BigQuery. Record accepted, quarantined, and loaded IDs. Correlate logs without repeating sensitive payloads. Direct MQ-to-Dataflow reduces hops. A dedicated transactional bridge or upstream outbox is preferable if the connector cannot provide a provable handoff with the selected runner and configuration. MQ consumption alone cannot reconstruct deleted messages.

**Follow-ups**

- **Can a queue depth of zero prove delivery?** It shows no messages are currently waiting on that queue. Check producer commits, in-flight processing, alternate queues, expiry, and downstream IDs.
- **What if the sink committed but the MQ ack did not?** Expect redelivery. Use the original event ID and enforce idempotent persistence or reconciliation at the sink.

### 14. Choose Pub/Sub, Kafka, or IBM MQ for an enterprise event

**Scenario.** A supplier shipment event serves stream analytics, a partner notification service, and a legacy transactional system.

**Ask.** Who needs replay and how far back? What ordering key is required? Which clients require JMS? Who will operate brokers?

**Say it aloud.** “I’d choose the event backbone based on consumer behavior and operating constraints. Pub/Sub is attractive for independent Google Cloud subscribers without broker management. Kafka is useful when partitioned replay, stream processing, or the existing ecosystem is important. I’d keep IBM MQ where the legacy application depends on its queue and transactional messaging interfaces, and bridge it with explicit handoff guarantees. I’d define order at the smallest business scope, such as shipment ID, and require stable event IDs across transports. Every consumer would handle retries and replays explicitly. Then I’d test the failure modes: producer retries, consumer restarts, a single hot key, and a sink outage where new traffic keeps arriving.”

**Walkthrough.** Transaction → outbox → stream → subscriptions/consumer groups → independent sinks. Kafka orders within a partition. Pub/Sub ordering depends on configuration and ordering-key scope. IBM MQ replay depends on a retained copy and the application’s queue design. Use schema compatibility rules, quarantine invalid records, and track end-to-end age and duplicates. CDC is an alternative to application-published events when the outbox or change-log design supports it.

**Follow-ups**

- **Does Pub/Sub exactly-once prevent duplicate database writes?** Its guarantee applies to supported pull subscriptions within the documented regional scope and applies to a Pub/Sub message ID. Publish-side duplicates with different IDs and a crash around an external write still require an idempotent effect.
- **What if one shipment key overwhelms capacity?** Measure skew. Preserve order for that shipment or redesign the order scope. Adding partitions alone does not split a single key.

### 15. Replay events after a bad production transform

**Scenario.** A two-hour release produced incorrect inventory facts. The raw events are retained, and live events keep arriving.

**Ask.** Which IDs and time range are affected? Is the sink append-only or mutable? Are notifications or financial side effects involved? Are original schemas still readable?

**Say it aloud.** “I’d stop the faulty transform, hold the affected output, and record the source range and code version. I’d run the corrected code with isolated consumers or an archive-based backfill, writing to staging. Before promoting any result, I’d compare input and output event IDs, verify rejected records, and review a sample of business outcomes. For current-state records, the merge needs a source version check so replayed events cannot overwrite newer data. I’d suppress external side effects unless the business explicitly needs them replayed. Finally, I’d monitor live and replay lanes separately, record the corrected range, and use the same reconciliation to prove that the repair is complete.”

**Walkthrough.** Retained topic or archive → isolated replay processor → staging → version-aware repair. Kafka can start a separate group at chosen offsets. Pub/Sub replay uses supported seek and retention settings. A shadow copy or targeted compensating transactions may be safer than resetting a live group. Limit command permissions, record audit details, and pause the replay if live lag rises.

**Follow-ups**

- **How do you choose a replay boundary?** Use offsets, sequence ranges, or source manifests as the durable boundary. Translate wall-clock time to source positions and verify edge records.
- **What if the events expired?** Recover from a raw archive, CDC history, or source snapshot. If the original sequence cannot be reconstructed, reconcile current state and document the historical gap.

[Pub/Sub delivery scope](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery) · [Quotas](https://docs.cloud.google.com/pubsub/quotas) · [Replay and seek](https://docs.cloud.google.com/pubsub/docs/replay-message) · [Kafka documentation](https://kafka.apache.org/documentation/)

## 6. Batch and streaming data platforms

### 16. Size a vehicle telemetry pipeline at 15 TB/day

**Scenario.** Design Kafka → Dataflow → BigQuery and Bigtable for 15 TB/day with a peak near 200,000 events/sec. Assume decimal units, raw payloads average 2,000 bytes, compressed Kafka bytes average half of raw, retention is seven days, replication factor is three, and load may grow 30%.

**Ask.** Is 15 TB measured before or after compression? How long do peaks last? What are the analytics and lookup access patterns? What replay speed and freshness are required?

**Say it aloud.** “I’d separate raw landing, curated analytics, and low-latency lookup. Kafka ingests device events with a key that supports required ordering and spreads load. Dataflow validates and enriches the stream, writes analytical records to BigQuery, and builds a Bigtable view for recent lookups. I’d keep an immutable archive for replay. At two kilobytes per event, the stated daily volume is about 87,000 events per second on average and about 400 megabytes per second raw at peak. That gap drives headroom and load testing. I’d choose partition count from benchmarked partition throughput, validate skew, and size workers and sinks independently. I’d prove freshness, correctness, and recovery by pausing a sink and measuring how fast the pipeline catches up.”

**Walkthrough.** Average 15 TB ÷ 86,400 s ≈ 174 MB/s raw. Peak with forecast growth is 520 MB/s raw or roughly 260 MB/s compressed before replication and protocol overhead. Seven-day replicated Kafka storage is 15 × 0.5 × 7 × 3 = 157.5 TB baseline or 204.75 TB after growth, before reserve, indexes, or overhead. If a representative partition sustains 8 MB/s compressed and you target 60% of that, 260 ÷ 4.8 requires at least 55 partitions for the throughput assumption. Validate partition skew and consumer parallelism. Partition BigQuery for common time filters and cluster where query patterns justify it. Design Bigtable keys for device scans without a monotonically increasing global prefix. Secure raw storage and sample IDs across both sinks. If the dashboard groups by minute, start with one-minute event-time windows and an explicit allowed-lateness policy. Use early results only when users can tolerate revisions. Send events outside the accepted lateness window to a repair path or reconcile them from the raw archive. Confirm whether consumers expect append-only panes or a versioned replacement of the window result.

```mermaid
flowchart LR
    K["Kafka events"] --> D["Dataflow"]
    D --> A["Raw archive"]
    D --> Q["BigQuery analytics"]
    D --> B["Bigtable lookups"]
```

**Follow-ups**

- **What if arrival peaks are caused by a few vehicles?** Measure partition throughput distributions. Split the key only if the ordering contract permits it, or use an aggregation layer to combine parallel shards.
- **What if one sink stalls?** Decouple sinks through durable replay boundaries when independent recovery matters. Monitor age per sink and reconcile both against the source, since their commits are independent.

### 17. Choose batch loading, Dataflow, or Cloud Run Jobs

**Scenario.** Partners drop nightly files. Some only need loading, while others require enrichment and duplicate-key filtering.

**Ask.** What is the file count and volume? Is transformation row-local or a large join? How do you identify a complete delivery? Which partitions or rows can be replaced?

**Say it aloud.** “For compatible files with light transformation, I’d stage them in Cloud Storage and use BigQuery load jobs, then validate row counts and run a set-based merge. I’d have an orchestration step track the file manifest and processing status. Cloud Run Jobs fits bounded custom logic such as validating partner headers or normalizing manageable files. Dataflow fits when the transformations require distributed parallelism or a Beam pipeline we can reuse. For a simple chain of Google Cloud API calls, I’d use Workflows. I’d use Cloud Composer where the team already operates Airflow DAGs and needs its scheduling, backfills, and dependency management. I’d benchmark the layout on representative files and test duplicate delivery and partial failures.”

**Walkthrough.** Cloud Storage delivery manifest → orchestration → raw load to staging → validation → deduplicated merge → publish. Use a stable job or run identity and distinguish a retried load from a new file generation. Deduplicate source keys before a BigQuery merge, then decide whether updates use a source version, event time, or authoritative batch order. Check bucket and dataset location compatibility. Use IAM scoped to staging and destination.

**Example BigQuery staging rule.** For one completed delivery, keep the highest source version for each key before a version-aware merge. This assumes all key and version values are validated and that conflicting payloads at the same version have been quarantined. The row ID is a stable tie-breaker for otherwise equivalent rows.

```sql
SELECT *
FROM staging.partner_rows
WHERE delivery_id = @delivery_id
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY business_key
  ORDER BY source_version DESC, source_row_id DESC
) = 1;
```

**Follow-ups**

- **Why not stream all files into BigQuery?** If nightly latency is acceptable and files already exist, load jobs simplify the write path. Streaming becomes useful when freshness or incremental downstream processing justifies it.
- **How do you rerun a half-failed batch?** Persist completed stages and use an idempotent staging/promotion contract. Verify file generation, row counts, and destination partitions before rerun or publication.

### 18. Find why a Dataflow telemetry job falls behind

**Scenario.** BigQuery freshness slips from 30 seconds to 15 minutes after a schema change. Source Kafka input remains steady.

**Ask.** Is lag rising on all partitions? Which transform shows system lag or errors? Did schema or connector configuration change? Which sink freshness worsened?

**Say it aloud.** “I’d compare Kafka partition lag and Dataflow freshness with per-stage throughput, errors, and sink latency. If a schema change created conversion errors, I’d isolate malformed records and verify the quarantine path is healthy. If workers are blocked on the BigQuery sink, I’d inspect write errors and throttling before increasing worker count. I’d restore the compatible schema path or temporarily divert affected records to durable storage. For the lasting fix, I’d test compatibility with previous and new producers and make sink retries observable. After deployment I’d measure backlog drain separately from ongoing ingestion, and reconcile source IDs and rejected rows so a recovered dashboard doesn’t hide missing events.”

**Walkthrough.** Kafka → parse → enrich → sink. Distinguish event-time watermark from arrival backlog. Hot keys can pin a stateful stage even when total CPU looks low. Stage-level changes include key redistribution, bounded external lookups, and independent sink queues. Dataflow processing mode, connector semantics, and external side effects have separate correctness boundaries. In a suitable BigQuery write path, application-created streams can use offsets to protect writes. A raw event ID remains useful for business reconciliation and replays.

**Follow-ups**

- **The backlog is 90 million events and spare throughput is 50,000/sec. How long to drain?** 90,000,000 ÷ 50,000 = 1,800 seconds, or 30 minutes, assuming steady spare capacity and no skew or throttling.
- **Will a faster watermark solve it?** Only if the issue is a timestamp or trigger policy. Locate whether the underlying bottleneck is late data, one slow partition, a stage, or the sink first.

[Dataflow Kafka input](https://docs.cloud.google.com/dataflow/docs/guides/read-from-kafka) · [Dataflow streaming guarantees](https://docs.cloud.google.com/dataflow/docs/concepts/exactly-once) · [Dataflow BigQuery writes](https://docs.cloud.google.com/dataflow/docs/guides/write-to-bigquery) · [BigQuery load jobs](https://docs.cloud.google.com/bigquery/docs/loading-data) · [Storage Write API best practices](https://docs.cloud.google.com/bigquery/docs/write-api-best-practices) · [Workflows and Cloud Run Jobs](https://docs.cloud.google.com/workflows/docs/tutorials/execute-cloud-run-jobs)

## 7. Reliability and disaster recovery

### 19. Design for a regional outage with a five-minute RPO

**Scenario.** A policy API requires recovery in 30 minutes and can lose up to five minutes of data in a regional disaster.

**Ask.** Do objectives apply to writes or only reads? What are residency constraints? What dependencies must survive? Who authorizes failover?

**Say it aloud.** “I’d map the objectives to the entire request path, starting with the database because its recovery behavior constrains the rest. I’d use a tested secondary service deployment plus a data strategy whose measured lag fits the five-minute RPO. Business-critical controls such as credentials, keys, load-balancer routing, and message processing need to be available in the alternate region. I’d use a clear writer ownership policy to avoid split-brain during promotion. The failover runbook would contain checks for replica lag, write fencing, synthetic reads and writes, and reconciliation. I’d prove the 30-minute RTO in an exercise timed from incident detection through validated customer traffic, then measure how many committed records were recoverable.”

**Walkthrough.** Main API region → primary data plane. Secondary API → replica or regional topology with documented failover behavior. Independent monitors and runbooks → failover decision. Backup restore is a fallback if restore times meet objectives. Select the data engine and topology from measured RPO/RTO, residency, write latency, and cost. Include the messaging and identity data planes in the drill.

**Follow-ups**

- **How do you validate RPO when clocks drift?** Compare business IDs or committed sequence checkpoints from upstream and recovered stores, using timestamp checks as an additional signal.
- **What if the secondary is healthy but replica lag exceeds five minutes?** Escalate to the agreed business decision maker. Preserve the best available recovery point and decide between delayed promotion, restricted operation, or accepting the documented loss.

### 20. Choose active-active or active-passive for inventory writes

**Scenario.** One business sponsor requests active-active inventory writes in two regions to avoid any outage. Inventory cannot be oversold.

**Ask.** Can orders be routed by inventory ownership? Are cross-region writes required for the same SKU? What latency is acceptable? Can a region operate read-only during a partition?

**Say it aloud.** “I’d separate the availability of application servers from the ownership of writes. We can run active application instances in both regions while using one authoritative write path or a database topology that gives the required consistency. If the same inventory unit can be sold in either region, I’d define an atomic reservation rule and test latency under cross-region load. An active-passive writer design is easier to reason about and may meet the recovery requirement. If we need independent regional writes, I’d explore allocating inventory by region with the business so each region has a clear limit. I’d choose using measured recovery time, write correctness under network partition, and operating cost.”

**Walkthrough.** Both API regions → authoritative transaction system, or route ownership by SKU/store. Add fencing, idempotent reservations, and stale-read labels. Validate a partitioned network and simultaneous duplicate submissions. A queue can pause commits during uncertainty if the product can tolerate pending transactions.

**Follow-ups**

- **How do you detect split-brain?** Alert on conflicting writer epochs and monitor duplicate reservation IDs, source versions, and unexpected cross-region writes. Design fencing to prevent a stale region from committing.
- **Would a fast DNS update be enough?** DNS may send traffic to the new region. The data owner, authorization, and dependencies still need to be ready and validated.

### 21. Recover from accidental deletion despite healthy replicas

**Scenario.** A deployment removes data across all replicas. Regional failure dashboards remain green.

**Ask.** When did the first bad write occur? What backups and point-in-time recovery are available? Which legitimate writes happened afterward? Who owns the restore decision?

**Say it aloud.** “I’d stop the destructive writer and preserve logs, backups, and the current database for investigation. Replication can carry the same logical error to every replica, so I’d restore to a separate environment at a point before the deletion. I’d verify schema and integrity, then identify valid writes after that point from an audit stream or outbox. Depending on impact, I’d repair affected records or promote the restored environment after reconciliation. I’d include identities, keys, endpoints, queues, and downstream caches in the recovery checks. To prevent recurrence, I’d narrow destructive privileges and add migration validation, protected backup retention, and a restore drill that includes the full application.”

**Walkthrough.** Disable writer → restore alternate instance → compare known good records → selectively apply valid writes → validate and cut over. A correction script on production may be faster when the affected key set is exact and auditable. Keep administrative restore access separate from routine application permissions. Confirm both logical deletion and recovery paths in exercises.

**Follow-ups**

- **How do you preserve legitimate new writes?** Use source event IDs or audit records to replay verified good operations in order. Put uncertain conflicts into a review queue.
- **When is RTO achieved?** When the agreed critical workflows are restored and validated, measured from the agreed start of the incident.

[Google Cloud disaster recovery planning guide](https://docs.cloud.google.com/architecture/dr-scenarios-planning-guide) · [Infrastructure outage recovery guidance](https://docs.cloud.google.com/architecture/disaster-recovery)

## 8. Security, privacy, and governance

### 22. Design tenant isolation for supplier documents

**Scenario.** A supplier portal stores contractual documents, extracts metadata, and serves internal analytics. A supplier must see only its own records.

**Ask.** Who can cross tenant boundaries? Are there regional or retention constraints? Can analysts see original documents? What isolation does a contract require?

**Say it aloud.** “I’d establish tenant identity at the application boundary and enforce resource authorization in every service that reads or writes data. The application would resolve access from trusted identity and entitlement data. I’d separate raw documents from approved analytical fields and grant each workload a narrow identity. Storage objects would remain private and authorized downloads would use short-lived links where appropriate. Analytics would use curated data and platform access controls such as authorized views or row policies when appropriate. For sensitive tenants I’d consider stronger separation using dedicated projects or datasets. I’d validate both normal workflows and attempts to access another supplier’s record, including caches, analytics, and document links.”

**Walkthrough.** SSO → authenticated API → entitlement check → private storage. Extractor → approved BigQuery dataset. Log resource IDs and access outcomes while minimizing sensitive values. Test access through route changes, copied URLs, search, and caches. Dedicated projects increase isolation and administrative cost. Scope service identities independently from end users.

**Follow-ups**

- **Can a tenant ID in the request enforce isolation?** Use it as an input. Resolve the user’s actual membership from trusted claims or entitlements and check it against the target resource.
- **What happens when access is revoked?** Define revocation latency for tokens, cached decisions, and signed links. Use short lifetimes and evaluate authorization again for high-risk operations.

### 23. Choose workload identity and credential rotation

**Scenario.** GKE workloads, Cloud Run services, and GitHub Actions share a long-lived service-account key. Replace it without interrupting deployments.

**Ask.** Which principals call each API? Are any third-party credentials unavoidable? Is there a staged rollout? What must be logged?

**Say it aloud.** “I’d inventory the callers and assign a separate identity to each workload and deployment pipeline. On Cloud Run I’d use the service’s runtime identity. On GKE I’d use Workload Identity Federation for GKE. For GitHub Actions I’d use external workload identity federation with restrictive repository and workflow claims. I’d grant each identity only the resource permissions it needs and validate access with a test workload before retiring the shared key. For vendor credentials that still require a secret, I’d store versions in Secret Manager and test a new version before disabling the old one. Finally, I’d verify that the old credential is no longer used and that the audit trail identifies each caller independently.”

**Walkthrough.** Deployment pipeline → federated short-lived credentials → deployment privileges. Runtime identity → scoped resource or secret access. Separate credential creation, deployment, and runtime permissions. A short-lived, controlled exception may be needed for an incompatible vendor integration. Scan for remaining key usage and account for secret caches and running revisions.

**Follow-ups**

- **Should every service automatically read the latest secret version?** For risky rotations, pin or control the version in rollout so you can verify and roll back. Respect the credential provider’s overlap policy.
- **What if CI can impersonate several production identities?** Split environments and service accounts, restrict claim mappings and impersonation, and use protected release approvals with independent auditing.

### 24. Investigate suspected cross-tenant data exposure

**Scenario.** A user reports seeing a document from another supplier after a policy update.

**Ask.** Which resource and identity were involved? Was it an API, cache, signed link, or search result? When did the policy change? Which evidence has been retained?

**Say it aloud.** “I’d treat the report as a security incident and contain the affected path while preserving evidence. I’d capture the exact request and resource references, restrict the unsafe route if needed, and involve the incident owner. Then I’d trace the identity, authorization decision, cache key, and document retrieval to see where isolation failed. A common design issue is caching by document ID without including the relevant authorization context or rechecking access. I’d apply a targeted fix and invalidation, test cross-tenant paths, and estimate exposure from trustworthy logs. Recovery would include verification that affected identities cannot still access documents through alternate paths.”

**Walkthrough.** Identity → API authorization → cache or document store → audit trail. Compare the policy version with cache entry creation. A temporary cache bypass reduces exposure at the cost of load, so enforce capacity protections. Scope forensic access and avoid copying sensitive documents into incident trackers.

**Follow-ups**

- **How do you estimate scope with incomplete logs?** Identify the affected release window, tenants, permission changes, and accessible objects, and distinguish confirmed access from potential exposure.
- **How do you prevent recurrence?** Centralize an auditable authorization rule and add negative cross-tenant tests for API, cache, search, export, and shared links.

[Google Cloud workload identities](https://docs.cloud.google.com/iam/docs/workload-identities) · [Federation guidance](https://docs.cloud.google.com/iam/docs/best-practices-for-using-workload-identity-federation) · [Secret Manager rotation schedules](https://docs.cloud.google.com/secret-manager/docs/rotation-recommendations)

## 9. Observability, performance, and incident response

### 25. Design observability for an order journey

**Scenario.** A customer order crosses a Spring Boot API, Pub/Sub, inventory updates, and a reporting pipeline. Support teams cannot answer where an individual order is stuck.

**Ask.** What is the user-visible deadline? Which checkpoints are durable? What data can appear in telemetry? Who owns each leg?

**Say it aloud.** “I’d give each order a durable business correlation ID and propagate trace context across supported HTTP and messaging boundaries. I’d use OpenTelemetry to record key transitions and Cloud Monitoring for latency, errors, saturation, and backlog age. I’d log structured state changes with the operation ID but keep sensitive fields out of telemetry. The support view would show the order’s last confirmed checkpoint and when it moved there. For alerts, I’d prioritize user impact and error-budget burn, then link to diagnostic dashboards for each service. I’d test the setup by deliberately delaying a worker and making sure the runbook tells an operator which stage owns the stuck order.”

**Walkthrough.** API span → publish span → subscriber processing span or linked trace → database or sink checkpoint. Keep aggregate metric labels bounded. Store high-cardinality identifiers in logs or traces where policy permits. A business state ledger complements tracing when operations span days or traces are sampled. Protect audit and operational logs with separate access controls.

**Follow-ups**

- **Why use both a business ID and trace ID?** The business ID survives retries, replays, and asynchronous delays. Trace IDs explain timing and dependencies for specific execution paths.
- **What percentile would you alert on?** Alert on an SLO aligned with impact. Use p95 and p99 diagnostics to examine distribution shifts. Avoid averaging percentiles across instances.

### 26. Choose between more telemetry and targeted sampling

**Scenario.** Logging and tracing costs grow quickly after traffic doubles. A proposal would keep only 1% of requests.

**Ask.** Which telemetry is required for security or audit? What incidents must remain diagnosable? Which labels or payloads drive cost? How long must evidence be retained?

**Say it aloud.** “I’d first separate audit and business reconciliation records from debugging telemetry. Then I’d break down spend by source, event type, and volume. I’d remove noisy success logs and high-cardinality metric labels before sampling away useful evidence. For traces, I’d retain representative traffic and prioritize slow requests and errors using an architecture that can support that sampling decision. I’d set different retention windows for investigation, compliance, and ordinary debugging. I’d compare the new configuration against incident scenarios we already know, using both a cost measure and the time it takes an operator to isolate a failure. That gives me a basis for adjusting sampling instead of picking an arbitrary percentage.”

**Walkthrough.** Instrumentation → collector or export → operational telemetry storage. Keep low-cardinality SLI metrics comprehensive where feasible. Tail-based sampling can preserve slow or failed traces but adds buffering and collector cost. Head-based sampling is simpler and can be combined with separate error logs. Validate redaction before export.

**Follow-ups**

- **How do you catch a regression on a low-volume route?** Give critical low-volume routes a separate sampling rule and run synthetic checks that exercise them.
- **How do you confirm reduced telemetry is sufficient?** Replay an incident exercise and compare time to identify the dependency, outcome, and affected traffic against the baseline.

### 27. Triage rising backlog across Kafka, Pub/Sub, and Dataflow

**Scenario.** A telemetry dashboard is stale. Multiple backlog metrics are rising, and application instances appear healthy.

**Ask.** What is the oldest unprocessed event? Which stage first diverged from normal throughput? Are failures correlated with a partition or sink? Are retries adding load?

**Say it aloud.** “I’d establish an end-to-end timeline and compare arrival and completion rates at each handoff. Kafka per-partition lag tells me whether the issue is concentrated. Pub/Sub unacked count and oldest message age show whether subscribers are keeping up, and Dataflow stage metrics help separate reader, transform, and sink behavior. I’d verify sink commit timestamps because a healthy worker can still be blocked on external capacity. For immediate mitigation I’d prioritize the live path, cap replay traffic, and isolate any hot key or failing sink. For the durable fix I’d correct the bottleneck and validate both backlog drain and ongoing event-age SLOs using a controlled load test.”

**Walkthrough.** Source broker → transport → transform → sink → dashboard. Distinguish event timestamp, publish timestamp, and commit timestamp. Scale consumers only when independent partitions, keys, and downstream capacity support it. A durable quarantine lane can unblock malformed records if the product accepts delayed repair. Keep permissions and raw event logging scoped.

**Follow-ups**

- **Lag falls but the dashboard stays stale. What next?** Check sink commit times, downstream refresh scheduling, query filters, and late-event policy.
- **Why measure age and count together?** A large rapidly draining queue can be healthy during a burst. A few old messages can signal a stuck key or poison record.

[Google Cloud Observability](https://cloud.google.com/products/operations) · [Dataflow Kafka input and performance guidance](https://docs.cloud.google.com/dataflow/docs/guides/read-from-kafka)

## 10. Platform engineering and DevSecOps

### 28. Design a deployment path for 30 service teams

**Scenario.** Teams deploy Java and Python workloads at different cadences and duplicate Terraform and pipeline configuration.

**Ask.** What controls are mandatory? Which teams deploy to GKE versus Cloud Run? Who approves exceptions? How are promoted artifacts and configuration versioned?

**Say it aloud.** “I’d offer reusable Terraform modules and a versioned build-and-deploy template. Each service would build one container image, run automated tests and vulnerability checks, and publish an immutable artifact to Artifact Registry. Promotion would use the same image digest across environments, with environment-specific configuration managed separately. I’d use federated CI identities and give each runtime its own permissions. The pipeline would run smoke tests and stage traffic before production promotion. Teams could choose Cloud Run or GKE within supported patterns. I’d pilot the templates with a few teams first, measure lead time and recovery from failed releases, and give teams a documented path for cases the template cannot yet handle.”

**Walkthrough.** Git → CI tests/scanning → Artifact Registry → authorized promotion → deployment → smoke and SLO gates. Version templates and document upgrade and exception policy. Alternatives include GitOps for Kubernetes deployments or service-specific pipelines when unusual requirements justify the extra maintenance. Test supply-chain controls by attempting an unauthorized promotion in a test environment.

**Follow-ups**

- **How do you make Terraform changes safe?** Use reviewed plans, least-privilege execution, protected state, and blast-radius separation. Validate rollback or recovery for destructive changes before apply.
- **Who owns a scanner finding?** The service owner assesses and remediates with security guidance. Enforce time-bound exceptions with explicit risk acceptance and an expiry.

### 29. Choose canary, blue-green, or feature flags

**Scenario.** A supplier API release introduces both a change to its search behavior and a backward-compatible database index. How would you deploy it?

**Ask.** What can be toggled at runtime? Can both versions read and write the same schema? How do you route a cohort? What metrics will gate promotion?

**Say it aloud.** “I’d deploy the backward-compatible index as a separate database change and monitor its impact. Then I’d use a canary to compare the new application revision with the existing one on a small amount of production traffic. I’d use a feature flag for the search change if product wants a controlled cohort or an immediate off switch. Blue-green is useful when a complete environment switch and fast traffic reversal justify keeping both environments warm. I’d define promotion gates for errors, p95 latency, and search correctness and watch those by revision or cohort. I’d also verify that rollback means compatible data and behavior as well as the ability to change where requests are routed.”

**Walkthrough.** Expand-compatible data change → deploy new revision → small traffic split → targeted flag → gradual promotion. Cloud Run supports revision-based traffic splits. For async consumers, use an isolated or deliberately coordinated rollout because request traffic percentages do not control message processing. Test legacy clients and index cost under writes.

**Follow-ups**

- **What if low traffic gives the canary weak evidence?** Increase time or sample size, add synthetic traffic, and review risk before promotion.
- **Can feature flags replace a canary?** They isolate a feature’s behavior. A canary also tests the new artifact, runtime, dependencies, and startup behavior.

### 30. Roll back an incompatible schema and consumer release

**Scenario.** After a release, old consumers cannot read a new event version and some database rows have already changed format.

**Ask.** Which producers and consumers are still active? Can old code read new rows? What data was modified? Is there a safe forward fix?

**Say it aloud.** “I’d first stop publishing the incompatible shape or divert it to a controlled lane, then identify the affected code versions and data range. A traffic rollback is only safe if the old code can still read the current database and event formats. If compatibility has already been broken, I’d restore it with a tested adapter or corrective release, or replay from a retained compatible boundary when that’s safer. I’d stage and reconcile data changes before resuming full flow. For future releases, I’d use expand-and-contract migrations and deploy readers capable of both formats before switching writers. I’d make compatibility tests and a rollback drill part of the release gate.”

**Walkthrough.** Schema expansion → dual-readable consumers → producer cutover → backfill and verification → contract old fields after the rollback window closes. Reconcile changed rows, malformed events, and offsets. Use a separate versioned topic if incompatible readers cannot coexist. Monitor read errors and preserve replayable records. Avoid dual writes without a consistent ownership or reconciliation contract.

**Follow-ups**

- **What if rollback would drop newly captured data?** Keep the old feature path compatible or use a forward fix. Preserve new fields in staging or a format existing code can safely ignore.
- **When can you remove older schema fields?** After all supported readers are upgraded, replay compatibility is covered, and the agreed rollback window expires.

[Cloud Run rollout and rollback](https://docs.cloud.google.com/run/docs/rollouts-rollbacks-traffic-migration) · [Container image vulnerability assessment](https://docs.cloud.google.com/security-command-center/docs/vulnerability-assessment-ar-overview)

## 11. Migration and cost optimization

### 31. Migrate a PCF banking application to GCP

**Scenario.** A banking application with Angular and Spring Boot runs on PCF. It serves sensitive data and must keep servicing users during migration.

**Ask.** Which platform bindings and dependencies exist? Can data and compute move separately? What write downtime is acceptable? What proves cutover success?

**Say it aloud.** “I’d inventory PCF service bindings, scheduled jobs, identity, networking, database behavior, and downstream consumers. I’d choose a low-risk migration wave and separate application cutover from database cutover where dependencies allow it. For stateless web services I’d evaluate Cloud Run, and I’d use GKE where workload control or continuous workers justify it. I’d deploy a parallel environment with equivalent controls, compare outputs with safe shadow traffic, and shift live traffic in stages. If the database must move, I’d backfill and synchronize it, establish one writer, and reconcile before switching. Rollback must include the data ownership plan, especially after the target accepts writes. I’d agree those decision points with product, operations, and security before the migration.”

**Walkthrough.** PCF inventory → GCP landing zone → parallel app → read-only comparison → controlled cutover. Use workload identity, network controls, and nonproduction data protections from day one. Choose supported CDC or a write freeze based on downtime, compatibility, and rollback viability. Alternatives include moving the runtime first, keeping components on premises temporarily, or replacing a subsystem with a managed platform. Monitor data parity, application latency, and integration success.

**Follow-ups**

- **Why avoid dual writes initially?** A partial success can create divergent state. Prefer a single authoritative writer plus CDC, or implement reconciliation and explicit recovery when dual writes are unavoidable.
- **When is migration rollback no longer a traffic switch?** Once new durable writes exist only on the target. Plan reverse synchronization, a controlled write freeze, or a forward recovery path.

### 32. Choose a cost-effective platform for bursty demand

**Scenario.** An API gets rare traffic spikes and a steady business-hours workload. Finance wants the cheapest solution that meets latency targets.

**Ask.** What are hourly traffic and latency distributions? What warm capacity is needed? What database and egress costs dominate? Who will operate the platform?

**Say it aloud.** “I’d model cost using measured usage and the same reliability targets for every option. On Cloud Run I’d estimate billable CPU and memory, concurrency, minimum instances, and request or instance billing under the chosen setting. On GKE I’d include cluster and workload capacity, utilization, and the engineering cost of operating it. Then I’d add database capacity, logs, storage, and egress to both. I’d benchmark with peak and low traffic, because cold starts and database limits can change the picture. If a managed runtime meets the latency target with modest warm capacity, I’d favor its lower operating burden. If sustained utilization dominates, I’d revisit whether shared Kubernetes capacity gives a materially better outcome.”

**Walkthrough.** Cost model = compute + database + network + storage + observability + operating effort. Example assumptions: 12 warm-equivalent instance-hours/day × 30 = 360 instance-hours/month for that portion of the model. Use regional official rates for CPU, memory, requests, and idle capacity under the actual billing mode. This workload model is illustrative and excludes burst capacity. Track cost per 1,000 successful requests alongside p95 and error rate.

**Follow-ups**

- **Would you purchase commitments immediately?** First measure a stable baseline and check applicable products and terms. Model conservative utilization and loss of flexibility.
- **What if egress dominates?** Examine locality, unnecessary transfer, payload size, and cross-region replicas. Preserve residency and recovery requirements while reducing traffic.

### 33. Diagnose a cost spike after a migration

**Scenario.** User traffic is flat, but costs rise 60% after moving reporting and integration workloads to GCP.

**Ask.** Which SKU, project, region, and label changed? Did data scanned or export volume rise? Are retries or duplicate jobs running? What customer impact would a limit have?

**Say it aloud.** “I’d use billing export to locate the changed SKU and compare the change with deployment and workload metrics. If BigQuery query cost jumped, I’d identify the jobs scanning more data and check partition filters, changed schedules, and duplicate runs. If networking increased, I’d inspect cross-region movement and external egress. For containment I’d pause clearly redundant jobs or protect noncritical workloads with approved quotas and budgets. I’d fix the underlying query, schedule, retry policy, or region placement, then confirm both cost per workload and business freshness. I’d add ownership labels and an alert so the next increase can be attributed quickly.”

**Walkthrough.** Billing export → top changed SKUs → matching workloads → root cause and corrective action. Audit jobs by principal and query pattern, using cost measures appropriate to on-demand or capacity-based pricing. Budget alerts are notification signals. Limit execution with supported controls where enforcement is needed. Compare before/after cost and freshness over equivalent traffic windows.

**Follow-ups**

- **When would you use BigQuery capacity pricing?** When a representative workload shows sustained or predictable usage and the cost and workload-isolation benefits justify it. Verify current rates and assignments before deciding.
- **How do you avoid blaming shared image or logging costs on the wrong team?** Attribute by project and labels where reliable, correlate with usage metrics, and explicitly allocate shared charges in the cost model.

[Migration wave planning](https://docs.cloud.google.com/migration-center/docs/plan-migration-waves) · [Cloud Run pricing](https://cloud.google.com/run/pricing) · [Dataflow pricing](https://cloud.google.com/dataflow/pricing) · [BigQuery pricing](https://cloud.google.com/bigquery/pricing)

## 12. Agentic AI and enterprise RAG

### 34. Design a supply-chain risk assistant

**Scenario.** A planner asks which parts are affected by a supplier disruption and what the approved mitigation is. The assistant must show evidence and obtain approval before changing records.

**Ask.** Which users may see each supplier or document? Which system owns current inventory? Which actions require approval? What constitutes task success?

**Say it aloud.** “I’d route the request into a bounded investigation using Gemini and Google ADK. The workflow would retrieve relevant approved playbook passages and call read-only tools for current supplier, part, and inventory data. I’d enforce document and tool authorization outside the model and preserve provenance so the answer can cite what supports each claim. For any write, I’d create a structured proposal and require approval before a separate authorized service executes it with an idempotency key. I’d evaluate retrieval, grounding, and tool execution independently. If the inventory tool fails or evidence conflicts, the assistant should say what it could verify and leave the case open. I’d start with a single orchestrator and add agents only if the workflow needs the separation.”

**Walkthrough.** UI → identity/API → ADK orchestration → permission-filtered retrieval and authorized MCP tools → cited response. Approved action → separate action service → audit and durable result. Test prompt injection resistance with controlled benign cases, forbidden documents, revoked access, stale inventory, and partially completed tasks. Put tool limits, deadlines, and access policies at the execution boundary. Use deterministic forms for well-defined transactions.

```mermaid
flowchart LR
    U["Planner UI"] --> O["Authorized orchestration"]
    O --> R["Permitted playbooks"]
    O --> M["Scoped MCP tools"]
    M --> A["Approval and execution"]
```

**Follow-ups**

- **Why separate playbooks from live inventory tools?** Documents explain policy. A live service establishes current state. Evaluate freshness and provenance appropriate to each source.
- **What does approval need to bind?** The exact action, payload, affected resource, requestor, expiry, and approver. Recheck authorization and current state before executing.

### 35. Choose a deterministic flow, a single agent, or multiple agents

**Scenario.** One product team wants separate agents for retrieval, planning, and every tool. Turn latency and answer quality are already concerns.

**Ask.** How predictable are the steps? What reasoning requires flexibility? Are there distinct access boundaries? What latency and cost are acceptable?

**Say it aloud.** “I’d start with the simplest execution model for each request. A fixed lookup or regulated write is usually a deterministic workflow with direct validation. A grounded policy question may need one retrieval and generation step. A supplier investigation may benefit from a Planner and Investigator if the planner must decide which evidence to collect and the investigator has a clearly bounded role. I’d compare those options on the same test set before adding an extra model call. The metrics I’d watch are task success, wrong tool calls, groundedness, latency, and cost per completed investigation. I’d keep routing and approval deterministic where business rules already define the behavior.”

**Walkthrough.** Route by task type and permission. Deterministic workflow for known business rules, retrieval flow for Q&A, bounded multi-step orchestration for variable investigations. Define handoffs with structured inputs and outputs. Avoid expanding tool privileges when splitting roles. Compare p95, task-level outcomes, and quality by intent before choosing.

**Follow-ups**

- **When is parallel investigation useful?** When evidence sources are independent and latency savings justify concurrency. Cap requests and define what to do if a branch times out.
- **What result would make you remove an agent?** No meaningful task success gain, higher failure rates on handoffs, or a latency and cost penalty that outweighs the observed benefit.

### 36. Investigate a drop in groundedness after an index rollout

**Scenario.** Offline scores mostly hold, but users retry more often and complain that answers cite incorrect guidance after a new index ships.

**Ask.** Which corpus, prompt, and model versions changed? Are failures concentrated by role or intent? Did permissions or document versions change? What does the human rubric measure?

**Say it aloud.** “I’d compare old and new versions on the same user-intent slices and review a sample where retry behavior changed. I’d inspect retrieval separately from generation: whether the right version was eligible, whether it ranked high enough, and whether the response actually followed it. I’d also examine tool outcomes for tasks that need live facts. If the new index is driving user-visible failures, I’d route back to the known-good version while preserving traces for diagnosis. Then I’d add representative cases to evaluation, keep a held-out set, and compare automatic scores with human review and actual task outcomes. I’d only promote again once the affected slices recover.”

**Walkthrough.** Version corpus, embedding/index configuration, prompt, model, and evaluator. Test relevance, source freshness, authorization, grounding, task completion, and retry rates independently. Compare hybrid retrieval or metadata filtering with the previous approach when query terms or policy version are important. Redact logs, review failure slices, and use a versioned rollout with rollback criteria.

**Follow-ups**

- **Why can a useful answer still be a task failure?** A policy summary may be correct while the agent failed to fetch affected parts or execute an authorized step. Score task-specific completion independently.
- **How do you calibrate an LLM judge?** Use a clear rubric and human-reviewed examples stratified by intent and failure type. Check disagreement patterns, revise the rubric, and rerun on held-out cases.

[Google Cloud agent trajectory and response evaluation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/evaluation-agents)

## 45-minute interview framework

| Time | Do this | Exit criterion |
|---|---|---|
| 0–5 min | Clarify core journey, scale, latency, consistency, availability, RTO/RPO, and constraints. | Agree on the primary requirement and two measurable targets. |
| 5–10 min | Estimate peak traffic, storage, bandwidth, and concurrency. State assumptions. | Identify the likely bottleneck and the units you will use. |
| 10–20 min | Draw the primary request or data path. Name system of record, key APIs, and asynchronous boundaries. | An interviewer can trace one request and one durable write. |
| 20–30 min | Deep-dive on the decision that matters most. Compare a credible alternative. | Explain what evidence would change your choice. |
| 30–40 min | Walk through a failure, recovery, security, operational signals, and meaningful cost drivers. | Explain how to detect impact and prove recovery. |
| 40–45 min | Summarize decisions, assumptions, what to test first, and open trade-offs. | State success criteria and invite the interviewer to choose a deeper topic. |

## GCP service decision table

| Decision | Choose this when | Validate before committing |
|---|---|---|
| Cloud Run vs GKE vs Compute Engine | Cloud Run for managed container serving, GKE for Kubernetes workload and platform control, Compute Engine when VM or OS control is necessary. | Protocols, workload lifecycle, regional quotas, scaling, dependencies, and team operating capacity. |
| External Application Load Balancer vs Apigee vs Cloud Armor | Load balancer for routing and entry point, Apigee for API policy and lifecycle, Cloud Armor for supported edge protections. They can be complementary. | Ingress bypass, backend compatibility, edge coverage, authentication and route ownership. |
| PSC vs VPN/Interconnect | PSC for private access to a published service. VPN/Interconnect for network connectivity between environments. | Supported targets, DNS, regional reachability, route scope, encryption, and failover. |
| Cloud SQL vs AlloyDB vs Spanner | Cloud SQL for conventional managed OLTP, AlloyDB for PostgreSQL-compatible workloads that justify its fit, Spanner for distributed relational requirements. | Transaction shape, write contention, HA topology, failover behavior, and tested cost. |
| Firestore vs Bigtable vs BigQuery | Firestore for document-centric access, Bigtable for low-latency wide-column key/range queries, BigQuery for analytical SQL. | Query access patterns, hot keys, data retention, and end-to-end query cost. |
| Pub/Sub vs Kafka vs IBM MQ | Pub/Sub for managed message distribution, Kafka for partitioned logs and stream processing, IBM MQ for existing queue/JMS and transactional integration contracts. | Ordering scope, retention, replay, deduplication, and acknowledgment behavior. |
| BigQuery load jobs vs Dataflow vs Cloud Run Jobs | Load jobs for compatible file ingestion, Dataflow for distributed transforms, Cloud Run Jobs for bounded custom execution. | Volume, data locality, retries, partition repair, and orchestration. |
| Workflows vs Cloud Composer | Workflows for API orchestration, Cloud Composer for managed Airflow DAGs and its ecosystem. | Team ownership, triggering, backfill, observability, and running cost. |
| Memorystore vs database read model | Cache when reuse warrants it and bounded staleness is acceptable. Read model when query shape and explicit state projection drive the need. | Invalidation, reconstruction, authorization, and fallback load. |
| Deterministic workflow vs single agent vs multi-agent | Select the minimum autonomy and orchestration needed for the task. | Correctness, scope of tools, auditability, latency, and cost per completed task. |

For numeric claims in a real interview, identify the region, product edition, and project quota before committing to a limit. Check supported configurations for connector and runtime behavior. Use current regional rates or the pricing calculator before offering a dollar estimate. The examples in this guide use workload math and avoid fixed cloud-rate assumptions. [Cloud Run quotas](https://docs.cloud.google.com/run/quotas) · [Pub/Sub quotas](https://docs.cloud.google.com/pubsub/quotas) · [Google Cloud Pricing Calculator](https://cloud.google.com/products/calculator)

## 10 scenarios to practice first

| Order | Scenario | What to rehearse |
|---|---|---|
| 1 | **4. Angular and Spring Boot supplier portal** | Draw the request path and explain your API, authorization, and asynchronous choices. |
| 2 | **16. Vehicle telemetry at 15 TB/day** | Do the throughput and storage math aloud, then explain where you would benchmark. |
| 3 | **12. Cloud Run p99 and Spanner CPU spikes** | Separate connection acquisition, SQL, and lock time. Name a safe mitigation and a durable fix. |
| 4 | **13. IBM MQ to BigQuery bridge** | Explain exactly what you would reconcile to account for 100 events. |
| 5 | **19. Regional outage and five-minute RPO** | Walk through writer promotion, dependencies, and proof of recovery. |
| 6 | **8. Private access to one inventory API** | Draw PSC producer and consumer roles and explain application authorization. |
| 7 | **34. Supply-chain risk assistant** | Trace evidence retrieval, scoped MCP calls, approval, and evaluation. |
| 8 | **31. PCF banking application migration** | Explain the single-writer cutover and rollback before and after target writes. |
| 9 | **30. Incompatible schema release** | Show expand-and-contract ordering and when a forward fix is safer. |
| 10 | **15. Targeted event replay** | Define the affected range, isolate the replay, protect side effects, and verify the repair. |
