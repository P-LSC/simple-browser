# simple-browser

A minimal, Linux-based, network-first HTTP client built as a learning project to understand how web networking actually works under the hood.

This project intentionally focuses on DNS, TCP, TLS, HTTP semantics, and observability rather than HTML rendering or frontend concerns.

---

## Motivation

Modern web browsers hide most of the networking behavior behind abstractions.  
This project exists to make those layers explicit and observable.

The goal is to better understand:
- how DNS resolution, TCP connections, and TLS handshakes behave in practice
- where latency comes from during a request
- how failures manifest at different layers
- how to observe and debug networked systems on Linux

---

## Non-goals

This project is **not** intended to:
- be a full web browser
- support JavaScript execution
- render complex HTML or CSS
- compete with existing HTTP clients
- be production-ready

Simplicity and observability are preferred over feature completeness.

---

## High-level scope

Currently planned scope includes:
- manual HTTP/1.1 requests
- DNS resolution and connection management
- TLS handshake and certificate validation
- basic connection pooling and timeouts
- structured logging, metrics, and traces

Rendering is limited to plain text output.

---

## Architecture (high level)

The project is structured into explicit layers:

- DNS resolution
- TCP connection handling
- TLS negotiation
- HTTP request/response handling
- Observability (metrics, logs, traces)

Each layer is intentionally kept visible and measurable.

---

## Getting started

Requirements:
- Ubuntu 24.04
- Go (recent version)