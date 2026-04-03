# Distributed Systems & Networks - Disk Scheduling Analysis

This project explores disk scheduling algorithms in a distributed systems context, specifically focusing on the Shortest Seek Time First (SSTF) algorithm through simulation.

## Project Structure

- `theory-part-1/`: Theoretical questions and analysis (Part 1).
- `theory-part-2/`: Theoretical questions and analysis (Part 2).
- `disk-scheduling-simulation/`: Contains simulation results for the SSTF scheduling policy using the DiskSim simulator.
  - `sstf_results.txt`: Comprehensive simulation statistics, including access time averages, standard deviations, and seek latency distributions using the `hp_c2247a.trace` trace file.

## Key Concepts

### SSTF Scheduling
Shortest Seek Time First (SSTF) is a disk scheduling algorithm that selects the pending request with the minimum seek time from the current head position. While it improves throughput compared to FCFS, it can potentially lead to starvation for requests far from the current head position.

### Simulation Environment
The simulation was conducted using **DiskSim v2.01.016**, an efficient, accurate, and highly configurable disk system simulator. 

- **Trace File:** `hp_c2247a.trace`
- **Metric analyzed:** Average access time, seek latency, and device queue statistics.
