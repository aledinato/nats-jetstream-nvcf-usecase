<style>
  h1,h2,h3,h4,h5{
    color:rgb(118, 185, 0);
  }
  strong, em{
    color:rgb(118, 185, 0);
  }
</style>

# NVIDIA CLOUD FUNCTIONS (NVCF)

NVCF is a Kubernetes-native, open-source platform and unified API layer designed to deploy AI workloads across multi-cluster environments while abstracting away underlying infrastructure management

Use cases:
- Real-time AI inference: serving AI models over HTTP/gRPC
- Low-latency streaming: streaming real-time video/audio over WebRTC
- Fine-tuning and simulations
- Multi-cluster operations: offers a single control plane to route workloads on heterogeneous GPU clusters

It uses NATS as message bus and on top of it it adds:
- **Ingress and protocols**: exposes public HTTP, gRCP, WebRTC streaming, holding HTTP connections while Pods cold-boot
- **Multi-cluster routing**: knows the hardware, health, availability of the clusters and routes traffic accordingly
- **Autoscaling**: scales resources based on traffic (horizontally, scale-to-zero)
- **Service execution**: manages resources and runs services with kubernetes
- **Models cold-boot**: uses caches and injection to fetch large model weights and secrets before the container start to speed up boot
- **Multi-tenant security**: per-account rate-limiting, NATS auth callout for dynamic messaging of credentials, encryption of user secrets, network boundaries

There are different types of *workloads* abstractions:
- **Functions**: long-running, invokable workloads. Used when a client needs an endpoint. E.g.  inference, streaming
- **Tasks**: asynchronous, run-to-completion workloads. Used for GPU jobs that should finish and report status instead of waiting invocation. E.g. batch inference, evaluation, fine-tuning

They can be packaged as:
- **Containers**: workload is a single service
- **Helm charts**: workload need multiple coordinated containers or services


## Building blocks

The components of the system are:
- **Clients**: send AI workloads requests (e.g. "Run Llama-3 on this prompt") for different AI services (e.g. LLM chatbot, image generator, STT model)
- **Container**: ships and runs the AI model 
- **Pods**: small bundle of tightly coupled containers that share memory and networking
  - *Init container*: dowloads model weight before startup
  - *Inference container*: runs the AI workload (e.g. vLLM)
  - *Utils Sidecar*: NVCF built-in helper talks through an outbound gRPC connection to the InvocationService. Sends the received prompts to the inference container and passes answers back over the connection
  - when deployed, the size of Pod is specified (e.g. "1 Pod = 4 H100 GPUs"). The AI inference server (like vLLM) distributes the model weights and math across the GPUs. When replicated horizontally the Pod is treated as an inseparable unit 
- **Node**: physical server/machine with several GPUs that run Pods (e.g. 8 NVIDIA H100 GPUs). 
- **Kubernetes cluster**: a set of nodes managed by kubernetes that handles:
  - *GPU allocation*: tracks free GPUs and assigns them to Pods
  - *Scaling (horizontal)*: replicate the Pods  on more GPUs when traffic spikes and scale down to 0 when there is no traffic
  - *Self-healing*: if a model crashes, kubernetes automatically restarts the Pod
- **NVCA**: NVIDIA Cluster Agent  (one per GPU cluster) *registers* the cluster with the control plane, consumes NATS messages transforms them in Kubernetes Custom Resources to manage *pod lifecycle* (actions like Pod creation, garbage collection)

### Physical hierachy
- **Region (geographical area)**: (e.g. Milan, Frankfurt)
- **Availability zones**: one or more data centers within a region connected with high speed fiber
- **Node (machine)**: single physical computer inside a data center (e.g. NVIDIA DGX server with 8 GPUs)

Depending on the type of cluster:
- A kubernetes cluster can span *multiple availability zones* within a region (treats the set of nodes in different areas as one single cluster)
- A data center can run *multiple kubernetes clusters* creating sets of nodes (in NVCF a data center could run independently a Hub Cluster and 2 GPU Spoke Clusters)
- A kubernetes cluster *cannot* span different regions due to network latency, so more independent kubernetes cluster are run in different regions and connected via NATS

## Architecture
NVCF is built around three independently scalable planes linked by **NATS JetStream**, allowing one central control plane to orchestrate many remote GPU worker clusters

