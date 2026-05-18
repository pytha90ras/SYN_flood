# SYN_flood

A multithreaded SYN flood tool built with Python and Scapy that sends spoofed TCP SYN packets to a target IP and port, exhausting the target's half-open connection table.

## How it works

- Sends TCP SYN packets with randomized spoofed source IPs and ports
- Uses multiple threads to maximize packet throughput
- Allows adding more threads dynamically while the attack is running
- Exits gracefully, waiting for all threads to finish before closing

## Requirements

- Python 3
- Scapy (`pip install scapy`)
- Root privileges
- Linux

## Usage

```bash
sudo python3 SYN_flood.py
```

You will be prompted to enter:
- Target IP address
- Target port
- Number of threads to start with

By default, source IPs are spoofed within the `172.16.x.x` range (last two octets randomized). This can be modified in the script to spoof all four octets for a wider range of source addresses.

While running, you can add more threads by entering a number, or enter `n` to stop.

## How SYN flood works

A normal TCP connection requires a three-way handshake — SYN, SYN-ACK, ACK. This tool sends SYN packets and never completes the handshake, forcing the target to allocate resources for each half-open connection until its table fills up and legitimate connections are refused.

## Disclaimer

This tool is intended for educational purposes and use in controlled lab environments only. Only use against systems you own or have explicit written permission to test. Unauthorized use is illegal.
