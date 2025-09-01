## [[Scheduling Metrics]]
## Basic Scheduling Algorithms

### FIFO (First In, First Out)
- **Strategy**: Run processes in order of arrival
- **Pros**: Simple to implement, fair in arrival order
- **Cons**: Poor turnaround time if long jobs arrive first (convoy effect)

### Shortest Job First (SJF)
- **Strategy**: Run the shortest job first
- **Pros**: Optimal turnaround time when all jobs arrive simultaneously
- **Cons**: Requires knowledge of job lengths, can starve long jobs

### Shortest Time-to-Completion First (STCF)
- **Strategy**: Preemptive version of SJF - always run job with least remaining time
- **Pros**: Better turnaround time than SJF with arrivals at different times
- **Cons**: Poor response time, still requires job length knowledge

### Round Robin (RR)
- **Strategy**: Give each process a time slice, then move to next process
- **Pros**: Good response time, fair CPU sharing
- **Cons**: Poor turnaround time for short jobs

## Advanced Scheduling: Multi-Level Feedback Queue (MLFQ)

MLFQ attempts to optimize for both turnaround time and response time without prior knowledge of job lengths.

### MLFQ Rules

**Rule 1**: If Priority(A) > Priority(B), A runs (B doesn't)
**Rule 2**: If Priority(A) = Priority(B), A & B run in Round Robin
**Rule 3**: When a job enters the system, it is placed at the highest priority (topmost queue)
**Rule 4a**: If a job uses up an entire time slice while running, its priority is reduced (moves down one queue)
**Rule 4b**: If a job gives up the CPU before the time slice is up, it stays at the same priority level
**Rule 4c**: To prevent gaming of scheduler, once a job uses up its time allotment at a given level (regardless of how many times it has given up the CPU), its priority is reduced
**Rule 5**: After some time period S, move all jobs in the system to the topmost queue

### MLFQ Benefits
- **Interactive processes** stay at high priority (good response time)
- **CPU-intensive processes** move to lower priority (don't interfere with interactive work)
- **Prevents starvation** through periodic priority boost (Rule 5)

## Proportional Share Scheduling

### Lottery Scheduling
- Each process gets tickets representing its share of CPU
- Scheduler randomly picks a winning ticket
- Process holding that ticket gets to run
- More tickets = higher probability of running

### Stride Scheduling
A deterministic version of proportional share scheduling:

```c
current = remove_min(queue);      // pick client with minimum pass value
schedule(current);                // use resource for quantum
current->pass += current->stride; // compute next pass using stride
insert(queue, current);           // put back into the queue
```

**Stride calculation**: `stride = large_number / tickets`
- Fewer tickets → larger stride → less frequent scheduling
- More tickets → smaller stride → more frequent scheduling
