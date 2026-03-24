# tcp-ip-in-rust

A userspace TCP/IP stack built from scratch in Rust, as a learning project.

## Goals

This project works up through the networking stack layer by layer, implementing each protocol from scratch and testing it with real network traffic at each stage. The aim is deep understanding of how the internet actually works — not a production-grade stack.

## Stages

### Stage 1 — IP Layer
- Set up a TUN virtual network device to capture raw packets
- Parse IPv4 packet headers
- Handle ICMP echo requests (ping)

**Milestone:** `ping` our virtual IP and get a real reply from our Rust code.

### Stage 2 — TCP
- Parse TCP segments
- Implement the TCP connection state machine (SYN / SYN-ACK / ACK)
- Data transfer, windowing, and connection teardown

**Milestone:** `curl` can open a TCP connection to our stack.

### Stage 3 — HTTP/1.1
- Parse HTTP requests over our TCP implementation
- Send HTTP responses

**Milestone:** `curl http://<our-ip>/` returns a response served entirely by our code.

### Stage 4 — TLS
- TLS record layer and handshake
- Certificate handling and cipher suite negotiation

**Milestone:** `curl https://<our-ip>/` completes a full TLS handshake with our stack.

## Running

> Instructions will be added as the project develops.

## References

- [RFC 791 — Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 792 — ICMP](https://www.rfc-editor.org/rfc/rfc792)
- [RFC 793 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 2616 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc2616)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
