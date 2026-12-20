# ARP Spoofer

A small Python script that uses Scapy to ARP-spoof a target and its gateway, so traffic between them passes through your machine. When you press Ctrl+C it sends corrected ARP replies to restore both ARP tables.

## Requirements

- Python 3
- Scapy (`pip install scapy`)
- Root privileges (raw packets)

## Usage

```
sudo python3 spoofer.py -t <target-ip> -g <gateway-ip>
```

- `-t`, `--target`: the victim's IP address
- `-g`, `--gateway`: the gateway's IP address

To forward the intercepted traffic instead of dropping it, enable IP forwarding first (Linux: `sudo sysctl -w net.ipv4.ip_forward=1`).

## Known limits

- IPv4 only.
- The gateway argument is required in practice; detecting it automatically is not implemented.

## Authorized use only

Only run this on networks you own or have written permission to test, such as your own lab.
