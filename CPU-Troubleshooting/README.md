# Day 2: Linux CPU Deep Dive — Pinpoint PID, User vs Kernel & Context Switching

A practical guide to isolating CPU bottlenecks: identifying the offending PID, separating User vs Kernel time (`%usr` vs `%sys`), and diagnosing true computation vs context-switching thrashing.

---

## 🎯 The 3 Critical CPU Questions

When CPU saturation strikes, answer these three questions in order:

1. **Is the CPU busy or queued?** (Saturation vs Utilization)
2. **Where is time being spent?** (User space, Kernel space, SoftIRQs, or Hypervisor Steal)
3. **Is it real computation or excessive thrashing?** (Productive execution vs Context-switching overhead)

---

## 🧠 Core Architecture Concepts

### 1. Linux Scheduler: CFS & EEVDF
* Modern Linux kernels use **CFS (Completely Fair Scheduler)** or **EEVDF (Earliest Eligible Virtual Deadline First)** (Linux 6.6+).
* When processes wait in the run queue (`r` in `vmstat`), that wait time represents **pure added latency** before application logic even starts executing.

### 2. Context Switching: Voluntary vs Involuntary
Context switching incurs heavy overhead: saving CPU registers, flushing TLB/CPU caches, and swapping thread stacks. High rates (**> 50,000–100,000/sec per host**) indicate cycle-wasting thrashing.

| Type | Trigger | Typical Cause |
| :--- | :--- | :--- |
| **Voluntary (`cswch/s`)** | Thread yields CPU voluntarily | Waiting on I/O, sleep calls, mutexes, lock contention |
| **Involuntary (`nvcswch/s`)** | Kernel forcefully preempts thread | Time-slice exhaustion, higher-priority thread preemption |

---

## 🔍 Day 2 Diagnostic Workflow

```text
[vmstat: r > cores OR CPU % > 80%]
                 │
                 ▼
       mpstat -P ALL 1 3
                 │
  ┌──────────────┼──────────────┬──────────────┐
  ▼              ▼              ▼              ▼
High %usr      High %sys      High %soft     High %steal
(> 70-80%)     (> 20-30%)     (> 10%)        (> 5%)
```

---

### Step 1: Detect CPU Saturation Trigger

Check if processes are backed up in the run queue:

```bash
vmstat -w 1 5
```

* **Trigger condition**: `r` > number of CPU cores **OR** overall CPU utilization > 80%.

---

### Step 2: Per-Core Breakdown Across Subsystems

```bash
mpstat -P ALL 1 3
```

Determine which CPU metric is spiking across your cores:

| Metric | Threshold | Diagnosis Branch |
| :--- | :--- | :--- |
| **`%usr`** | `> 70-80%` | Application code CPU burn ➔ **Branch A** |
| **`%sys`** | `> 20-30%` | Kernel syscall / context-switch overload ➔ **Branch B** |
| **`%soft`** | `> 10%` | Network / packet interrupt storm ➔ **Branch C** |
| **`%steal`** | `> 5%` | Hypervisor CPU starvation / noisy neighbor ➔ **Branch D** |

---

## 🛠️ Diagnostic Branches

### Branch A: High `%usr` (Application CPU Burn)

1. **Identify offending process(es):**
   ```bash
   pidstat -u 1 3
   ```

2. **Break down by thread under that PID:**
   ```bash
   pidstat -t -p <PID> 1 3
   ```

3. **Profile application stack / Generate Flame Graph:**
   ```bash
   # Option 1: Linux perf
   perf top -p <PID>

   # Record for a flame graph:
   perf record -F 99 -p <PID> -g -- sleep 10
   perf report

   # Option 2: BCC / eBPF tools
   profile-bpfcc -p <PID> -F 99 10
   ```

---

### Branch B: High `%sys` (Kernel Overhead & Context Switching)

1. **Check context switch rate per process:**
   ```bash
   pidstat -w -u 1 3
   ```
   * Inspect **`cswch/s`** (voluntary) vs **`nvcswch/s`** (involuntary).
   * **High `cswch/s`**: Lock contention, database connection pool bottlenecks, blocking I/O.
   * **High `nvcswch/s`**: CPU oversubscription; too many active threads fighting for CPU cores.

2. **Inspect Kernel Call Stacks in Real Time:**
   ```bash
   perf top -g
   ```
   * Look for spinlocks (`raw_spin_lock`), memory allocation routines, or frequent filesystem syscalls (`read`, `write`, `epoll_wait`).

---

### Branch C: High `%soft` (SoftIRQ / Network Flood)

1. **Identify the interrupt type:**
   ```bash
   watch -d -n 1 cat /proc/softirqs
   ```
   * Look for rapidly incrementing rows (usually `NET_RX` or `NET_TX`).

2. **Check network interface packet rates:**
   ```bash
   sar -n DEV 1 3
   ```
   * High `rxpck/s` or `txpck/s` indicates packet storms, SYN floods, or un-coalesced network traffic.

---

### Branch D: High `%steal` (Hypervisor Starvation)

* **Root Cause**: Virtual machine CPU starvation due to hypervisor overcommitment or "noisy neighbors" on shared cloud hosts.
* **Resolution**:
  * Check cloud provider metrics (e.g., AWS CloudWatch CPU Credit Balance for `t*` burstable instances).
  * Resize the VM instance or migrate to dedicated/compute-optimized instances.

---

## 📋 Command Cheat Sheet

| Command | Purpose |
| :--- | :--- |
| `mpstat -P ALL 1 3` | Per-core CPU utilization breakdown (`%usr`, `%sys`, `%soft`, `%steal`) |
| `pidstat -u 1 3` | Top CPU-consuming processes and command names |
| `pidstat -t -p <PID> 1 3` | Thread-level CPU breakdown for a specific PID |
| `pidstat -w 1 3` | Voluntary (`cswch/s`) and involuntary (`nvcswch/s`) context switches |
| `perf top -g` | Live interactive call-graph sampling of kernel and user functions |
| `cat /proc/softirqs` | Counters for network RX/TX, timers, block, and RCU software interrupts |
| `sar -n DEV 1 3` | Network interface bandwidth and packet transfer rates |