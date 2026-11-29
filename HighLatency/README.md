Day1: High Latency/ System slow in Linux servers.

Commands to run in order:

1. Run: uptime
-> Is load > cores? (yes: CPU or IO saturated; No: Chcek network or app logic)

2. Run: dmesg -T | tail -n 50
-> Any OOM kills or hardware errors? (Yes: Mmeory/HW issue; No : continue)

3. Run vmstat -w 1 5
-> If wa > 20% & b > 0 --> Run: iostat -xz 1 ---> Storage/Disk issue
-> If si/so > 0 --> Run: free -h --> Memory thrashing issue
-> If us > 80% --> Run: pidstat -1 ---> App code CPU burn
-> If sy > 30% --> Run: pidstat -1 ---> syscall / kernel overload
-> If all heatlty --> Run: ss -s /sar ---> Network/external delay

si -> Swap-in (reading from disk into RAM)
so -> swap-out (writing from RAM to disk)
bi -> blocksIn (reading from disk)
bo -> BlocksOut (writing to disk)
us -> user space
sy -> system space
id -> Idel CPU
wa -> I/O wait%
st ->steal time