1. **Invocation plane**
   - receives HTTP/gRPC requests and publish them to NATS JetStream
   - manages HTTP invocation and holds connections during cold-start
   - enforces per-account concurrency and request rate limits
2. **Control plane**
   - exposes API for CRUD, deployment and inspection
   - monitors utilization and queue depth to guide autoscaling
   - tracks health and capacity of Pods and GPUs
   - holds and manages secrets and credentials
   - uses Apache Cassandra for saving control plane metadata
3. **Compute plane**
   - runs inside every kubernetes GPU cluster
   - holds the NVCA and Pods
   - integrates acceleration techniques for cold-start
   - exports metrics for observability

<img src="imgs/architecture.jpeg" width="100%">

NVCF is server-side and is split across a **Hub-and-Spoke** distributed architecture:
- **Central Hub (Control & Invocation planes)**: run in a kubernetes cluster. For high availability the hub is distributed spreading replicas across availability zones (different data centers) within one region
- **Remote Spokes (Compute plane)**: run inside each GPU Kubernetes cluster (local or remote) with its own NVCA

The NATS topology depends on the the scale:
- **Self-managed NVCF (default)**: single region/hybrid setups
  - Central Hub (1 location): runs a single highly available NATS JetStream cluster (3-5 servers with Raft for consensus)
  - Remote Spokes (multiple regions): do not run any NATS server, NVCA acts as a NATS client (over TLS, subscribes to cluster scoped subjects `Create.NVCA.*.{clusterID}.*.`)
- **Leaf-node topology**: when remote GPU data center has firewall or needs local NATS
  - Central Hub (1 location): runs NATS JetStream cluster 
  - Remote Spokes (multiple regions): runs compute plain + small NATS server (leaf node). NVCA talks to the local NATS node which connect over TLS to the main Hub
- **Supercluster topology**: used for global cloud scale
  - Regional Hub (multiple regions): control and invocation planes are distributed across regional hubs (C/I planes + NATS cluster) which connect through gateways (requests stay regional while global states like keys are synchronized globally)
  - Remote Spokes (multiple regions): connects to the nearest regional Hub either using a leaf node or directly as client

  
## Request Lifecycle

Function lifecycle:
1. Creation: developer register a function pointing a container image or Helm chart
2. Deployment: developer binds function to target GPU type, regional cluster group and scaling bounds
3. Invocation: clients invoke function through API endpoints, NVCF routes the requests

Request lifecycle (synchronous HTTP):
1. Autoscaler detects zero utilization, sets desired instance count to 0 (no pods running)
2. Caller sends invocation request to InvocationService, authentication is validated and rate limits are checked
3. InvocationService selects target cluster and publishes the payload to the cluster-scoped NATS JetStream subject (`Create.NVCA.*.{clusterID}.*.*`)
4. Autoscaler detects queue depth > 0 and sets desired instances to > 1
5. NVCA in the GPU cluster consumes the message, creates the kubernetes custom resource and spins up or wakes up the function pod
6. The util sidecar in the Pod creates an outbound gRPC connection to the InvocationService
7. The InvocationService sends the payload to the function pod and the pod returns the response
8. NVCA terminated triggers pod deletion and garbage collection

<img src="imgs/lifecycle.png" width="100%">

Long scale up events or heavy cold starts can cause timeouts or retry pressure. Loading a 70B model into VRAM can take even minutes. So NVCF uses **NATS JetStream** as a **durable request buffer**, messages are buffered until the pod is ready, so requests never fail or timeout 

---
Sources:

