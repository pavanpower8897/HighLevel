Metadata
category
Distributed Systems
tags
Kafka
Redis
Event-Driven Architecture
Scalability
System Design
title
Bulk vs Individual Station Assignment Publishing
Bulk vs Individual Station Assignment Publishing
Engineering learning note --- Distributed systems and event-driven
architecture

Executive recommendation
Retain bulk publishing, but replace positional comma-separated
fields with a structured payload containing independently validatable
vehicle-assignment objects.

This preserves efficient communication and pipelined Redis writes while
providing most of the failure isolation associated with per-vehicle
messages.

Core principle: Choose the right failure boundary without
unnecessarily changing the communication unit. A vehicle can be the
unit of validation and processing even when a batch is the unit of
transport.

1. The two options
Dimension Bulk messages One message per vehicle

Transport unit One Kafka message One Kafka message per
contains many assignment
assignments

Failure isolation Requires record-level Naturally isolated per
validation in the message
consumer

Infrastructure overhead Lower message and Higher message,
dispatch overhead scheduling and broker
overhead

Processing Batch processing and Fine-grained
Redis pipelining independent processing

Ordering Batch/partition Can key by vehicle for
ordering; validate per-vehicle ordering
solve version

Completeness Can track expected Requires explicit
batches per solver run run-level completion
tracking

Best fit Periodic large solver Streaming or
runs independently
actionable events
Bulk optimizes communication efficiency. Individual messages optimize
independent delivery and processing. Neither is universally better.

2. Scale economics: network round trips
Assumptions
These are illustrative estimates, not production measurements:

20,000 vehicles per city per solver cycle.
500 vehicles per Kafka batch.
Redis pipeline size of 50 vehicles.
Each vehicle requires one GET and one SET.
Bulk processing uses two Redis commands per vehicle, pipelined in
groups of 50.
    Vehicles     Bulk Kafka     Individual     Bulk Redis     Individual
                   messages Kafka messages    round trips    Redis round
                                                                   trips
      20,000             40         20,000            800         40,000

      50,000            100         50,000          2,000        100,000

     100,000            200        100,000          4,000        200,000

     200,000            400        200,000          8,000        400,000
Important distinction
The number of Redis commands is approximately the same in both designs:
two commands per vehicle.

Bulk primarily reduces network round trips and per-message overhead.
It does not eliminate the underlying Redis work.

If Redis CPU or command execution is the bottleneck, batching alone will
not fix it. Measure the actual bottleneck before optimizing the
transport format.

What becomes expensive with individual publishing?
At 200,000 vehicles per solver cycle, individual publishing means
200,000 Kafka messages instead of 400 bulk messages. This can increase:

Message metadata and serialization overhead.
Producer and broker request overhead.
Consumer scheduling and dispatch overhead.
Acknowledgement and retry activity.
Operational complexity when tuning consumer concurrency.
Horizontal consumer scaling can help throughput, but it introduces
additional coordination and infrastructure cost.

3. Trade-off: infrastructure efficiency vs failure isolation
With positional arrays such as vehicle_ids and station_ids, a length
mismatch can invalidate the entire batch. That makes the batch a
dangerously large failure boundary.

Per-vehicle Kafka messages avoid this, but they are not the only way to
isolate failures.

Better payload shape
Use one structured object per vehicle:

{
  "solve_id": "solve-123",
  "city_id": "1",
  "batch_number": 1,
  "total_batches": 40,
  "assignments": [
    {
      "vehicle_number": "A",
      "lat": 28.52,
      "lng": 77.15,
      "stations": [
        {
          "id": 45,
          "expected_batteries": 5,
          "expected_wait_min": 8
        }
      ]
    },
    {
      "vehicle_number": "B",
      "lat": 28.53,
      "lng": 77.16,
      "stations": [
        {
          "id": 46,
          "expected_batteries": 3,
          "expected_wait_min": 6
        }
      ]
    }
  ]
}
The consumer should:

Validate each assignment independently.
Skip and count malformed records.
Continue processing valid records.
Retry the batch for infrastructure-level failures only when replay
is safe and idempotent.
Key learning: Don't pay the infrastructure cost of individual
publishing just to achieve failure isolation. Fix the failure boundary
in the payload and consumer.

4. Trade-off: fast partial updates vs consistent solver state
Bulk delivery can expose partial results if some batches fail.
Individual delivery can make partial visibility even more granular.

Neither transport model automatically guarantees that all vehicles are
using one coherent solver snapshot.

Example
A solver run produces 20,000 assignments across 40 batches. If only 25
batches are consumed successfully:

12,500 vehicles may have new assignments.
7,500 vehicles may still have previous assignments.
The overall station allocation may no longer reflect the solver's
intended distribution.
This mixed snapshot may be more dangerous than a small processing delay.

