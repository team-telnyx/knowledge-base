---
title: 'Telnyx WireGuard Peer Configuration: Linux, macOS, and Windows'
summary: This guide provides step-by-step instructions for configuring Telnyx WireGuard
  peer interfaces on Linux, macOS, and Windows systems using a `.conf` file generated
  from the Telnyx Quick Start. Each platform includes installation, tunnel creation,
  activation, and validation steps.
sources:
- url: https://developers.telnyx.com/docs/network/wireguard-peer-config/linux
- url: https://developers.telnyx.com/docs/network/wireguard-peer-config/macos
- url: https://developers.telnyx.com/docs/network/wireguard-peer-config/windows
updated_at: 2026-12-15T16:19:13Z
---

# Telnyx WireGuard Peer Configuration: Linux, macOS, and Windows

This guide provides step-by-step instructions for configuring Telnyx WireGuard peer interfaces on Linux, macOS, and Windows systems using a `.conf` file generated from the Telnyx Quick Start. Each platform includes installation, tunnel creation, activation, and validation steps.

## Overview

This guide covers setting up Telnyx WireGuard peer configurations on Linux, macOS, and Windows using a `.conf` file obtained from the [Telnyx Quick Start](WireGuard Interface Guide) page.

## Prerequisites for All Platforms

- A `.conf` file generated from the [Quick Start](WireGuard Interface Guide) process.
- Administrative privileges on the target system.

## Linux Configuration

### Step 1: Install WireGuard

```bash
ubuntu@ip-10-10-11-10:~$ sudo apt install wireguard
```

### Step 2: Bring Up the Interface

Assuming the config file is located at `/etc/wireguard/peer1.conf`:

```bash
ubuntu@ip-10-10-11-10:~$ sudo wg-quick up peer1
[#] ip link add peer1 type wireguard
[#] wg setconf peer1 /dev/fd/63
[#] ip -4 address add 172.27.0.2/32 dev peer1
[#] ip link set mtu 8921 up dev peer1
[#] ip -4 route add 172.27.0.0/24 dev peer1
```

### Step 3: Validate and Test

Check the connection status:

```bash
ubuntu@ip-10-10-11-10:~$ sudo wg show
interface: peer1
  public key: Jt1zAJD6W2BZgOwtUsNY2KrMO0oRfUmfAEZGNEUZKiQ=
  private key: (hidden)
  listening port: 43548

peer: XYy8e5EKtE1F0fwwMgr792/9noYs53uRZBX5O3XJ4Eg=
  endpoint: 64.16.243.3:5107
  allowed ips: 172.27.0.0/24
  latest handshake: 1 minute, 28 seconds ago
  transfer: 92 B received, 2.86 KiB sent
  persistent keepalive: every 1 second
```

Test connectivity to a peer:

```bash
ubuntu@ip-10-10-11-10:~$ ping 172.27.0.3
PING 172.27.0.3 (172.27.0.3) 56(84) bytes of data.
64 bytes from 172.27.0.3: icmp_seq=1 ttl=63 time=25.8 ms
64 bytes from 172.27.0.3: icmp_seq=2 ttl=63 time=25.6 ms
64 bytes from 172.27.0.3: icmp_seq=3 ttl=63 time=25.5 ms
^C
--- 172.27.0.3 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2004ms
rtt min/avg/max/mdev = 25.493/25.610/25.751/0.106 ms
```

## macOS Configuration

### Step 1: Install WireGuard Client

Download and install the macOS client from [WireGuard's official site](https://www.wireguard.com/install/).

### Step 2: Create a Tunnel

Use the WireGuard application to import your configuration:

1. Select "Import Tunnel(s) from File..." and load your `.conf` file.

!_images/create-tunnel.png

2. Activate the tunnel:

!_images/activate.png

3. Confirm the tunnel is active:

!_images/activate-success.png

### Step 3: Validate and Test

Ping a connected peer:

```bash
user@macbook-pro wireguard % ping 172.27.0.3
PING 172.27.0.3 (172.27.0.3): 56 data bytes
64 bytes from 172.27.0.3: icmp_seq=0 ttl=63 time=35.006 ms
64 bytes from 172.27.0.3: icmp_seq=1 ttl=63 time=32.528 ms
64 bytes from 172.27.0.3: icmp_seq=2 ttl=63 time=33.376 ms
^C
--- 172.27.0.3 ping statistics ---
3 packets transmitted, 3 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 32.528/33.637/35.006/1.028 ms
```

## Windows Configuration

### Step 1: Install WireGuard Client

Download and install the Windows client from [WireGuard's official site](https://www.wireguard.com/install/).

### Step 2: Create a Tunnel

Launch the WireGuard application:

1. Import the tunnel configuration:

!_images/windows-import-tunnel.png

2. Activate the tunnel:

!_images/windows-activate-tunnel.png

Confirmation of successful activation will show "Status: Active".

### Step 3: Validate and Test

Try pinging a connected peer:

```cmd
ping 172.27.0.3
```

If ping fails, use a simple HTTP server to test connectivity:

```python
import socket

SERVER_HOST = "0.0.0.0"
SERVER_PORT = 8000

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server_socket.bind((SERVER_HOST, SERVER_PORT))
server_socket.listen(1)

while True:
    client_connection, client_address = server_socket.accept()
    request = client_connection.recv(1024).decode()
    response = 'HTTP/1.0 200 OK\n\nIt works!'
    client_connection.sendall(response.encode())
    client_connection.close()
```

Run the server on one peer (`python3 server.py`) and access it from the other:

```bash
$ curl --location 'http://172.27.0.4:8000/'
It works!
```

## Next Steps

For advanced configurations and use cases, refer to the [WireGuard Interface Guide](WireGuard Interface Guide) provided by Telnyx.