[https://www.linkedin.com/pulse/day-10-nvidia-cloud-functions-nvcf-serverless-gpu-era-kubesimplify-xbdec/]

[https://blog.kubesimplify.com/nvcf-is-now-open-source-inside-nvidia-s-gpu-function-platform]

[https://docs.nvidia.com/nvcf/overview/architecture-overview]

\+ Gemini

**Summary and deep dive on NATS JetStream in NVCF**

# NVIDIA Cloud Functions (NVCF) & NATS JetStream Architecture

NVCF is a Kubernetes-native, open-source platform and unified API layer designed to deploy AI workloads across multi-cluster environments while abstracting away underlying infrastructure management.

**Core Use Cases:**
- **Real-time AI inference:** Serving AI models over HTTP/gRPC.
- **Low-latency streaming:** Streaming real-time video/audio over WebRTC.
- **Batch & async jobs:** Fine-tuning, evaluation, and simulations.
- **Multi-cluster operations:** A single control plane routing workloads across heterogeneous GPU clusters.

Built with **NATS** as its messaging backbone, NVCF adds:
- **Ingress and protocols:** Public HTTP, gRPC, and WebRTC endpoints, holding connections while Pods cold-boot.
- **Multi-cluster routing:** Hardware, health, and availability-aware routing.
- **Autoscaling:** Horizontal scaling and scale-to-zero based on utilization and queue depth.
- **Service execution:** Kubernetes-native lifecycle management via Custom Resource Definitions (CRDs).
- **Cold-boot acceleration:** Model weight caching and secret injection before container startup.
- **Multi-tenant security:** Per-account rate limiting, NATS auth callout, secret encryption, and network boundaries.

### Workload Abstractions & Packaging
- **Functions:** Long-running, invokable workloads exposing an endpoint (e.g., inference, streaming).
- **Tasks (NVCT):** Asynchronous, run-to-completion GPU jobs (e.g., batch inference, evaluation, fine-tuning).
- **Containers:** Single-service workloads.
- **Helm charts:** Multi-container or coordinated multi-service workloads.

---

## 1. Building Blocks & Physical Hierarchy

- **Clients:** Send AI workload requests (e.g., prompts, audio, batch payloads) over HTTP/SSE, gRPC, or OpenAI-compatible APIs.
- **Pods:** Co-located containers sharing memory and networking, treated as an inseparable unit when replicated horizontally:
  - *Init container (`worker-init`):* Downloads model weights and artifacts before startup.
  - *Inference container:* Runs the AI workload (e.g., vLLM).
  - *Sidecar (`worker-utils` or `pylon`):* `worker-utils` connects to NATS and proxies work/callbacks between the container and the Invocation Plane; `pylon` serves the direct LLM request-router path.
- **Node:** Physical server hosting multiple GPUs (e.g., 8 × NVIDIA H100).
- **Kubernetes Cluster:** Manages GPU allocation, horizontal Pod scaling, and self-healing.
- **NVCA (NVIDIA Cluster Agent):** One operator per GPU cluster. It registers the cluster with the Control Plane, consumes cluster-scoped NATS JetStream lifecycle commands, and translates them into Kubernetes Custom Resources (`ICMSRequest`, `MiniService`) to manage Pod creation and garbage collection. **NVCA is strictly on the orchestration plane—it never routes individual inference requests.**

**Physical Hierarchy:**
- **Region:** Geographical area (e.g., Milan, Frankfurt). A single Kubernetes cluster *cannot* span multiple regions due to latency; regional clusters are linked via NATS instead.
- **Availability Zones (AZs):** Data centers within a region linked by high-speed fiber. A single Kubernetes cluster can span multiple AZs.
- **Node:** Individual physical machine inside a data center.

---

## 2. Architecture: Hub-and-Spoke & Three Planes

NVCF splits responsibilities across three independently scalable planes linked by **NATS JetStream** (shared across all planes, rather than isolated inside the Invocation Plane):

1. **Control Plane (Hub):**
   - `nvcf-api`: CRUD, deployment specs, authorization delegation, and NATS worker token webhook.
   - `function-autoscaler` (Rust): Leader-elected discovery and sharded scaling loop using Cassandra LWT locks and PromQL queries (VictoriaMetrics) to update `requiredNumberOfInstances`.
   - `ICMS` (formerly `SIS`, Spot Instance Service): Registers GPU clusters and publishes Pod/Task lifecycle messages to NATS JetStream.
   - `nats-auth-callout-service` (Go): Dynamic NATS authentication (NKey, OAuth2 JWT, webhook).
   - Stateful/support services: **Apache Cassandra** (metadata/locks), **OpenBao** (secrets/PKI), and **VictoriaMetrics**.
2. **Invocation Plane (Hub):**
   - `http-invocation` (Rust/Axum): Receives HTTP/HTTP2/SSE requests, delegates auth to `nvcf-api`, checks limits via `ratelimiter` (Go/Olric).
   - `grpc-proxy` (Go): Handles HTTP/2 gRPC ingress, bearer tokens, stateful sessions (`nvcf-reqid`), and internal concurrency queues.
   - `llm-api-gateway` + `llm-request-router` (Go): Exposes OpenAI-compatible endpoints and routes directly to `pylon` sidecars.
   - `worker-callback-proxy` (Envoy, optional for multi-cluster HA): Accepts outbound worker callbacks on TCP/UDP port `10084` and forwards them to the exact `http-invocation` or `grpc-proxy` replica holding the client connection.
3. **Compute Plane (Spokes):**
   - Runs inside every GPU Kubernetes cluster with **NVCA**, admission webhooks, and Function/Task Pods.

### Hub-and-Spoke Pattern
The **Central Hub** runs the Control Plane, Invocation Plane, and quorum services (`Cassandra`, `NATS`, `OpenBao` at 3 replicas in HA). **Remote Spokes** run only the Compute Plane and initiate **outbound-only** TLS connections to the Hub—eliminating the need to expose inbound ports on remote GPU clusters behind firewalls/NAT.

---

## 3. NATS Topologies

| Topology                   | Layout                                                                                                                                       | Primary Purpose                                                                                                                             |
| :------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| **Self-managed (default)** | Central Hub runs a 3-node NATS JetStream cluster (Raft quorum, `RF=3`). Remote spokes run **no** NATS server; NVCA connects as a TLS client. | Single-region or hybrid setups with minimal operational overhead.                                                                           |
| **Leaf-node**              | Central Hub runs the JetStream cluster; each remote spoke runs a lightweight local NATS **leaf node** connected over TLS to the Hub.         | Remote GPU data centers behind restrictive firewalls, unstable WAN links, or requiring local traffic aggregation.                           |
| **Supercluster**           | Multiple regional Hubs (C/I planes + NATS clusters) linked via **NATS Gateways**; spokes connect to the nearest Hub.                         | Global cloud scale: keeps requests and data regional (low latency, data locality) while synchronizing only subscribed global state/chatter. |

---

## 4. Deep Dive: NATS JetStream Streams, Actors & Use Cases

In NVCF's open-source self-managed stack, **NATS JetStream streams use memory storage** (replicated across 3 nodes with Raft `RF=3` for availability rather than disk persistence). They serve distinct orchestration and dispatch roles:

| Stream / Channel                                                     | Subject Pattern                               | Producer → Consumer                                                                 | Purpose & Key Details                                                                                                                                                                                                                                                 |
| :------------------------------------------------------------------- | :-------------------------------------------- | :---------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`CreateNvcaFunctionTaskStream`**                                   | `Create.NVCA.*.{clusterID}.*.*`               | **ICMS (`sis`)** → **NVCA** (durable consumer `{streamName}-{clusterID}`)           | Global orchestration stream for provisioning/scaling Functions and launching Tasks. Payload JSON: `{requestId, ncaId, action, deploymentId, functionDetails, taskDetails}`. NVCA translates it into `ICMSRequest` (`nvca/v2beta1`) and deduplicates by NATS sequence. |
| **`TerminateNvcaStream`**                                            | `Terminate.NVCA.{clusterID}`                  | **ICMS (`sis`)** → **NVCA** (durable consumer `{streamName}-{clusterID}`)           | Global teardown stream for scale-down, scale-to-zero, undeploy, Task cancellation/timeout/completion, and Pod garbage collection.                                                                                                                                     |
| **Worker request path** *(internal stream names not publicly fixed)* | Scoped per `function version` (account `APP`) | **`http-invocation` / `grpc-proxy`** → **`worker-utils`** (competing pull consumer) | Dispatches inference *work messages* (headers, attach tokens, and the callback address of the exact Hub replica holding the client request).                                                                                                                          |
| **Cross-cluster chatter**                                            | Regional NATS subjects                        | **`http-invocation`**, **`grpc-proxy`**, **`llm-api-gateway`**                      | Lightweight *usage-state chatter* across replicas/regions. For `llm-api-gateway`, this is the **only** use of NATS.                                                                                                                                                   |
| **Auth Callout**                                                     | Core NATS Request/Reply                       | **NATS Server** ↔ **`nats-auth-callout-service`**                                   | Authenticates workers and NVCA via `POST /v2/nvcf/webhook/nats-auth`. Supports shared `nkey` or scoped `token` auth (restricting a worker strictly to its own `function version` subjects).                                                                           |

### Lifecycle Stream Triggers
- **Published to `CreateNvcaFunctionTaskStream` when:**
  - A Function is initially deployed (`POST /v2/nvcf/deployments/...`).
  - `function-autoscaler` raises `requiredNumberOfInstances` via `nvcf-api` (including scale-up from `0`).
  - A user raises `minInstances` via `PATCH`, or a `DEGRADED` function requires replacement replicas.
  - A Task (NVCT) is launched (`taskDetails` travels directly in this message).
- **Published to `TerminateNvcaStream` when:**
  - `function-autoscaler` scales down or hits `SCALING__SCALE_TO_ZERO_IDLE_TIMEOUT_SECONDS` (default **1,800s / 30 min**).
  - A user undeploys a Function or lowers `maxInstances`.
  - A Task finishes (`COMPLETED`), errors, is canceled/deleted, or exceeds `maxRuntimeDuration`.

---

## 5. Competing Consumers, Backpressure & Flow Control

Unlike NVCA (which uses **one durable consumer per cluster** `{streamName}-{clusterID}`), Function Pods **must not** each create a separate durable consumer—that would cause pub-sub fan-out and run every prompt on every GPU.

Instead, JetStream implements the **competing consumers** pattern:
- **Single shared durable pull consumer per function:** JetStream tracks state centrally via Raft. Newly booted Pods attach to the existing consumer and immediately pull the next unacknowledged message.
- **No duplicate processing:** Pulling message `M1` marks it *in-flight* and starts `AckWait`. Other Pods pull `M2`. Once inference completes, `Ack` marks `M1` done (or deletes it under `WorkQueue` retention).
- **Crash recovery & long inferences:** If a Pod dies before `Ack`, JetStream redelivers `M1` when `AckWait` expires. For slow generations, the worker sends `InProgress` to reset the timer without triggering duplicate delivery.

**Preventing Worker Auto-Flooding:**
1. **Slot-gated pulling:** `worker-utils` tracks the container's available concurrency (`max_concurrency - in_flight`) and requests a batch strictly matching free GPU slots. Full Pods stop pulling.
2. **Long polling (`max_wait`):** When the queue is empty, pull requests wait server-side until a message arrives or the timer expires, avoiding busy-polling.
3. **Broker-side limits:** `MaxAckPending` caps unacknowledged messages across the consumer; `MaxRequestBatch` / `MaxRequestMaxBytes` bound single pulls; `MaxWaiting` limits concurrent pending pull requests; `MaxDeliver` stops poison-message loops.
4. **Upstream protection:** `ratelimiter` enforces per-account and per-function limits before requests enter the queue.

---

## 6. Request Dispatch: Pull (NATS) vs. Push (`llm-request-router`)

NVCF does **not** use a single uniform data path across all workload types. How requests and payloads reach a Pod depends on the protocol:

| Workload Path                                 | Dispatch Mechanism                                               | Payload / Callback Transport                                                                                                  | Key Reason                                                                                                                                                            |
| :-------------------------------------------- | :--------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Generic HTTP / SSE** (`http-invocation`)    | **Pull via NATS** (`work message` published to JetStream)        | Worker opens outbound **HTTP/1** callback to the specific `invocation-service` Pod (port `8443` direct or Envoy TCP `10084`). | Decoupling, outbound-only networking, natural load balancing across stateless Pods, and buffering during cold-start.                                                  |
| **Stateful gRPC** (`grpc-proxy`)              | Internal memory queue → **Pull via NATS**                        | Worker opens outbound **HTTP/1 CONNECT** (port `10086`, single-replica legacy) or **HTTP/3 CONNECT** (Envoy UDP `10084`, HA). | Supports stateful sessions (`nvcf-reqid`) while keeping worker connections outbound.                                                                                  |
| **OpenAI-compatible LLM** (`llm-api-gateway`) | **Active Push** via `llm-request-router` (no NATS worker stream) | Direct router → worker gateway → `pylon` sidecar.                                                                             | Enables **KV-cache reuse** via sticky routing (`prompt_cache_key`) and load-aware algorithms (`round_robin`, `power_of_two`, `pulsar`, `groq_multiregion`, `random`). |

### Why Not Mix Both Inside a Single JetStream Stream?
A hybrid design—publishing generic requests to `work.{funcId}.shared` and sticky requests to `work.{funcId}.pod.{podId}`—is conceptually possible (**note:** NATS never publishes to wildcards; wildcards are subscription/filter-only, and `WorkQueue` retention forbids overlapping consumer filters). However, pure JetStream mixing adds heavy trade-offs:
- **State overhead remains:** The Invocation Plane still needs to track which `podId` holds which KV cache.
- **Head-of-line blocking & crashes:** If Pod `A` stalls or scales down, messages on its exclusive `1:1` consumer cannot be stolen by healthy Pods without timeout-and-republish logic.
- **Dual-consumer scheduling & Raft churn:** Workers must balance concurrency across two consumers (risking starvation or over-fetching), and creating ephemeral durable consumers per Pod increases Raft metadata churn during frequent scale-to-zero cycles.

Where outbound-only NATS affinity *is* desired, a cleaner pattern is **best-effort Core NATS** for sticky routing with fast fallback to a shared JetStream queue on timeout, or **fixed logical shards** (`work.{funcId}.shard.{0..N-1}`) to keep the durable consumer count constant.

---

## 7. End-to-End Request Lifecycle (Separating Control & Data Flows)

To avoid conflating orchestration and inference, the lifecycle is best understood as two cooperating flows:

**Flow A — Pod Provisioning & Teardown (Control Plane ↔ Compute Plane)**
1. A deploy, `function-autoscaler` decision, or Task creation triggers **ICMS** to publish a JSON command to **`CreateNvcaFunctionTaskStream`** (`Create.NVCA.*.{clusterID}.*.*`).
2. The target cluster's **NVCA** pulls the message from its durable consumer (`{streamName}-{clusterID}`), creates an `ICMSRequest` CRD, and reconciles the Pod (`worker-init` → inference container → `worker-utils` sidecar).
3. On scale-down, undeploy, or Task completion, **ICMS** publishes to **`TerminateNvcaStream`** (`Terminate.NVCA.{clusterID}`), triggering Pod deletion and garbage collection.

**Flow B — Synchronous HTTP Invocation (with Cold-Start from Zero)**
1. **Idle state:** Autoscaler keeps desired instances at `0`; no Pods are running.
2. **Ingress:** Client calls `http-invocation` (`POST /v2/nvcf/exec/functions/{id}` or `Host: {FUNCTION_ID}.invocation.<domain>`).
3. **Validation:** `http-invocation` validates auth via `nvcf-api`, checks limits via `ratelimiter`, assigns `nvcf-reqid`, and attaches W3C `traceparent`.
4. **Buffering:** If no Pod is ready (e.g., loading a 70B model into VRAM can take minutes), the request is buffered via NATS JetStream so it does not drop immediately, while `http-invocation` holds the client connection open.
5. **Wake-up:** Autoscaling detects demand and raises `requiredNumberOfInstances` (`≥ 1`), triggering **Flow A**.
6. **Pull, callback & response:** Once the model is ready in VRAM, `worker-utils` pulls the *work message* from NATS, opens the outbound callback to the exact `http-invocation` Pod holding the client connection, forwards the prompt to the local inference container, and streams the response back to the client.
7. **Scale-to-zero:** After the idle timeout (`1,800s` default) with no traffic, the autoscaler resets desired instances to `0` and **ICMS** publishes to **`TerminateNvcaStream`**.

---

## Sources
- [NVIDIA Cloud Functions (NVCF) Documentation](https://docs.nvidia.com/nvcf/overview/overview)
- [NVCF Architecture Overview](https://docs.nvidia.com/nvcf/overview/architecture-overview)
- [NVCF Self-Managed High Availability & Worker Callback Proxy](https://docs.nvidia.com/nvcf/self-managed/high-availability)
- [NVCF Function Autoscaling & Upgrade Recovery](https://docs.nvidia.com/nvcf/self-managed/upgrade-recovery)
- [NVCF LLM Gateway](https://docs.nvidia.com/nvcf/overview/llm-gateway)
- [NVIDIA/nvcf (dsx-ai-factory/nvcf) on GitHub](https://github.com/NVIDIA/nvcf)
- [Synadia — Scaling Global AI Inference with NATS JetStream](https://www.synadia.com/blog/scaling-global-ai-inference-with-nats-jetstream)