Separate delivery from activation
Consider assigning every solver run a unique solve_id or version.

Generate assignments with a unique solve_id.
Consume and validate each batch.
Durably track processed batches and record-level outcomes.
Compare received/processed batch counts against total_batches.
Activate the new solver snapshot only after the required
completeness condition is met.
Use a timeout, bounded retries and a fallback to the previous active
snapshot.
Implementation caution: A completion marker alone does not provide
atomic visibility. If readers must never observe a mixed snapshot, use
durable staging plus an atomic version/pointer switch, or an
equivalent consistency mechanism.

This separates three concepts:

Delivery: Did the consumer receive the data?
Processing: Were the assignments validated and written?
Activation: Is this solver run now the active snapshot?
5. Other scale considerations
5.1 Kafka partitioning
Using city_id as the Kafka key:

Keeps a city's batches on one partition.
Preserves ordering within that city's stream.
Can create a hot partition for a high-volume city.
If a city becomes a bottleneck, consider deterministic sharding within a
city.

Using vehicle_number as the key distributes assignments across
partitions and makes per-vehicle ordering easier, but loses natural
ordering across batches of the same solver run.

Remember: Kafka ordering is guaranteed only within a partition.
Retain solve-version checks regardless of the keying strategy.

5.2 Retry amplification
A transient Redis failure may cause a whole batch to be replayed, while
individual messages can retry only the failed vehicle.

Scenario Bulk Individual

One vehicle fails Skip one record with Isolated to one message
validation record-level handling

Redis transient failure May retry the batch Retry individual
message

Consumer crashes Replay batch Replay individual
messages

Poison message Can block processing if Can isolate one message
not isolated
Recommended safeguards:

Keep writes idempotent.
Distinguish record-level errors from infrastructure errors.
Use bounded retries.
Define dead-letter or quarantine handling for poison records.
Avoid retrying an entire batch because one vehicle has invalid data.
5.3 Payload size and backpressure
Bound batches by both:

Maximum vehicle-record count.
Maximum serialized message size.
A batch of 500 simple assignments may be small, while 500 assignments
with multiple station recommendations and metadata may be much larger.

Monitor:

Consumer lag.
Batch processing time.
Redis pipeline latency.
Batch retry rate.
Invalid-record rate.
Per-city partition load.
Serialized payload size.
Tune batch size using measurements, not only a fixed vehicle count.

6. Recommended design
Area Recommendation

Publishing Keep bulk publishing for periodic
solver runs

Payload Structured object per vehicle;
avoid parallel positional arrays

Batch bounds Set maximum vehicle count and
maximum serialized size

Consumer Validate and process each vehicle
independently

Redis Retain pipelined writes; measure
whether Redis or network is the
bottleneck

Freshness Use solve_id/version and
per-vehicle freshness checks

Completeness Track expected vs processed batches
and alert on incomplete runs

Activation Use versioned staging and atomic
activation if snapshot consistency
is required

Partitioning Start with city-level key if load
permits; monitor hot partitions
When should we reconsider individual publishing?
Revisit per-vehicle events if:

Downstream services need to react to each assignment independently.
The solver becomes streaming or incremental.
Per-vehicle event lifecycle and replay become first-class
requirements.
Per-vehicle ordering is important to consumers.
Measured message overhead is acceptable at the target scale.
Do not switch solely to avoid positional-payload failure.

7. Questions for the design review
What is the measured bottleneck today? Kafka throughput,
consumer CPU, Redis latency, network round trips or worker
scheduling?
What is the acceptable assignment propagation latency?
Milliseconds, seconds or within the solver interval?
Must all assignments from one solver run become active together,
or is partial visibility acceptable?
Can a small percentage of invalid assignments be isolated without
replaying the full batch?
How does the design behave at 10× fleet scale, and what metric
would trigger a change?
Final takeaway
We should retain bulk publishing because it is more efficient for
large periodic solver runs. But we should make every vehicle
assignment independently processable, add run-level completeness
tracking, and separate delivery from activation where consistency
requires it. This gives us record-level failure isolation without
paying the cost of one Kafka message per vehicle.

Decision principle: Optimize for the system's measured bottleneck
and required consistency model---not for message granularity in
isolation.

Personal learning: broader system-design lessons
Separate transport granularity from processing granularity. They
do not have to be the same.
Choose failure boundaries deliberately. A malformed record
should not unnecessarily invalidate unrelated records.
Distinguish throughput from latency. Fewer messages and fewer
network round trips improve efficiency, but may not improve
time-to-first-result.
Separate data delivery from state activation. Receiving data
does not automatically mean a new snapshot is safe to expose.
Measure before scaling. Identify whether the bottleneck is the
broker, consumer, network, Redis or application logic.
Design for 10× growth without prematurely paying 10×
infrastructure cost.
