# Day 1: High Latency / Slow System in Linux Servers

Step-by-step triage workflow and performance diagnosis guide for Linux servers.

---

## 🧠 The USE Method Framework

The **USE Method** (by Brendan Gregg) is an industry-standard methodology for analyzing server bottlenecks. For every resource, evaluate:
1. **Utilization**: Percentage of time the resource was busy servicing work.
2. **Saturation**: The degree to which extra work is queued waiting for the resource.
3. **Errors**: Count of error events.

### Linux USE Method Cheat Sheet

| Resource | Utilization | Saturation | Errors |
| :--- | :--- | :--- | :--- |
| **CPU** | `mpstat 1`, `top` (`%Cpu`) | `uptime` (load avg), `vmstat 1` (`r` col) | `dmesg -T` (MCE, throttling) |
| **Memory** | `free -h` (`used/total`) | `vmstat 1` (`si`/`so`), `sar -B` | `dmesg -T` (OOM killer events) |
| **Storage (Disk)** | `iostat -xz 1` (`%util`) | `iostat -xz 1` (`await`, `aqu-sz`), `vmstat 1` (`b`) | `dmesg -T`, `smartctl` |
| **Network** | `sar -n DEV 1`, `ip -s link` | `sar -n EDEV 1` (drops), `netstat -s`, `ss -s` | `ip -s link` (errors, drops) |

---

## 🔍 Triage Workflow (Run in Order)

### 1. Check System Load (CPU / IO Saturation)
```bash
uptime
```
* **Decision**: Is **`load average` > number of CPU cores**?
  * **Yes** ➔ CPU or I/O is saturated (proceed to inspect below).
  * **No** ➔ System is not overloaded. Check network or application logic.

---

### 2. Check Kernel Logs (Errors & Memory Kills)
```bash
dmesg -T | tail -n 50
```
* **Decision**: Are there any Out-Of-Memory (OOM) kills or hardware errors?
  * **Yes** ➔ Memory or Hardware issue detected.
  * **No** ➔ Clean; proceed to step 3.

---

### 3. Diagnose Subsystem Bottlenecks
```bash
vmstat -w 1 5
```

Inspect the columns and trigger the corresponding diagnostic command:

| Metric Condition | Action Command | Identified Issue / Root Cause |
| :--- | :--- | :--- |
| **`wa > 20%` & `b > 0`** | `iostat -xz 1` | **Storage / Disk saturation** |
| **`si > 0` or `so > 0`** | `free -h` | **Memory thrashing / swapping** |
| **`us > 80%`** | `pidstat 1` | **Application code CPU burn** |
| **`sy > 30%`** | `pidstat 1` | **Syscall / Kernel overload** |
| **All healthy** | `ss -s` or `sar` | **Network or external service delay** |

---

## 📖 `vmstat` Metric Reference

| Metric | Name | Description |
| :---: | :--- | :--- |
| **`r`** | Run Queue | Number of processes waiting for CPU time (saturation) |
| **`b`** | Blocked | Number of processes in uninterruptible sleep (waiting on I/O) |
| **`si`** | Swap-In | Memory pages read from disk swap into RAM per second |
| **`so`** | Swap-Out | Memory pages written from RAM into disk swap per second |
| **`bi`** | Blocks In | Blocks read from a block device / storage per second |
| **`bo`** | Blocks Out | Blocks written to a block device / storage per second |
| **`us`** | User CPU | Time spent running non-kernel user application code (%) |
| **`sy`** | System CPU | Time spent running kernel code / system calls (%) |
| **`id`** | Idle CPU | Percentage of time CPU is idle (%) |
| **`wa`** | I/O Wait | CPU time spent waiting for outstanding disk I/O (%) |
| **`st`** | Steal Time | CPU time stolen by the hypervisor (VMs / cloud instances) |