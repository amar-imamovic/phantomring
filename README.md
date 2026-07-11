# Hack The Box - Sherlocks - Very Easy - PhantomRing



## What is the SHA256 hash of the malicious binary?

- Answer: 2d7b1b2178f76c26893b2a56cbf9b36700235259e76b893d53817d5b66b634a5

## What is the IP address hardcoded in the binary for C2 communication?

- Answer: 192.168.56.1

## What port does the agent connect to on the C2 server?

- Answer: 4445

## How many seconds does the agent wait before attempting to reconnect after a failed connection?

- Answer: 120

## How many different commands does the agent support? (excluding invalid commands)

- Answer: 11

## What Linux kernel interface does this malware abuse to evade EDR syscall monitoring?

- Answer: io_uring

## What file does the agent read to enumerate logged-in users?

- Answer: /var/run/utmp

## What directory does the agent scan when searching for SUID binaries for privilege escalation?

- Answer: /usr/bin

## What string does the agent search for in /proc/[pid]/maps to identify security tools using eBPF?

- Answer: anon_inode:bpf-map

## What is the full path of the first tracing file the agent attempts to disable?

- Answer: /sys/kernel/debug/tracing/tracing_on

## What procfs path does the agent read to find its own executable location before self-destruction?

- Answer: /proc/self/exe

## What command string is compared by the agent to trigger deletion of its own binary?

- Answer: sdestruct