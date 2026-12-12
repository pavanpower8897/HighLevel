
The most important takeaway
There are three different costs:
1. Lock contention: Goroutines compete for exclusive access to shared data.
2. Scheduling overhead: Runtime coordinates which goroutine gets to execute.
3. Cache-coherence overhead: CPU cores coordinate access to shared memory.


Great question. This is where understanding the Go scheduler and CPU architecture becomes important.

Let's understand why lock handoffs and scheduling consume CPU resources instead of doing useful business work.
1. First, understand what happens when a goroutine requests a mutex
Suppose 100 goroutines are executing this code:
var mu sync.Mutex

func updateMap(key string) {
    mu.Lock()
    data[key]++
    mu.Unlock()
}


Only one goroutine can hold the mutex at a time.

Imagine G1 currently owns the lock.
Initial state
G1
Holds lock

G2
Waiting

G3
Waiting

G4
Waiting

Other goroutines may also be waiting or doing work outside the critical section.

2. Why does lock handoff create overhead?
Let's follow what happens.

Step 1: G1 acquires the lock

G1 executes:
mu.Lock()
data[key]++


It performs the actual business operation.

Step 2: G1 releases the lock
mu.Unlock()


Now another goroutine can acquire the lock.

Step 3: Another goroutine needs to run

Suppose G2 is waiting.

The runtime may need to wake a waiter and coordinate access to the mutex.

Step 4: G2 gets CPU time and executes

G2 must acquire the lock and perform its operation.

This coordination has costs:
- Mutex state must be updated atomically.
- Waiting goroutines may need to be awakened.
- Scheduler queues may need to be updated.
- The CPU may need to synchronize cache lines between cores.
These operations consume time without directly updating your application data.

One important nuance: Go mutexes have optimized fast paths. Not every Unlock() causes a goroutine wake-up or an expensive context switch. The overhead becomes significant under heavy contention.
3. Why does scheduling create overhead?
Now let's understand the Go scheduler.

Go uses an M:N scheduler:
- G = Goroutine (your application task)
- M = OS thread
- P = Processor resource required to execute Go code
Suppose you have:
- 8 CPU cores available to Go.
- 200 goroutines ready to execute.
The scheduler needs to distribute runnable goroutines across available execution resources.
