# DNS Packet Analyzer

A lightweight DNS traffic monitoring tool built in Go that captures DNS packets in real time, tracks visited domains, and records the frequency of DNS requests. The application also compares captured domains against a custom monitor list and highlights domains of interest.

---

## Overview

DNS Packet Analyzer passively listens to DNS traffic on an active network interface (Wi-Fi or Ethernet) and extracts queried domain names. Every DNS request is counted and stored in memory, allowing users to monitor browsing activity without relying on browser history.

In addition to tracking all visited domains, the application supports a configurable monitor list. If a queried domain matches an entry in the monitor list, it is flagged and displayed separately along with its visit frequency.

---

## Features

- Capture DNS packets in real time
- Monitor DNS traffic on any active network interface
- Count the number of DNS requests for each domain
- Detect domains from a custom monitor list
- Separate monitored domains from regular DNS traffic
- REST API for retrieving captured data
- Lightweight and easy to deploy

---

## Project Structure

```
.
├── src/
│   ├── main.go
│   ├── packet_capture.go
│   ├── parser.go
│   └── ...
├── monitor_list.txt
├── go.mod
├── README.md
```

---

## Requirements

- Go 1.20 or later
- macOS or Linux
- Administrator (sudo/root) privileges
- Active network interface (Wi-Fi or Ethernet)

---

## Running the Application

Determine your active network interface.

On macOS:

```bash
ifconfig
```

Common interfaces:

- Wi-Fi → `en0`
- Ethernet → `en1`

Run the application:

```bash
sudo go run src/main.go en0
```

Root privileges are required because packet capture libraries require direct access to the network interface.

---

## Building

Compile the project:

```bash
go build
```

Or build an executable:

```bash
go build -o dns-packet-analyzer main.go
```

Run the executable:

```bash
sudo ./dns-packet-analyzer en0
```

---

## REST API

### Get All Visited Domains

Returns all captured DNS domains and their visit frequency.

**Endpoint**

```
GET http://localhost:8880/data
```

Example Response

```json
[
  {
    "Domain": "google.com",
    "Count": 15
  },
  {
    "Domain": "github.com",
    "Count": 7
  },
  {
    "Domain": "stackoverflow.com",
    "Count": 3
  }
]
```

---

### Get Monitored Domains

Returns only domains that appear in both the captured DNS traffic and the monitor list.

**Endpoint**

```
GET http://localhost:8880/monitor
```

Example Response

```json
[
  {
    "Domain": "example.com",
    "Count": 5
  },
  {
    "Domain": "testsite.org",
    "Count": 2
  }
]
```

---

## Monitor List

The application loads monitored domains from:

```
monitor_list.txt
```

Example:

```
example.com
github.com
google.com
stackoverflow.com
```

Whenever one of these domains appears in DNS traffic, it is added to the monitored domains list and its frequency is updated.

---

## How It Works

1. Opens the specified network interface.
2. Captures DNS packets in real time.
3. Extracts queried domain names.
4. Updates frequency counts for each domain.
5. Checks whether the domain exists in the monitor list.
6. Exposes captured data through REST API endpoints.

---

## Technologies Used

- Go
- gopacket
- libpcap
- REST API
- DNS Protocol
- Network Packet Capture

---

## Applications

- DNS traffic monitoring
- Network debugging
- Learning packet analysis
- Network security research
- Monitoring frequently accessed domains
- Educational networking projects

---

## Future Improvements

- Persistent database storage
- Export data as CSV or JSON
- Real-time dashboard
- Time-based analytics
- Domain filtering
- IPv6 support
- HTTPS/TLS traffic metadata
- Docker deployment

---

## Sample Output

### Visited Domains

| Domain | Count |
|---------|------:|
| google.com | 15 |
| github.com | 7 |
| stackoverflow.com | 3 |

### Monitored Domains

| Domain | Count |
|---------|------:|
| github.com | 7 |
| google.com | 15 |

---

## Resume Description

Developed a Go-based DNS packet analyzer that captures real-time DNS traffic, tracks domain access frequency, identifies monitored domains using a configurable watchlist, and exposes captured data through REST APIs for network monitoring and analysis.