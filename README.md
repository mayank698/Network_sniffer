# Network Sniffer

A simple Python-based packet sniffer that captures HTTP requests and attempts to extract sensitive information such as usernames and passwords from network traffic.

## Features
- Captures packets on a specified network interface
- Detects HTTP requests and prints requested URLs
- Searches for keywords (e.g., username, password) in packet payloads
- Built with [Scapy](https://scapy.net/) and [scapy-http](https://github.com/invernizzi/scapy-http)

## Requirements
- Python 3.13+
- scapy >= 2.6.1
- scapy-http >= 1.8.2

## Installation
1. Clone this repository or download the source files.
2. Install dependencies:
   ```sh
   pip install scapy scapy-http
   ```
   Or use the provided `pyproject.toml` with your preferred Python package manager.

## Usage
Edit the interface name in `packet_sniffer.py` (default is `eth0`).
Run the sniffer:
```sh
python packet_sniffer.py
```

## Example Output
```
www.example.com/login
b'username=admin&password=1234'
```

## Notes
- You may need administrator/root privileges to sniff packets.
- Works best on Linux. For Windows, use the correct interface name (e.g., `Ethernet`, `Wi-Fi`).
- This tool is for educational purposes only. Do not use it on networks without permission.

## License
MIT
