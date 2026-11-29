# Day 1: High Latency / Slow System in Linux Servers

Step-by-step triage workflow for diagnosing slow Linux servers and high latency.

---

## 🔍 Triage Workflow (Run in Order)

### 1. Check System Load
```bash
uptime
```
* **Decision**: Is **`load average` > number of CPU cores**?
  * **Yes** ➔ CPU or I/O is saturated (investigate bottlenecks below).
  * **No** ➔ System is not overloaded. Check network or application logic.

---

### 2. Check Kernel Logs for OOM or Hardware Issues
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

| Condition | Next Command | Suspected Root Cause |
| :--- | :--- | :--- |
| **`wa > 20%` & `b > 0`** | `iostat -xz 1` | **Storage / Disk bottleneck** |
| **`si > 0` or `so > 0`** | `free -h` | **Memory thrashing / swapping** |
| **`us > 80%`** | `pidstat 1` | **Application code CPU burn** |
| **`sy > 30%`** | `pidstat 1` | **Syscall / Kernel overload** |
| **All healthy** | `ss -s` or `sar` | **Network or external service delay** |

---

## 📖 `vmstat` Metric Reference

| Metric | Name | Description |
| :---: | :--- | :--- |
| **`si`** | Swap-In | Memory pages read from disk swap into RAM (per sec) |
| **`so`** | Swap-Out | Memory pages written from RAM into disk swap (per sec) |
| **`bi`** | Blocks In | Blocks read from a block device / storage |
| **`bo`** | Blocks Out | Blocks written to a block device / storage |
| **`us`** | User CPU | Time spent running non-kernel application code |
| **`sy`** | System CPU | Time spent running kernel code / system calls |
| **`id`** | Idle CPU | Percentage of time CPU is idle |
| **`wa`** | I/O Wait | CPU time spent waiting for outstanding disk I/O |
| **`st`** | Steal Time | CPU time stolen by the hypervisor (VMs / cloud instances) |