# ESSAY_TASKS.md — Performance Characteristics Evaluator Tasks

This document describes the three core tasks that the **performance-characteristics-evaluator** function must perform to fulfill its purpose of evaluating how well a candidate item's performance profile fits a given context.

## Task 1: Core Performance Metrics Assessment

**Purpose:** Evaluate the fundamental performance metrics (throughput, latency, and resource efficiency) to determine if the item can handle the workload described in the context.

**What this task evaluates:**

This task focuses on the quantitative performance dimensions that directly determine whether the system can do the work required. It examines:

- **Throughput and Capacity:** Can the item handle the volume of work implied by the context? Does it have appropriate headroom for growth or variance? Will it handle peak loads mentioned in the context?

- **Latency Appropriateness:** Does the item's latency profile match the use case class? For real-time contexts (gaming, trading, interactive UIs), sub-millisecond to low-millisecond latency is critical. For interactive contexts (web APIs, user requests), hundreds of milliseconds are acceptable. For batch contexts (ETL, reports, analytics), latency is largely irrelevant. The task must infer the latency class from context descriptions.

- **Resource Efficiency:** Does the item's consumption of CPU, memory, disk, and network resources fit the deployment constraints and cost sensitivity described in the context? A memory-hungry system is inappropriate for edge deployment. An inefficient system is costly in cloud contexts. Resource consumption must be proportionate to the work performed.

**Key evaluation signals:**

- **LOW appropriateness:** Insufficient throughput for stated load, latency too high for use case class (e.g., seconds when milliseconds are needed), excessive resource consumption for deployment environment, no headroom for variance or growth, performance claims lack specificity or credibility
- **HIGH appropriateness:** Throughput meets or exceeds requirements with reasonable headroom, latency appropriate for use case class including tail latency (P95, P99), resource consumption proportionate to constraints and budget, performance claims are specific and contextualized, proven at relevant scale

The task must detect both underperformance (hard penalty) and overperformance (gentle penalty). A system with 10x the needed throughput using 10x the resources scores lower than one matching requirements efficiently.

## Task 2: Scalability and Operational Resilience

**Purpose:** Evaluate whether the item can grow, adapt, and remain reliable under the conditions described in the context.

**What this task evaluates:**

This task focuses on dynamic performance characteristics — how the system behaves as conditions change:

- **Scalability:** Can the item scale to meet growth expectations in the context? Does it support the scaling model the deployment environment requires (horizontal vs. vertical, auto-scaling vs. manual, cloud-native vs. on-premise)? Are scaling limits mentioned, and do they align with projected needs?

- **Reliability and Failure Characteristics:** Does the item's reliability model match the criticality implied by the context? Financial systems need extreme reliability and data durability. Social features can tolerate occasional failures. Does the item fail gracefully or catastrophically? What happens during partial failures, network partitions, or resource exhaustion?

- **Cold Start and Warm-up Behavior:** Does the item's initialization time fit the deployment pattern? Serverless contexts demand fast cold starts (seconds). Auto-scaling contexts need quick warm-up. Long-running services can tolerate slow initialization. Does the item reach steady-state performance quickly or slowly?

**Key evaluation signals:**

- **LOW appropriateness:** Cannot scale to meet growth projections, scaling model doesn't fit deployment environment (e.g., requires horizontal scaling but context is single-server), catastrophic failure modes in a high-reliability context, single points of failure where redundancy is needed, slow cold start in serverless/auto-scaling contexts, long warm-up period preventing effective auto-scaling, reliability claims without architectural support
- **HIGH appropriateness:** Scalability model matches deployment environment and growth trajectory, proven scaling track record at relevant scale, graceful degradation under failure, redundancy proportionate to reliability requirements, fast cold start when deployment pattern demands it (or cold start irrelevant for long-running contexts), quick warm-up enabling responsive scaling, failure recovery mechanisms appropriate for criticality level

The task must recognize that scalability only matters when growth is expected, reliability requirements vary by context, and cold start performance is deployment-pattern dependent. Penalizing a batch system for slow cold start is inappropriate; penalizing a serverless function for slow cold start is critical.

## Task 3: Adversarial Resilience and Holistic Integration

**Purpose:** Evaluate the item's performance under hostile conditions and provide a holistic assessment that captures dimension interactions and overall contextual fit.

**What this task evaluates:**

This task addresses both adversarial scenarios and the complete picture:

- **Performance Under Adversarial Conditions:** Does the item maintain acceptable performance when facing hostile inputs, abuse, or attacks? For public-facing contexts, this includes rate limiting, input validation, resource bounds, timeout handling, circuit breakers, backpressure mechanisms, and DDoS resilience. For internal contexts, this may be less critical but still relevant for robustness.

- **Holistic Integration:** Synthesizing across all dimensions, does the item's complete performance profile fit the context? Do dimension interactions reveal problems (e.g., good throughput but poor latency, high scalability but slow cold start undermining it)? Is the overall complexity proportionate to needs? Does the item's performance philosophy align with the context's requirements (e.g., eventual consistency for a system requiring strong consistency)?

**Key evaluation signals:**

- **LOW appropriateness:** Public-facing system without rate limiting or input validation, no backpressure mechanisms in high-throughput contexts, vulnerable to algorithmic complexity attacks, resource exhaustion possible under adversarial load, dimension conflicts (scalability undermined by cold start, throughput achieved at unacceptable latency), over-engineering creating unnecessary complexity, performance claims that don't map to actual workload patterns in context, mismatch in consistency model or architectural philosophy
- **HIGH appropriateness:** Adversarial resilience proportionate to threat exposure, rate limiting and input validation present when needed, backpressure and circuit breakers for reliability, graceful degradation under attack, dimensions work together harmoniously, complexity proportionate to requirements, performance claims align with context's actual workload, proven production track record in similar contexts, architectural philosophy matches context needs

This task must capture what individual dimension assessments might miss: the gestalt, the interactions, the subtleties. It should detect "performance theater" — systems that look impressive on benchmarks but don't fit the actual use case. It should recognize when all dimensions align to create an excellent fit, or when conflicts between dimensions create problems despite individually good scores.

---

## Summary

These three tasks work together to provide comprehensive evaluation:

1. **Core Performance Metrics Assessment** — Can it do the work? (throughput, latency, resources)
2. **Scalability and Operational Resilience** — Can it grow and stay reliable? (scaling, failures, cold start)
3. **Adversarial Resilience and Holistic Integration** — Can it handle abuse, and does everything fit together? (adversarial conditions, gestalt)

Each task produces a score based on the binary LOW/HIGH responses, and the final function output combines these scores to produce a single 0-1 scalar representing the overall contextual appropriateness of the item's performance characteristics.
