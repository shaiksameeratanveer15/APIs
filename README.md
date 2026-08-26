# API Engineering — From First Principles to Production

> A first-principles, engineering-focused journey from computer and networking fundamentals to designing, building, scaling, securing, and operating production-grade APIs, with a specialization in AI/LLM systems.

---

## Table of Contents

- [Learning Philosophy](#learning-philosophy)
- [Knowledge Levels](#knowledge-levels)
- [Curriculum](#curriculum)
  - [Phase 0 — Engineering Foundations](#phase-0--engineering-foundations)
  - [Phase 1 — HTTP from First Principles](#phase-1--http-from-first-principles)
  - [Phase 2 — What an API Actually Is](#phase-2--what-an-api-actually-is)
  - [Phase 3 — API Design](#phase-3--api-design)
  - [Phase 4 — API Contracts](#phase-4--api-contracts)
  - [Phase 5 — Implementing APIs](#phase-5--implementing-apis)
  - [Phase 6 — Databases and APIs](#phase-6--databases-and-apis)
  - [Phase 7 — Reliability Engineering](#phase-7--reliability-engineering)
  - [Phase 8 — Scalability](#phase-8--scalability)
  - [Phase 9 — Distributed Systems](#phase-9--distributed-systems)
  - [Phase 10 — API Security](#phase-10--api-security)
  - [Phase 11 — AI APIs](#phase-11--ai-apis)
  - [Phase 12 — Production Architecture](#phase-12--production-architecture)
  - [Phase 13 — Observability](#phase-13--observability)
  - [Phase 14 — Testing](#phase-14--testing)
  - [Phase 15 — Deployment and Operations](#phase-15--deployment-and-operations)
- [Projects](#projects)
- [Engineering Exercises](#engineering-exercises)
- [References](#references)

---

# Learning Philosophy

This curriculum is designed to develop **API engineering judgment**, not merely framework proficiency.

The progression is:

```text
Understand
    ↓
Reason from first principles
    ↓
Design
    ↓
Implement
    ↓
Test
    ↓
Observe
    ↓
Analyze failure
    ↓
Optimize
    ↓
Scale
```
# Phase 0 — Engineering Foundations

> Before touching FastAPI, Express, Spring Boot, Django, Go, or any other API framework, understand the machinery underneath APIs.

The objective of Phase 0 is to build enough understanding of **computers, operating systems, and networking** that later API concepts are not treated as magic.

By the end of this phase, you should be able to reason about what happens when one program communicates with another program across a network.

---

## Phase 0 Overview

| Area | Focus |
|---|---|
| Computers | CPU, memory, storage, instructions, processes, threads, system calls, file descriptors, sockets, buffers |
| Operating Systems | Processes, threads, concurrency, parallelism, scheduling, I/O, memory, resource limits |
| Networking | Packets, IP, ports, TCP, UDP, connections, DNS, routing, latency, bandwidth, TLS |

---

# 0.1 Computers

Understanding APIs requires understanding the computer executing the API.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 0.1.1 | CPU | | | Not Started | | | |
| 0.1.2 | RAM | | | Not Started | | | |
| 0.1.3 | Storage | | | Not Started | | | |
| 0.1.4 | Instructions | | | Not Started | | | |
| 0.1.5 | Processes | | | Not Started | | | |
| 0.1.6 | Threads | | | Not Started | | | |
| 0.1.7 | Context Switching | | | Not Started | | | |
| 0.1.8 | System Calls | | | Not Started | | | |
| 0.1.9 | File Descriptors | | | Not Started | | | |
| 0.1.10 | Sockets | | | Not Started | | | |
| 0.1.11 | Buffers | | | Not Started | | | |

---

# 0.2 Operating Systems

An API server ultimately runs as one or more processes managed by an operating system.

Understanding the OS helps explain:

- why blocking I/O matters
- why concurrency exists
- how servers handle many connections
- what a thread actually does
- how applications interact with hardware
- why resource limits can bring an API down

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 0.2.1 | Process vs Thread | | | Not Started | | | |
| 0.2.2 | Concurrency vs Parallelism | | | Not Started | | | |
| 0.2.3 | Scheduling | | | Not Started | | | |
| 0.2.4 | Blocking vs Non-blocking I/O | | | Not Started | | | |
| 0.2.5 | Synchronous vs Asynchronous Execution | | | Not Started | | | |
| 0.2.6 | Memory | | | Not Started | | | |
| 0.2.7 | Resource Limits | | | Not Started | | | |

---

# 0.3 Networking

APIs are distributed programs communicating over networks.

We therefore need to understand the fundamental mechanisms that allow one machine to communicate with another.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 0.3.1 | Packets | | | Not Started | | | |
| 0.3.2 | IP | | | Not Started | | | |
| 0.3.3 | Ports | | | Not Started | | | |
| 0.3.4 | TCP | | | Not Started | | | |
| 0.3.5 | UDP | | | Not Started | | | |
| 0.3.6 | Connections | | | Not Started | | | |
| 0.3.7 | DNS | | | Not Started | | | |
| 0.3.8 | Routing | | | Not Started | | | |
| 0.3.9 | Latency | | | Not Started | | | |
| 0.3.10 | Bandwidth | | | Not Started | | | |
| 0.3.11 | TLS | | | Not Started | | | |

---

# Phase 0 Milestone

At the end of Phase 0, you should be able to explain the journey of data from one program to another without jumping directly to "HTTP."

For example:

```text
Application
     ↓
Process
     ↓
System Call
     ↓
Socket
     ↓
Transport Layer
     ↓
TCP / UDP
     ↓
IP
     ↓
Network
     ↓
Remote Machine
     ↓
Operating System
     ↓
Socket
     ↓
Application Process
```

# Phase 1 — HTTP from First Principles

> HTTP is the foundation of the modern web and one of the most important building blocks of API engineering.

The objective of Phase 1 is not simply to learn how to send an HTTP request.

The objective is to understand **what HTTP is, why it exists, how it works, what happens on the wire, and how its behavior affects API design and production systems.**

By the end of this phase, an HTTP request and response should no longer look like an abstraction provided by a framework.

You should be able to reason about the actual communication taking place between client and server.

---

# Phase 1 Overview

| Area | Focus |
|---|---|
| HTTP Fundamentals | Requests, responses, methods, status codes, headers, bodies |
| HTTP Addressing | URLs, query parameters, path parameters |
| Representation | JSON, MIME types, content negotiation |
| State | Cookies, authentication |
| Performance | Compression, caching, conditional requests, connection reuse |
| Security | TLS and HTTPS |
| HTTP Versions | HTTP/1.1, HTTP/2, HTTP/3 |
| Connection Behavior | Keep-alive, multiplexing, connection reuse |

---

# 1.1 HTTP Fundamentals

We begin by understanding HTTP itself rather than immediately jumping into REST or API frameworks.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.1.1 | What Is HTTP? | | | Not Started | | | |
| 1.1.2 | Why HTTP Exists | | | Not Started | | | |
| 1.1.3 | HTTP as an Application-Layer Protocol | | | Not Started | | | |
| 1.1.4 | HTTP Request | | | Not Started | | | |
| 1.1.5 | HTTP Response | | | Not Started | | | |
| 1.1.6 | Request Line | | | Not Started | | | |
| 1.1.7 | Status Line | | | Not Started | | | |
| 1.1.8 | Headers | | | Not Started | | | |
| 1.1.9 | Body | | | Not Started | | | |
| 1.1.10 | HTTP Message Structure | | | Not Started | | | |

---

# 1.2 HTTP Methods

HTTP methods communicate the intended operation of a request.

We will study their semantics rather than memorizing a list of verbs.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.2.1 | GET | | | Not Started | | | |
| 1.2.2 | POST | | | Not Started | | | |
| 1.2.3 | PUT | | | Not Started | | | |
| 1.2.4 | PATCH | | | Not Started | | | |
| 1.2.5 | DELETE | | | Not Started | | | |
| 1.2.6 | HEAD | | | Not Started | | | |
| 1.2.7 | OPTIONS | | | Not Started | | | |
| 1.2.8 | Safe Methods | | | Not Started | | | |
| 1.2.9 | Idempotent Methods | | | Not Started | | | |
| 1.2.10 | Method Semantics | | | Not Started | | | |

---

# 1.3 HTTP Status Codes

Status codes allow a server to communicate the outcome or state of a request.

We will understand their semantics and how clients should reason about them.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.3.1 | Status Code Classes | | | Not Started | | | |
| 1.3.2 | 1xx Informational | | | Not Started | | | |
| 1.3.3 | 2xx Success | | | Not Started | | | |
| 1.3.4 | 3xx Redirection | | | Not Started | | | |
| 1.3.5 | 4xx Client Errors | | | Not Started | | | |
| 1.3.6 | 5xx Server Errors | | | Not Started | | | |
| 1.3.7 | Common Status Codes | | | Not Started | | | |
| 1.3.8 | Choosing the Correct Status Code | | | Not Started | | | |

---

# 1.4 HTTP Headers

Headers carry metadata that controls and describes HTTP communication.

We will study both request and response headers and understand how they affect behavior.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.4.1 | What Are Headers? | | | Not Started | | | |
| 1.4.2 | Request Headers | | | Not Started | | | |
| 1.4.3 | Response Headers | | | Not Started | | | |
| 1.4.4 | Host | | | Not Started | | | |
| 1.4.5 | Content-Type | | | Not Started | | | |
| 1.4.6 | Content-Length | | | Not Started | | | |
| 1.4.7 | Accept | | | Not Started | | | |
| 1.4.8 | Authorization | | | Not Started | | | |
| 1.4.9 | Cache-Control | | | Not Started | | | |
| 1.4.10 | Location | | | Not Started | | | |
| 1.4.11 | User-Agent | | | Not Started | | | |
| 1.4.12 | Custom Headers | | | Not Started | | | |

---

# 1.5 HTTP Body

The HTTP body carries data associated with a request or response.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.5.1 | What Is an HTTP Body? | | | Not Started | | | |
| 1.5.2 | Request Bodies | | | Not Started | | | |
| 1.5.3 | Response Bodies | | | Not Started | | | |
| 1.5.4 | Body Framing | | | Not Started | | | |
| 1.5.5 | Content-Length | | | Not Started | | | |
| 1.5.6 | Transfer-Encoding | | | Not Started | | | |
| 1.5.7 | Streaming Bodies | | | Not Started | | | |

---

# 1.6 URLs and HTTP Addressing

Understanding URLs is essential for understanding how HTTP identifies the target of a request.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.6.1 | What Is a URL? | | | Not Started | | | |
| 1.6.2 | URL Structure | | | Not Started | | | |
| 1.6.3 | Scheme | | | Not Started | | | |
| 1.6.4 | Authority | | | Not Started | | | |
| 1.6.5 | Host | | | Not Started | | | |
| 1.6.6 | Port | | | Not Started | | | |
| 1.6.7 | Path | | | Not Started | | | |
| 1.6.8 | Query | | | Not Started | | | |
| 1.6.9 | Fragment | | | Not Started | | | |
| 1.6.10 | URL Encoding | | | Not Started | | | |

---

# 1.7 Query Parameters

Query parameters provide additional information in a request target.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.7.1 | What Are Query Parameters? | | | Not Started | | | |
| 1.7.2 | Query Strings | | | Not Started | | | |
| 1.7.3 | Filtering | | | Not Started | | | |
| 1.7.4 | Sorting | | | Not Started | | | |
| 1.7.5 | Pagination | | | Not Started | | | |
| 1.7.6 | Search Parameters | | | Not Started | | | |
| 1.7.7 | Encoding Query Parameters | | | Not Started | | | |

---

# 1.8 Path Parameters

Path parameters identify specific resources or hierarchical targets within a URL path.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.8.1 | Resource Paths | | | Not Started | | | |
| 1.8.2 | Path Parameters | | | Not Started | | | |
| 1.8.3 | Path Parameter Encoding | | | Not Started | | | |
| 1.8.4 | Path vs Query Parameters | | | Not Started | | | |

---

# 1.9 Cookies

Cookies provide a mechanism for maintaining state across HTTP requests.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.9.1 | Why Cookies Exist | | | Not Started | | | |
| 1.9.2 | Set-Cookie | | | Not Started | | | |
| 1.9.3 | Cookie Request Header | | | Not Started | | | |
| 1.9.4 | Cookie Scope | | | Not Started | | | |
| 1.9.5 | Secure Cookies | | | Not Started | | | |
| 1.9.6 | HttpOnly | | | Not Started | | | |
| 1.9.7 | SameSite | | | Not Started | | | |
| 1.9.8 | Cookie-Based Sessions | | | Not Started | | | |

---

# 1.10 Content Representation

HTTP transfers representations of resources and data.

We need to understand how clients and servers communicate what those representations mean.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.10.1 | Representation | | | Not Started | | | |
| 1.10.2 | MIME Types | | | Not Started | | | |
| 1.10.3 | Media Types | | | Not Started | | | |
| 1.10.4 | Content-Type | | | Not Started | | | |
| 1.10.5 | Accept | | | Not Started | | | |
| 1.10.6 | Content Negotiation | | | Not Started | | | |
| 1.10.7 | Character Encoding | | | Not Started | | | |
| 1.10.8 | JSON | | | Not Started | | | |

---

# 1.11 Compression

HTTP can use compression to reduce the amount of data transmitted over the network.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.11.1 | Why Compression Matters | | | Not Started | | | |
| 1.11.2 | Content-Encoding | | | Not Started | | | |
| 1.11.3 | Accept-Encoding | | | Not Started | | | |
| 1.11.4 | Gzip | | | Not Started | | | |
| 1.11.5 | Brotli | | | Not Started | | | |
| 1.11.6 | Compression Trade-offs | | | Not Started | | | |

---

# 1.12 HTTP Caching

Caching can dramatically reduce latency, bandwidth consumption, server load, and downstream work.

We will understand HTTP caching as a protocol mechanism rather than simply treating caching as "put it in Redis."

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.12.1 | Why Caching Exists | | | Not Started | | | |
| 1.12.2 | Cache-Control | | | Not Started | | | |
| 1.12.3 | Freshness | | | Not Started | | | |
| 1.12.4 | Cacheability | | | Not Started | | | |
| 1.12.5 | Shared vs Private Caches | | | Not Started | | | |
| 1.12.6 | Browser Caching | | | Not Started | | | |
| 1.12.7 | Proxy Caching | | | Not Started | | | |
| 1.12.8 | CDN Caching | | | Not Started | | | |
| 1.12.9 | Cache Invalidation | | | Not Started | | | |

---

# 1.13 Conditional Requests

Conditional requests allow clients and caches to ask whether a representation has changed.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.13.1 | Why Conditional Requests Exist | | | Not Started | | | |
| 1.13.2 | ETag | | | Not Started | | | |
| 1.13.3 | If-None-Match | | | Not Started | | | |
| 1.13.4 | Last-Modified | | | Not Started | | | |
| 1.13.5 | If-Modified-Since | | | Not Started | | | |
| 1.13.6 | 304 Not Modified | | | Not Started | | | |
| 1.13.7 | Conditional Request Design | | | Not Started | | | |

---

# 1.14 Redirects

Redirects allow a server to tell a client that the requested resource or operation should be handled at another location.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.14.1 | Why Redirects Exist | | | Not Started | | | |
| 1.14.2 | 301 | | | Not Started | | | |
| 1.14.3 | 302 | | | Not Started | | | |
| 1.14.4 | 303 | | | Not Started | | | |
| 1.14.5 | 307 | | | Not Started | | | |
| 1.14.6 | 308 | | | Not Started | | | |
| 1.14.7 | Redirect Method Semantics | | | Not Started | | | |

---

# 1.15 HTTP Authentication

Authentication establishes who or what is making a request.

This phase introduces the HTTP-level concepts; more comprehensive API security will be covered later.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.15.1 | Authentication vs Authorization | | | Not Started | | | |
| 1.15.2 | HTTP Authentication Model | | | Not Started | | | |
| 1.15.3 | Authorization Header | | | Not Started | | | |
| 1.15.4 | Basic Authentication | | | Not Started | | | |
| 1.15.5 | Bearer Authentication | | | Not Started | | | |
| 1.15.6 | Authentication Failures | | | Not Started | | | |

---

# 1.16 TLS and HTTPS

TLS protects HTTP communication against interception and tampering.

We will understand how HTTPS fits between HTTP and the underlying transport/network stack.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.16.1 | Why TLS Exists | | | Not Started | | | |
| 1.16.2 | TLS Overview | | | Not Started | | | |
| 1.16.3 | Encryption | | | Not Started | | | |
| 1.16.4 | Authentication | | | Not Started | | | |
| 1.16.5 | Certificates | | | Not Started | | | |
| 1.16.6 | Certificate Authorities | | | Not Started | | | |
| 1.16.7 | TLS Handshake | | | Not Started | | | |
| 1.16.8 | HTTPS | | | Not Started | | | |
| 1.16.9 | TLS and API Security | | | Not Started | | | |

---

# 1.17 HTTP/1.1

HTTP/1.1 is essential for understanding the historical and technical foundations of modern HTTP.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.17.1 | HTTP/1.1 Overview | | | Not Started | | | |
| 1.17.2 | Persistent Connections | | | Not Started | | | |
| 1.17.3 | Connection Reuse | | | Not Started | | | |
| 1.17.4 | Keep-Alive | | | Not Started | | | |
| 1.17.5 | Request/Response Ordering | | | Not Started | | | |
| 1.17.6 | Chunked Transfer | | | Not Started | | | |
| 1.17.7 | HTTP/1.1 Limitations | | | Not Started | | | |
| 1.17.8 | Head-of-Line Blocking | | | Not Started | | | |

---

# 1.18 HTTP/2

HTTP/2 changes how HTTP messages are transported and multiplexed over connections.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.18.1 | HTTP/2 Overview | | | Not Started | | | |
| 1.18.2 | Binary Framing | | | Not Started | | | |
| 1.18.3 | Streams | | | Not Started | | | |
| 1.18.4 | Frames | | | Not Started | | | |
| 1.18.5 | Multiplexing | | | Not Started | | | |
| 1.18.6 | Header Compression | | | Not Started | | | |
| 1.18.7 | Connection Reuse | | | Not Started | | | |
| 1.18.8 | HTTP/2 Flow Control | | | Not Started | | | |
| 1.18.9 | HTTP/2 Trade-offs | | | Not Started | | | |

---

# 1.19 HTTP/3

HTTP/3 changes the transport foundation of HTTP by using QUIC over UDP.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.19.1 | HTTP/3 Overview | | | Not Started | | | |
| 1.19.2 | Why HTTP/3 Exists | | | Not Started | | | |
| 1.19.3 | QUIC | | | Not Started | | | |
| 1.19.4 | HTTP/3 over QUIC | | | Not Started | | | |
| 1.19.5 | Stream Multiplexing | | | Not Started | | | |
| 1.19.6 | Connection Migration | | | Not Started | | | |
| 1.19.7 | HTTP/3 vs HTTP/2 | | | Not Started | | | |
| 1.19.8 | HTTP/3 Trade-offs | | | Not Started | | | |

---

# 1.20 Connection Management

Understanding connections is critical for reasoning about API latency, resource usage, throughput, and scalability.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 1.20.1 | What Is a Connection? | | | Not Started | | | |
| 1.20.2 | Connection Establishment | | | Not Started | | | |
| 1.20.3 | Connection Reuse | | | Not Started | | | |
| 1.20.4 | Keep-Alive | | | Not Started | | | |
| 1.20.5 | Connection Pools | | | Not Started | | | |
| 1.20.6 | Connection Limits | | | Not Started | | | |
| 1.20.7 | Connection Timeout | | | Not Started | | | |
| 1.20.8 | Connection Lifecycle | | | Not Started | | | |

---

# Phase 1 Practical Work

Throughout this phase, we will not rely exclusively on frameworks.

We will inspect HTTP directly using tools such as:

```text
curl
and other low-level debugging tools when appropriate.

Practical work will progressively include:

Constructing HTTP requests manually
Inspecting raw HTTP requests and responses
Examining headers
Sending different HTTP methods
Working with request bodies
Working with query and path parameters
Testing status codes
Inspecting cookies
Testing content negotiation
Testing compression
Observing caching behavior
Working with conditional requests
Inspecting redirects
Inspecting TLS connections
Comparing HTTP/1.1 and HTTP/2 behavior
Exploring HTTP/3 and QUIC behavior
Measuring connection reuse and latency
```

Phase 1 Milestone

By the end of Phase 1, you should be able to look at something like:

POST /v1/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer <token>

{
  "name": "Alice"
}

and explain:

What the request line means
What the method represents
What the request target is
Why the Host header exists
What Content-Type describes
What Authorization represents
Why the body exists
How JSON is represented
How the server determines how to interpret the body
What response the server might produce
Which status code is appropriate
Which headers might appear in the response
How TLS protects the communication
How the request travels over the underlying transport
How connection reuse affects performance
How HTTP/1.1 differs from HTTP/2
How HTTP/2 differs from HTTP/3
Phase 1 Capstone

We should be able to trace a complete request:

Client Application
        ↓
URL
        ↓
DNS Resolution
        ↓
IP Address
        ↓
TCP / QUIC
        ↓
TLS
        ↓
HTTP
        ↓
Request
        ↓
Server
        ↓
Response
        ↓
HTTP
        ↓
TLS
        ↓
TCP / QUIC
        ↓
Client

The goal is to understand what each layer contributes rather than treating the entire operation as:

"The client sends an HTTP request."

Phase 1 → Phase 2

At the end of Phase 1, we understand the protocol used to communicate.

The next question is:

What exactly is an API within this communication system?

That leads into Phase 2:

Computer
   ↓
Operating System
   ↓
Network
   ↓
Transport
   ↓
TLS
   ↓
HTTP
   ↓
API
   ↓
API Contract
   ↓
API Design
```
# Phase 2 — What an API Actually Is

> An API is not simply a URL, an HTTP endpoint, or a framework feature.
>
> In this phase, we will develop a precise understanding of what an API is, why APIs exist, what constitutes an API contract, and how different API communication models solve different problems.

The objective of Phase 2 is to move from understanding **HTTP as a communication protocol** to understanding **APIs as interfaces and contracts between independently interacting software components**.

By the end of this phase, you should be able to explain:

> What exactly is an API, where does it begin and end, what is being exposed, what is being promised, and what assumptions exist between the client and the server?

---

# Phase 2 Overview

| Area | Focus |
|---|---|
| API Fundamentals | API, interface, contract, implementation, protocol |
| API Architecture | Client, server, service, endpoint, resource, operation |
| API Contracts | Inputs, outputs, behavior, errors, compatibility |
| API Styles | REST, RPC, gRPC, GraphQL |
| Real-Time Communication | WebSockets, Server-Sent Events |
| Asynchronous Communication | Webhooks, event-driven APIs |
| Architectural Judgment | Choosing the appropriate API model |

---

# 2.1 What Is an API?

We begin with the fundamental question rather than starting with REST.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.1.1 | What Is an API? | | | Not Started | | | |
| 2.1.2 | Why APIs Exist | | | Not Started | | | |
| 2.1.3 | API as an Interface | | | Not Started | | | |
| 2.1.4 | API as a Contract | | | Not Started | | | |
| 2.1.5 | API vs Implementation | | | Not Started | | | |
| 2.1.6 | API vs Protocol | | | Not Started | | | |
| 2.1.7 | API vs Library | | | Not Started | | | |
| 2.1.8 | API vs Service | | | Not Started | | | |
| 2.1.9 | API Boundaries | | | Not Started | | | |

---

# 2.2 Interfaces

An interface defines how one component can interact with another without necessarily exposing its internal implementation.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.2.1 | What Is an Interface? | | | Not Started | | | |
| 2.2.2 | Interface vs Implementation | | | Not Started | | | |
| 2.2.3 | Local Interfaces | | | Not Started | | | |
| 2.2.4 | Remote Interfaces | | | Not Started | | | |
| 2.2.5 | Abstraction Boundaries | | | Not Started | | | |
| 2.2.6 | Information Hiding | | | Not Started | | | |
| 2.2.7 | Interface Stability | | | Not Started | | | |

---

# 2.3 API Contracts

An API contract describes what interacting software can expect from one another.

We will examine contracts beyond simply documenting endpoint URLs.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.3.1 | What Is an API Contract? | | | Not Started | | | |
| 2.3.2 | Inputs | | | Not Started | | | |
| 2.3.3 | Outputs | | | Not Started | | | |
| 2.3.4 | Behavior | | | Not Started | | | |
| 2.3.5 | Errors | | | Not Started | | | |
| 2.3.6 | Preconditions | | | Not Started | | | |
| 2.3.7 | Postconditions | | | Not Started | | | |
| 2.3.8 | Invariants | | | Not Started | | | |
| 2.3.9 | Side Effects | | | Not Started | | | |
| 2.3.10 | Contract Ownership | | | Not Started | | | |

---

# 2.4 API Participants

We need precise terminology for the components involved in API communication.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.4.1 | Client | | | Not Started | | | |
| 2.4.2 | Server | | | Not Started | | | |
| 2.4.3 | Service | | | Not Started | | | |
| 2.4.4 | Consumer | | | Not Started | | | |
| 2.4.5 | Provider | | | Not Started | | | |
| 2.4.6 | Endpoint | | | Not Started | | | |
| 2.4.7 | Resource | | | Not Started | | | |
| 2.4.8 | Operation | | | Not Started | | | |
| 2.4.9 | Request | | | Not Started | | | |
| 2.4.10 | Response | | | Not Started | | | |

---

# 2.5 Local APIs vs Remote APIs

A major conceptual transition occurs when an interface crosses a process or machine boundary.

We will compare local function calls with remote communication.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.5.1 | Function Calls | | | Not Started | | | |
| 2.5.2 | Library APIs | | | Not Started | | | |
| 2.5.3 | Process Boundaries | | | Not Started | | | |
| 2.5.4 | Inter-Process APIs | | | Not Started | | | |
| 2.5.5 | Network Boundaries | | | Not Started | | | |
| 2.5.6 | Remote Procedure Calls | | | Not Started | | | |
| 2.5.7 | Why Remote Calls Are Different | | | Not Started | | | |
| 2.5.8 | Fallacies of Distributed Computing | | | Not Started | | | |

---

# 2.6 Protocols

An API and a protocol are related, but they are not the same thing.

We will establish a precise distinction.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.6.1 | What Is a Protocol? | | | Not Started | | | |
| 2.6.2 | Protocol Rules | | | Not Started | | | |
| 2.6.3 | Protocol Semantics | | | Not Started | | | |
| 2.6.4 | Protocol State | | | Not Started | | | |
| 2.6.5 | HTTP as a Protocol | | | Not Started | | | |
| 2.6.6 | API Using HTTP | | | Not Started | | | |
| 2.6.7 | API vs Protocol | | | Not Started | | | |

---

# 2.7 API Endpoints

We will examine what an endpoint actually represents rather than equating an endpoint with a URL.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.7.1 | What Is an Endpoint? | | | Not Started | | | |
| 2.7.2 | Endpoint vs URL | | | Not Started | | | |
| 2.7.3 | Endpoint vs Resource | | | Not Started | | | |
| 2.7.4 | Endpoint vs Operation | | | Not Started | | | |
| 2.7.5 | Endpoint Semantics | | | Not Started | | | |
| 2.7.6 | Endpoint Lifecycle | | | Not Started | | | |

---

# 2.8 API Resources

Many API designs expose concepts as resources.

We will understand why resource modeling is useful and where it becomes limiting.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.8.1 | What Is a Resource? | | | Not Started | | | |
| 2.8.2 | Resource Identity | | | Not Started | | | |
| 2.8.3 | Resource State | | | Not Started | | | |
| 2.8.4 | Resource Representation | | | Not Started | | | |
| 2.8.5 | Resource Relationships | | | Not Started | | | |
| 2.8.6 | Resource Lifecycle | | | Not Started | | | |
| 2.8.7 | Resources vs Operations | | | Not Started | | | |

---

# 2.9 API Operations

Not every API interaction is naturally represented as CRUD over resources.

We will study operations, commands, and actions.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.9.1 | What Is an Operation? | | | Not Started | | | |
| 2.9.2 | Commands | | | Not Started | | | |
| 2.9.3 | Queries | | | Not Started | | | |
| 2.9.4 | Actions | | | Not Started | | | |
| 2.9.5 | State Transitions | | | Not Started | | | |
| 2.9.6 | CRUD vs Domain Operations | | | Not Started | | | |
| 2.9.7 | When CRUD Is Not Enough | | | Not Started | | | |

---

# 2.10 API Styles

There is no single universally correct API architecture.

We will study the major communication models and their trade-offs.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.10.1 | API Style Overview | | | Not Started | | | |
| 2.10.2 | REST | | | Not Started | | | |
| 2.10.3 | RPC | | | Not Started | | | |
| 2.10.4 | gRPC | | | Not Started | | | |
| 2.10.5 | GraphQL | | | Not Started | | | |
| 2.10.6 | WebSockets | | | Not Started | | | |
| 2.10.7 | Server-Sent Events | | | Not Started | | | |
| 2.10.8 | Webhooks | | | Not Started | | | |
| 2.10.9 | Event-Driven APIs | | | Not Started | | | |

---

# 2.11 REST

REST will be studied from its architectural constraints and principles rather than reducing it to:

> "Use nouns in URLs and HTTP verbs."

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.11.1 | What Is REST? | | | Not Started | | | |
| 2.11.2 | REST Architectural Constraints | | | Not Started | | | |
| 2.11.3 | Client-Server | | | Not Started | | | |
| 2.11.4 | Statelessness | | | Not Started | | | |
| 2.11.5 | Cacheability | | | Not Started | | | |
| 2.11.6 | Uniform Interface | | | Not Started | | | |
| 2.11.7 | Layered System | | | Not Started | | | |
| 2.11.8 | Code-on-Demand | | | Not Started | | | |
| 2.11.9 | REST vs Common REST Practices | | | Not Started | | | |
| 2.11.10 | REST Trade-offs | | | Not Started | | | |

---

# 2.12 RPC

RPC models remote communication in terms of invoking operations.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.12.1 | What Is RPC? | | | Not Started | | | |
| 2.12.2 | Remote Procedure Calls | | | Not Started | | | |
| 2.12.3 | RPC Interface Definitions | | | Not Started | | | |
| 2.12.4 | Serialization | | | Not Started | | | |
| 2.12.5 | Error Semantics | | | Not Started | | | |
| 2.12.6 | RPC Trade-offs | | | Not Started | | | |

---

# 2.13 gRPC

gRPC provides a strongly typed RPC model commonly used for service-to-service communication.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.13.1 | What Is gRPC? | | | Not Started | | | |
| 2.13.2 | Protocol Buffers | | | Not Started | | | |
| 2.13.3 | Service Definitions | | | Not Started | | | |
| 2.13.4 | Unary RPC | | | Not Started | | | |
| 2.13.5 | Server Streaming | | | Not Started | | | |
| 2.13.6 | Client Streaming | | | Not Started | | | |
| 2.13.7 | Bidirectional Streaming | | | Not Started | | | |
| 2.13.8 | gRPC Error Model | | | Not Started | | | |
| 2.13.9 | gRPC vs REST | | | Not Started | | | |
| 2.13.10 | gRPC Trade-offs | | | Not Started | | | |

---

# 2.14 GraphQL

GraphQL exposes a query-oriented API model where clients specify the data they need.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.14.1 | What Is GraphQL? | | | Not Started | | | |
| 2.14.2 | Schema | | | Not Started | | | |
| 2.14.3 | Types | | | Not Started | | | |
| 2.14.4 | Queries | | | Not Started | | | |
| 2.14.5 | Mutations | | | Not Started | | | |
| 2.14.6 | Resolvers | | | Not Started | | | |
| 2.14.7 | Introspection | | | Not Started | | | |
| 2.14.8 | GraphQL Error Model | | | Not Started | | | |
| 2.14.9 | GraphQL vs REST | | | Not Started | | | |
| 2.14.10 | GraphQL Trade-offs | | | Not Started | | | |

---

# 2.15 WebSockets

WebSockets enable long-lived, bidirectional communication between client and server.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.15.1 | Why WebSockets Exist | | | Not Started | | | |
| 2.15.2 | WebSocket Handshake | | | Not Started | | | |
| 2.15.3 | Persistent Connections | | | Not Started | | | |
| 2.15.4 | Bidirectional Communication | | | Not Started | | | |
| 2.15.5 | WebSocket Frames | | | Not Started | | | |
| 2.15.6 | Connection Lifecycle | | | Not Started | | | |
| 2.15.7 | WebSocket Failure Modes | | | Not Started | | | |
| 2.15.8 | WebSockets vs HTTP | | | Not Started | | | |
| 2.15.9 | WebSockets vs SSE | | | Not Started | | | |

---

# 2.16 Server-Sent Events

SSE provides a mechanism for servers to continuously send events to clients over HTTP.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.16.1 | What Is SSE? | | | Not Started | | | |
| 2.16.2 | Event Streams | | | Not Started | | | |
| 2.16.3 | Event Format | | | Not Started | | | |
| 2.16.4 | Connection Lifecycle | | | Not Started | | | |
| 2.16.5 | Reconnection | | | Not Started | | | |
| 2.16.6 | SSE vs WebSockets | | | Not Started | | | |
| 2.16.7 | SSE for AI Streaming | | | Not Started | | | |

---

# 2.17 Webhooks

Webhooks allow one system to notify another system about events.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.17.1 | What Is a Webhook? | | | Not Started | | | |
| 2.17.2 | Push vs Pull | | | Not Started | | | |
| 2.17.3 | Webhook Delivery | | | Not Started | | | |
| 2.17.4 | Webhook Authentication | | | Not Started | | | |
| 2.17.5 | Signature Verification | | | Not Started | | | |
| 2.17.6 | Retries | | | Not Started | | | |
| 2.17.7 | Duplicate Events | | | Not Started | | | |
| 2.17.8 | Idempotent Webhook Processing | | | Not Started | | | |
| 2.17.9 | Webhook Failure Handling | | | Not Started | | | |

---

# 2.18 Event-Driven APIs

Event-driven systems communicate through events rather than only direct request/response interactions.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.18.1 | What Is an Event? | | | Not Started | | | |
| 2.18.2 | Commands vs Events | | | Not Started | | | |
| 2.18.3 | Producers | | | Not Started | | | |
| 2.18.4 | Consumers | | | Not Started | | | |
| 2.18.5 | Event Brokers | | | Not Started | | | |
| 2.18.6 | Event Schemas | | | Not Started | | | |
| 2.18.7 | Event Ordering | | | Not Started | | | |
| 2.18.8 | Event Delivery | | | Not Started | | | |
| 2.18.9 | Event-Driven vs Request/Response | | | Not Started | | | |

---

# 2.19 Choosing an API Style

The objective is not to memorize which technology is "best."

We will learn to select an architecture based on requirements.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.19.1 | Requirement Analysis | | | Not Started | | | |
| 2.19.2 | Request/Response Requirements | | | Not Started | | | |
| 2.19.3 | Streaming Requirements | | | Not Started | | | |
| 2.19.4 | Real-Time Requirements | | | Not Started | | | |
| 2.19.5 | Internal vs External APIs | | | Not Started | | | |
| 2.19.6 | Strong Typing Requirements | | | Not Started | | | |
| 2.19.7 | Client Flexibility | | | Not Started | | | |
| 2.19.8 | Operational Complexity | | | Not Started | | | |
| 2.19.9 | Performance Requirements | | | Not Started | | | |
| 2.19.10 | API Style Trade-offs | | | Not Started | | | |

---

# 2.20 API Evolution

An API is not designed once and forgotten.

Once clients depend on an API, changing it becomes a compatibility problem.

We will introduce the foundations here; detailed contract evolution will be covered in the API Design phase.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 2.20.1 | API Consumers and Dependencies | | | Not Started | | | |
| 2.20.2 | Breaking Changes | | | Not Started | | | |
| 2.20.3 | Non-Breaking Changes | | | Not Started | | | |
| 2.20.4 | Compatibility | | | Not Started | | | |
| 2.20.5 | API Versioning | | | Not Started | | | |
| 2.20.6 | Deprecation | | | Not Started | | | |
| 2.20.7 | API Lifecycle | | | Not Started | | | |

---

# Phase 2 Practical Work

Throughout this phase, we will build small examples that demonstrate the difference between API concepts and implementations.

Practical work will include:

- Designing a simple API contract
- Comparing local function calls with remote API calls
- Designing resource-oriented APIs
- Designing operation-oriented APIs
- Implementing a small REST API
- Implementing a small RPC API
- Comparing REST and RPC designs for the same problem
- Defining a small gRPC service
- Designing a GraphQL schema
- Building a basic WebSocket interaction
- Building a basic SSE stream
- Designing and consuming a webhook
- Modeling an event-driven interaction
- Choosing an API style based on requirements

---

# Phase 2 Design Exercises

We will repeatedly take the same business problem and model it using different API styles.

For example:

```text
Problem:
A document-processing platform allows users to upload documents,
start processing, monitor progress, and retrieve results.
We might explore:

REST
   ↓
POST /documents
POST /documents/{id}/process
GET  /documents/{id}

Then:

RPC
   ↓
CreateDocument()
ProcessDocument()
GetDocument()

Then:

GraphQL
   ↓
Query document state
Mutation to start processing
Subscription for updates

Then:

Event-driven
   ↓
DocumentUploaded
DocumentProcessingStarted
DocumentProcessingCompleted
DocumentProcessingFailed

The goal is to understand why the designs differ, not merely how their syntax differs.

Phase 2 Milestone

By the end of Phase 2, you should be able to clearly distinguish:

Protocol
    ≠
API
    ≠
Interface
    ≠
Contract
    ≠
Implementation
    ≠
Service
    ≠
Endpoint
    ≠
Resource
    ≠
Operation

You should also be able to explain:

"This system uses HTTP as its communication protocol and exposes a REST-style API whose contract defines resources, operations, representations, errors, and behavioral expectations."

rather than simply saying:

"It's a REST API."

Phase 2 Capstone

Given a set of requirements, you should be able to:

Identify the clients and servers.
Identify the system boundaries.
Identify the resources and/or operations.
Define the API interface.
Define the API contract.
Identify expected inputs and outputs.
Identify errors and failure cases.
Decide whether request/response is sufficient.
Determine whether streaming is required.
Determine whether events or webhooks are appropriate.
Compare REST, RPC, GraphQL, WebSockets, SSE, and event-driven approaches.
Explain the trade-offs behind your final choice.

The emphasis is on engineering reasoning, not technology preference.

Phase 2 → Phase 3

Phase 1 established:

How programs communicate using HTTP.

Phase 2 establishes:

What an API actually represents.

Phase 3 will answer:

How do we design a good API?

We will move from:

API
  ↓
API Contract
  ↓
Resources
  ↓
Operations
  ↓
Schemas
  ↓
Errors
  ↓
Compatibility
  ↓
Versioning
  ↓
API Design

That is where we begin developing actual API architecture and design judgment.
```

# Phase 3 — API Design

> This phase is where we move from understanding APIs to learning how to **design them deliberately**.

A working API is not necessarily a well-designed API.

The objective of Phase 3 is to develop the ability to take requirements and derive an API that has clear boundaries, predictable behavior, strong contracts, good ergonomics, and a sustainable evolution strategy.

We will repeatedly ask:

> **Why should this API look this way?**

rather than simply copying conventions.

---

# Phase 3 Overview

| Area | Focus |
|---|---|
| API Design Principles | Consistency, simplicity, predictability, explicitness |
| Resource Modeling | Resources, identities, relationships, boundaries |
| Operations | CRUD, commands, actions, state transitions |
| URL Design | Paths, nesting, identifiers, query parameters |
| Request Design | Methods, parameters, headers, bodies |
| Response Design | Representations, metadata, pagination |
| Schema Design | Types, required fields, nullable fields, enums |
| Error Design | Error semantics, machine-readable errors |
| Compatibility | Breaking vs non-breaking changes |
| Versioning | API evolution and deprecation |
| API Governance | Consistency, standards, documentation |

---

# 3.1 API Design Principles

Before designing endpoints, we establish the principles that guide good API design.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 3.1.1 | What Makes an API Well Designed? | | | Not Started | | | |
| 3.1.2 | Consistency | | | Not Started | | | |
| 3.1.3 | Predictability | | | Not Started | | | |
| 3.1.4 | Simplicity | | | Not Started | | | |
| 3.1.5 | Explicitness | | | Not Started | | | |
| 3.1.6 | Discoverability | | | Not Started | | | |
| 3.1.7 | Usability | | | Not Started | | | |
| 3.1.8 | Stability | | | Not Started | | | |
| 3.1.9 | Extensibility | | | Not Started | | | |
| 3.1.10 | Principle of Least Surprise | | | Not Started | | | |

---

# 3.2 Requirements → API Design

API design starts with understanding the problem, not writing URLs.

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 3.2.1 | Understanding Business Requirements | | | Not Started | | | |
| 3.2.2 | Identifying Actors | | | Not Started | | | |
| 3.2.3 | Identifying Use Cases | | | Not Started | | | |
| 3.2.4 | Identifying System Boundaries | | | Not Started | | | |
| 3.2.5 | Identifying Domain Concepts | | | Not Started | | | |
| 3.2.6 | Identifying Resources | | | Not Started | | | |
| 3.2.7 | Identifying Operations | | | Not Started | | | |
| 3.2.8 | Identifying State Transitions | | | Not Started | | | |
| 3.2.9 | Identifying Failure Cases | | | Not Started | | | |
| 3.2.10 | Turning Requirements into an API Contract | | | Not Started | | | |

---

# 3.3 Resource Modeling

Resource modeling is one of the central parts of API design.

For example:

```text
/users
/users/{user_id}

/projects
/projects/{project_id}

/projects/{project_id}/documents
We will ask:

Why are these resources?

Why are they separate?

What relationship exists between them?

Where should the boundary be?

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.3.1	Identifying Resources			Not Started			
3.3.2	Resource Identity			Not Started			
3.3.3	Resource State			Not Started			
3.3.4	Resource Representation			Not Started			
3.3.5	Resource Boundaries			Not Started			
3.3.6	Resource Relationships			Not Started			
3.3.7	Aggregate Boundaries			Not Started			
3.3.8	Parent-Child Relationships			Not Started			
3.3.9	Nested Resources			Not Started			
3.3.10	Flat vs Nested Resources			Not Started			
3.3.11	Subresources			Not Started			
3.3.12	Resource Naming			Not Started			
3.4 Nouns vs Verbs

A common API design heuristic is:

/users
/projects
/documents

rather than:

/createUser
/deleteUser
/processDocument

But real systems often require operations that cannot naturally be represented as CRUD.

We will understand where each approach makes sense.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.4.1	Resource-Oriented Design			Not Started			
3.4.2	Verb-Oriented Design			Not Started			
3.4.3	CRUD Operations			Not Started			
3.4.4	Domain Commands			Not Started			
3.4.5	Actions			Not Started			
3.4.6	When Verbs Are Appropriate			Not Started			
3.4.7	Modeling Complex Operations			Not Started			
3.5 API Operations

We will design operations around their semantics rather than forcing everything into CRUD.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.5.1	Create			Not Started			
3.5.2	Read			Not Started			
3.5.3	Update			Not Started			
3.5.4	Delete			Not Started			
3.5.5	Partial Update			Not Started			
3.5.6	Commands			Not Started			
3.5.7	Actions			Not Started			
3.5.8	State Transitions			Not Started			
3.5.9	Long-Running Operations			Not Started			
3.5.10	Asynchronous Operations			Not Started			
3.6 URL and Path Design

URLs are part of the API's external interface and should communicate meaningful structure.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.6.1	URL Naming Conventions			Not Started			
3.6.2	Plural vs Singular Resources			Not Started			
3.6.3	Resource Identifiers			Not Started			
3.6.4	Path Parameters			Not Started			
3.6.5	Nested Paths			Not Started			
3.6.6	Path Depth			Not Started			
3.6.7	URL Stability			Not Started			
3.6.8	URL Design Anti-Patterns			Not Started			
3.7 Query Parameters

Query parameters are useful for controlling retrieval behavior without changing resource identity.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.7.1	Filtering			Not Started			
3.7.2	Sorting			Not Started			
3.7.3	Searching			Not Started			
3.7.4	Pagination			Not Started			
3.7.5	Field Selection			Not Started			
3.7.6	Expansion			Not Started			
3.7.7	Query Parameter Naming			Not Started			
3.7.8	Complex Query Parameters			Not Started			
3.8 Request Design

An API request should make the intended operation clear and provide the necessary information without unnecessary coupling.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.8.1	Request Structure			Not Started			
3.8.2	Request Headers			Not Started			
3.8.3	Path Parameters			Not Started			
3.8.4	Query Parameters			Not Started			
3.8.5	Request Body			Not Started			
3.8.6	Request Metadata			Not Started			
3.8.7	Request Validation			Not Started			
3.8.8	Request Size Limits			Not Started			
3.9 Response Design

Responses should be predictable, useful, and stable enough for clients to depend upon.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.9.1	Response Structure			Not Started			
3.9.2	Resource Representations			Not Started			
3.9.3	Response Metadata			Not Started			
3.9.4	Collection Responses			Not Started			
3.9.5	Single-Resource Responses			Not Started			
3.9.6	Empty Responses			Not Started			
3.9.7	Response Headers			Not Started			
3.9.8	Response Consistency			Not Started			
3.10 API Schema Design

Schemas define the structure and constraints of API data.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.10.1	What Is a Schema?			Not Started			
3.10.2	Primitive Types			Not Started			
3.10.3	Objects			Not Started			
3.10.4	Arrays			Not Started			
3.10.5	Required Fields			Not Started			
3.10.6	Optional Fields			Not Started			
3.10.7	Nullable Fields			Not Started			
3.10.8	Enums			Not Started			
3.10.9	Constraints			Not Started			
3.10.10	Nested Schemas			Not Started			
3.10.11	Schema Composition			Not Started			
3.10.12	Schema Reuse			Not Started			
3.11 Optional vs Required vs Nullable

These concepts are frequently confused and can create subtle compatibility problems.

We will explicitly distinguish:

field absent
field present with null
field present with value
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.11.1	Required Fields			Not Started			
3.11.2	Optional Fields			Not Started			
3.11.3	Nullable Fields			Not Started			
3.11.4	Optional + Nullable			Not Started			
3.11.5	Default Values			Not Started			
3.11.6	Backwards Compatibility Implications			Not Started			
3.12 Identifiers

Resource identity is a fundamental API design concern.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.12.1	What Is an Identifier?			Not Started			
3.12.2	Natural Identifiers			Not Started			
3.12.3	Surrogate Identifiers			Not Started			
3.12.4	Integer IDs			Not Started			
3.12.5	UUIDs			Not Started			
3.12.6	Opaque IDs			Not Started			
3.12.7	Public vs Internal IDs			Not Started			
3.12.8	Identifier Stability			Not Started			
3.13 Pagination

APIs frequently need to return collections larger than a practical response size.

We will study pagination as a correctness and scalability problem, not merely a UI feature.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.13.1	Why Pagination Exists			Not Started			
3.13.2	Offset Pagination			Not Started			
3.13.3	Cursor Pagination			Not Started			
3.13.4	Keyset Pagination			Not Started			
3.13.5	Stable Ordering			Not Started			
3.13.6	Pagination Under Mutation			Not Started			
3.13.7	Pagination Metadata			Not Started			
3.13.8	Choosing a Pagination Strategy			Not Started			
3.14 Error Design

Errors are part of the API contract.

A client should not need to parse human-readable strings to understand what happened.

For example:

{
  "error": {
    "code": "DOCUMENT_PROCESSING_FAILED",
    "message": "Document processing failed.",
    "request_id": "req_123"
  }
}

We will understand why a structured error contract is valuable.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.14.1	Why Error Contracts Matter			Not Started			
3.14.2	HTTP Status vs Application Error			Not Started			
3.14.3	Machine-Readable Error Codes			Not Started			
3.14.4	Human-Readable Messages			Not Started			
3.14.5	Error Metadata			Not Started			
3.14.6	Validation Errors			Not Started			
3.14.7	Authentication Errors			Not Started			
3.14.8	Authorization Errors			Not Started			
3.14.9	Conflict Errors			Not Started			
3.14.10	Rate-Limit Errors			Not Started			
3.14.11	Internal Errors			Not Started			
3.14.12	Error Information Leakage			Not Started			
3.15 Validation

Input validation protects the system and makes API behavior predictable.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.15.1	Why Validate Input?			Not Started			
3.15.2	Type Validation			Not Started			
3.15.3	Structural Validation			Not Started			
3.15.4	Semantic Validation			Not Started			
3.15.5	Cross-Field Validation			Not Started			
3.15.6	Validation Boundaries			Not Started			
3.15.7	Validation Error Design			Not Started			
3.15.8	Client vs Server Validation			Not Started			
3.16 State and State Transitions

Some domains cannot be modeled correctly as simple CRUD.

For example:

pending
   ↓
processing
   ↓
completed

or:

pending
   ↓
failed
   ↓
retrying
   ↓
completed

We will learn how to model state transitions explicitly.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.16.1	Resource State			Not Started			
3.16.2	State Machines			Not Started			
3.16.3	Valid Transitions			Not Started			
3.16.4	Invalid Transitions			Not Started			
3.16.5	Commands vs State Updates			Not Started			
3.16.6	Asynchronous State Transitions			Not Started			
3.16.7	State Transition Errors			Not Started			
3.17 Long-Running Operations

Some operations should not remain inside a single synchronous HTTP request.

Examples include:

Document processing
Video transcoding
Large data exports
AI inference
Model training
Batch processing
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.17.1	Synchronous vs Asynchronous Operations			Not Started			
3.17.2	Operation Duration			Not Started			
3.17.3	202 Accepted			Not Started			
3.17.4	Job Resources			Not Started			
3.17.5	Job Status APIs			Not Started			
3.17.6	Polling			Not Started			
3.17.7	Webhooks			Not Started			
3.17.8	Streaming Progress			Not Started			
3.17.9	Cancellation			Not Started			
3.18 API Compatibility

Once clients depend on an API, changing the contract can have consequences.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.18.1	What Is Compatibility?			Not Started			
3.18.2	Backwards Compatibility			Not Started			
3.18.3	Forwards Compatibility			Not Started			
3.18.4	Breaking Changes			Not Started			
3.18.5	Non-Breaking Changes			Not Started			
3.18.6	Adding Fields			Not Started			
3.18.7	Removing Fields			Not Started			
3.18.8	Changing Types			Not Started			
3.18.9	Changing Semantics			Not Started			
3.18.10	Compatibility Testing			Not Started			
3.19 Schema Evolution

Schemas inevitably change as systems evolve.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.19.1	Why Schemas Evolve			Not Started			
3.19.2	Adding Fields			Not Started			
3.19.3	Removing Fields			Not Started			
3.19.4	Deprecating Fields			Not Started			
3.19.5	Renaming Fields			Not Started			
3.19.6	Type Changes			Not Started			
3.19.7	Enum Evolution			Not Started			
3.19.8	Schema Compatibility			Not Started			
3.20 API Versioning

Versioning is one strategy for managing incompatible changes.

We will examine when it is useful and when it can create unnecessary complexity.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.20.1	Why Version APIs?			Not Started			
3.20.2	URL Versioning			Not Started			
3.20.3	Header-Based Versioning			Not Started			
3.20.4	Media-Type Versioning			Not Started			
3.20.5	Versioning Trade-offs			Not Started			
3.20.6	Avoiding Unnecessary Versions			Not Started			
3.20.7	Deprecation Strategy			Not Started			
3.20.8	Migration Strategy			Not Started			
3.21 API Idempotency

Idempotency is important when clients may retry requests.

We will introduce the design implications here and revisit implementation and distributed failure in later phases.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.21.1	What Is Idempotency?			Not Started			
3.21.2	HTTP Idempotency Semantics			Not Started			
3.21.3	Application-Level Idempotency			Not Started			
3.21.4	Idempotency Keys			Not Started			
3.21.5	Duplicate Requests			Not Started			
3.21.6	Idempotency and Retries			Not Started			
3.21.7	Idempotency Storage			Not Started			
3.22 API Documentation

Documentation is part of the API developer experience and contract.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.22.1	Why API Documentation Matters			Not Started			
3.22.2	Endpoint Documentation			Not Started			
3.22.3	Request Documentation			Not Started			
3.22.4	Response Documentation			Not Started			
3.22.5	Error Documentation			Not Started			
3.22.6	Examples			Not Started			
3.22.7	OpenAPI			Not Started			
3.22.8	Documentation vs Implementation			Not Started			
3.23 API Governance

Large organizations need consistency across many APIs.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
3.23.1	What Is API Governance?			Not Started			
3.23.2	API Standards			Not Started			
3.23.3	Naming Conventions			Not Started			
3.23.4	Error Standards			Not Started			
3.23.5	Schema Standards			Not Started			
3.23.6	Review Processes			Not Started			
3.23.7	Automated API Linting			Not Started			
3.23.8	Organization-Wide API Consistency			Not Started			
Phase 3 Design Exercises

We will not learn API design only through theory.

You will repeatedly receive requirements and design the API before seeing a solution.

Example:

A company is building a document-processing platform.

Users can:

- create projects
- upload documents
- start processing
- monitor processing status
- retrieve extracted data
- retry failed processing
- delete documents

You will first produce:

Resources
    ↓
Relationships
    ↓
Operations
    ↓
URLs
    ↓
Methods
    ↓
Request schemas
    ↓
Response schemas
    ↓
Errors
    ↓
State transitions
    ↓
Async behavior

Then we will challenge the design.

Phase 3 Design Review Process

For each major design exercise:

Requirements
     ↓
Your API Design
     ↓
Assumptions
     ↓
Resource Model
     ↓
Operation Model
     ↓
Contract
     ↓
Failure Cases
     ↓
Compatibility Analysis
     ↓
Alternative Designs
     ↓
Trade-offs
     ↓
Final Design

The goal is to develop the ability to justify an API design rather than merely produce one.

Phase 3 Milestone

By the end of Phase 3, given a set of requirements, you should be able to design an API contract containing:

Resources
    ↓
Identifiers
    ↓
Relationships
    ↓
Operations
    ↓
HTTP Methods
    ↓
URLs
    ↓
Query Parameters
    ↓
Request Schemas
    ↓
Response Schemas
    ↓
Status Codes
    ↓
Error Contract
    ↓
Pagination
    ↓
State Transitions
    ↓
Async Operations
    ↓
Compatibility Strategy
    ↓
Versioning / Deprecation Strategy

You should also be able to explain why every major design decision exists.

Phase 3 Capstone

Design an API for a realistic system without writing implementation code.

Possible systems include:

Document Processing API
Payment API
File Storage API
Notification API
AI Inference API
Job Processing API
Multi-Tenant SaaS API

The exercise will require you to produce:

Domain model
Resource model
Resource relationships
Endpoint definitions
HTTP methods
Request schemas
Response schemas
Error model
Pagination strategy
Filtering and sorting strategy
State machine
Long-running operation strategy
Idempotency strategy
Compatibility strategy
Versioning strategy
Documentation outline

Then we will review the design as if it were a real engineering design review.

Phase 3 → Phase 4

Phase 1 established:

HTTP

Phase 2 established:

What an API is

Phase 3 establishes:

How to design an API

Now we can finally move toward implementation.

The next layer becomes:

Requirements
      ↓
API Design
      ↓
API Contract
      ↓
Framework
      ↓
Implementation
      ↓
Database
      ↓
Testing
      ↓
Production
Next Phase

Phase 4 — Implementing APIs

We will begin with Python and FastAPI, but the goal will not be to become a "FastAPI developer."

The goal is to understand:

How does an API design become a real running system?

We will deliberately connect:

HTTP concept
      ↓
API design concept
      ↓
Framework abstraction
      ↓
Application code
      ↓
Operating system
      ↓
Network

so that the framework never becomes a black box.
```
# Phase 4 — Implementing APIs

> This phase bridges the gap between **API design** and a real, executable API.

We will use **Python + FastAPI** as our initial implementation stack, but the objective is not to become framework-dependent.

The goal is:

> **Understand how an API contract becomes a reliable software system.**

We will continuously distinguish:

```text
HTTP
  ↓
API Design
  ↓
API Contract
  ↓
Framework
  ↓
Application Code
  ↓
Operating System
  ↓
Network
Phase 4 Overview
Area	Focus
Python Foundations	Language features required for API development
Application Structure	Organizing an API codebase
FastAPI Foundations	Routes, handlers, requests, responses
Routing	Path operations and route resolution
Dependency Injection	Dependencies and composition
Validation	Request and response validation
Serialization	Converting between data and representations
Middleware	Cross-cutting request/response behavior
Error Handling	Exceptions and error contracts
Configuration	Environment and application configuration
Async Programming	async, await, event loops
Database Integration	Connecting API logic to persistence
API Documentation	OpenAPI and generated documentation
Testing	Testing API behavior
Project Architecture	Separating concerns
Production Structure	Preparing the application for deployment
4.1 Python Foundations for API Engineering

We will learn only what is necessary to understand the implementation deeply, while avoiding treating Python itself as a separate curriculum.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.1.1	Python Execution Model			Not Started			
4.1.2	Variables and Objects			Not Started			
4.1.3	Functions			Not Started			
4.1.4	Arguments and Parameters			Not Started			
4.1.5	Classes and Objects			Not Started			
4.1.6	Exceptions			Not Started			
4.1.7	Modules and Packages			Not Started			
4.1.8	Type Hints			Not Started			
4.1.9	Generics			Not Started			
4.1.10	Dataclasses			Not Started			
4.1.11	Context Managers			Not Started			
4.1.12	Iterators and Generators			Not Started			
4.2 Python Application Environment

Before writing an API, we need to understand how the application actually runs.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.2.1	Python Interpreter			Not Started			
4.2.2	Virtual Environments			Not Started			
4.2.3	Package Management			Not Started			
4.2.4	pyproject.toml			Not Started			
4.2.5	Dependency Management			Not Started			
4.2.6	Application Entry Points			Not Started			
4.2.7	Environment Variables			Not Started			
4.2.8	Development vs Production Environment			Not Started			
4.3 What Actually Runs an API?

Before FastAPI, we need to understand the execution chain.

Client
   ↓
Network
   ↓
TCP
   ↓
HTTP
   ↓
HTTP Server
   ↓
ASGI Server
   ↓
FastAPI
   ↓
Router
   ↓
Endpoint Handler
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.3.1	Process Hosting the API			Not Started			
4.3.2	HTTP Server vs Application			Not Started			
4.3.3	WSGI vs ASGI			Not Started			
4.3.4	ASGI			Not Started			
4.3.5	ASGI Server			Not Started			
4.3.6	Uvicorn			Not Started			
4.3.7	Application Lifecycle			Not Started			
4.3.8	Request Execution Flow			Not Started			
4.3.9	Response Execution Flow			Not Started			
4.4 FastAPI Foundations

Now we introduce FastAPI.

The first objective is not memorizing decorators.

It is understanding:

What abstraction is FastAPI providing?

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.4.1	What FastAPI Is			Not Started			
4.4.2	FastAPI Application Object			Not Started			
4.4.3	Application Startup			Not Started			
4.4.4	First Endpoint			Not Started			
4.4.5	Route Decorators			Not Started			
4.4.6	Path Operations			Not Started			
4.4.7	Request Handling			Not Started			
4.4.8	Response Handling			Not Started			
4.4.9	Running the Application			Not Started			
4.4.10	Development Server			Not Started			
4.5 Routing

Routing determines which application operation handles a request.

GET /users
        ↓
users handler

GET /users/42
        ↓
user handler

POST /users
        ↓
create-user handler
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.5.1	What Is Routing?			Not Started			
4.5.2	Route Matching			Not Started			
4.5.3	HTTP Method Matching			Not Started			
4.5.4	Path Parameters			Not Started			
4.5.5	Query Parameters			Not Started			
4.5.6	Route Ordering			Not Started			
4.5.7	Static vs Dynamic Paths			Not Started			
4.5.8	Routers and Route Groups			Not Started			
4.5.9	Prefixes and Tags			Not Started			
4.6 Request Data

An API receives data through several different mechanisms.

HTTP Request
 ├── Path
 ├── Query
 ├── Headers
 ├── Cookies
 └── Body

We will understand where each belongs and why.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.6.1	Path Parameters			Not Started			
4.6.2	Query Parameters			Not Started			
4.6.3	Request Headers			Not Started			
4.6.4	Cookies			Not Started			
4.6.5	Request Body			Not Started			
4.6.6	Form Data			Not Started			
4.6.7	File Uploads			Not Started			
4.6.8	Multipart Requests			Not Started			
4.7 Pydantic and Data Models

FastAPI relies heavily on data modeling and validation.

We will understand the underlying problem before using the abstraction.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.7.1	Why Data Models Exist			Not Started			
4.7.2	Pydantic			Not Started			
4.7.3	Model Definitions			Not Started			
4.7.4	Type Validation			Not Started			
4.7.5	Required Fields			Not Started			
4.7.6	Optional Fields			Not Started			
4.7.7	Nullable Fields			Not Started			
4.7.8	Default Values			Not Started			
4.7.9	Nested Models			Not Started			
4.7.10	Custom Validation			Not Started			
4.7.11	Model Serialization			Not Started			
4.7.12	Model Configuration			Not Started			
4.8 Request Validation

We connect the API contract from Phase 3 to actual implementation.

HTTP Request
     ↓
Parse
     ↓
Validate
     ↓
Application Logic
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.8.1	Validation Pipeline			Not Started			
4.8.2	Type Validation			Not Started			
4.8.3	Constraint Validation			Not Started			
4.8.4	Semantic Validation			Not Started			
4.8.5	Validation Errors			Not Started			
4.8.6	Custom Validators			Not Started			
4.8.7	Validation Boundaries			Not Started			
4.9 Response Models

The server should control and document what it exposes to clients.

Internal Object
      ↓
Response Model
      ↓
Serialization
      ↓
HTTP Response
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.9.1	Response Models			Not Started			
4.9.2	Response Validation			Not Started			
4.9.3	Serialization			Not Started			
4.9.4	Field Inclusion/Exclusion			Not Started			
4.9.5	Sensitive Field Protection			Not Started			
4.9.6	Nested Response Models			Not Started			
4.9.7	Collection Responses			Not Started			
4.10 Dependency Injection

Dependency injection becomes important as APIs grow.

For example:

Request
   ↓
Authentication
   ↓
Database Session
   ↓
Current User
   ↓
Business Logic
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.10.1	What Is Dependency Injection?			Not Started			
4.10.2	Why Dependency Injection Exists			Not Started			
4.10.3	Dependencies in FastAPI			Not Started			
4.10.4	Dependency Composition			Not Started			
4.10.5	Shared Dependencies			Not Started			
4.10.6	Request-Scoped Dependencies			Not Started			
4.10.7	Dependency Overrides			Not Started			
4.10.8	Dependency Injection for Testing			Not Started			
4.11 Middleware

Middleware sits around request/response processing.

Conceptually:

Request
   ↓
Middleware
   ↓
Middleware
   ↓
Route Handler
   ↓
Middleware
   ↓
Middleware
   ↓
Response

We will first understand the abstraction and then use framework middleware.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.11.1	What Is Middleware?			Not Started			
4.11.2	Middleware Execution Model			Not Started			
4.11.3	Request Middleware			Not Started			
4.11.4	Response Middleware			Not Started			
4.11.5	Middleware Ordering			Not Started			
4.11.6	Authentication Middleware			Not Started			
4.11.7	Logging Middleware			Not Started			
4.11.8	Request ID Middleware			Not Started			
4.11.9	Timing Middleware			Not Started			
4.11.10	Writing Custom Middleware			Not Started			
4.12 Exception and Error Handling

Application failures must be converted into appropriate API responses.

Application Error
       ↓
Exception
       ↓
Exception Handler
       ↓
API Error Contract
       ↓
HTTP Response
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.12.1	Python Exceptions			Not Started			
4.12.2	HTTP Errors			Not Started			
4.12.3	Framework Exceptions			Not Started			
4.12.4	Custom Exceptions			Not Started			
4.12.5	Exception Handlers			Not Started			
4.12.6	Global Error Handling			Not Started			
4.12.7	Error Logging			Not Started			
4.12.8	Preventing Sensitive Error Leakage			Not Started			
4.13 Async Programming

This is one of the most important implementation topics for API engineering.

We will not simply learn:

async def
await

We will understand what actually happens.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.13.1	Synchronous Execution			Not Started			
4.13.2	Asynchronous Execution			Not Started			
4.13.3	Blocking Operations			Not Started			
4.13.4	Non-Blocking Operations			Not Started			
4.13.5	async			Not Started			
4.13.6	await			Not Started			
4.13.7	Coroutines			Not Started			
4.13.8	Event Loop			Not Started			
4.13.9	Tasks			Not Started			
4.13.10	Concurrency vs Parallelism			Not Started			
4.13.11	Blocking the Event Loop			Not Started			
4.13.12	Async I/O			Not Started			
4.13.13	Sync vs Async Endpoints			Not Started			
4.14 Application Lifecycle

Production applications need controlled startup and shutdown behavior.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.14.1	Application Startup			Not Started			
4.14.2	Application Shutdown			Not Started			
4.14.3	Lifespan Events			Not Started			
4.14.4	Database Initialization			Not Started			
4.14.5	Resource Cleanup			Not Started			
4.14.6	Graceful Shutdown			Not Started			
4.15 Application Architecture

We will avoid putting everything into route handlers.

Bad:

Route
 ├── validation
 ├── database
 ├── business logic
 ├── external API
 ├── error handling
 └── response formatting

Instead, we will progressively separate concerns.

API Layer
    ↓
Application Layer
    ↓
Domain Layer
    ↓
Infrastructure Layer
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.15.1	Separation of Concerns			Not Started			
4.15.2	Layered Architecture			Not Started			
4.15.3	API Layer			Not Started			
4.15.4	Service/Application Layer			Not Started			
4.15.5	Domain Layer			Not Started			
4.15.6	Infrastructure Layer			Not Started			
4.15.7	Repository Pattern			Not Started			
4.15.8	Service Layer			Not Started			
4.15.9	Dependency Boundaries			Not Started			
4.15.10	Avoiding Over-Engineering			Not Started			
4.16 Configuration Management

Configuration should be externalized rather than hard-coded into application logic.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.16.1	Configuration vs Code			Not Started			
4.16.2	Environment Variables			Not Started			
4.16.3	Configuration Objects			Not Started			
4.16.4	Development Configuration			Not Started			
4.16.5	Production Configuration			Not Started			
4.16.6	Secrets vs Configuration			Not Started			
4.16.7	Configuration Validation			Not Started			
4.17 Database Integration — Introduction

We will introduce persistence here, while the deeper database engineering work belongs to the next phase.

HTTP Request
      ↓
API
      ↓
Application Logic
      ↓
Database Access
      ↓
Database
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.17.1	Why APIs Need Persistence			Not Started			
4.17.2	Database Connection			Not Started			
4.17.3	Database Sessions			Not Started			
4.17.4	Connection Lifecycle			Not Started			
4.17.5	ORM Concept			Not Started			
4.17.6	SQL vs ORM			Not Started			
4.17.7	Repository Boundaries			Not Started			
4.17.8	Transactions Introduction			Not Started			
4.18 OpenAPI and API Documentation

FastAPI can generate an OpenAPI description of the API.

We will understand what that actually means rather than treating generated Swagger UI as magic.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.18.1	What Is OpenAPI?			Not Started			
4.18.2	OpenAPI Specification			Not Started			
4.18.3	Schema Generation			Not Started			
4.18.4	Interactive Documentation			Not Started			
4.18.5	Swagger UI			Not Started			
4.18.6	ReDoc			Not Started			
4.18.7	Documentation Accuracy			Not Started			
4.18.8	Contract-First vs Code-First			Not Started			
4.19 Testing APIs

Testing begins before the API reaches production.

We will test behavior rather than implementation details wherever possible.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.19.1	Testing Philosophy			Not Started			
4.19.2	Unit Tests			Not Started			
4.19.3	API Tests			Not Started			
4.19.4	Request Validation Tests			Not Started			
4.19.5	Response Tests			Not Started			
4.19.6	Error Tests			Not Started			
4.19.7	Dependency Overrides			Not Started			
4.19.8	Database Integration Tests			Not Started			
4.19.9	Test Isolation			Not Started			
4.19.10	Test Fixtures			Not Started			
4.20 API Project Structure

We will build a maintainable project rather than a single-file demo.

A starting structure might eventually look like:

app/
├── main.py
├── api/
│   ├── routes/
│   └── dependencies/
├── schemas/
├── services/
├── domain/
├── repositories/
├── infrastructure/
├── config/
└── tests/

The structure itself is not the goal.

We will understand why each boundary exists and when it is unnecessary.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.20.1	Project Structure			Not Started			
4.20.2	Package Boundaries			Not Started			
4.20.3	Route Organization			Not Started			
4.20.4	Schema Organization			Not Started			
4.20.5	Service Organization			Not Started			
4.20.6	Repository Organization			Not Started			
4.20.7	Configuration Organization			Not Started			
4.20.8	Test Organization			Not Started			
4.21 Logging

An API should provide enough information to understand what happened during execution.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
4.21.1	Why Logging Exists			Not Started			
4.21.2	Log Levels			Not Started			
4.21.3	Structured Logging			Not Started			
4.21.4	Request Logging			Not Started			
4.21.5	Error Logging			Not Started			
4.21.6	Sensitive Data in Logs			Not Started			
4.21.7	Request IDs			Not Started			
4.22 Building the First Real API

We will now combine the concepts into a complete application.

Project
User Management API

The API will support:

Users
 ├── Create
 ├── Retrieve
 ├── List
 ├── Update
 └── Delete

We will implement:

request schemas
response schemas
validation
routing
error handling
dependency injection
persistence
tests
documentation
configuration
logging
4.23 Project Evolution

The same API will evolve through multiple architectural stages.

Stage 1 — Minimal
Client
   ↓
FastAPI
   ↓
Handler
Stage 2 — Structured
Client
   ↓
FastAPI
   ↓
Router
   ↓
Service
   ↓
Repository
   ↓
Database
Stage 3 — Production-Oriented
Client
   ↓
HTTP
   ↓
ASGI Server
   ↓
Middleware
   ↓
Router
   ↓
Validation
   ↓
Application Service
   ↓
Repository
   ↓
Database

The purpose is to understand why architecture evolves.

Phase 4 Design Exercises

Throughout this phase, you will not simply copy implementation patterns.

You will be given problems such as:

A client needs to upload a document.

The document may take several minutes to process.

The processing system can fail.

The client may retry the request.

The API must expose processing status.

Before writing code, you will answer:

What endpoint should exist?
What HTTP method should it use?
What should the request contain?
What should the response contain?
Should the operation be synchronous?
What status code should be returned?
How is the operation represented?
How should failures be represented?
How should retries behave?
How will the implementation be structured?

Only then will we implement it.

Phase 4 Capstone

Build a production-structured API using:

Python
FastAPI
Pydantic
PostgreSQL
SQLAlchemy
Alembic
Pytest
OpenAPI

The exact technology choices will be verified and adjusted when we reach implementation.

The API should include:

Users
Projects
Documents
Processing Jobs

with relationships such as:

User
 └── Projects
       └── Documents
             └── Processing Jobs

It should support:

CRUD operations
validation
structured errors
pagination
filtering
authentication preparation
database persistence
transactions
dependency injection
asynchronous endpoints where appropriate
background processing preparation
logging
request IDs
OpenAPI documentation
automated tests
Phase 4 Engineering Review

After implementation, we will inspect the application from multiple perspectives.

HTTP
Is the HTTP behavior correct?
API Design
Does the contract make sense?
Application Architecture
Are responsibilities separated correctly?
Python
Is the implementation idiomatic and maintainable?
Async
Are blocking operations being handled correctly?
Database
Are connections and transactions handled correctly?
Testing
What behavior is actually verified?
Operations
How would this behave in production?
Phase 4 Milestone

By the end of Phase 4, you should be able to take an API contract and turn it into a working application while understanding what happens underneath the framework.

You should be able to explain:

HTTP Request
      ↓
ASGI Server
      ↓
FastAPI
      ↓
Middleware
      ↓
Router
      ↓
Dependency Resolution
      ↓
Validation
      ↓
Application Logic
      ↓
Repository
      ↓
Database
      ↓
Response Model
      ↓
Serialization
      ↓
HTTP Response

You should also be able to identify where failures can occur at each stage.

Phase 4 → Phase 5

At this point, we will have learned how to build an API.

But building an API is not the same as building a correct data-backed system.

The next phase will therefore focus deeply on:

API
  ↓
Database
  ↓
Transactions
  ↓
Concurrency
  ↓
Consistency
  ↓
Correctness
Next Phase

Phase 5 — Databases and APIs

We will go deeply into SQL, relational modeling, transactions, ACID, isolation, indexes, locking, connection pools, migrations, concurrency, optimistic/pessimistic locking, ORM behavior, and N+1 queries.

The central question will become:

What happens when multiple API requests interact with the same persistent state at the same time?
```
# Phase 5 — Databases and APIs

> APIs become significantly more interesting when they interact with persistent state.

In the previous phase, we learned how to implement an API.

Now we need to understand what happens when:

- multiple clients modify the same data
- requests fail halfway through
- transactions overlap
- database connections are exhausted
- queries become slow
- indexes are missing
- two requests race with each other
- application state and database state disagree

The goal is not:

> “I know how to use an ORM.”

The goal is:

> **I understand how APIs interact with persistent state and can reason about correctness, concurrency, and performance.**

---

# Phase 5 Overview

| Area | Focus |
|---|---|
| Database Fundamentals | Why databases exist and what problems they solve |
| Relational Databases | Tables, rows, relationships and constraints |
| SQL | Querying and modifying persistent data |
| Data Modeling | Designing schemas and relationships |
| Keys & Constraints | Primary keys, foreign keys and integrity |
| Transactions | Atomic units of database work |
| ACID | Atomicity, consistency, isolation and durability |
| Isolation | Concurrent transactions and visibility |
| Locking | Preventing conflicting operations |
| Concurrency | Race conditions and lost updates |
| Indexes | Query performance and tradeoffs |
| Query Planning | How databases execute queries |
| Connection Pools | Managing database connections |
| Migrations | Safely evolving schemas |
| ORM | Mapping application objects to database state |
| SQL vs ORM | Choosing the appropriate abstraction |
| API + Database | Designing correct persistence boundaries |
| N+1 Queries | Detecting and preventing inefficient access |
| Optimistic Concurrency | Version-based conflict detection |
| Pessimistic Concurrency | Lock-based conflict prevention |
| Failure Handling | Partial failures and rollback |
| Performance | Query latency, throughput and bottlenecks |
| Testing | Verifying database behavior |
| Capstone | Building a robust database-backed API |

---

# 5.1 Why Do Databases Exist?

Before learning SQL, we will ask the more fundamental question:

> **Why can't our API simply store everything in memory?**

We will examine:

- persistence
- durability
- shared state
- concurrent access
- querying
- consistency
- recovery
- data integrity
- scalability

## Topics

| Seq. | Topic | Start Date | Finish Date | Status | Notes | Resources | Practical Work |
|---:|---|---|---|---|---|---|---|
| 5.1.1 | In-Memory State | | | Not Started | | | |
| 5.1.2 | Persistent State | | | Not Started | | | |
| 5.1.3 | Why Persistence Matters | | | Not Started | | | |
| 5.1.4 | Database Responsibilities | | | Not Started | | | |
| 5.1.5 | Application State vs Persistent State | | | Not Started | | | |
| 5.1.6 | Database as a Shared State System | | | Not Started | | | |

---

# 5.2 Database Fundamentals

We will build a mental model of what a database actually does.

```text
Application
     ↓
Database Driver
     ↓
Database Connection
     ↓
Database Server
     ↓
Storage
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.2.1	Database Server			Not Started			
5.2.2	Database Client			Not Started			
5.2.3	Database Connection			Not Started			
5.2.4	Database Session			Not Started			
5.2.5	Queries			Not Started			
5.2.6	Results			Not Started			
5.2.7	Persistence			Not Started			
5.2.8	Database Storage			Not Started			
5.3 Relational Databases

We will use relational databases as the primary model.

Users
────────────────────
id
name
email
created_at

Projects
────────────────────
id
name
owner_id
created_at

The important question is not just:

“How do I create a table?”

It is:

How should reality be represented as data?

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.3.1	Relational Model			Not Started			
5.3.2	Tables			Not Started			
5.3.3	Rows			Not Started			
5.3.4	Columns			Not Started			
5.3.5	Domains and Data Types			Not Started			
5.3.6	Relationships			Not Started			
5.3.7	One-to-One			Not Started			
5.3.8	One-to-Many			Not Started			
5.3.9	Many-to-Many			Not Started			
5.4 SQL Fundamentals

SQL is not simply a language for CRUD.

We will understand how SQL expresses operations over relational data.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.4.1	SELECT			Not Started			
5.4.2	INSERT			Not Started			
5.4.3	UPDATE			Not Started			
5.4.4	DELETE			Not Started			
5.4.5	WHERE			Not Started			
5.4.6	ORDER BY			Not Started			
5.4.7	LIMIT			Not Started			
5.4.8	OFFSET			Not Started			
5.4.9	DISTINCT			Not Started			
5.4.10	Aggregations			Not Started			
5.4.11	GROUP BY			Not Started			
5.4.12	HAVING			Not Started			
5.4.13	JOIN			Not Started			
5.4.14	Subqueries			Not Started			
5.4.15	Common Table Expressions			Not Started			
5.4.16	Window Functions			Not Started			
5.5 Data Modeling

A database schema is a model of the domain.

We will learn to derive schemas from requirements rather than starting with tables arbitrarily.

For example:

User
 └── Project
       └── Document
             └── ProcessingJob
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.5.1	Domain Modeling			Not Started			
5.5.2	Entities			Not Started			
5.5.3	Attributes			Not Started			
5.5.4	Relationships			Not Started			
5.5.5	Cardinality			Not Started			
5.5.6	Normalization			Not Started			
5.5.7	Denormalization			Not Started			
5.5.8	Aggregate Boundaries			Not Started			
5.5.9	Schema Design Tradeoffs			Not Started			
5.6 Keys and Constraints

The database should help enforce correctness.

Application
      ↓
Database
      ↓
Integrity Constraints
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.6.1	Primary Keys			Not Started			
5.6.2	Natural Keys			Not Started			
5.6.3	Surrogate Keys			Not Started			
5.6.4	Foreign Keys			Not Started			
5.6.5	UNIQUE Constraints			Not Started			
5.6.6	NOT NULL			Not Started			
5.6.7	CHECK Constraints			Not Started			
5.6.8	Referential Integrity			Not Started			
5.6.9	Database Constraints vs Application Validation			Not Started			
5.7 NULL and Three-Valued Logic

NULL deserves special attention because it behaves differently from ordinary values.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.7.1	What NULL Means			Not Started			
5.7.2	NULL Comparisons			Not Started			
5.7.3	Three-Valued Logic			Not Started			
5.7.4	IS NULL			Not Started			
5.7.5	NULL in Aggregations			Not Started			
5.7.6	Nullable API Fields vs Database NULL			Not Started			
5.8 Transactions

This is one of the most important concepts in database engineering.

A transaction represents a unit of work.

BEGIN
   ↓
Operation A
   ↓
Operation B
   ↓
Operation C
   ↓
COMMIT

Or:

BEGIN
   ↓
Operation A
   ↓
Operation B
   X
Failure
   ↓
ROLLBACK
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.8.1	What Is a Transaction?			Not Started			
5.8.2	BEGIN			Not Started			
5.8.3	COMMIT			Not Started			
5.8.4	ROLLBACK			Not Started			
5.8.5	Transaction Boundaries			Not Started			
5.8.6	Transaction Scope			Not Started			
5.8.7	Nested Transactions			Not Started			
5.8.8	Savepoints			Not Started			
5.9 ACID

We will deeply understand:

A — Atomicity
C — Consistency
I — Isolation
D — Durability

The goal is not memorization.

We will ask:

What failure does each property protect against?

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.9.1	Atomicity			Not Started			
5.9.2	Consistency			Not Started			
5.9.3	Isolation			Not Started			
5.9.4	Durability			Not Started			
5.9.5	ACID Tradeoffs			Not Started			
5.9.6	ACID in Real Systems			Not Started			
5.10 Concurrency

Now we introduce the core problem:

What happens when two requests access the same data simultaneously?

Example:

Account balance = ₹1000

Request A → withdraw ₹700
Request B → withdraw ₹700

If both requests read the balance before either writes the result, what happens?

This leads to race conditions.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.10.1	Concurrent Transactions			Not Started			
5.10.2	Race Conditions			Not Started			
5.10.3	Lost Updates			Not Started			
5.10.4	Dirty Reads			Not Started			
5.10.5	Non-Repeatable Reads			Not Started			
5.10.6	Phantom Reads			Not Started			
5.10.7	Write Conflicts			Not Started			
5.11 Transaction Isolation

Different isolation levels provide different guarantees.

We will understand the tradeoff between concurrency and correctness.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.11.1	Why Isolation Exists			Not Started			
5.11.2	Read Uncommitted			Not Started			
5.11.3	Read Committed			Not Started			
5.11.4	Repeatable Read			Not Started			
5.11.5	Serializable			Not Started			
5.11.6	Snapshot Isolation			Not Started			
5.11.7	Isolation vs Performance			Not Started			
5.11.8	Database-Specific Behavior			Not Started			
5.12 Locking

Locks are one mechanism databases use to coordinate concurrent operations.

Transaction A
     │
     │ acquire lock
     ▼
   Row X
     ▲
     │ waiting
     │
Transaction B
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.12.1	Why Locks Exist			Not Started			
5.12.2	Shared Locks			Not Started			
5.12.3	Exclusive Locks			Not Started			
5.12.4	Row-Level Locks			Not Started			
5.12.5	Table-Level Locks			Not Started			
5.12.6	Lock Contention			Not Started			
5.12.7	Deadlocks			Not Started			
5.12.8	Deadlock Detection			Not Started			
5.13 Optimistic Concurrency

Instead of preventing conflicts beforehand, optimistic concurrency detects conflicts when updating.

Example:

Document
version = 7

Client reads:

version = 7

Another client updates it:

version = 8

First client attempts:

UPDATE ...
WHERE id = 123
AND version = 7

No row is updated.

A conflict occurred.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.13.1	What Is Optimistic Concurrency?			Not Started			
5.13.2	Version Columns			Not Started			
5.13.3	Compare-and-Swap Pattern			Not Started			
5.13.4	Conflict Detection			Not Started			
5.13.5	API Implementation			Not Started			
5.13.6	HTTP Representation of Conflicts			Not Started			
5.14 Pessimistic Concurrency

Instead of detecting conflicts later, we explicitly lock the data.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.14.1	What Is Pessimistic Concurrency?			Not Started			
5.14.2	Row Locking			Not Started			
5.14.3	SELECT FOR UPDATE			Not Started			
5.14.4	Lock Duration			Not Started			
5.14.5	Lock Contention			Not Started			
5.14.6	Choosing Optimistic vs Pessimistic			Not Started			
5.15 Indexes

Indexes can dramatically improve query performance.

But indexes are not free.

Query
  ↓
Index
  ↓
Rows

We will understand:

lookup speed
storage cost
write cost
index selectivity
composite indexes
query patterns
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.15.1	Why Indexes Exist			Not Started			
5.15.2	Full Table Scan			Not Started			
5.15.3	Index Lookup			Not Started			
5.15.4	B-Tree Indexes			Not Started			
5.15.5	Composite Indexes			Not Started			
5.15.6	Index Selectivity			Not Started			
5.15.7	Unique Indexes			Not Started			
5.15.8	Index Write Cost			Not Started			
5.15.9	Over-Indexing			Not Started			
5.16 Query Planning

Writing SQL is only part of the story.

We need to understand how the database decides to execute it.

SQL Query
    ↓
Parser
    ↓
Planner / Optimizer
    ↓
Execution Plan
    ↓
Execution
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.16.1	Query Planner			Not Started			
5.16.2	Execution Plans			Not Started			
5.16.3	EXPLAIN			Not Started			
5.16.4	EXPLAIN ANALYZE			Not Started			
5.16.5	Sequential Scans			Not Started			
5.16.6	Index Scans			Not Started			
5.16.7	Join Strategies			Not Started			
5.16.8	Query Optimization			Not Started			
5.17 Connection Pools

API servers frequently handle many concurrent requests.

We cannot create a new database connection for every request indefinitely.

API Requests
 ├──────┐
 ├──────┤
 ├──────┤
 └──────┘
        ↓
 Connection Pool
 ├── Connection
 ├── Connection
 ├── Connection
 └── Connection
        ↓
    Database
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.17.1	Database Connections			Not Started			
5.17.2	Why Connections Are Expensive			Not Started			
5.17.3	Connection Pools			Not Started			
5.17.4	Pool Size			Not Started			
5.17.5	Connection Checkout			Not Started			
5.17.6	Connection Return			Not Started			
5.17.7	Pool Exhaustion			Not Started			
5.17.8	API Concurrency vs DB Capacity			Not Started			
5.18 Migrations

Schemas evolve.

We need to change databases without destroying existing data.

Schema v1
   ↓
Migration
   ↓
Schema v2
   ↓
Migration
   ↓
Schema v3
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.18.1	Why Migrations Exist			Not Started			
5.18.2	Schema Versioning			Not Started			
5.18.3	Alembic			Not Started			
5.18.4	Creating Migrations			Not Started			
5.18.5	Applying Migrations			Not Started			
5.18.6	Reverting Migrations			Not Started			
5.18.7	Data Migrations			Not Started			
5.18.8	Safe Schema Changes			Not Started			
5.18.9	Zero-Downtime Migration Concepts			Not Started			
5.19 ORM Fundamentals

An ORM provides an abstraction between application code and relational data.

Python Objects
      ↓
ORM
      ↓
SQL
      ↓
Database

We will understand what the ORM does and what it hides.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.19.1	What Is an ORM?			Not Started			
5.19.2	Object-Relational Mapping			Not Started			
5.19.3	Models			Not Started			
5.19.4	Relationships			Not Started			
5.19.5	ORM Queries			Not Started			
5.19.6	ORM Transactions			Not Started			
5.19.7	ORM Identity Map			Not Started			
5.19.8	Lazy Loading			Not Started			
5.19.9	Eager Loading			Not Started			
5.20 SQL vs ORM

We will deliberately use both.

The question is not:

“Which one is better?”

Instead:

Which abstraction is appropriate for this problem?

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.20.1	When ORM Helps			Not Started			
5.20.2	When Raw SQL Helps			Not Started			
5.20.3	Complex Queries			Not Started			
5.20.4	Performance-Critical Queries			Not Started			
5.20.5	ORM Abstraction Leaks			Not Started			
5.20.6	Mixing ORM and SQL			Not Started			
5.21 The N+1 Query Problem

One of the most common API/database performance problems.

Example:

GET /users

Query users
   ↓
100 users

Then:

Query projects for user 1
Query projects for user 2
Query projects for user 3
...
Query projects for user 100

Instead of:

1 query
+
100 queries
=
101 queries

we should reason about how the data can be retrieved efficiently.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.21.1	What Is N+1?			Not Started			
5.21.2	Why ORMs Produce N+1			Not Started			
5.21.3	Detecting N+1			Not Started			
5.21.4	Eager Loading			Not Started			
5.21.5	Join Strategies			Not Started			
5.21.6	Query Counting			Not Started			
5.22 Pagination

Large datasets cannot simply be returned in one response.

We will understand:

Offset Pagination

and:

Cursor Pagination
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.22.1	Why Pagination Exists			Not Started			
5.22.2	LIMIT/OFFSET			Not Started			
5.22.3	Offset Pagination Problems			Not Started			
5.22.4	Cursor Pagination			Not Started			
5.22.5	Stable Ordering			Not Started			
5.22.6	Pagination Under Concurrent Writes			Not Started			
5.23 API + Database Transactions

Now we connect API behavior with database correctness.

Example:

POST /payments
        ↓
Validate request
        ↓
Begin transaction
        ↓
Create payment
        ↓
Update account
        ↓
Commit
        ↓
Return response

We will ask:

Where should the transaction begin and end?

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.23.1	API Transaction Boundaries			Not Started			
5.23.2	Transaction Per Request			Not Started			
5.23.3	Transaction Scope			Not Started			
5.23.4	Commit Timing			Not Started			
5.23.5	Rollback on Failure			Not Started			
5.23.6	External Calls Inside Transactions			Not Started			
5.23.7	Long-Running Transactions			Not Started			
5.24 External Systems and Database Consistency

Consider:

API
 ↓
Database
 ↓
Payment Provider

What if:

Database update succeeds
Payment provider fails

Or:

Payment succeeds
Database update fails

There is no simple database transaction spanning arbitrary external systems.

This prepares us for distributed systems.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.24.1	Database + External Service			Not Started			
5.24.2	Partial Failure			Not Started			
5.24.3	Transaction Boundaries			Not Started			
5.24.4	Compensation			Not Started			
5.24.5	Outbox Pattern Introduction			Not Started			
5.24.6	Eventual Consistency Introduction			Not Started			
5.25 Database Performance

Performance is not simply:

“Add an index.”

We will understand the complete path.

Client
  ↓
API
  ↓
Application
  ↓
Connection Pool
  ↓
Database
  ↓
Query Planner
  ↓
Storage
  ↓
Response
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.25.1	Query Latency			Not Started			
5.25.2	Throughput			Not Started			
5.25.3	Slow Queries			Not Started			
5.25.4	Query Plans			Not Started			
5.25.5	Index Optimization			Not Started			
5.25.6	Connection Pool Bottlenecks			Not Started			
5.25.7	Database CPU			Not Started			
5.25.8	Database I/O			Not Started			
5.25.9	Performance Measurement			Not Started			
5.26 Database Testing

We need to test actual database behavior, not just mock everything.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
5.26.1	Unit vs Database Tests			Not Started			
5.26.2	Integration Tests			Not Started			
5.26.3	Test Database			Not Started			
5.26.4	Transaction Isolation in Tests			Not Started			
5.26.5	Fixture Management			Not Started			
5.26.6	Migration Testing			Not Started			
5.26.7	Constraint Testing			Not Started			
5.26.8	Concurrency Testing			Not Started			
5.27 Failure Scenarios

We will deliberately break the system.

Examples:

Duplicate request
Client
  ↓
POST
  ↓
Database
  ↓
Timeout

Client retries.

What happens?

Concurrent update
Client A ──┐
           ├── Same row
Client B ──┘

What happens?

Database unavailable
API
 ↓
Database
 X

What does the API return?

Connection pool exhausted
100 requests
     ↓
10 DB connections

What happens to the remaining requests?

Topics
Seq.	Scenario	Start Date	Finish Date	Status	Notes	Practical Work
5.27.1	Duplicate Insert			Not Started		
5.27.2	Concurrent Update			Not Started		
5.27.3	Database Timeout			Not Started		
5.27.4	Database Unavailable			Not Started		
5.27.5	Connection Pool Exhaustion			Not Started		
5.27.6	Deadlock			Not Started		
5.27.7	Transaction Rollback			Not Started		
5.27.8	Partial External Failure			Not Started		
5.28 Database Design Exercises

Before implementing a schema, you will receive requirements and design it yourself.

Example:

A SaaS platform has:

Users
Organizations
Projects
Documents
Document versions
Processing jobs

A user can belong to multiple organizations.

A project belongs to one organization.

A document belongs to one project.

A document can have many versions.

A document version can have multiple processing jobs.

You will determine:

tables
primary keys
foreign keys
relationships
constraints
indexes
transaction boundaries
concurrency requirements
5.29 Capstone Project
Production-Structured Document API

We will build a database-backed API around:

Organization
    ↓
Project
    ↓
Document
    ↓
Document Version
    ↓
Processing Job

The system should support:

Organizations
Create
Retrieve
Update
List
Projects
Create
Retrieve
Update
Delete
List
Documents
Create
Retrieve
Update
Delete
List
Versions
Create
Retrieve
List
Processing Jobs
Create
Retrieve
Update Status
List
5.30 Capstone Requirements

The system must include:

relational schema
primary keys
foreign keys
database constraints
indexes
migrations
transactions
connection pooling
pagination
filtering
sorting
SQL queries
ORM usage
transaction management
optimistic concurrency
database error handling
API error handling
integration tests
concurrency tests
query-performance investigation
5.31 Capstone Architecture

The application should eventually resemble:

                    Client
                      │
                      ▼
                 FastAPI API
                      │
              ┌───────┴────────┐
              │                │
           Router          Validation
              │                │
              └───────┬────────┘
                      ▼
                Application
                  Service
                      │
                      ▼
                 Repository
                      │
                      ▼
                Connection Pool
                      │
                      ▼
                  PostgreSQL

But architecture is not assumed.

We will derive it from the requirements.

Phase 5 Engineering Questions

Throughout this phase, we will repeatedly ask questions such as:

What happens if two requests update the same row?

Where should the transaction begin?

Where should it end?

Should this operation use optimistic or pessimistic concurrency?

Should this constraint exist in the application, database, or both?

Why is this query slow?

Why did the ORM generate these SQL queries?

Why are there 101 database queries?

What happens when the connection pool is exhausted?

What happens if the database crashes immediately after COMMIT?

What happens if an external API succeeds but our database transaction fails?

Can this operation safely be retried?

These questions are more important than memorizing SQL syntax.

Phase 5 Milestone

By the end of Phase 5, you should be able to:

design a relational schema from requirements
write non-trivial SQL
understand primary and foreign keys
use database constraints correctly
explain transactions
explain ACID
reason about isolation levels
identify race conditions
understand locks
detect deadlocks
implement optimistic concurrency
implement pessimistic concurrency
design useful indexes
inspect query plans
manage connection pools
create and manage migrations
understand ORM behavior
identify N+1 queries
design pagination
define API/database transaction boundaries
test database behavior
reason about database failure

Most importantly:

You should be able to look at an API operation that modifies persistent state and reason about whether it is actually correct under concurrency and failure.

Phase 5 → Phase 6

At the end of this phase, we know how to build an API that interacts correctly with a database.

But real systems don't only fail because of incorrect database operations.

They fail because:

Network calls hang
Services become unavailable
Requests are duplicated
Dependencies become slow
Queues grow
Workers crash
Retries amplify outages

That takes us into the next major area:

Phase 6 — Reliability Engineering

We will study:

Timeouts
Retries
Backoff
Jitter
Idempotency
Circuit Breakers
Rate Limiting
Bulkheads
Queues
Backpressure
Failure Detection
Graceful Degradation

The central question becomes:

How do we make an API behave correctly when the systems it depends on are slow, failing, overloaded, or partially unavailable?
```

# Phase 6 — Reliability Engineering

> A production API is not defined by what happens when everything works.
>
> It is defined by what happens when things **fail**.

At this stage, we already understand:

```text
Computer
   ↓
Operating System
   ↓
Network
   ↓
HTTP
   ↓
API
   ↓
API Design
   ↓
Implementation
   ↓
Database
Now we introduce the reality of production systems:

Networks fail.
Servers crash.
Databases become slow.
Dependencies time out.
Requests are duplicated.
Queues grow.
Workers die.
Clients retry.
Services overload each other.

The goal of this phase is to learn how to design APIs that remain correct, predictable, and recoverable under failure.

Phase 6 Overview
Area	Focus
Failure	Understanding how distributed systems fail
Timeouts	Bounding how long operations may wait
Retries	Recovering from transient failures
Backoff	Avoiding immediate repeated failures
Jitter	Preventing synchronized retries
Idempotency	Making repeated operations safe
Error Handling	Designing meaningful failure behavior
Circuit Breakers	Preventing cascading failures
Bulkheads	Isolating failures
Rate Limiting	Controlling request volume
Backpressure	Preventing overload
Queues	Decoupling producers and consumers
Async Processing	Moving long-running work out of requests
Graceful Degradation	Continuing with reduced functionality
Failure Detection	Health and dependency monitoring
Resilience	Designing for partial failure
Testing	Deliberately testing failure
Production	Building a reliable API under load
6.1 What Does Reliability Mean?

We will begin by defining reliability precisely.

A system can:

return correct responses
remain available
recover from failures
avoid corrupting state
behave predictably under load
preserve important operations
fail safely

Reliability is therefore more than:

“The server doesn't crash.”

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.1.1	What Is Reliability?			Not Started			
6.1.2	Correctness vs Availability			Not Started			
6.1.3	Reliability vs Performance			Not Started			
6.1.4	Reliability vs Scalability			Not Started			
6.1.5	Failure vs Fault			Not Started			
6.1.6	Resilience			Not Started			
6.1.7	Graceful Failure			Not Started			
6.2 Failure in Distributed Systems

The first major mental shift:

A dependency failing is normal.

Consider:

Client
   ↓
API
   ↓
Database

The database might:

- be unavailable
- respond slowly
- reject connections
- return errors
- become overloaded

Or:

API
 ↓
Payment Provider
 X
Network failure

The API may not know whether the payment succeeded.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.2.1	Partial Failure			Not Started			
6.2.2	Dependency Failure			Not Started			
6.2.3	Network Failure			Not Started			
6.2.4	Process Failure			Not Started			
6.2.5	Hardware Failure			Not Started			
6.2.6	Unknown Outcome			Not Started			
6.2.7	Failure Propagation			Not Started			
6.3 Timeouts

One of the most important reliability mechanisms.

Consider:

API
 │
 │ request
 ▼
Dependency
 │
 │ ...
 │
 │ ...
 │
 └── never responds

Without a timeout:

request
   ↓
waiting
   ↓
waiting
   ↓
waiting
   ↓
waiting

Eventually enough requests can accumulate to exhaust resources.

A timeout establishes a boundary:

Request
   │
   ├───────────────┐
   │               │
   │           timeout
   │               │
   ▼               ▼
Success          Failure
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.3.1	Why Timeouts Exist			Not Started			
6.3.2	Connection Timeout			Not Started			
6.3.3	Read Timeout			Not Started			
6.3.4	Write Timeout			Not Started			
6.3.5	Request Timeout			Not Started			
6.3.6	Database Timeout			Not Started			
6.3.7	External API Timeout			Not Started			
6.3.8	Timeout Budgets			Not Started			
6.3.9	Timeout Propagation			Not Started			
6.4 Why Timeout Values Matter

A timeout is not simply:

timeout = 30

We need to ask:

Why 30 seconds?

Consider:

Client
   ↓
API
   ↓
Service A
   ↓
Service B
   ↓
Database

Each dependency consumes part of the overall latency budget.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.4.1	Latency Budgets			Not Started			
6.4.2	Deadline Propagation			Not Started			
6.4.3	Nested Timeouts			Not Started			
6.4.4	Timeout Budget Allocation			Not Started			
6.4.5	Cancellation			Not Started			
6.5 Retries

Transient failures sometimes succeed when attempted again.

Example:

Request
   ↓
Service
   X
Temporary failure

Retry:

Request
   ↓
Service
   ↓
Success

But retries are dangerous.

If 1,000 clients all retry simultaneously:

1000 requests
     ↓
Failure
     ↓
1000 retries
     ↓
Service becomes more overloaded
     ↓
Failure
     ↓
1000 more retries

This can create a retry storm.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.5.1	Why Retries Exist			Not Started			
6.5.2	Transient Failures			Not Started			
6.5.3	Retryable Errors			Not Started			
6.5.4	Non-Retryable Errors			Not Started			
6.5.5	Maximum Retry Attempts			Not Started			
6.5.6	Retry Budgets			Not Started			
6.5.7	Retry Storms			Not Started			
6.6 Exponential Backoff

Instead of:

retry
retry
retry
retry

we can progressively increase the delay:

Attempt 1
   ↓
wait
   ↓
Attempt 2
   ↓
wait longer
   ↓
Attempt 3
   ↓
wait even longer

Conceptually:

delay = base × 2^attempt

with an appropriate maximum.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.6.1	Why Backoff Exists			Not Started			
6.6.2	Linear Backoff			Not Started			
6.6.3	Exponential Backoff			Not Started			
6.6.4	Maximum Backoff			Not Started			
6.6.5	Retry Timing			Not Started			
6.7 Jitter

Even exponential backoff can produce synchronized retries.

Imagine:

Client A → retry at 4s
Client B → retry at 4s
Client C → retry at 4s
Client D → retry at 4s

Jitter introduces randomness:

Client A → 3.7s
Client B → 4.2s
Client C → 3.4s
Client D → 4.8s

This spreads load over time.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.7.1	Why Jitter Exists			Not Started			
6.7.2	Full Jitter			Not Started			
6.7.3	Equal Jitter			Not Started			
6.7.4	Decorrelated Jitter			Not Started			
6.7.5	Retry Distribution			Not Started			
6.8 Idempotency

This is one of the most important concepts for reliable APIs.

Suppose:

POST /payments

The server processes the payment.

But the response is lost:

Client
  │
  │ POST payment
  ▼
Server
  │
  │ payment succeeds
  ▼
Payment Provider
  │
  │ success
  ▼
Server
  X
Network failure

The client doesn't know whether the payment succeeded.

It retries.

Without idempotency:

Payment 1
Payment 2

With an idempotency key:

POST /payments
Idempotency-Key: abc123

the server can recognize the duplicate operation.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.8.1	What Is Idempotency?			Not Started			
6.8.2	Mathematical Idempotency			Not Started			
6.8.3	API Idempotency			Not Started			
6.8.4	Idempotency Keys			Not Started			
6.8.5	Idempotency Storage			Not Started			
6.8.6	Duplicate Requests			Not Started			
6.8.7	Idempotency Expiration			Not Started			
6.8.8	Idempotency and Transactions			Not Started			
6.9 Safe vs Unsafe Retries

Not every request should automatically be retried.

We will reason about:

GET
POST
PUT
PATCH
DELETE

and distinguish:

safe operations
idempotent operations
non-idempotent operations
retryable failures
non-retryable failures
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.9.1	Safe HTTP Methods			Not Started			
6.9.2	Idempotent HTTP Methods			Not Started			
6.9.3	Retrying GET			Not Started			
6.9.4	Retrying POST			Not Started			
6.9.5	Retrying PUT			Not Started			
6.9.6	Retrying DELETE			Not Started			
6.9.7	Retry Decision Matrix			Not Started			
6.10 Error Handling

An API must communicate failure clearly.

We will distinguish:

Client Error
Server Error
Dependency Error
Timeout
Rate Limit
Validation Failure
Authentication Failure
Authorization Failure
Conflict
Unknown Failure
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.10.1	Error Categories			Not Started			
6.10.2	HTTP Error Responses			Not Started			
6.10.3	Machine-Readable Errors			Not Started			
6.10.4	Retryable vs Non-Retryable Errors			Not Started			
6.10.5	Error Propagation			Not Started			
6.10.6	Dependency Error Mapping			Not Started			
6.10.7	Internal vs External Error Messages			Not Started			
6.11 Circuit Breakers

Suppose:

API
 ↓
Dependency
 X

and the dependency keeps failing.

Continuing to send requests may waste resources.

A circuit breaker can transition through states:

        ┌─────────────┐
        │   CLOSED    │
        └──────┬──────┘
               │ failures
               ▼
        ┌─────────────┐
        │    OPEN     │
        └──────┬──────┘
               │ wait
               ▼
        ┌─────────────┐
        │ HALF-OPEN   │
        └──────┬──────┘
               │
       success │ failure
          ↓       ↓
       CLOSED    OPEN
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.11.1	Why Circuit Breakers Exist			Not Started			
6.11.2	Closed State			Not Started			
6.11.3	Open State			Not Started			
6.11.4	Half-Open State			Not Started			
6.11.5	Failure Thresholds			Not Started			
6.11.6	Recovery Detection			Not Started			
6.11.7	Circuit Breaker Tradeoffs			Not Started			
6.12 Bulkheads

One failing dependency should not necessarily consume all resources.

Consider:

API
 ├── Payments
 ├── Search
 ├── Analytics
 └── Notifications

If Analytics becomes slow:

Analytics
   ↓
Consumes all workers
   ↓
Payments also fail

Bulkheads isolate resources.

Payments Pool
Search Pool
Analytics Pool
Notifications Pool
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.12.1	What Is Bulkheading?			Not Started			
6.12.2	Resource Isolation			Not Started			
6.12.3	Connection Pool Isolation			Not Started			
6.12.4	Worker Pool Isolation			Not Started			
6.12.5	Dependency Isolation			Not Started			
6.13 Rate Limiting

An API cannot accept unlimited traffic.

We need mechanisms to control request volume.

Clients
 ├── Request
 ├── Request
 ├── Request
 ├── Request
 └── Request
        ↓
   Rate Limiter
        ↓
   API Server
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.13.1	Why Rate Limiting Exists			Not Started			
6.13.2	Requests per Second			Not Started			
6.13.3	Fixed Window			Not Started			
6.13.4	Sliding Window			Not Started			
6.13.5	Token Bucket			Not Started			
6.13.6	Leaky Bucket			Not Started			
6.13.7	Per-User Limits			Not Started			
6.13.8	Per-IP Limits			Not Started			
6.13.9	Distributed Rate Limiting			Not Started			
6.13.10	HTTP 429			Not Started			
6.14 Backpressure

Suppose producers are faster than consumers.

Producer
   │
   │ 1000 jobs/sec
   ▼
Queue
   │
   │ 100 jobs/sec
   ▼
Worker

The queue grows indefinitely.

Backpressure answers:

What should happen when downstream capacity is exhausted?

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.14.1	What Is Backpressure?			Not Started			
6.14.2	Producer vs Consumer Rate			Not Started			
6.14.3	Queue Growth			Not Started			
6.14.4	Bounded Queues			Not Started			
6.14.5	Load Shedding			Not Started			
6.14.6	Admission Control			Not Started			
6.15 Queues

Queues allow systems to decouple work.

Client
   ↓
API
   ↓
Queue
   ↓
Worker
   ↓
Database / External Service

Instead of making the client wait for the entire operation:

Request
   ↓
Create Job
   ↓
202 Accepted

The work can happen asynchronously.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.15.1	Why Queues Exist			Not Started			
6.15.2	Producer			Not Started			
6.15.3	Consumer			Not Started			
6.15.4	Queue			Not Started			
6.15.5	Message			Not Started			
6.15.6	Queue Depth			Not Started			
6.15.7	Consumer Throughput			Not Started			
6.15.8	Dead-Letter Queues			Not Started			
6.16 Asynchronous Processing

Long-running operations should not necessarily remain inside an HTTP request.

Example:

POST /documents/process
        ↓
Validate
        ↓
Create Job
        ↓
Enqueue Job
        ↓
202 Accepted

Then:

Worker
   ↓
Process Document
   ↓
Update Job

Client can query:

GET /jobs/{job_id}
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.16.1	Synchronous vs Asynchronous Work			Not Started			
6.16.2	Long-Running Operations			Not Started			
6.16.3	Background Jobs			Not Started			
6.16.4	Job State			Not Started			
6.16.5	202 Accepted			Not Started			
6.16.6	Job Polling			Not Started			
6.16.7	Job Cancellation			Not Started			
6.16.8	Job Retry			Not Started			
6.17 Message Delivery Semantics

Distributed systems must deal with message delivery uncertainty.

We will study:

At-most-once
At-least-once
Effectively-once

The key question:

What happens if the worker crashes after processing the message but before acknowledging it?

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.17.1	Message Delivery			Not Started			
6.17.2	At-Most-Once			Not Started			
6.17.3	At-Least-Once			Not Started			
6.17.4	Effectively-Once Processing			Not Started			
6.17.5	Acknowledgements			Not Started			
6.17.6	Duplicate Messages			Not Started			
6.17.7	Deduplication			Not Started			
6.18 Graceful Degradation

Not every dependency is equally important.

Suppose:

API
 ├── Database       ← critical
 ├── Payments       ← critical
 ├── Recommendations← optional
 └── Analytics      ← optional

If Recommendations fails, perhaps the API can still operate.

Full functionality
       ↓
Dependency failure
       ↓
Reduced functionality
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.18.1	What Is Graceful Degradation?			Not Started			
6.18.2	Critical vs Optional Dependencies			Not Started			
6.18.3	Fallbacks			Not Started			
6.18.4	Default Responses			Not Started			
6.18.5	Feature Degradation			Not Started			
6.18.6	Fail-Open vs Fail-Closed			Not Started			
6.19 Health Checks

Production systems need to expose their state.

We will distinguish:

Liveness
Readiness
Health
Dependency Health

For example:

GET /health/live
GET /health/ready

A process can be alive but unable to serve traffic.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.19.1	Why Health Checks Exist			Not Started			
6.19.2	Liveness			Not Started			
6.19.3	Readiness			Not Started			
6.19.4	Dependency Health			Not Started			
6.19.5	Health Check Failure			Not Started			
6.19.6	Health Check Pitfalls			Not Started			
6.20 Load Shedding

Sometimes the system simply cannot serve everyone.

Instead of allowing everything to fail slowly:

10000 requests
      ↓
System capacity = 1000
      ↓
Everything becomes slow
      ↓
System collapses

we may deliberately reject work:

10000 requests
      ↓
Admission control
      ↓
1000 accepted
9000 rejected quickly

This can preserve system stability.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.20.1	What Is Load Shedding?			Not Started			
6.20.2	Admission Control			Not Started			
6.20.3	Priority Requests			Not Started			
6.20.4	Protecting Critical Traffic			Not Started			
6.20.5	Fail-Fast Behavior			Not Started			
6.21 Cascading Failures

One of the most important reliability concepts.

Consider:

Service A
   ↓
Service B
   ↓
Service C

If C becomes slow:

C slows down
   ↓
B requests accumulate
   ↓
B resources become exhausted
   ↓
A requests accumulate
   ↓
A becomes overloaded

One failure becomes a system-wide failure.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
6.21.1	Cascading Failure			Not Started			
6.21.2	Resource Exhaustion			Not Started			
6.21.3	Queue Amplification			Not Started			
6.21.4	Retry Amplification			Not Started			
6.21.5	Dependency Cascades			Not Started			
6.21.6	Preventing Cascades			Not Started			
6.22 Reliability Patterns

We will combine the mechanisms we've learned.

Timeout
   +
Retry
   +
Backoff
   +
Jitter
   +
Circuit Breaker
   +
Rate Limiting
   +
Bulkhead
   +
Backpressure
   +
Idempotency

The important question is:

When should each mechanism be used?

Topics
Seq.	Pattern	Start Date	Finish Date	Status	Notes	Practical Work
6.22.1	Timeout Pattern			Not Started		
6.22.2	Retry Pattern			Not Started		
6.22.3	Circuit Breaker Pattern			Not Started		
6.22.4	Bulkhead Pattern			Not Started		
6.22.5	Rate Limiting Pattern			Not Started		
6.22.6	Backpressure Pattern			Not Started		
6.22.7	Load Shedding Pattern			Not Started		
6.22.8	Idempotency Pattern			Not Started		
6.22.9	Graceful Degradation Pattern			Not Started		
6.23 Retry + Idempotency

These concepts must be understood together.

Consider:

Client
  │
  │ POST
  ▼
API
  │
  │ process
  ▼
Database
  │
  │ success
  ▼
API
  X
response lost

Client retries.

We need to reason about:

Retry
   +
Idempotency
   +
Database Transaction
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Practical Work
6.23.1	Retry + Idempotency			Not Started		
6.23.2	Duplicate Side Effects			Not Started		
6.23.3	Idempotency Record			Not Started		
6.23.4	Atomic Idempotency Handling			Not Started		
6.23.5	Retry After Timeout			Not Started		
6.24 Reliability and APIs

Now we apply the concepts directly to HTTP APIs.

We will design APIs that correctly handle:

Timeout
Retry
Duplicate Request
Conflict
Overload
Dependency Failure
Partial Failure
Unknown Outcome
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Practical Work
6.24.1	Reliable HTTP Requests			Not Started		
6.24.2	Retryable HTTP Responses			Not Started		
6.24.3	429 Rate Limiting			Not Started		
6.24.4	408 Timeout			Not Started		
6.24.5	409 Conflict			Not Started		
6.24.6	503 Service Unavailable			Not Started		
6.24.7	Retry-After			Not Started		
6.24.8	Idempotency Headers			Not Started		
6.25 Reliability Testing

We won't simply hope the system behaves correctly.

We will deliberately create failures.

Dependency
   ↓
Inject Failure
   ↓
Observe System
   ↓
Verify Behavior
Topics
Seq.	Test	Start Date	Finish Date	Status	Notes	Practical Work
6.25.1	Timeout Testing			Not Started		
6.25.2	Retry Testing			Not Started		
6.25.3	Duplicate Request Testing			Not Started		
6.25.4	Rate Limit Testing			Not Started		
6.25.5	Queue Overload Testing			Not Started		
6.25.6	Dependency Failure Testing			Not Started		
6.25.7	Database Failure Testing			Not Started		
6.25.8	Worker Failure Testing			Not Started		
6.25.9	Recovery Testing			Not Started		
6.26 Failure Injection

We will intentionally introduce:

Slow dependency
Failed dependency
Dropped response
Dropped connection
Database timeout
Worker crash
Queue overload
Duplicate request
Network interruption

The objective is to observe:

Does the system fail safely?

6.27 Reliability Capstone
Reliable Document Processing API

We will extend the database-backed API from Phase 5.

The system will support:

Client
   ↓
API
   ↓
Job Creation
   ↓
Queue
   ↓
Worker
   ↓
Document Processing
   ↓
Database

The processing operation may involve an external service.

Therefore:

API
 ↓
External Service

must handle:

timeouts
retries
backoff
jitter
idempotency
dependency failures
6.28 Capstone Requirements

The system should implement:

Request Timeout

External operations must have bounded execution time.

Retry

Transient failures may be retried.

Exponential Backoff

Retries should not happen immediately.

Jitter

Retries should be distributed.

Idempotency

Duplicate job submissions should not create duplicate work.

Queue

Long-running processing should happen asynchronously.

Rate Limiting

Clients should have bounded request rates.

Backpressure

The system should behave predictably when workers cannot keep up.

Dead-Letter Queue

Jobs that repeatedly fail should be isolated.

Graceful Degradation

Optional functionality should fail without taking down the entire API.

Health Checks

The system should expose meaningful readiness/liveness information.

6.29 Capstone Architecture

Eventually:

                           Clients
                              │
                              ▼
                       ┌─────────────┐
                       │    API      │
                       └──────┬──────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
               Rate Limit           Validation
                    │                   │
                    └─────────┬─────────┘
                              │
                              ▼
                       ┌─────────────┐
                       │ Application │
                       └──────┬──────┘
                              │
                  ┌───────────┴───────────┐
                  │                       │
                  ▼                       ▼
              PostgreSQL              Queue
                                          │
                                          ▼
                                       Workers
                                          │
                              ┌───────────┴───────────┐
                              ▼                       ▼
                       External API              Database
                              │
                       Timeout + Retry
                       Backoff + Jitter
                       Circuit Breaker

The architecture itself is not the lesson.

The lesson is:

Which reliability mechanism belongs where, and why?

6.30 Reliability Design Exercises

Before implementing anything, we will reason through scenarios.

Scenario 1 — Payment
POST /payments

The payment provider succeeds, but our response is lost.

Questions:

Should we retry?
How do we prevent double charging?
Where does the idempotency key live?
What happens if our database is unavailable?
Scenario 2 — AI Generation
POST /generations

The model provider takes 90 seconds.

Questions:

Should the HTTP request remain open?
Should we create a job?
How do we retry?
What happens if the provider succeeds but our worker crashes?
Scenario 3 — Dependency Overload
API
 ↓
LLM Provider

The provider becomes slow.

Questions:

What timeout should we use?
Should we retry?
How much?
Should we open a circuit?
Should requests be queued?
When should we reject traffic?
Scenario 4 — Queue Growth
Producer = 10,000 jobs/sec
Worker = 1,000 jobs/sec

Questions:

How quickly does the queue grow?
What happens when storage fills?
Should the API accept more jobs?
Should we shed load?
Which requests should receive priority?
6.31 Production Failure Scenarios

We will investigate realistic incidents.

Incident	What We Learn
Database becomes slow	Timeouts and resource exhaustion
External API becomes unavailable	Retries and circuit breakers
Clients retry aggressively	Retry storms
Worker crashes	Message delivery semantics
Duplicate payment request	Idempotency
Queue grows indefinitely	Backpressure
API receives sudden traffic spike	Rate limiting and load shedding
Optional dependency fails	Graceful degradation
One service exhausts connections	Bulkheads
Dependency recovers	Circuit breaker recovery
Phase 6 Engineering Questions

Throughout this phase, repeatedly ask:

What happens if this dependency never responds?

Should this operation be retried?

What happens if the retry also fails?

Could the retry duplicate a side effect?

How do we know whether the original operation succeeded?

What prevents retries from making the outage worse?

What happens when downstream capacity is exhausted?

Should we queue this work or reject it?

What functionality can safely be degraded?

What happens when 10,000 clients do this simultaneously?

How does the system recover after the dependency comes back?

These questions are the foundation of reliability engineering.

Phase 6 Milestone

By the end of Phase 6, you should be able to:

explain partial failure
design meaningful timeout boundaries
distinguish timeout types
design retry policies
identify retryable failures
implement exponential backoff
understand jitter
explain retry storms
design idempotent APIs
handle unknown operation outcomes
design machine-readable errors
understand circuit breakers
understand bulkheads
implement rate limiting
understand backpressure
design asynchronous processing
understand queue semantics
reason about at-most-once and at-least-once delivery
design dead-letter handling
implement graceful degradation
design health checks
understand cascading failures
perform failure injection
test recovery behavior

Most importantly:

You should be able to design an API that behaves correctly when dependencies are slow, unavailable, duplicated, overloaded, or partially successful.

Phase 6 → Phase 7

At this point we can build an API that:

understands HTTP
        ↓
has a good contract
        ↓
uses a database correctly
        ↓
handles concurrency
        ↓
handles failures

But a reliable API still needs to survive growth.

Eventually:

10 users
   ↓
1,000 users
   ↓
100,000 users
   ↓
1,000,000 users

The architecture begins to change.

We need to understand:

Horizontal Scaling
Load Balancing
Reverse Proxies
Caching
Redis
Queues
Workers
Stateless Services
Connection Pooling
Replication
Partitioning
Sharding
Backpressure
Autoscaling

That takes us into:

Phase 7 — Scalability

The central question becomes:

How do we make an API handle dramatically more traffic without simply making one machine bigger?
```
# Phase 7 — Scalability

> A reliable API can survive failure.
>
> A scalable API can survive **growth**.

At this stage, we understand:

```text
Computer
   ↓
Operating System
   ↓
Networking
   ↓
HTTP
   ↓
APIs
   ↓
API Design
   ↓
Implementation
   ↓
Databases
   ↓
Reliability
Now we ask a different question:

What happens when the system has to serve 10×, 100×, or 10,000× more traffic?

We will learn how to reason about scalability rather than simply adding more servers.

Phase 7 Overview
Area	Focus
Scalability	What it actually means for a system to scale
Capacity	Understanding system limits
Load	Requests, users, data, and work
Vertical Scaling	Making individual machines larger
Horizontal Scaling	Adding more machines
Statelessness	Designing services that can scale out
Load Balancing	Distributing traffic
Reverse Proxies	Controlling and routing traffic
Connection Pooling	Managing expensive connections
Caching	Avoiding unnecessary work
Redis	Distributed caching and coordination
Queues	Decoupling workloads
Workers	Scaling asynchronous processing
Backpressure	Controlling overload
Rate Limiting	Protecting capacity
Replication	Increasing availability and read capacity
Partitioning	Splitting data
Sharding	Distributing data across machines
Autoscaling	Dynamically adjusting capacity
Bottlenecks	Finding what actually limits the system
Capacity Planning	Predicting required resources
Architecture	Designing scalable systems
7.1 What Does Scalability Mean?

Scalability is not simply:

“The application is fast.”

A system can be fast at 100 requests/sec and completely fail at 10,000 requests/sec.

We will distinguish:

performance
scalability
throughput
latency
capacity
utilization
efficiency
availability
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
7.1.1	What Is Scalability?			Not Started			
7.1.2	Scalability vs Performance			Not Started			
7.1.3	Throughput			Not Started			
7.1.4	Latency			Not Started			
7.1.5	Capacity			Not Started			
7.1.6	Utilization			Not Started			
7.1.7	Efficiency			Not Started			
7.2 Measuring Load

Before scaling a system, we need to know what load actually means.

For an API:

Requests / second

is only one dimension.

We may also have:

Concurrent requests
Request size
Response size
Database queries
CPU work
Memory usage
Network traffic
Queue depth
Storage I/O
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
7.2.1	Requests per Second			Not Started			
7.2.2	Concurrent Requests			Not Started			
7.2.3	Request Size			Not Started			
7.2.4	Response Size			Not Started			
7.2.5	CPU Load			Not Started			
7.2.6	Memory Load			Not Started			
7.2.7	Network Load			Not Started			
7.2.8	Database Load			Not Started			
7.2.9	Queue Load			Not Started			
7.3 Vertical Scaling

The simplest scaling strategy:

Small Server
     ↓
Bigger Server

For example:

2 CPU
4 GB RAM
     ↓
16 CPU
64 GB RAM

Vertical scaling is simple, but it has limits.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
7.3.1	What Is Vertical Scaling?			Not Started			
7.3.2	CPU Scaling			Not Started			
7.3.3	Memory Scaling			Not Started			
7.3.4	Storage Scaling			Not Started			
7.3.5	Network Scaling			Not Started			
7.3.6	Limits of Vertical Scaling			Not Started			
7.4 Horizontal Scaling

Instead of making one machine bigger:

Server

we add more machines:

Server 1
Server 2
Server 3
Server 4

Traffic can then be distributed across them.

                 ┌── Server 1
                 │
Client → LB ─────┼── Server 2
                 │
                 ├── Server 3
                 │
                 └── Server 4
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
7.4.1	What Is Horizontal Scaling?			Not Started			
7.4.2	Scale-Out			Not Started			
7.4.3	Scale-In			Not Started			
7.4.4	Stateless Services			Not Started			
7.4.5	Shared State			Not Started			
7.4.6	Horizontal Scaling Limits			Not Started			
7.5 Stateless API Servers

Horizontal scaling becomes much easier when API servers do not depend on local memory for important state.

Bad:

Client
  ↓
Server A
  ↓
Session stored in RAM

Next request:

Client
  ↓
Server B
  X
Session not found

Instead:

                 ┌── Server A ──┐
Client → LB ─────┼── Server B ──┼── Shared State
                 └── Server C ──┘
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
7.5.1	What Is Statelessness?			Not Started			
7.5.2	Local Memory State			Not Started			
7.5.3	Shared State			Not Started			
7.5.4	Sessions and Scaling			Not Started			
7.5.5	Sticky Sessions			Not Started			
7.5.6	Stateless Authentication			Not Started			
7.5.7	Distributed Session Storage			Not Started			
7.6 Load Balancing

A load balancer distributes incoming traffic.

                    ┌── API 1
                    │
Client → Load Balancer ── API 2
                    │
                    └── API 3

We will study how it decides where requests go.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
7.6.1	Why Load Balancers Exist			Not Started			
7.6.2	Layer 4 Load Balancing			Not Started			
7.6.3	Layer 7 Load Balancing			Not Started			
7.6.4	Round Robin			Not Started			
7.6.5	Weighted Routing			Not Started			
7.6.6	Least Connections			Not Started			
7.6.7	Consistent Hashing			Not Started			
7.6.8	Health-Based Routing			Not Started			
7.6.9	Load Balancer Failure			Not Started			
7.7 Reverse Proxies

We will understand the role of a reverse proxy:

Internet
   ↓
Reverse Proxy
   ↓
API Servers

It can provide:

routing
TLS termination
connection management
buffering
compression
caching
access control
load balancing
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
7.7.1	What Is a Reverse Proxy?			Not Started			
7.7.2	Forward vs Reverse Proxy			Not Started			
7.7.3	TLS Termination			Not Started			
7.7.4	Request Routing			Not Started			
7.7.5	Proxy Buffering			Not Started			
7.7.6	Proxy Timeouts			Not Started			
7.8 Connection Pooling

Connections are resources.

For example:

API
 ↓
Database

Opening a new database connection for every request can become expensive.

Instead:

API
 ↓
Connection Pool
 ├── Connection
 ├── Connection
 ├── Connection
 └── Connection
       ↓
   Database
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Resources	Practical Work
7.8.1	Why Connections Are Expensive			Not Started			
7.8.2	Connection Pools			Not Started			
7.8.3	Pool Size			Not Started			
7.8.4	Pool Exhaustion			Not Started			
7.8.5	Connection Lifetime			Not Started			
7.8.6	API-to-Database Scaling			Not Started			
7.9 The Database Scaling Problem

Suppose:

100 API servers
      ↓
1 Database

Adding API servers doesn't necessarily make the system faster.

The database can become the bottleneck.

API 1 ──┐
API 2 ──┤
API 3 ──┤
API 4 ──┼──→ Database
...     │
API 100 ┘

We need to understand:

Scaling one layer can overload another layer.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Practical Work
7.9.1	Database Bottlenecks			Not Started		
7.9.2	Connection Limits			Not Started		
7.9.3	Query Throughput			Not Started		
7.9.4	CPU Bottlenecks			Not Started		
7.9.5	Disk I/O Bottlenecks			Not Started		
7.9.6	Lock Contention			Not Started		
7.10 Caching

The fastest database query is often:

The query you don't execute.

Instead of:

Client
 ↓
API
 ↓
Database
 ↓
Response

we can use:

Client
 ↓
API
 ↓
Cache
 ↓
Response

If the value isn't cached:

Cache Miss
   ↓
Database
   ↓
Cache
   ↓
Response
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Practical Work
7.10.1	What Is Caching?			Not Started		
7.10.2	Cache Hit			Not Started		
7.10.3	Cache Miss			Not Started		
7.10.4	Cache Invalidation			Not Started		
7.10.5	TTL			Not Started		
7.10.6	Cache Eviction			Not Started		
7.10.7	Cache Consistency			Not Started		
7.10.8	Cache Stampede			Not Started		
7.10.9	Cache-Aside			Not Started		
7.11 Redis

We will use Redis as a practical tool for understanding distributed caching and coordination.

Potential uses:

Cache
Sessions
Rate Limits
Distributed Locks
Queues
Counters
Temporary State

We will focus on understanding the underlying problem rather than memorizing Redis commands.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Practical Work
7.11.1	Redis Mental Model			Not Started		
7.11.2	Key-Value Storage			Not Started		
7.11.3	TTLs			Not Started		
7.11.4	Atomic Operations			Not Started		
7.11.5	Counters			Not Started		
7.11.6	Redis as Cache			Not Started		
7.11.7	Redis as Rate Limiter			Not Started		
7.11.8	Redis Failure			Not Started		
7.12 Cache Invalidation

Caching introduces a fundamental problem:

Database
   │
   │ updated
   ▼
Cache
   │
   │ stale
   ▼
Client

We will examine:

TTL-based invalidation
explicit invalidation
write-through
write-back
cache-aside
stale data
consistency tradeoffs
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Practical Work
7.12.1	Why Cache Invalidation Is Hard			Not Started		
7.12.2	TTL-Based Invalidation			Not Started		
7.12.3	Explicit Invalidation			Not Started		
7.12.4	Write-Through Cache			Not Started		
7.12.5	Write-Back Cache			Not Started		
7.12.6	Cache-Aside			Not Started		
7.12.7	Stale Data			Not Started		
7.13 Cache Stampede

Suppose a popular cache entry expires:

Cache
   X
Expired

Thousands of requests simultaneously hit the database:

10000 requests
      ↓
10000 database queries
      ↓
Database overloaded

We will study ways to prevent this.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.13.1	Cache Stampede			Not Started	
7.13.2	Request Coalescing			Not Started	
7.13.3	Locking			Not Started	
7.13.4	Early Refresh			Not Started	
7.13.5	Jittered TTLs			Not Started	
7.14 Queues and Workers

Queues allow us to scale work independently.

                ┌── Worker 1
                │
API → Queue ────┼── Worker 2
                │
                ├── Worker 3
                │
                └── Worker 4

If workload increases:

4 workers
   ↓
20 workers
   ↓
100 workers

The worker layer can scale independently from the API layer.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.14.1	Why Queues Help Scaling			Not Started	
7.14.2	Worker Pools			Not Started	
7.14.3	Worker Concurrency			Not Started	
7.14.4	Queue Depth			Not Started	
7.14.5	Consumer Scaling			Not Started	
7.14.6	Worker Autoscaling			Not Started	
7.14.7	Poison Messages			Not Started	
7.15 Backpressure and Capacity

Scaling workers indefinitely is not always correct.

If the downstream system supports:

1000 operations/sec

but workers produce:

10000 operations/sec

we simply move the bottleneck.

We will reason about:

Producer capacity
        ↓
Queue capacity
        ↓
Worker capacity
        ↓
Database capacity
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.15.1	Capacity Mismatch			Not Started	
7.15.2	Queue Growth			Not Started	
7.15.3	Worker Scaling			Not Started	
7.15.4	Downstream Capacity			Not Started	
7.15.5	Backpressure			Not Started	
7.15.6	Load Shedding			Not Started	
7.16 Read Replication

A database may become read-heavy.

Instead of:

API
 ↓
Primary

we can have:

             ┌── Replica 1
             │
API → Router ┼── Replica 2
             │
             └── Replica 3

Writes → Primary

We will study the tradeoffs.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.16.1	Why Replication Exists			Not Started	
7.16.2	Primary / Replica			Not Started	
7.16.3	Read Replicas			Not Started	
7.16.4	Replication Lag			Not Started	
7.16.5	Read-After-Write			Not Started	
7.16.6	Replica Failure			Not Started	
7.17 Database Partitioning

Large datasets can become difficult to manage.

Instead of:

One huge table

we may divide data into partitions.

For example:

orders_2024
orders_2025
orders_2026

Partitioning is about dividing data logically or physically.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.17.1	Why Partition Data?			Not Started	
7.17.2	Range Partitioning			Not Started	
7.17.3	List Partitioning			Not Started	
7.17.4	Hash Partitioning			Not Started	
7.17.5	Partition Pruning			Not Started	
7.17.6	Partition Management			Not Started	
7.18 Sharding

Eventually one database machine may no longer be enough.

We may distribute data across multiple database nodes.

                 ┌── Shard 1
                 │
Application ─────┼── Shard 2
                 │
                 └── Shard 3

Now we face much harder engineering problems.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.18.1	What Is Sharding?			Not Started	
7.18.2	Shard Keys			Not Started	
7.18.3	Hash Sharding			Not Started	
7.18.4	Range Sharding			Not Started	
7.18.5	Hot Shards			Not Started	
7.18.6	Rebalancing			Not Started	
7.18.7	Cross-Shard Queries			Not Started	
7.18.8	Cross-Shard Transactions			Not Started	
7.19 Consistent Hashing

Distributed systems sometimes need to map keys to nodes.

A naive approach:

node = hash(key) % N

has a major problem when N changes.

Consistent hashing helps reduce the amount of data that must move when nodes are added or removed.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.19.1	Hashing			Not Started	
7.19.2	Hash Ring			Not Started	
7.19.3	Node Addition			Not Started	
7.19.4	Node Removal			Not Started	
7.19.5	Virtual Nodes			Not Started	
7.19.6	Consistent Hashing Tradeoffs			Not Started	
7.20 Bottleneck Analysis

One of the most important skills in scalability engineering:

Find the bottleneck before scaling anything.

Consider:

Client
   ↓
Load Balancer
   ↓
API
   ↓
Redis
   ↓
Database
   ↓
External API

Which one limits throughput?

We will learn how to determine that.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.20.1	What Is a Bottleneck?			Not Started	
7.20.2	CPU Bottleneck			Not Started	
7.20.3	Memory Bottleneck			Not Started	
7.20.4	Network Bottleneck			Not Started	
7.20.5	Database Bottleneck			Not Started	
7.20.6	Lock Bottleneck			Not Started	
7.20.7	Queue Bottleneck			Not Started	
7.20.8	External Dependency Bottleneck			Not Started	
7.21 Little's Law

We will introduce the relationship:

L = λW

Where:

L = average number of items in the system
λ = arrival rate
W = average time in the system

This gives us a powerful way to reason about:

concurrency
throughput
latency
queues
worker capacity
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.21.1	Little's Law			Not Started	
7.21.2	Throughput and Latency			Not Started	
7.21.3	Concurrency			Not Started	
7.21.4	Queueing Examples			Not Started	
7.21.5	Capacity Estimation			Not Started	
7.22 Capacity Planning

We will learn to estimate:

How many requests?
How many servers?
How much CPU?
How much memory?
How many database connections?
How many workers?
How much storage?
How much network bandwidth?

Example:

Expected traffic = 10,000 req/sec

One API instance = 500 req/sec

Required instances ≈ 20

But real engineering requires headroom.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.22.1	Capacity Estimation			Not Started	
7.22.2	Traffic Estimation			Not Started	
7.22.3	CPU Estimation			Not Started	
7.22.4	Memory Estimation			Not Started	
7.22.5	Database Capacity			Not Started	
7.22.6	Worker Capacity			Not Started	
7.22.7	Capacity Headroom			Not Started	
7.22.8	Growth Planning			Not Started	
7.23 Autoscaling

Instead of manually changing the number of instances:

5 servers
   ↓
10 servers
   ↓
20 servers

the system can adjust capacity automatically.

We will study different scaling signals:

CPU
Memory
Request rate
Latency
Queue depth
Custom metrics
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.23.1	What Is Autoscaling?			Not Started	
7.23.2	Scale-Out Triggers			Not Started	
7.23.3	Scale-In Triggers			Not Started	
7.23.4	CPU-Based Scaling			Not Started	
7.23.5	Queue-Based Scaling			Not Started	
7.23.6	Latency-Based Scaling			Not Started	
7.23.7	Scaling Delays			Not Started	
7.23.8	Autoscaling Instability			Not Started	
7.24 Cold Starts

Some environments create new instances only when demand increases.

That introduces startup latency:

Traffic spike
    ↓
Need new instance
    ↓
Start process
    ↓
Load application
    ↓
Ready

We will study the tradeoffs between:

always-on capacity
dynamic capacity
startup latency
warm instances
cold instances
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.24.1	What Is a Cold Start?			Not Started	
7.24.2	Startup Latency			Not Started	
7.24.3	Warm Instances			Not Started	
7.24.4	Capacity vs Cost			Not Started	
7.25 Scaling AI APIs

AI APIs introduce unusual scaling problems.

A traditional API may have:

Request
   ↓
Database
   ↓
Response

An AI API may have:

Request
   ↓
Prompt Construction
   ↓
LLM Provider
   ↓
Streaming
   ↓
Persistence

The model call may be:

slow
expensive
rate-limited
variable in latency
limited by token throughput
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
7.25.1	AI API Throughput			Not Started	
7.25.2	Token Throughput			Not Started	
7.25.3	Provider Rate Limits			Not Started	
7.25.4	Concurrent Generations			Not Started	
7.25.5	Streaming Connections			Not Started	
7.25.6	Queue-Based Inference			Not Started	
7.25.7	Model Routing			Not Started	
7.25.8	Cost-Based Scaling			Not Started	
7.26 Multi-Layer Scaling

A production system may look like:

                         Clients
                            │
                            ▼
                       CDN / Edge
                            │
                            ▼
                     Load Balancer
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
          API Server                  API Server
              │                           │
              └─────────────┬─────────────┘
                            │
                 ┌──────────┼──────────┐
                 ▼          ▼          ▼
              Redis      Database     Queue
                           │            │
                           │            ▼
                           │         Workers
                           │            │
                           │            ▼
                           │       External APIs
                           │
                           ▼
                         Storage

We will learn to identify the capacity limits of every layer.

7.27 Scaling Tradeoffs

Scaling introduces tradeoffs.

More servers may mean:

Higher capacity
+
Higher cost
+
More coordination
+
More network traffic
+
More operational complexity

Caching may mean:

Lower database load
+
Lower latency
-
Potentially stale data
-
Invalidation complexity

Replication may mean:

Higher read capacity
+
Higher availability
-
Replication lag
-
Operational complexity

We will explicitly analyze these tradeoffs.

7.28 Scalability Design Exercises
Scenario 1 — Growing API

Current system:

1 API
1 PostgreSQL

Traffic:

100 req/sec

Expected traffic:

10,000 req/sec

Questions:

What do we scale first?
Is the API stateless?
Do we need a load balancer?
What happens to the database?
Where could caching help?
Scenario 2 — Read-Heavy API
95% reads
5% writes

Questions:

Should we cache?
Should we add read replicas?
What consistency guarantees are required?
How do we handle stale data?
Scenario 3 — Heavy Background Processing
API
 ↓
Queue
 ↓
Workers

Traffic suddenly increases 20×.

Questions:

Should API servers scale?
Should workers scale?
How do we detect worker capacity?
What happens to queue depth?
When should we reject work?
Scenario 4 — Multi-Tenant API
Tenant A → 10 req/sec
Tenant B → 20 req/sec
Tenant C → 50,000 req/sec

Questions:

Can one tenant consume all capacity?
Should rate limits be per tenant?
Should resources be isolated?
Should large tenants receive dedicated infrastructure?
7.29 Scalability Capstone
High-Traffic Document API

We will evolve the reliable document-processing API.

Starting architecture:

Client
   ↓
API
   ↓
PostgreSQL

Eventually:

                         Clients
                            │
                            ▼
                       Load Balancer
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
              API 1                  API 2
                 │                     │
                 └──────────┬──────────┘
                            │
                   ┌────────┴────────┐
                   ▼                 ▼
                 Redis             Queue
                   │                 │
                   │            ┌────┴────┐
                   │            ▼         ▼
                   │         Worker 1  Worker 2
                   │            │         │
                   └────────────┴────┬────┘
                                     │
                                     ▼
                                PostgreSQL
                                     │
                              Read Replicas
7.30 Capstone Requirements

The system should support:

Horizontal API Scaling

Multiple API instances should serve traffic.

Load Balancing

Requests should be distributed across healthy instances.

Statelessness

Important application state should not depend on one API process.

Redis Caching

Frequently accessed data should avoid unnecessary database queries.

Connection Pooling

Database connections should be reused and bounded.

Asynchronous Workers

Expensive document processing should happen outside the request path.

Queue Scaling

Worker count should be independently scalable.

Rate Limiting

Traffic should be controlled per appropriate client boundary.

Backpressure

The system should respond predictably when downstream capacity is exhausted.

Database Scaling

We should understand when and why to introduce:

Read replicas
Partitioning
Sharding

rather than adding them blindly.

Autoscaling

API and worker capacity should be capable of scaling based on meaningful signals.

7.31 Scalability Testing

We will test the system under increasing load.

100 req/sec
     ↓
500 req/sec
     ↓
1,000 req/sec
     ↓
5,000 req/sec
     ↓
10,000 req/sec

We will observe:

Latency
Throughput
CPU
Memory
Database connections
Database CPU
Cache hit rate
Queue depth
Worker utilization
Error rate
Testing Types
Test	Purpose
Load Test	Expected production traffic
Stress Test	Find system limits
Spike Test	Sudden traffic increase
Soak Test	Long-duration stability
Capacity Test	Determine maximum sustainable load
Failure + Load Test	Observe failure under traffic
7.32 Scaling Metrics

We will learn to track:

Requests/sec
Concurrent requests
p50 latency
p95 latency
p99 latency
Error rate
CPU utilization
Memory utilization
Database connections
Cache hit rate
Queue depth
Worker utilization
Throughput
Saturation

The important question is not:

“Is CPU at 80%?”

It is:

“What resource is limiting useful throughput?”

Phase 7 Engineering Questions

Throughout this phase, repeatedly ask:

What is the current bottleneck?

Can we remove the work instead of scaling it?

Can we cache it?

Can we process it asynchronously?

Can we scale this component independently?

Does adding API servers actually help?

What happens to the database when we add 100 API servers?

Where is state stored?

What happens when a server disappears?

What happens when traffic suddenly increases 20×?

What happens when one tenant consumes most of the capacity?

What happens when the queue grows faster than workers can consume it?

What is the cost of this scaling strategy?

Phase 7 Milestone

By the end of Phase 7, you should be able to:

explain scalability
distinguish scalability from performance
measure system load
understand vertical scaling
understand horizontal scaling
design stateless API services
understand load balancing
understand reverse proxies
design connection pools
identify database bottlenecks
understand caching
use Redis appropriately
reason about cache invalidation
prevent cache stampedes
scale asynchronous workers
understand queue capacity
reason about backpressure
understand read replicas
understand replication lag
understand partitioning
understand sharding
understand consistent hashing
perform capacity estimation
identify bottlenecks
understand Little's Law
reason about autoscaling
design scalable AI APIs
perform load and stress testing
analyze scalability tradeoffs

Most importantly:

You should be able to look at a growing API and determine what actually needs to scale, why it needs to scale, and what new problems that scaling introduces.

Phase 7 → Phase 8

At this point we have:

API
 ↓
Good Contract
 ↓
Database
 ↓
Reliability
 ↓
Scalability

But scaling a system introduces a deeper problem:

One machine
    ↓
Many machines
    ↓
Many processes
    ↓
Many services
    ↓
Network communication
    ↓
Partial failure
    ↓
Distributed state

We now enter the world of:

Distributed Systems

This takes us into:

Phase 8 — Distributed Systems

The central question becomes:

What changes when your system is no longer one program running on one machine, but many independent programs communicating over an unreliable network?
```

# Phase 8 — Distributed Systems

> A distributed system is not simply a collection of servers.
>
> It is a system where **multiple independent components must coordinate over a network**, while any of them can fail independently.

By this point, we understand:

```text
Computer
   ↓
Operating System
   ↓
Networking
   ↓
HTTP
   ↓
APIs
   ↓
API Design
   ↓
Implementation
   ↓
Databases
   ↓
Reliability
   ↓
Scalability
Now we cross an important boundary.

A single-process application is relatively easy to reason about:

Process
   ↓
Memory
   ↓
Database

A distributed system looks more like:

             ┌── Service A
             │
Client ──────┼── Service B
             │
             ├── Database
             │
             ├── Cache
             │
             └── Queue

Now:

messages can be delayed
messages can be duplicated
messages can be lost
machines can crash
networks can partition
clocks can disagree
data can temporarily disagree
requests can succeed while responses are lost

This phase is about learning how to reason about those failures.

Phase 8 Overview
Area	Focus
Distributed Systems	What makes a system distributed
Partial Failure	Why failures are fundamentally different
Networks	Unreliable communication
Time	Clocks and ordering
Consistency	What different nodes see
Availability	Serving requests during failures
CAP	Tradeoffs during network partitions
Replication	Maintaining multiple copies
Consensus	Getting nodes to agree
Messaging	Reliable communication between services
Delivery Semantics	At-most-once, at-least-once, effectively-once
Ordering	Understanding event order
Deduplication	Handling repeated messages
Idempotency	Safe retries
Distributed Transactions	Coordinating multiple resources
Locks	Coordination across processes
Leader Election	Choosing one coordinator
Event-Driven Systems	Communicating through events
Distributed Workflows	Coordinating long-running operations
Failure Handling	Designing for partial failure
Distributed Observability	Understanding multi-service systems
8.1 What Is a Distributed System?

We begin with the fundamentals.

Compare:

Single Process

Program
 ├── Function A
 ├── Function B
 └── Function C

with:

Distributed System

Machine A              Machine B
┌───────────┐          ┌───────────┐
│ Service A │ ───────→ │ Service B │
└───────────┘          └───────────┘

The second system introduces network failure.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Practical Work
8.1.1	What Is a Distributed System?			Not Started		
8.1.2	Distributed vs Local Systems			Not Started		
8.1.3	Independent Processes			Not Started		
8.1.4	Network Communication			Not Started		
8.1.5	Shared vs Distributed State			Not Started		
8.1.6	Why Distribution Is Hard			Not Started		
8.2 The Fundamental Problem — Partial Failure

In a single process:

Process crashes
    ↓
Everything stops

In a distributed system:

Service A ───── Service B
    │               │
    │               X
    │          Service B crashes
    │
    ▼
Still running

Service A doesn't automatically know whether:

B crashed
the network failed
B is slow
the response was lost
B processed the request but the response disappeared

This is one of the most important concepts in distributed systems.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Practical Work
8.2.1	What Is Partial Failure?			Not Started		
8.2.2	Process Failure			Not Started		
8.2.3	Network Failure			Not Started		
8.2.4	Slow Dependencies			Not Started		
8.2.5	Lost Responses			Not Started		
8.2.6	Failure Detection			Not Started		
8.3 The Network Is Not a Function Call

A local function call:

result = calculate()

has relatively predictable semantics.

A network call:

result = remote_service.calculate()

has fundamentally different failure modes.

The request could:

Client
  │
  │ request
  ▼
Server
  │
  │ processes request
  ▼
Response
  X
Network failure

The server may have successfully completed the operation even though the client never received the response.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.3.1	Local Function Calls vs RPC			Not Started	
8.3.2	Network Latency			Not Started	
8.3.3	Packet Loss			Not Started	
8.3.4	Retransmission			Not Started	
8.3.5	Lost Requests			Not Started	
8.3.6	Lost Responses			Not Started	
8.3.7	Duplicate Requests			Not Started	
8.4 Time and Clocks

Distributed machines have separate clocks.

Machine A
10:00:00.001

Machine B
10:00:00.100

These clocks may differ.

This creates problems when we try to answer:

Which event happened first?

We will study:

physical clocks
clock drift
clock skew
synchronization
monotonic clocks
logical clocks
event ordering
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.4.1	Physical Clocks			Not Started	
8.4.2	Clock Skew			Not Started	
8.4.3	Clock Drift			Not Started	
8.4.4	Monotonic Clocks			Not Started	
8.4.5	Time Synchronization			Not Started	
8.4.6	Why Wall-Clock Time Is Dangerous			Not Started	
8.5 Ordering Events

Suppose:

Service A:
Event 1
Event 2

and:

Service B:
Event 3
Event 4

What is the global order?

There may not be one obvious answer.

We will distinguish:

Local ordering
Causal ordering
Global ordering
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.5.1	Event Ordering			Not Started	
8.5.2	Causality			Not Started	
8.5.3	Happened-Before Relation			Not Started	
8.5.4	Logical Clocks			Not Started	
8.5.5	Lamport Clocks			Not Started	
8.5.6	Vector Clocks			Not Started	
8.6 Replication

Replication means maintaining multiple copies of data.

             ┌── Replica A
             │
Database ────┼── Replica B
             │
             └── Replica C

Why?

availability
fault tolerance
read scaling
geographic distribution

But replication introduces consistency problems.

Topics
Seq.	Topic	Start Date	Finish Date	Practical Work
8.6.1	Why Replicate Data?			
8.6.2	Primary-Replica Replication			
8.6.3	Multi-Primary Replication			
8.6.4	Synchronous Replication			
8.6.5	Asynchronous Replication			
8.6.6	Replication Lag			
8.6.7	Replica Failure			
8.6.8	Replication Tradeoffs			
8.7 Consistency

Suppose:

Client A
   │
   ▼
Replica A
   │
   │ writes X = 10
   ▼

Meanwhile:

Client B
   │
   ▼
Replica B
   │
   │ reads X
   ▼
   X = 5

Both replicas temporarily disagree.

We need to define what consistency actually means.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.7.1	What Is Consistency?			Not Started	
8.7.2	Strong Consistency			Not Started	
8.7.3	Eventual Consistency			Not Started	
8.7.4	Read-Your-Writes			Not Started	
8.7.5	Monotonic Reads			Not Started	
8.7.6	Causal Consistency			Not Started	
8.7.7	Consistency Tradeoffs			Not Started	
8.8 Availability

Availability asks:

Can the system continue serving requests?

Consider:

Replica A
    X

Replica B
    ✓

Can the system still respond?

Availability is not simply:

HTTP 200 = available

We will reason about:

service availability
dependency availability
degraded operation
failover
recovery
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.8.1	What Is Availability?			Not Started	
8.8.2	Availability vs Reliability			Not Started	
8.8.3	Failover			Not Started	
8.8.4	Degraded Service			Not Started	
8.8.5	Recovery			Not Started	
8.9 CAP Theorem

We will carefully study CAP rather than reducing it to:

“Pick two of three.”

The important question is what happens when a network partition occurs.

        Network Partition
               X
        ┌──────┴──────┐
        │             │
     Node A          Node B

During a partition, the system must make fundamental tradeoffs between consistency and availability.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.9.1	CAP Theorem			Not Started	
8.9.2	Consistency in CAP			Not Started	
8.9.3	Availability in CAP			Not Started	
8.9.4	Partition Tolerance			Not Started	
8.9.5	Network Partitions			Not Started	
8.9.6	CAP Misconceptions			Not Started	
8.9.7	CAP Design Examples			Not Started	
8.10 Quorums

With replicated data:

Replica 1
Replica 2
Replica 3

we can sometimes use quorum-based reads and writes.

For example:

N = number of replicas
W = write quorum
R = read quorum

We will understand why quorum intersections matter.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.10.1	What Is a Quorum?			Not Started	
8.10.2	Read Quorum			Not Started	
8.10.3	Write Quorum			Not Started	
8.10.4	Quorum Intersection			Not Started	
8.10.5	Quorum Failure			Not Started	
8.11 Message Delivery Semantics

Distributed systems often communicate through messages.

But what does it mean to "deliver" a message?

We will distinguish:

At-most-once
At-least-once
Effectively-once
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.11.1	Message Delivery			Not Started	
8.11.2	At-Most-Once Delivery			Not Started	
8.11.3	At-Least-Once Delivery			Not Started	
8.11.4	Exactly-Once Claims			Not Started	
8.11.5	Effectively-Once Processing			Not Started	
8.11.6	Delivery Tradeoffs			Not Started	
8.12 Duplicate Messages

Suppose:

Producer
   │
   │ message
   ▼
Consumer
   │
   │ processes
   ▼
Database
   │
   X
   │ acknowledgement lost

The producer sends the message again.

Now:

Consumer
   ↓
Same message
   ↓
Again

We must design for duplication.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.12.1	Why Duplicates Happen			Not Started	
8.12.2	Message IDs			Not Started	
8.12.3	Deduplication			Not Started	
8.12.4	Idempotent Consumers			Not Started	
8.12.5	Deduplication Storage			Not Started	
8.13 Idempotency

We already encountered idempotency in reliability engineering.

Now we study it in distributed systems.

For example:

POST /payments
Idempotency-Key: abc123

The same operation may arrive multiple times.

We want:

Request 1 → charge once
Request 2 → same result
Request 3 → same result
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.13.1	Mathematical Idempotency			Not Started	
8.13.2	API Idempotency			Not Started	
8.13.3	Message Idempotency			Not Started	
8.13.4	Idempotency Keys			Not Started	
8.13.5	Idempotency Storage			Not Started	
8.13.6	Idempotency Failure Modes			Not Started	
8.14 Distributed Transactions

A local transaction:

Database
 ├── Operation A
 ├── Operation B
 └── COMMIT

is relatively straightforward.

A distributed transaction may involve:

Service A
   │
   ├── Database A
   │
   └── Service B
          │
          └── Database B

Now we need coordination across independent systems.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.14.1	Local vs Distributed Transactions			Not Started	
8.14.2	Atomicity Across Services			Not Started	
8.14.3	Two-Phase Commit			Not Started	
8.14.4	Coordinator Failure			Not Started	
8.14.5	Distributed Transaction Tradeoffs			Not Started	
8.15 Sagas

Instead of one global transaction, a workflow may consist of multiple local transactions.

Create Order
     ↓
Reserve Inventory
     ↓
Charge Payment
     ↓
Create Shipment

If something fails:

Create Order ✓
Reserve Inventory ✓
Charge Payment X

we may need compensating actions.

Cancel Inventory Reservation
       ↓
Cancel Order

This is the foundation of the Saga pattern.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.15.1	What Is a Saga?			Not Started	
8.15.2	Local Transactions			Not Started	
8.15.3	Compensation			Not Started	
8.15.4	Choreography			Not Started	
8.15.5	Orchestration			Not Started	
8.15.6	Saga Failure Modes			Not Started	
8.16 Distributed Locks

Suppose many workers try to perform the same operation:

Worker A ──┐
Worker B ──┼──→ Same Resource
Worker C ──┘

We may need coordination.

A distributed lock attempts to ensure:

Only one worker
      ↓
Critical operation

But distributed locks are much harder than local locks.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.16.1	Local Locks			Not Started	
8.16.2	Distributed Locks			Not Started	
8.16.3	Lock Ownership			Not Started	
8.16.4	Lock Expiration			Not Started	
8.16.5	Lock Holder Failure			Not Started	
8.16.6	Fencing Tokens			Not Started	
8.17 Leader Election

Some distributed systems need one node to act as coordinator.

        Cluster
   ┌──────┼──────┐
   ▼      ▼      ▼
 Node A  Node B  Node C
    ↑
  Leader

If the leader fails:

Leader
   X
   ↓
Election
   ↓
New Leader
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.17.1	Why Leaders Exist			Not Started	
8.17.2	Leader Election			Not Started	
8.17.3	Leader Failure			Not Started	
8.17.4	Split Brain			Not Started	
8.17.5	Fencing			Not Started	
8.17.6	Leader Lease			Not Started	
8.18 Consensus

One of the deepest problems in distributed systems:

How can multiple machines agree on a value despite failures?

We will introduce consensus conceptually before studying algorithms.

Node A ─┐
Node B ─┼──→ Agreement
Node C ─┘
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.18.1	What Is Consensus?			Not Started	
8.18.2	Why Consensus Is Hard			Not Started	
8.18.3	Fault Models			Not Started	
8.18.4	Consensus Requirements			Not Started	
8.18.5	Safety vs Liveness			Not Started	
8.19 Raft

We will study Raft as a practical consensus algorithm.

The goal is not memorizing implementation details.

The goal is understanding:

Leader
Followers
Candidate
Election
Log Replication
Commit
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.19.1	Raft Overview			Not Started	
8.19.2	Leader Election			Not Started	
8.19.3	Terms			Not Started	
8.19.4	Log Replication			Not Started	
8.19.5	Commit Index			Not Started	
8.19.6	Safety			Not Started	
8.19.7	Failure Recovery			Not Started	
8.20 Split Brain

Imagine:

       Network Partition
              X
      ┌───────┴───────┐
      │               │
   Leader A         Leader B

Both sides believe they are the leader.

This can produce:

conflicting writes
duplicated work
corrupted state
inconsistent decisions

We will understand how systems prevent this.

Topics
Seq.	Topic	Start Date	Finish Date	Practical Work
8.20.1	What Is Split Brain?			
8.20.2	How Split Brain Happens			
8.20.3	Quorum Protection			
8.20.4	Fencing			
8.20.5	Recovery From Split Brain			
8.21 Event-Driven Architecture

Instead of:

Service A
   ↓
HTTP
   ↓
Service B

we can communicate through events:

Service A
   ↓
Event
   ↓
Message Broker
   ↓
Service B

Potential benefits:

decoupling
asynchronous processing
independent scaling
event history
resilience

But also:

eventual consistency
debugging complexity
duplicate messages
ordering problems
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.21.1	What Is Event-Driven Architecture?			Not Started	
8.21.2	Events vs Commands			Not Started	
8.21.3	Producers			Not Started	
8.21.4	Consumers			Not Started	
8.21.5	Brokers			Not Started	
8.21.6	Event Ordering			Not Started	
8.21.7	Event Duplication			Not Started	
8.21.8	Eventual Consistency			Not Started	
8.22 Event Sourcing

Instead of storing only current state:

Account Balance = $500

we can store the sequence of events:

Account Created
Deposit $1000
Withdraw $300
Withdraw $200

and derive current state from the event history.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.22.1	What Is Event Sourcing?			Not Started	
8.22.2	Events as Source of Truth			Not Started	
8.22.3	Event Replay			Not Started	
8.22.4	Snapshots			Not Started	
8.22.5	Schema Evolution			Not Started	
8.22.6	Event Sourcing Tradeoffs			Not Started	
8.23 CQRS

Command Query Responsibility Segregation separates:

Commands
   ↓
Write Model

from:

Queries
   ↓
Read Model

Potential architecture:

              ┌── Write Model
              │
Client ───────┤
              │
              └── Read Model

We will understand when this architecture is useful and when it is unnecessary complexity.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.23.1	What Is CQRS?			Not Started	
8.23.2	Command Model			Not Started	
8.23.3	Query Model			Not Started	
8.23.4	Read Model Updates			Not Started	
8.23.5	CQRS + Event Sourcing			Not Started	
8.23.6	CQRS Tradeoffs			Not Started	
8.24 Outbox Pattern

A common distributed-system problem:

Database Transaction
        +
Publish Event

What if:

Database Commit ✓
Publish Event    X

Now the database says the operation happened, but the event was never published.

The Outbox pattern addresses this class of problem.

Transaction
   ↓
Database
 ├── Business Data
 └── Outbox Event
          ↓
      Publisher
          ↓
      Message Broker
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.24.1	Dual-Write Problem			Not Started	
8.24.2	Outbox Pattern			Not Started	
8.24.3	Outbox Publisher			Not Started	
8.24.4	Duplicate Publishing			Not Started	
8.24.5	Consumer Idempotency			Not Started	
8.25 Distributed Workflows

Some operations take minutes or hours.

For example:

Create AI Job
      ↓
Upload Documents
      ↓
Process Documents
      ↓
Generate Embeddings
      ↓
Build Index
      ↓
Run Evaluation
      ↓
Complete

We need to track state across failures.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.25.1	Long-Running Workflows			Not Started	
8.25.2	Workflow State			Not Started	
8.25.3	Retries			Not Started	
8.25.4	Compensation			Not Started	
8.25.5	Workflow Recovery			Not Started	
8.25.6	Workflow Idempotency			Not Started	
8.26 Distributed Rate Limiting

A local rate limiter:

API Server
   ↓
Counter

is insufficient when there are multiple servers.

             ┌── API 1
             │
Client ──────┼── API 2
             │
             └── API 3

The rate limit needs to be coordinated.

Possible approaches:

Redis
Distributed counters
Token bucket
Leaky bucket
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.26.1	Why Local Rate Limiting Fails			Not Started	
8.26.2	Distributed Counters			Not Started	
8.26.3	Token Bucket			Not Started	
8.26.4	Leaky Bucket			Not Started	
8.26.5	Distributed Rate Limiters			Not Started	
8.27 Distributed Caching

Caching becomes more complicated when:

API 1 ──┐
API 2 ──┼── Shared Cache
API 3 ──┘

We need to consider:

cache consistency
invalidation
concurrent updates
cache failures
stampedes
hot keys
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.27.1	Shared Distributed Cache			Not Started	
8.27.2	Cache Consistency			Not Started	
8.27.3	Hot Keys			Not Started	
8.27.4	Distributed Cache Failure			Not Started	
8.27.5	Cache Stampede Prevention			Not Started	
8.28 Failure Models

Different systems assume different kinds of failures.

We will distinguish:

Crash Failure
Omission Failure
Timing Failure
Network Partition
Byzantine Failure

This matters because the system we design depends on what failures we are trying to tolerate.

Topics
Seq.	Topic	Start Date	Finish Date	Practical Work
8.28.1	Crash Failures			
8.28.2	Omission Failures			
8.28.3	Timing Failures			
8.28.4	Network Partitions			
8.28.5	Byzantine Failures			
8.28.6	Failure Assumptions			
8.29 Safety and Liveness

Distributed algorithms often reason about two broad properties.

Safety

Something bad never happens.

Example:

Two nodes must never both become the valid leader.
Liveness

Something good eventually happens.

Example:

A healthy cluster eventually elects a leader.

A system may preserve safety by refusing to make progress.

A system may preserve liveness by taking actions that risk violating safety.

We will learn to reason about both.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.29.1	Safety			Not Started	
8.29.2	Liveness			Not Started	
8.29.3	Safety vs Liveness			Not Started	
8.29.4	Distributed Algorithm Examples			Not Started	
8.30 Distributed Observability

In a monolith:

Request
   ↓
Application
   ↓
Database

Debugging may be relatively straightforward.

In a distributed system:

Client
  ↓
API
  ↓
Service A
  ↓
Service B
  ↓
Queue
  ↓
Worker
  ↓
Database

We need to connect all those operations.

This leads directly to:

Request ID
Trace ID
Span ID
Correlation ID
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
8.30.1	Distributed Logs			Not Started	
8.30.2	Correlation IDs			Not Started	
8.30.3	Trace IDs			Not Started	
8.30.4	Spans			Not Started	
8.30.5	Distributed Tracing			Not Started	
8.30.6	Cross-Service Debugging			Not Started	
8.31 Distributed Systems Design Exercises

We will repeatedly design systems before implementing them.

Scenario 1 — Payment Processing
Client
  ↓
API
  ↓
Payment Service
  ↓
Payment Provider

Questions:

What if the provider times out?
What if payment succeeds but the response is lost?
What if the client retries?
How do we prevent duplicate charges?
Where does idempotency live?
How do we reconcile uncertain payment state?
Scenario 2 — Order Processing
Order
 ↓
Inventory
 ↓
Payment
 ↓
Shipping

Questions:

What happens if payment fails?
What if inventory reservation succeeds but payment fails?
Should we use a distributed transaction?
Would a Saga make more sense?
Where should events be emitted?
Scenario 3 — Distributed Job Processing
API
 ↓
Queue
 ↓
Worker Cluster

Questions:

What if two workers process the same job?
What if a worker crashes halfway through?
How do we retry?
How do we deduplicate?
What happens if the queue is unavailable?
Scenario 4 — Global API
              ┌── Region A
Client ───────┤
              └── Region B

Questions:

Where does data live?
How is it replicated?
What happens during a regional partition?
Do we prefer consistency or availability?
How do users find the nearest healthy region?
8.32 Distributed Systems Capstone
Multi-Service AI Processing Platform

We will design a system like:

                              Clients
                                 │
                                 ▼
                           API Gateway
                                 │
                                 ▼
                          API Service
                                 │
               ┌─────────────────┼─────────────────┐
               │                 │                 │
               ▼                 ▼                 ▼
             Redis           PostgreSQL          Queue
                                                   │
                              ┌────────────────────┼──────────────────┐
                              ▼                    ▼                  ▼
                           Worker A             Worker B           Worker C
                              │                    │                  │
                              └────────────────────┼──────────────────┘
                                                   │
                              ┌────────────────────┼──────────────────┐
                              ▼                    ▼                  ▼
                           LLM API             Vector DB          Storage

Now introduce failures:

LLM Provider     X
Redis            X
Worker           X
Database Replica X
Network          X
Queue            X

The system should continue operating where possible.

8.33 Capstone Requirements

The system should support:

Replication

Important data should have appropriate redundancy.

Idempotency

Repeated requests must not accidentally produce repeated side effects.

Message Delivery

The system must explicitly choose appropriate delivery semantics.

Deduplication

Repeated messages should be safely handled.

Distributed Rate Limiting

Limits must work across multiple API instances.

Queue Processing

Jobs should survive worker failures.

Retry Handling

Retries must not create duplicate side effects.

Distributed Locking

Where necessary, competing workers must coordinate safely.

Leader Election

Where coordination requires a single active leader, the system should handle leader failure.

Event-Driven Communication

Services should communicate asynchronously where appropriate.

Outbox Pattern

Database state and emitted events should remain consistent.

Distributed Tracing

A request should be traceable across:

API
 ↓
Service
 ↓
Queue
 ↓
Worker
 ↓
Database
 ↓
LLM
8.34 Distributed Failure Exercises

For every architecture we build, we will deliberately ask:

What if this component crashes?

What if the network drops the request?

What if the response is lost?

What if the response arrives twice?

What if the dependency is slow instead of down?

What if two nodes both believe they are the leader?

What if replicas disagree?

What if the queue contains duplicate messages?

What if the database commits but the event is not published?

What if the event is published but the consumer crashes?

What if the consumer processes the event and crashes before acknowledging it?

What if the network partitions the cluster?

These questions become our distributed-systems mental checklist.

8.35 What We Will Build

Throughout this phase, we will build progressively more realistic systems.

Project 1 — Distributed Counter

Understand:

Multiple writers
Shared state
Race conditions
Consistency
Project 2 — Reliable Job Queue

Build:

Producer
   ↓
Queue
   ↓
Workers

with:

retries
acknowledgements
duplicate handling
idempotent processing
Project 3 — Distributed Rate Limiter

Build:

API 1 ──┐
API 2 ──┼── Redis
API 3 ──┘
Project 4 — Event-Driven Order System

Build:

Order
 ↓
Event
 ↓
Inventory
 ↓
Payment
 ↓
Shipping

with failure handling.

Project 5 — Outbox-Based API

Build:

API
 ↓
Database Transaction
 ├── Business Data
 └── Outbox
        ↓
     Publisher
        ↓
     Broker
Project 6 — Raft-Inspired Cluster

Implement a simplified consensus system to understand:

leader election
terms
log replication
failure recovery
Project 7 — Distributed AI Workflow

Build:

API
 ↓
Job
 ↓
Queue
 ↓
Workers
 ↓
LLM
 ↓
Vector DB
 ↓
Persistence

with:

retries
idempotency
distributed tracing
failure recovery
asynchronous processing
8.36 Engineering Questions

Throughout Phase 8, repeatedly ask:

What happens if the network fails?

What happens if the response is lost?

What happens if the message arrives twice?

What happens if the dependency is slow?

What state exists on each machine?

Who owns that state?

How do nodes agree?

What happens during a partition?

What consistency guarantee do we actually need?

Can we tolerate stale data?

What happens if the leader crashes?

How do we know whether an operation actually happened?

What happens if the database commits but the event does not publish?

What happens if the event publishes twice?

What happens when recovery begins?

Phase 8 Milestone

By the end of Phase 8, you should be able to:

explain what makes a system distributed
understand partial failure
reason about unreliable networks
understand network partitions
understand distributed clocks
reason about event ordering
understand replication
distinguish consistency models
understand availability
explain CAP correctly
understand quorum systems
distinguish delivery semantics
design idempotent consumers
handle duplicate messages
understand distributed transactions
understand Sagas
reason about distributed locks
understand leader election
understand split brain
understand consensus conceptually
understand Raft fundamentals
design event-driven systems
understand event sourcing
understand CQRS
understand the Outbox pattern
design distributed workflows
build distributed rate limiters
reason about distributed caching
understand safety vs liveness
debug distributed systems using tracing
design systems around partial failure

Most importantly:

You should stop thinking of distributed systems as “multiple servers.”

You should start thinking:

Multiple independent components
          +
Unreliable communication
          +
Independent failure
          +
Shared business state
          +
Coordination
          +
Consistency requirements

That is where distributed-systems engineering begins.

Phase 8 → Phase 9

At this point our architecture knowledge looks like:

                API Engineering
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
     Design       Reliability    Scalability
        │             │             │
        └─────────────┼─────────────┘
                      ▼
             Distributed Systems
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
    Replication    Messaging     Consensus
        │             │             │
        └─────────────┼─────────────┘
                      ▼
             Complex Production
                 Architectures

The next major concern is:

Phase 9 — Security

We now have systems that communicate, scale, replicate, process sensitive data, and interact with external services.

The next question is:

Who is allowed to do what, how do we establish trust, and what happens when that trust is abused?
```


  # Phase 9 — Security

> Security is not a checklist of technologies.
>
> It is the engineering discipline of understanding **what is trusted, why it is trusted, what an attacker can control, and what happens when assumptions fail.**

By this point, we understand:

```text
Computer
   ↓
Operating System
   ↓
Networking
   ↓
HTTP
   ↓
APIs
   ↓
API Design
   ↓
Implementation
   ↓
Databases
   ↓
Reliability
   ↓
Scalability
   ↓
Distributed Systems
Now we ask:

How do we make these systems trustworthy when users, clients, networks, dependencies, and even our own assumptions cannot automatically be trusted?

Security will therefore be studied from first principles.

Phase 9 Overview
Area	Focus
Security Fundamentals	Threats, assets, trust boundaries
Threat Modeling	Identifying and prioritizing threats
Authentication	Proving who someone is
Authorization	Deciding what they can do
Sessions	Maintaining authenticated state
Passwords	Secure credential storage
Tokens	Representing authentication/authorization
JWT	Stateless token-based authentication
OAuth 2.0	Delegated authorization
OpenID Connect	Authentication on top of OAuth
API Keys	Machine/client authentication
Service Authentication	Service-to-service trust
RBAC	Role-based authorization
ABAC	Attribute-based authorization
Multi-Tenancy	Tenant isolation
TLS	Securing communication
Browser Security	CORS, CSRF, cookies
Injection	Preventing untrusted input from becoming code
SSRF	Preventing server-side request abuse
Request Security	Validation, limits, abuse prevention
Secrets	Managing sensitive configuration
Cryptography	Hashing, encryption, signatures
Security Operations	Logging, detection, incident response
API Security	Applying everything to real APIs
9.1 Security From First Principles

Before learning specific mechanisms, we need to understand what security is protecting.

A system may contain:

Users
Credentials
Personal Data
Financial Data
API Keys
Tokens
Database Records
Infrastructure
Business Operations

Security starts by identifying:

Asset
   ↓
Threat
   ↓
Vulnerability
   ↓
Attack
   ↓
Impact
Topics
Seq.	Topic	Start Date	Finish Date	Status	Notes	Practical Work
9.1.1	What Is Security?			Not Started		
9.1.2	Assets			Not Started		
9.1.3	Threats			Not Started		
9.1.4	Vulnerabilities			Not Started		
9.1.5	Attacks			Not Started		
9.1.6	Impact			Not Started		
9.1.7	Security Assumptions			Not Started		
9.2 The CIA Triad

A foundational security model:

        Security
       /    |    \
      /     |     \
Confidentiality Integrity Availability
Confidentiality

Only authorized parties can access information.

Integrity

Data cannot be modified improperly.

Availability

Authorized users can access the system when needed.

We will understand why these goals can sometimes conflict.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.2.1	Confidentiality			Not Started	
9.2.2	Integrity			Not Started	
9.2.3	Availability			Not Started	
9.2.4	CIA Tradeoffs			Not Started	
9.3 Trust Boundaries

One of the most important questions in security:

Where does trusted data become untrusted data?

For example:

Browser
   │
   │ untrusted input
   ▼
API
   │
   │ validated input
   ▼
Application
   │
   ▼
Database

We need to identify every trust boundary.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.3.1	What Is Trust?			Not Started	
9.3.2	Trust Boundaries			Not Started	
9.3.3	Trusted vs Untrusted Data			Not Started	
9.3.4	Trust Between Services			Not Started	
9.3.5	Zero Trust Concepts			Not Started	
9.4 Threat Modeling

Before securing a system, we need to understand how it can be attacked.

We will learn to look at an architecture like:

Client
   ↓
API Gateway
   ↓
API
   ↓
Database
   ↓
External Service

and ask:

Who can attack this?
What can they control?
What can they access?
What can they modify?
What happens if a component is compromised?
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.4.1	What Is Threat Modeling?			Not Started	
9.4.2	Attack Surface			Not Started	
9.4.3	Entry Points			Not Started	
9.4.4	Assets and Threats			Not Started	
9.4.5	STRIDE			Not Started	
9.4.6	Threat Prioritization			Not Started	
9.4.7	Threat Modeling an API			Not Started	
9.5 Authentication vs Authorization

These concepts must never be confused.

Authentication

Who are you?

Client
   ↓
Credentials
   ↓
Identity
Authorization

What are you allowed to do?

Identity
   ↓
Permissions
   ↓
Allowed Action

For example:

Alice
   ↓
Authenticated ✓
   ↓
Can read document ✓
   ↓
Can delete document ✗
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.5.1	Authentication			Not Started	
9.5.2	Authorization			Not Started	
9.5.3	Authentication vs Authorization			Not Started	
9.5.4	Identity			Not Started	
9.5.5	Permissions			Not Started	
9.5.6	Trust Decisions			Not Started	
9.6 Identity

We need to understand what an identity actually represents.

User
 ↓
Identity
 ↓
Credentials
 ↓
Authenticated Session

We will distinguish:

user identity
account
principal
credential
session
token
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.6.1	User Identity			Not Started	
9.6.2	Principal			Not Started	
9.6.3	Credentials			Not Started	
9.6.4	Identity Providers			Not Started	
9.6.5	Identity Lifecycle			Not Started	
9.7 Password Security

Passwords should never be stored as plaintext.

We will understand:

Password
   ↓
Password Hashing Function
   ↓
Stored Hash

and why ordinary encryption or fast cryptographic hashes are not sufficient for password storage.

We will study:

password hashing
salts
work factors
password verification
password reset
credential stuffing
brute-force attacks
password policies
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.7.1	Plaintext Password Problem			Not Started	
9.7.2	Hashing			Not Started	
9.7.3	Salts			Not Started	
9.7.4	Password Hashing Algorithms			Not Started	
9.7.5	Work Factors			Not Started	
9.7.6	Password Verification			Not Started	
9.7.7	Password Reset			Not Started	
9.7.8	Credential Stuffing			Not Started	
9.8 Cryptography Fundamentals

We do not need to become cryptographers, but we need to understand the primitives we rely on.

Hashing
Encryption
Digital Signatures
Key Exchange

We will distinguish them carefully.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.8.1	Cryptography Fundamentals			Not Started	
9.8.2	Hash Functions			Not Started	
9.8.3	Symmetric Encryption			Not Started	
9.8.4	Asymmetric Cryptography			Not Started	
9.8.5	Digital Signatures			Not Started	
9.8.6	Key Exchange			Not Started	
9.8.7	Public and Private Keys			Not Started	
9.8.8	Cryptographic Key Management			Not Started	
9.9 TLS

We already encountered TLS in networking and HTTP.

Now we go deeper.

Client
   │
   │ TLS Handshake
   ▼
Server
   │
   │ Encrypted Communication
   ▼

TLS provides important properties such as:

confidentiality
integrity
server authentication

We will understand what actually happens during the handshake.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.9.1	Why TLS Exists			Not Started	
9.9.2	TLS Handshake			Not Started	
9.9.3	Certificates			Not Started	
9.9.4	Certificate Authorities			Not Started	
9.9.5	Public Key Cryptography in TLS			Not Started	
9.9.6	Session Keys			Not Started	
9.9.7	Certificate Validation			Not Started	
9.9.8	TLS Failure Modes			Not Started	
9.10 Cookies and Sessions

Traditional web authentication often uses sessions.

Login
  ↓
Server creates session
  ↓
Session ID
  ↓
Cookie
  ↓
Browser

Then:

Browser
  ↓
Cookie
  ↓
Server
  ↓
Session
  ↓
User Identity

We will understand:

session identifiers
server-side sessions
cookies
Secure
HttpOnly
SameSite
expiration
session rotation
session invalidation
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.10.1	What Is a Session?			Not Started	
9.10.2	Session IDs			Not Started	
9.10.3	Cookies			Not Started	
9.10.4	Secure Cookies			Not Started	
9.10.5	HttpOnly			Not Started	
9.10.6	SameSite			Not Started	
9.10.7	Session Expiration			Not Started	
9.10.8	Session Rotation			Not Started	
9.11 Tokens

An alternative model is to represent authentication information using a token.

Client
   │
   │ Authorization: Bearer <token>
   ▼
API

We will understand:

opaque tokens
signed tokens
access tokens
refresh tokens
token lifetime
token revocation
token storage
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.11.1	What Is a Token?			Not Started	
9.11.2	Opaque Tokens			Not Started	
9.11.3	Signed Tokens			Not Started	
9.11.4	Access Tokens			Not Started	
9.11.5	Refresh Tokens			Not Started	
9.11.6	Token Expiration			Not Started	
9.11.7	Token Revocation			Not Started	
9.12 JWT

JWTs are commonly used in APIs.

Example:

Authorization: Bearer <JWT>

We will understand what JWT actually provides and, equally importantly, what it does not provide.

Conceptually:

Header
Payload
Signature

We will study:

claims
signing
verification
expiration
issuer
audience
key management
token misuse
JWT misconceptions
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.12.1	JWT Structure			Not Started	
9.12.2	Header			Not Started	
9.12.3	Payload			Not Started	
9.12.4	Claims			Not Started	
9.12.5	Signature			Not Started	
9.12.6	JWT Verification			Not Started	
9.12.7	Expiration			Not Started	
9.12.8	JWT Security Considerations			Not Started	
9.13 OAuth 2.0

OAuth addresses delegated authorization.

The key idea:

A client can obtain limited access to a resource without obtaining the user's password.

Conceptually:

User
  ↓
Authorization Server
  ↓
Access Token
  ↓
Client
  ↓
Resource Server

We will understand OAuth as a protocol framework rather than memorizing endpoints.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.13.1	Why OAuth Exists			Not Started	
9.13.2	OAuth Roles			Not Started	
9.13.3	Authorization Server			Not Started	
9.13.4	Resource Server			Not Started	
9.13.5	Client			Not Started	
9.13.6	Access Tokens			Not Started	
9.13.7	Authorization Code Flow			Not Started	
9.13.8	PKCE			Not Started	
9.13.9	Scopes			Not Started	
9.13.10	OAuth Security Considerations			Not Started	
9.14 OpenID Connect

OAuth answers:

What can this client access?

OpenID Connect adds an identity layer:

Who is the user?

Conceptually:

OAuth 2.0
    +
Identity Layer
    ↓
OpenID Connect

We will understand:

ID tokens
user identity
claims
discovery
userinfo
authentication flows
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.14.1	Why OIDC Exists			Not Started	
9.14.2	OAuth vs OIDC			Not Started	
9.14.3	ID Tokens			Not Started	
9.14.4	Claims			Not Started	
9.14.5	UserInfo			Not Started	
9.14.6	OIDC Flow			Not Started	
9.15 API Keys

API keys are often used for:

Application → API

rather than:

Human → Application

We will study:

API key generation
storage
rotation
expiration
scoping
revocation
leakage
rate limiting
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.15.1	What Is an API Key?			Not Started	
9.15.2	API Key Authentication			Not Started	
9.15.3	Key Storage			Not Started	
9.15.4	Key Rotation			Not Started	
9.15.5	Key Revocation			Not Started	
9.15.6	API Key Leakage			Not Started	
9.16 Service-to-Service Authentication

In a distributed architecture:

API Service
     ↓
Payment Service
     ↓
Notification Service
     ↓
AI Service

We cannot simply assume:

"It's inside our network, so it's trusted."

We will study:

service identities
machine credentials
mTLS
service accounts
workload identity
short-lived credentials
authorization between services
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.16.1	Service Identity			Not Started	
9.16.2	Service Accounts			Not Started	
9.16.3	Service-to-Service Authentication			Not Started	
9.16.4	mTLS			Not Started	
9.16.5	Short-Lived Credentials			Not Started	
9.16.6	Workload Identity			Not Started	
9.17 Authorization

Once we know who the caller is:

Identity
   ↓
Authorization Decision
   ↓
Allow / Deny

Authorization becomes one of the most important parts of API design.

We will study:

permissions
roles
resources
actions
ownership
policies
scopes
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.17.1	Authorization Fundamentals			Not Started	
9.17.2	Permissions			Not Started	
9.17.3	Resource Ownership			Not Started	
9.17.4	Action-Based Authorization			Not Started	
9.17.5	Policy-Based Authorization			Not Started	
9.17.6	Authorization Failures			Not Started	
9.18 RBAC

Role-Based Access Control:

User
 ↓
Role
 ↓
Permissions

For example:

Alice
 ↓
Admin
 ↓
create
read
update
delete

We will understand when RBAC works and where it becomes too coarse.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.18.1	What Is RBAC?			Not Started	
9.18.2	Roles			Not Started	
9.18.3	Permissions			Not Started	
9.18.4	Role Hierarchies			Not Started	
9.18.5	RBAC Design Problems			Not Started	
9.19 ABAC

Attribute-Based Access Control makes decisions based on attributes.

User
Resource
Action
Context
   ↓
Policy
   ↓
Allow / Deny

Example:

User.department == Document.department
AND
User.role == "manager"
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.19.1	What Is ABAC?			Not Started	
9.19.2	User Attributes			Not Started	
9.19.3	Resource Attributes			Not Started	
9.19.4	Context Attributes			Not Started	
9.19.5	Policy Evaluation			Not Started	
9.19.6	RBAC vs ABAC			Not Started	
9.20 Multi-Tenant Security

AI platforms and SaaS systems commonly have:

Tenant A
Tenant B
Tenant C

The most important requirement:

Tenant A must never access Tenant B's data.

Architecture:

             API
              │
       ┌──────┴──────┐
       ▼             ▼
   Tenant A       Tenant B
     Data           Data

We will study tenant isolation at every layer.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.20.1	What Is Multi-Tenancy?			Not Started	
9.20.2	Tenant Identity			Not Started	
9.20.3	Tenant Isolation			Not Started	
9.20.4	Database Isolation			Not Started	
9.20.5	Cache Isolation			Not Started	
9.20.6	Storage Isolation			Not Started	
9.20.7	Vector Database Isolation			Not Started	
9.20.8	Cross-Tenant Data Leakage			Not Started	
9.21 Input Validation

Every external input should be treated as untrusted.

Client Input
     ↓
Validation
     ↓
Normalization
     ↓
Business Logic

We will study:

schema validation
type validation
length limits
format validation
semantic validation
allowlists
denylists
canonicalization
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.21.1	Untrusted Input			Not Started	
9.21.2	Schema Validation			Not Started	
9.21.3	Input Constraints			Not Started	
9.21.4	Canonicalization			Not Started	
9.21.5	Validation vs Sanitization			Not Started	
9.22 Injection

Injection happens when untrusted data changes the meaning of a command or query.

Examples include:

SQL Injection
Command Injection
Template Injection
LDAP Injection

Conceptually:

Untrusted Input
      ↓
Interpreter
      ↓
Unexpected Meaning
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.22.1	Injection Fundamentals			Not Started	
9.22.2	SQL Injection			Not Started	
9.22.3	Command Injection			Not Started	
9.22.4	Template Injection			Not Started	
9.22.5	Parameterized Queries			Not Started	
9.22.6	Injection Prevention			Not Started	
9.23 SSRF

Server-Side Request Forgery occurs when an attacker can influence the server into making requests they should not control.

Attacker
   ↓
API
   ↓
Server makes request
   ↓
Internal Resource

Potential targets may include:

internal services
cloud metadata services
private network endpoints

We will understand the architectural problem and defenses.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.23.1	What Is SSRF?			Not Started	
9.23.2	Why SSRF Happens			Not Started	
9.23.3	URL Validation			Not Started	
9.23.4	Network-Level Protection			Not Started	
9.23.5	SSRF Defense in APIs			Not Started	
9.24 CORS

CORS is a browser security mechanism controlling whether browser-based JavaScript can make cross-origin requests.

We will distinguish:

Browser Security
        ≠
Server Authentication
        ≠
Authorization

This distinction is critical.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.24.1	Same-Origin Policy			Not Started	
9.24.2	What Is CORS?			Not Started	
9.24.3	Simple Requests			Not Started	
9.24.4	Preflight Requests			Not Started	
9.24.5	CORS Headers			Not Started	
9.24.6	CORS Misconfigurations			Not Started	
9.25 CSRF

Cross-Site Request Forgery is primarily relevant to browser-based authenticated sessions.

Conceptually:

Victim Browser
      │
      │ automatically sends credentials
      ▼
Target Website

We will understand:

why cookies matter
CSRF tokens
SameSite cookies
origin checking
when CSRF applies
when it does not
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.25.1	What Is CSRF?			Not Started	
9.25.2	Why Cookies Enable CSRF			Not Started	
9.25.3	CSRF Tokens			Not Started	
9.25.4	SameSite Defense			Not Started	
9.25.5	Origin Checking			Not Started	
9.25.6	CSRF vs CORS			Not Started	
9.26 XSS

Cross-Site Scripting occurs when attacker-controlled content is executed as script in another user's browser context.

Conceptually:

Attacker Input
      ↓
Application
      ↓
Browser
      ↓
Unexpected Script Execution

We will study:

reflected XSS
stored XSS
DOM-based XSS
output encoding
Content Security Policy
safe rendering
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.26.1	What Is XSS?			Not Started	
9.26.2	Reflected XSS			Not Started	
9.26.3	Stored XSS			Not Started	
9.26.4	DOM-Based XSS			Not Started	
9.26.5	Output Encoding			Not Started	
9.26.6	Content Security Policy			Not Started	
9.27 Security Headers

HTTP headers can provide important browser security controls.

We will study concepts such as:

Content-Security-Policy
Strict-Transport-Security
X-Content-Type-Options
Referrer-Policy

The goal is understanding what each mechanism protects and its limitations.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.27.1	Security Headers			Not Started	
9.27.2	HSTS			Not Started	
9.27.3	Content Security Policy			Not Started	
9.27.4	Content-Type Protection			Not Started	
9.27.5	Referrer Policy			Not Started	
9.28 Secrets Management

Secrets include:

Database Passwords
API Keys
Private Keys
Signing Keys
Cloud Credentials
LLM Provider Keys

They should not casually live in:

Source Code
Git History
Logs
Error Messages
Client Bundles

We will study:

environment configuration
secret stores
rotation
short-lived credentials
access control
secret leakage
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.28.1	What Is a Secret?			Not Started	
9.28.2	Secret Storage			Not Started	
9.28.3	Secret Rotation			Not Started	
9.28.4	Secret Injection			Not Started	
9.28.5	Secret Leakage			Not Started	
9.28.6	Short-Lived Credentials			Not Started	
9.29 API Abuse Prevention

Authentication alone does not prevent abuse.

An authenticated user can still:

Send too many requests
Upload huge files
Create expensive jobs
Consume excessive tokens
Trigger expensive database operations

We will study:

rate limiting
quotas
request size limits
concurrency limits
cost limits
abuse detection
account restrictions
Topics
Seq.	Topic	Start Date	Finish Date	Practical Work
9.29.1	API Abuse			
9.29.2	Rate Limiting			
9.29.3	Quotas			
9.29.4	Request Size Limits			
9.29.5	Concurrency Limits			
9.29.6	Cost Controls			
9.29.7	Abuse Detection			
9.30 File Upload Security

APIs frequently accept:

Images
PDFs
Documents
Videos
Archives

Uploads create a large attack surface.

We will study:

file size limits
content validation
MIME types
file names
storage isolation
malware scanning
archive attacks
signed upload URLs
download authorization
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.30.1	File Upload Threats			Not Started	
9.30.2	File Size Limits			Not Started	
9.30.3	MIME Validation			Not Started	
9.30.4	File Name Security			Not Started	
9.30.5	Storage Isolation			Not Started	
9.30.6	Malware Scanning			Not Started	
9.30.7	Signed URLs			Not Started	
9.31 API Error Security

Errors can accidentally reveal:

Database Structure
Internal Paths
Credentials
Stack Traces
Service Names
Implementation Details

We need to balance:

Useful Error
      +
Safe Error

For example:

{
  "error": {
    "code": "DOCUMENT_NOT_FOUND",
    "message": "Document not found.",
    "request_id": "req_123"
  }
}

rather than exposing internal implementation details.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.31.1	Secure Error Handling			Not Started	
9.31.2	Information Disclosure			Not Started	
9.31.3	Safe Error Messages			Not Started	
9.31.4	Stack Trace Exposure			Not Started	
9.31.5	Request IDs			Not Started	
9.32 Logging and Security

Security logs help answer:

What happened?

Who did it?

When?

From where?

What resource was accessed?

We will study:

authentication events
authorization failures
suspicious activity
audit logs
structured logs
correlation IDs
sensitive-data handling
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.32.1	Security Logging			Not Started	
9.32.2	Audit Logs			Not Started	
9.32.3	Authentication Logs			Not Started	
9.32.4	Authorization Logs			Not Started	
9.32.5	Suspicious Activity			Not Started	
9.32.6	Sensitive Data in Logs			Not Started	
9.33 Security Monitoring

Security isn't complete when the system is deployed.

We need to detect:

Repeated Login Failures
Token Abuse
Privilege Escalation
Unusual API Usage
Data Exfiltration
Suspicious Requests

We will understand:

security metrics
alerts
anomaly detection
incident signals
monitoring boundaries
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.33.1	Security Monitoring			Not Started	
9.33.2	Security Metrics			Not Started	
9.33.3	Alerting			Not Started	
9.33.4	Anomaly Detection			Not Started	
9.33.5	Incident Signals			Not Started	
9.34 Dependency and Supply-Chain Security

Our application depends on:

Libraries
Frameworks
Containers
Base Images
Build Tools
CI/CD
Third-Party APIs

A vulnerability in a dependency can become our vulnerability.

We will study:

dependency management
vulnerability scanning
lock files
dependency updates
software supply chain
compromised packages
container image security
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.34.1	Supply-Chain Security			Not Started	
9.34.2	Dependency Vulnerabilities			Not Started	
9.34.3	Dependency Pinning			Not Started	
9.34.4	Package Integrity			Not Started	
9.34.5	Container Security			Not Started	
9.34.6	CI/CD Security			Not Started	
9.35 Secure API Architecture

Now we combine everything.

A secure architecture might look like:

                         Internet
                            │
                            ▼
                    ┌───────────────┐
                    │ CDN / Gateway │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Authentication│
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Authorization │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ API Service   │
                    └───────┬───────┘
                            │
             ┌──────────────┼──────────────┐
             ▼              ▼              ▼
        PostgreSQL       Redis          Queue
             │                             │
             │                             ▼
             │                          Workers
             │                             │
             │                       ┌─────┴─────┐
             │                       ▼           ▼
             │                    Storage      LLM
             │
             ▼
        Audit / Logs

At every boundary we ask:

Who is calling?
What are they allowed to do?
What data can they access?
What input can they control?
What happens if this component is compromised?
What happens if credentials leak?
What happens if the network is attacked?
What happens if the dependency is compromised?
9.36 AI API Security

AI systems introduce additional security concerns.

Architecture:

Client
  ↓
API
  ↓
Prompt Construction
  ↓
LLM
  ↓
Tools / External Systems
  ↓
Database

Now consider:

User Input
   ↓
Prompt
   ↓
LLM
   ↓
Tool Call
   ↓
External System

The model itself should not automatically become a trusted authority.

We will study:

prompt injection
indirect prompt injection
tool authorization
model output validation
data leakage
tenant isolation
model access control
provider credentials
AI abuse
token/cost limits
unsafe tool execution
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
9.36.1	AI API Threat Model			Not Started	
9.36.2	Prompt Injection			Not Started	
9.36.3	Indirect Prompt Injection			Not Started	
9.36.4	Tool Authorization			Not Started	
9.36.5	Model Output Validation			Not Started	
9.36.6	AI Data Leakage			Not Started	
9.36.7	AI Cost Abuse			Not Started	
9.36.8	Multi-Tenant AI Security			Not Started	
9.37 Security Design Exercises

We will not simply memorize vulnerabilities.

We will repeatedly design systems and attack our own assumptions.

Scenario 1 — User Authentication

Design:

POST /login
POST /logout
POST /refresh
GET /me

Questions:

Where are credentials stored?
How are passwords hashed?
Where is the session/token stored?
How does logout work?
How do we revoke credentials?
What happens if a token leaks?
How do we detect brute-force attempts?
Scenario 2 — Document API
POST /documents
GET /documents/{id}
DELETE /documents/{id}

Questions:

Who can create documents?
Who can read them?
Who can delete them?
How do we prevent IDOR?
How do we isolate tenants?
What happens if a user guesses another document ID?
Scenario 3 — File Upload API
POST /documents/upload

Questions:

How large can the file be?
What file types are allowed?
Where is the file stored?
Can uploaded files execute?
Who can download them?
How are signed URLs generated?
How do we scan files?
Scenario 4 — AI Tool-Calling API
User
 ↓
API
 ↓
LLM
 ↓
Tool
 ↓
Database

Questions:

Can the model delete data?
Who authorized the tool call?
Can user input influence the tool arguments?
What happens if the model generates a malicious request?
Should every tool have separate permissions?
What should be logged?
9.38 Security Capstone
Multi-Tenant AI API Platform

We will design a production-style AI platform supporting:

Users
Organizations
Projects
Documents
Models
API Keys
Jobs
Usage
Billing

Architecture:

                         Clients
                            │
                            ▼
                      API Gateway
                            │
                    ┌───────┴────────┐
                    ▼                ▼
              Authentication    Rate Limiting
                    │                │
                    └───────┬────────┘
                            ▼
                       API Service
                            │
                 ┌──────────┼──────────┐
                 ▼          ▼          ▼
            PostgreSQL    Redis       Queue
                 │                     │
                 │                     ▼
                 │                  Workers
                 │                     │
                 │              ┌──────┼──────┐
                 │              ▼      ▼      ▼
                 │             LLM   Storage  Vector DB
                 │
                 ▼
             Audit Logs
9.39 Capstone Security Requirements
Authentication

Users must securely authenticate.

Authorization

Every protected operation must verify permissions.

Tenant Isolation
Tenant A
   X
Tenant B Data

must never happen.

API Key Management

Keys must support:

creation
rotation
expiration
revocation
scoping
Secrets Management

Provider credentials must never be exposed to clients.

Rate Limiting

Limits should operate across multiple API instances.

Input Validation

All external input must be validated.

Secure File Handling

Uploaded documents must be safely processed.

Audit Logging

Security-sensitive actions must be traceable.

TLS

Communication must be appropriately protected.

Abuse Prevention

The system should defend against:

brute force
request floods
excessive AI usage
oversized requests
expensive operations
AI Security

The system must not blindly trust:

User Input
LLM Output
Tool Arguments
Retrieved Documents
9.40 Security Failure Exercises

For every system, we will ask:

What happens if a user's password is leaked?

What happens if an access token is stolen?

What happens if an API key appears in Git?

What happens if a user modifies the resource ID in the URL?

What happens if a user belongs to two tenants?

What happens if the cache contains another tenant's data?

What happens if an uploaded file is malicious?

What happens if a user sends extremely large input?

What happens if a dependency is compromised?

What happens if an internal service is compromised?

What happens if an LLM generates an unauthorized tool call?

What happens if a database query receives attacker-controlled input?

What happens if authentication succeeds but authorization fails?

What happens if a security control itself becomes unavailable?

9.41 What We Will Build

Throughout Phase 9, we will build progressively more secure systems.

Project 1 — Authentication Service

Build:

Register
   ↓
Login
   ↓
Session / Token
   ↓
Authenticated API

with secure password handling.

Project 2 — Authorization System

Build:

User
 ↓
Role
 ↓
Permissions
 ↓
Resource

with RBAC.

Project 3 — Multi-Tenant API

Build:

Tenant
 ├── Users
 ├── Projects
 └── Documents

with strict tenant isolation.

Project 4 — Secure File Upload API

Implement:

validation
size limits
storage isolation
signed URLs
authorization
scanning pipeline
Project 5 — OAuth/OIDC Integration

Build an API that supports an external identity provider.

Understand the complete flow rather than simply copying framework configuration.

Project 6 — Service-to-Service Security

Build:

API
 ↓
Service A
 ↓
Service B

with explicit service identities and authorization.

Project 7 — Secure AI API

Build:

Client
 ↓
Authenticated API
 ↓
Authorization
 ↓
Prompt Construction
 ↓
LLM
 ↓
Validation
 ↓
Response
Project 8 — Secure AI Platform

Combine:

authentication
authorization
tenants
API keys
quotas
rate limits
secure storage
audit logs
tool authorization
AI-specific threat modeling
9.42 Engineering Questions

Throughout Phase 9, repeatedly ask:

What exactly is being trusted here?

Who is the caller?

How do we know who the caller is?

What are they allowed to do?

What data can they access?

What input can they control?

Where is the trust boundary?

What happens if credentials leak?

What happens if a token is stolen?

What happens if a service is compromised?

What happens if the database is exposed?

What happens if an attacker controls the input?

What happens if the model output is malicious or incorrect?

What happens if an internal service cannot be trusted?

What happens if our security assumption is wrong?

Phase 9 Milestone

By the end of Phase 9, you should be able to:

reason about security from first principles
identify assets and threats
identify trust boundaries
perform basic threat modeling
distinguish authentication from authorization
understand identity and principals
securely handle passwords
understand hashing and encryption
understand digital signatures
understand TLS
understand cookies and sessions
understand access and refresh tokens
understand JWTs
understand OAuth 2.0
understand OpenID Connect
understand API keys
design service-to-service authentication
implement RBAC
reason about ABAC
design tenant isolation
validate untrusted input
understand SQL injection
understand command injection
understand SSRF
understand CORS
understand CSRF
understand XSS
use security headers appropriately
manage secrets safely
design API abuse controls
secure file uploads
design safe API errors
implement security logging
reason about security monitoring
understand software supply-chain risks
threat-model AI APIs
reason about prompt injection
secure tool-calling systems
design secure multi-tenant AI platforms

Most importantly:

You should stop thinking of security as “adding authentication.”

Instead, you should start thinking:

                    Security
                       │
       ┌───────────────┼────────────────┐
       ▼               ▼                ▼
   Identity        Authorization    Trust Boundaries
       │               │                │
       ▼               ▼                ▼
 Authentication     Policies       Input Validation
       │               │                │
       └───────────────┼────────────────┘
                       ▼
                Data Protection
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
         TLS        Secrets      Encryption
          │            │            │
          └────────────┼────────────┘
                       ▼
                Abuse Prevention
                       │
                       ▼
                 Monitoring
                       │
                       ▼
                Incident Response

The central question throughout this phase remains:

What exactly is being trusted here, and what happens if that trust is misplaced?

Phase 9 → Phase 10

At this point we can reason about:

API
 ↓
Database
 ↓
Distributed Systems
 ↓
Security

We can build systems that:

communicate
persist data
scale
tolerate failures
coordinate across machines
authenticate users
authorize operations
protect sensitive data

The next major challenge is to understand systems that are specifically built around AI workloads.

Phase 10 — AI APIs & AI Systems

We will move from:

Traditional API
      ↓
Request
      ↓
Business Logic
      ↓
Database
      ↓
Response

toward:

AI API
   ↓
Authentication
   ↓
Validation
   ↓
Prompt / Context Construction
   ↓
Model Routing
   ↓
LLM
   ↓
Streaming / Async Processing
   ↓
Tool Calls / RAG
   ↓
Validation
   ↓
Persistence
   ↓
Observability
   ↓
Client

The goal is not to become someone who can merely call an LLM API.

The goal is to become an engineer who can design reliable, secure, observable, scalable AI systems.
```
# Phase 10 — AI APIs & AI Systems

> AI APIs are not simply traditional APIs with an LLM behind them.
>
> They introduce new engineering problems around probabilistic behavior, token budgets, context limits, streaming, latency, cost, model failures, tool execution, retrieval, evaluation, and safety.

By this point, we understand:

```text
Computer
   ↓
Operating System
   ↓
Networking
   ↓
HTTP
   ↓
APIs
   ↓
API Design
   ↓
Implementation
   ↓
Databases
   ↓
Reliability
   ↓
Scalability
   ↓
Distributed Systems
   ↓
Security
Now we specialize.

The goal is not:

"I know how to call OpenAI/Anthropic/Gemini/etc."

The goal is:

I can design, implement, secure, observe, test, and operate production-grade AI APIs.

Phase 10 Overview
Area	Focus
AI API Fundamentals	What makes AI APIs different
Model APIs	Requests, responses, parameters
Tokens	Tokenization, budgets, costs
Context Windows	Context limits and management
Prompt Engineering	Structured prompt construction
Structured Outputs	Reliable machine-readable responses
Streaming	Token streaming and incremental responses
SSE	Server-Sent Events
WebSockets	Bidirectional communication
Async Inference	Long-running AI operations
Background Jobs	Queues and workers
Model Routing	Choosing models dynamically
Fallbacks	Provider/model failure handling
Rate Limits	Provider and application limits
Cost Control	Token and request budgets
AI Observability	Tracing AI workloads
Evaluation	Measuring AI quality
RAG	Retrieval-Augmented Generation
Embeddings	Semantic representations
Vector Databases	Similarity search
Document Processing	Ingestion pipelines
Tool Calling	Models interacting with systems
Agent Systems	Multi-step AI workflows
Guardrails	Controlling model behavior
AI Security	Prompt injection and data leakage
AI Reliability	Handling probabilistic failures
AI Architecture	Production AI systems
10.1 What Makes AI APIs Different?

A traditional API often looks like:

Request
   ↓
Business Logic
   ↓
Database
   ↓
Response

An AI API may look like:

Request
   ↓
Validation
   ↓
Prompt Construction
   ↓
Context Retrieval
   ↓
Model
   ↓
Streaming
   ↓
Validation
   ↓
Persistence
   ↓
Response

The output may not be deterministic.

The latency may vary significantly.

The cost may depend on input and output size.

The response may be streamed.

The model may refuse, hallucinate, timeout, or return malformed output.

These differences fundamentally change API engineering.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.1.1	What Makes AI APIs Different?			Not Started	
10.1.2	Deterministic vs Probabilistic Systems			Not Started	
10.1.3	AI Latency			Not Started	
10.1.4	AI Cost			Not Started	
10.1.5	AI Failure Modes			Not Started	
10.1.6	AI API Architecture			Not Started	
10.2 Model APIs

We begin with the basic interaction:

Client
   ↓
AI API
   ↓
Model Provider
   ↓
Model
   ↓
Response

We will understand what actually happens between the application and model provider.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.2.1	Model API Fundamentals			Not Started	
10.2.2	Request Structure			Not Started	
10.2.3	Response Structure			Not Started	
10.2.4	Model Selection			Not Started	
10.2.5	Generation Parameters			Not Started	
10.2.6	Provider APIs			Not Started	
10.2.7	Provider Abstractions			Not Started	
10.3 Tokens

AI systems operate on tokens rather than simply characters or words.

Conceptually:

Text
 ↓
Tokenizer
 ↓
Tokens
 ↓
Model

Token counts affect:

Context
Cost
Latency
Limits

We will understand tokenization rather than treating token counts as magic numbers.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.3.1	What Is a Token?			Not Started	
10.3.2	Tokenization			Not Started	
10.3.3	Input Tokens			Not Started	
10.3.4	Output Tokens			Not Started	
10.3.5	Token Budgets			Not Started	
10.3.6	Token Cost			Not Started	
10.3.7	Token Estimation			Not Started	
10.3.8	Token Optimization			Not Started	
10.4 Context Windows

A model can only process a bounded amount of context.

┌───────────────────────────────┐
│       Context Window          │
│                               │
│ System Instructions           │
│ Conversation                  │
│ Retrieved Documents           │
│ User Input                    │
│ Tool Results                  │
│                               │
└───────────────────────────────┘

We will study:

context limits
context composition
context budgeting
truncation
summarization
conversation history
retrieval selection
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.4.1	Context Window			Not Started	
10.4.2	Context Composition			Not Started	
10.4.3	Context Budgeting			Not Started	
10.4.4	Context Truncation			Not Started	
10.4.5	Conversation Management			Not Started	
10.4.6	Context Compression			Not Started	
10.5 Prompt Construction

A production AI system should not simply concatenate strings.

We need to reason about:

System Instructions
        +
Developer Instructions
        +
User Input
        +
Retrieved Context
        +
Tool Results
        ↓
Final Model Input

We will study:

prompt templates
instruction hierarchy
variable substitution
context insertion
prompt versioning
prompt validation
prompt composition
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.5.1	Prompt Fundamentals			Not Started	
10.5.2	Prompt Templates			Not Started	
10.5.3	System Instructions			Not Started	
10.5.4	User Input			Not Started	
10.5.5	Context Injection			Not Started	
10.5.6	Prompt Versioning			Not Started	
10.5.7	Prompt Testing			Not Started	
10.6 Structured Outputs

Traditional APIs return structured data:

{
  "id": 42,
  "status": "completed"
}

AI models naturally generate language.

We need to bridge:

Probabilistic Model
        ↓
Structured Output
        ↓
Application Logic

We will study:

JSON output
schemas
validation
constrained generation
malformed responses
retries
fallback behavior
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.6.1	Structured AI Output			Not Started	
10.6.2	JSON Generation			Not Started	
10.6.3	Schema Validation			Not Started	
10.6.4	Structured Output Constraints			Not Started	
10.6.5	Malformed Output Handling			Not Started	
10.6.6	Output Validation			Not Started	
10.7 Streaming

Traditional APIs often behave like:

Request
   ↓
Wait
   ↓
Complete Response

AI APIs often benefit from:

Request
   ↓
Token
   ↓
Token
   ↓
Token
   ↓
Token
   ↓
Complete

This changes the API design considerably.

We will study:

time-to-first-token
incremental responses
streaming protocols
buffering
cancellation
client disconnects
partial responses
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.7.1	Why Streaming Exists			Not Started	
10.7.2	Streaming Responses			Not Started	
10.7.3	Time to First Token			Not Started	
10.7.4	Incremental Data			Not Started	
10.7.5	Client Disconnects			Not Started	
10.7.6	Cancellation			Not Started	
10.7.7	Streaming Failure Modes			Not Started	
10.8 Server-Sent Events

SSE is particularly useful for one-way server-to-client streaming.

Client
   │
   │ HTTP connection
   ▼
Server
   │
   ├── event
   ├── event
   ├── event
   └── event

We will understand:

event streams
connection lifecycle
reconnection
event IDs
heartbeats
buffering
proxy behavior
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.8.1	SSE Fundamentals			Not Started	
10.8.2	Event Format			Not Started	
10.8.3	SSE Connections			Not Started	
10.8.4	Reconnection			Not Started	
10.8.5	Event IDs			Not Started	
10.8.6	SSE for AI Streaming			Not Started	
10.9 WebSockets

Some applications require bidirectional communication.

Client
  ⇅
Server

We will understand when WebSockets make more sense than SSE.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.9.1	WebSocket Fundamentals			Not Started	
10.9.2	Connection Lifecycle			Not Started	
10.9.3	Bidirectional Communication			Not Started	
10.9.4	WebSockets vs SSE			Not Started	
10.9.5	WebSocket Scaling			Not Started	
10.9.6	AI Applications			Not Started	
10.10 Asynchronous AI Jobs

Some AI operations may take too long to perform within a normal request.

Instead:

POST /jobs

returns:

{
  "job_id": "job_123",
  "status": "queued"
}

Then:

GET /jobs/job_123

returns the current state.

Architecture:

Client
   ↓
API
   ↓
Job
   ↓
Queue
   ↓
Worker
   ↓
Model
   ↓
Result
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.10.1	Long-Running AI Operations			Not Started	
10.10.2	Job APIs			Not Started	
10.10.3	Job State Machines			Not Started	
10.10.4	Queues			Not Started	
10.10.5	Workers			Not Started	
10.10.6	Job Retries			Not Started	
10.10.7	Job Idempotency			Not Started	
10.10.8	Job Cancellation			Not Started	
10.11 Model Routing

A production AI system may have multiple models:

                Request
                   │
                   ▼
             Model Router
              /    |    \
             /     |     \
            ▼      ▼      ▼
         Fast    Strong   Cheap
         Model    Model    Model

The router may consider:

latency
cost
capability
context requirements
reliability
availability
workload type
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.11.1	Model Routing			Not Started	
10.11.2	Capability-Based Routing			Not Started	
10.11.3	Cost-Based Routing			Not Started	
10.11.4	Latency-Based Routing			Not Started	
10.11.5	Provider Selection			Not Started	
10.11.6	Routing Policies			Not Started	
10.12 Fallback Models and Providers

AI providers can fail.

Application
    │
    ▼
Provider A
    │
    X
    │
    ▼
Provider B

But fallback isn't always safe.

We must consider:

model capability differences
output differences
cost
context limits
latency
data policies
compatibility
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.12.1	Provider Failures			Not Started	
10.12.2	Model Fallbacks			Not Started	
10.12.3	Capability Compatibility			Not Started	
10.12.4	Fallback Policies			Not Started	
10.12.5	Fallback Failure Modes			Not Started	
10.13 AI Rate Limits

AI providers commonly enforce limits on:

Requests
Tokens
Concurrency

Our API may also impose its own limits.

Client
  ↓
Our Rate Limit
  ↓
Provider Rate Limit
  ↓
Model

We will study:

requests per minute
tokens per minute
concurrency
quotas
retry-after
backoff
tenant-level limits
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.13.1	Provider Rate Limits			Not Started	
10.13.2	Application Rate Limits			Not Started	
10.13.3	Token Limits			Not Started	
10.13.4	Concurrency Limits			Not Started	
10.13.5	Tenant Quotas			Not Started	
10.13.6	Backoff			Not Started	
10.14 AI Cost Engineering

AI APIs introduce variable compute cost.

Conceptually:

Request
   ↓
Input Tokens
   +
Output Tokens
   ↓
Model Pricing
   ↓
Request Cost

We will study:

cost estimation
token budgets
maximum output limits
model selection
caching
prompt optimization
tenant budgets
cost attribution
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.14.1	AI Cost Fundamentals			Not Started	
10.14.2	Token-Based Cost			Not Started	
10.14.3	Cost Estimation			Not Started	
10.14.4	Cost Budgets			Not Started	
10.14.5	Cost Attribution			Not Started	
10.14.6	Cost Optimization			Not Started	
10.15 AI Caching

Some AI requests may be reusable.

Request
   ↓
Cache?
  / \
Yes  No
 │    │
 ▼    ▼
Response → Model

But caching AI output raises questions:

Is the request deterministic enough?
Can data become stale?
Is the response tenant-specific?
Can private data leak across users?
How do we construct cache keys?
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.15.1	AI Caching			Not Started	
10.15.2	Cache Keys			Not Started	
10.15.3	Semantic Caching			Not Started	
10.15.4	Cache Invalidation			Not Started	
10.15.5	Tenant-Safe Caching			Not Started	
10.16 AI Observability

Traditional observability:

Logs
Metrics
Traces

AI systems additionally need:

Model
Prompt
Tokens
Latency
Cost
Provider
Output
Evaluation

We will build traces such as:

Request
 │
 ├── Authentication: 5ms
 │
 ├── Retrieval: 35ms
 │
 ├── Prompt Construction: 2ms
 │
 ├── LLM: 2.1s
 │
 └── Persistence: 10ms
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.16.1	AI Observability			Not Started	
10.16.2	AI Logging			Not Started	
10.16.3	Token Metrics			Not Started	
10.16.4	Model Latency			Not Started	
10.16.5	AI Cost Metrics			Not Started	
10.16.6	Distributed AI Tracing			Not Started	
10.16.7	OpenTelemetry for AI Systems			Not Started	
10.17 AI Evaluation

A traditional API can often be tested with:

Input
 ↓
Expected Output

AI systems may not have one exact correct answer.

Instead:

Input
 ↓
Model
 ↓
Candidate Output
 ↓
Evaluation
 ↓
Quality Score

We will study:

correctness
relevance
groundedness
consistency
safety
latency
cost
regression testing
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.17.1	Why AI Evaluation Is Different			Not Started	
10.17.2	Evaluation Datasets			Not Started	
10.17.3	Quality Metrics			Not Started	
10.17.4	Human Evaluation			Not Started	
10.17.5	Automated Evaluation			Not Started	
10.17.6	Regression Evaluation			Not Started	
10.17.7	Evaluation in CI/CD			Not Started	
10.18 RAG

Retrieval-Augmented Generation:

User
  ↓
Query
  ↓
Retriever
  ↓
Relevant Documents
  ↓
Context
  ↓
LLM
  ↓
Answer

The important question is:

How do we retrieve the right information before asking the model to generate an answer?

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.18.1	What Is RAG?			Not Started	
10.18.2	Retrieval			Not Started	
10.18.3	Context Construction			Not Started	
10.18.4	Retrieval Quality			Not Started	
10.18.5	RAG Failure Modes			Not Started	
10.18.6	RAG Evaluation			Not Started	
10.19 Embeddings

Embeddings represent data in vector space.

Conceptually:

Text
 ↓
Embedding Model
 ↓
Vector

Similar concepts tend to have nearby representations.

We will understand:

embedding models
vector dimensions
similarity
cosine similarity
distance metrics
embedding generation
embedding versioning
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.19.1	What Is an Embedding?			Not Started	
10.19.2	Vector Representations			Not Started	
10.19.3	Similarity			Not Started	
10.19.4	Cosine Similarity			Not Started	
10.19.5	Vector Dimensions			Not Started	
10.19.6	Embedding Models			Not Started	
10.19.7	Embedding Versioning			Not Started	
10.20 Vector Databases

A vector database allows efficient similarity search.

Query
 ↓
Embedding
 ↓
Vector Search
 ↓
Top K Results
 ↓
Context
 ↓
LLM

We will study:

vector storage
indexes
similarity search
metadata filters
top-k retrieval
hybrid search
filtering
multi-tenancy
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.20.1	Vector Database Fundamentals			Not Started	
10.20.2	Similarity Search			Not Started	
10.20.3	Vector Indexes			Not Started	
10.20.4	Metadata Filtering			Not Started	
10.20.5	Top-K Retrieval			Not Started	
10.20.6	Hybrid Search			Not Started	
10.20.7	Tenant Isolation			Not Started	
10.21 Document Ingestion

A RAG system starts before retrieval.

Document
   ↓
Load
   ↓
Parse
   ↓
Clean
   ↓
Chunk
   ↓
Embed
   ↓
Store

We will study:

PDFs
HTML
Markdown
office documents
OCR
metadata
chunking
ingestion jobs
reprocessing
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.21.1	Document Ingestion			Not Started	
10.21.2	Document Parsing			Not Started	
10.21.3	Text Extraction			Not Started	
10.21.4	Chunking			Not Started	
10.21.5	Chunk Metadata			Not Started	
10.21.6	Embedding Pipeline			Not Started	
10.21.7	Re-ingestion			Not Started	
10.22 Chunking

One of the most important RAG design decisions.

Document
 ↓
Chunks
 ↓
Embeddings
 ↓
Vector Store

Poor chunking can produce poor retrieval.

We will examine:

fixed-size chunks
token-based chunks
semantic chunks
overlapping chunks
document-aware chunking
metadata-aware chunking
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.22.1	Why Chunking Matters			Not Started	
10.22.2	Fixed-Size Chunking			Not Started	
10.22.3	Token-Based Chunking			Not Started	
10.22.4	Overlap			Not Started	
10.22.5	Semantic Chunking			Not Started	
10.22.6	Document-Aware Chunking			Not Started	
10.22.7	Chunking Evaluation			Not Started	
10.23 Retrieval Pipelines

A serious RAG pipeline may look like:

Query
 ↓
Query Processing
 ↓
Embedding
 ↓
Vector Search
 ↓
Metadata Filtering
 ↓
Re-ranking
 ↓
Top Results
 ↓
Context Construction
 ↓
LLM

We will study each stage.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.23.1	Query Processing			Not Started	
10.23.2	Vector Retrieval			Not Started	
10.23.3	Metadata Filtering			Not Started	
10.23.4	Re-ranking			Not Started	
10.23.5	Context Selection			Not Started	
10.23.6	Retrieval Evaluation			Not Started	
10.24 Tool Calling

AI systems increasingly allow models to interact with external systems.

User
 ↓
LLM
 ↓
Tool Call
 ↓
API / Database / Service
 ↓
Tool Result
 ↓
LLM
 ↓
Response

The critical security question:

Should the model be allowed to perform the requested action?

The model should not automatically become the authorization layer.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.24.1	What Is Tool Calling?			Not Started	
10.24.2	Tool Definitions			Not Started	
10.24.3	Tool Arguments			Not Started	
10.24.4	Tool Execution			Not Started	
10.24.5	Tool Result Handling			Not Started	
10.24.6	Tool Authorization			Not Started	
10.24.7	Tool Failure Handling			Not Started	
10.25 Agent Systems

An agent may perform multiple steps:

Goal
 ↓
Plan
 ↓
Tool
 ↓
Observation
 ↓
Reason
 ↓
Tool
 ↓
Observation
 ↓
Final Result

We will distinguish:

Simple LLM Call
       ↓
Workflow
       ↓
Tool-Using System
       ↓
Agent

We will avoid calling every LLM application an "agent."

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.25.1	What Is an Agent?			Not Started	
10.25.2	Workflows vs Agents			Not Started	
10.25.3	Planning			Not Started	
10.25.4	Tool Use			Not Started	
10.25.5	State			Not Started	
10.25.6	Agent Loops			Not Started	
10.25.7	Agent Failure Modes			Not Started	
10.26 AI Guardrails

AI output should not automatically be trusted.

Model
 ↓
Validation
 ↓
Policy Check
 ↓
Application

Guardrails may include:

schema validation
content filtering
business rules
tool restrictions
output validation
maximum actions
maximum cost
human approval
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.26.1	AI Guardrails			Not Started	
10.26.2	Input Guardrails			Not Started	
10.26.3	Output Guardrails			Not Started	
10.26.4	Tool Guardrails			Not Started	
10.26.5	Business Rules			Not Started	
10.26.6	Human Approval			Not Started	
10.27 AI Security

AI systems introduce additional attack surfaces.

User
 ↓
Prompt
 ↓
Retriever
 ↓
Documents
 ↓
LLM
 ↓
Tools
 ↓
External Systems

Every stage can introduce risk.

We will study:

prompt injection
indirect prompt injection
sensitive information disclosure
data poisoning
malicious documents
tool abuse
model manipulation
cross-tenant leakage
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.27.1	AI Threat Modeling			Not Started	
10.27.2	Prompt Injection			Not Started	
10.27.3	Indirect Prompt Injection			Not Started	
10.27.4	Retrieval Security			Not Started	
10.27.5	Tool Security			Not Started	
10.27.6	Data Leakage			Not Started	
10.27.7	Cross-Tenant AI Security			Not Started	
10.28 AI Reliability

AI providers can fail in many ways:

Timeout
Rate Limit
Malformed Output
Provider Outage
Model Refusal
Unexpected Output
Context Overflow
Cost Explosion

We will apply the reliability principles from previous phases.

Timeouts
Retries
Backoff
Jitter
Idempotency
Circuit Breaking
Fallbacks
Budgets
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.28.1	AI Failure Modes			Not Started	
10.28.2	AI Timeouts			Not Started	
10.28.3	AI Retries			Not Started	
10.28.4	AI Fallbacks			Not Started	
10.28.5	Circuit Breakers			Not Started	
10.28.6	AI Budgets			Not Started	
10.28.7	Provider Outages			Not Started	
10.29 AI Testing

We need to test more than whether the endpoint returns HTTP 200.

Testing layers:

Unit Tests
    ↓
API Tests
    ↓
Integration Tests
    ↓
Model Tests
    ↓
Evaluation Tests
    ↓
Load Tests
    ↓
Failure Tests

We will study:

deterministic tests
mock models
evaluation datasets
golden datasets
regression tests
adversarial tests
load testing
streaming tests
tool-call tests
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.29.1	AI Testing Fundamentals			Not Started	
10.29.2	Mocking Model Providers			Not Started	
10.29.3	Evaluation Datasets			Not Started	
10.29.4	Regression Tests			Not Started	
10.29.5	Adversarial Testing			Not Started	
10.29.6	Streaming Tests			Not Started	
10.29.7	Tool-Calling Tests			Not Started	
10.29.8	AI Load Testing			Not Started	
10.30 AI Data Lifecycle

AI applications process significant amounts of data.

Upload
 ↓
Ingestion
 ↓
Processing
 ↓
Storage
 ↓
Retrieval
 ↓
Prompt
 ↓
Model
 ↓
Output
 ↓
Persistence

We will ask:

Where does data live?
How long is it retained?
Who can access it?
Is it sent to external providers?
How is it deleted?
How is tenant isolation maintained?
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
10.30.1	AI Data Lifecycle			Not Started	
10.30.2	Data Retention			Not Started	
10.30.3	Data Deletion			Not Started	
10.30.4	Provider Data Handling			Not Started	
10.30.5	Tenant Data Isolation			Not Started	
10.30.6	Data Governance			Not Started	
10.31 AI API Architecture

Now we combine the concepts.

A production AI API may look like:

                         ┌───────────────┐
                         │    Clients    │
                         └───────┬───────┘
                                 │
                                 ▼
                       ┌──────────────────┐
                       │ API Gateway      │
                       └────────┬─────────┘
                                │
                 ┌──────────────┼──────────────┐
                 ▼              ▼              ▼
          Authentication   Rate Limits     Quotas
                 │              │              │
                 └──────────────┼──────────────┘
                                ▼
                       ┌─────────────────┐
                       │   API Service   │
                       └────────┬────────┘
                                │
                 ┌──────────────┼──────────────┐
                 ▼              ▼              ▼
             PostgreSQL       Redis          Queue
                 │                             │
                 │                             ▼
                 │                          Workers
                 │                             │
                 │                  ┌──────────┼──────────┐
                 │                  ▼          ▼          ▼
                 │                LLM API   Vector DB  Storage
                 │
                 ▼
             Audit Logs
                 │
                 ▼
          Observability

We will learn how to derive this architecture from requirements rather than memorizing it.

10.32 Multi-Tenant AI Platform

We will design:

Organization
   │
   ├── Users
   ├── Projects
   ├── API Keys
   ├── Documents
   ├── Models
   ├── Jobs
   └── Usage

Every request must carry sufficient identity and tenant context.

Request
   ↓
Authentication
   ↓
Tenant Identification
   ↓
Authorization
   ↓
Business Logic
   ↓
Tenant-Scoped Data

We will investigate failure cases such as:

Tenant A
   │
   │ malicious request
   ▼
API
   │
   X
   ▼
Tenant B Data

and determine how to prevent them.

10.33 AI API Cost Architecture

A production AI platform needs cost controls.

User
 ↓
Request
 ↓
Authentication
 ↓
Tenant Quota
 ↓
Token Budget
 ↓
Model Selection
 ↓
Provider
 ↓
Usage Recording
 ↓
Billing / Cost Tracking

We will design:

per-user limits
per-tenant limits
per-model budgets
token budgets
request budgets
monthly quotas
cost attribution
runaway request protection
10.34 AI API Streaming Architecture

We will build:

Client
  │
  │ POST /chat
  ▼
API
  │
  │ request
  ▼
Model Provider
  │
  │ token stream
  ▼
API
  │
  │ SSE
  ▼
Client

We will handle:

disconnects
provider failures
cancellation
partial output
heartbeats
buffering
retries
connection limits
10.35 AI Job Architecture

For long-running operations:

Client
   │
   │ POST /jobs
   ▼
API
   │
   ▼
Database
   │
   ▼
Queue
   │
   ▼
Worker
   │
   ├── Retrieve
   ├── Process
   ├── Generate
   └── Persist
   │
   ▼
Job Complete

The client can then query:

GET /jobs/{job_id}

or subscribe to updates.

10.36 AI System Design Exercises

We will repeatedly design systems before implementing them.

Exercise 1 — Chat API

Design:

POST /chat

Requirements:

authentication
conversation history
streaming
token limits
cost tracking
provider failure handling

Questions:

Where is conversation state stored?
How is context constructed?
How do you handle client disconnects?
How do you enforce token limits?
What happens when the provider times out?
Exercise 2 — Document Q&A

Design:

POST /documents
POST /documents/{id}/process
POST /chat

Architecture:

Document
 ↓
Ingestion
 ↓
Chunking
 ↓
Embedding
 ↓
Vector Store
 ↓
Retrieval
 ↓
LLM

Questions:

How do you process large documents?
How do you handle re-ingestion?
How do you isolate tenants?
How do you evaluate retrieval quality?
Exercise 3 — AI Agent

Design:

User
 ↓
Agent
 ↓
Search Tool
 ↓
Database Tool
 ↓
Email Tool

Questions:

Which tools can the agent use?
Who authorizes each tool?
What happens if the model repeatedly calls tools?
How do you prevent destructive actions?
How do you audit actions?
Exercise 4 — Multi-Model AI Platform

Requirements:

Fast Model
Strong Model
Cheap Model
Fallback Provider

Design a router based on:

Cost
Latency
Capability
Availability
10.37 Projects

We will build progressively more serious systems.

Project 1 — Basic LLM API

Build:

POST /chat

with:

authentication
validation
model call
structured response
error handling
Project 2 — Streaming AI API

Build:

POST /chat/stream

using SSE.

Include:

streaming
cancellation
client disconnect handling
request IDs
observability
Project 3 — Async AI Job API

Build:

POST /jobs
GET /jobs/{id}
POST /jobs/{id}/cancel

with:

API
 ↓
Queue
 ↓
Worker
 ↓
LLM
Project 4 — RAG API

Build:

Documents
   ↓
Ingestion
   ↓
Chunking
   ↓
Embeddings
   ↓
Vector DB
   ↓
Retrieval
   ↓
LLM
Project 5 — Multi-Tenant RAG

Add:

Organizations
Users
Projects
Documents
Permissions

and guarantee tenant isolation.

Project 6 — Multi-Model Gateway

Build:

Client
 ↓
AI Gateway
 ↓
Model Router
 ├── Provider A
 ├── Provider B
 └── Provider C

Implement:

routing
fallbacks
rate limits
quotas
cost tracking
Project 7 — Tool-Using AI

Build:

User
 ↓
LLM
 ↓
Tools
 ├── Search
 ├── Database
 └── External API

with explicit authorization.

Project 8 — Production AI Platform

Combine:

Authentication
Authorization
Multi-Tenancy
API Keys
Rate Limiting
Quotas
Streaming
Queues
Workers
RAG
Tool Calling
Model Routing
Fallbacks
Observability
Evaluation
Cost Controls
Security
10.38 Phase 10 Capstone
Production AI Platform

We will design a system resembling a real startup/MNC AI platform.

                         ┌───────────────┐
                         │    Clients    │
                         └───────┬───────┘
                                 │
                                 ▼
                      ┌────────────────────┐
                      │ CDN / API Gateway  │
                      └─────────┬──────────┘
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼
       Authentication      Rate Limits       Quotas
              │                 │                 │
              └─────────────────┼─────────────────┘
                                ▼
                       ┌──────────────────┐
                       │   API Service    │
                       └────────┬─────────┘
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼
         PostgreSQL          Redis             Queue
              │                 │                 │
              │                 │                 ▼
              │                 │              Workers
              │                 │                 │
              │                 │       ┌─────────┼─────────┐
              │                 │       ▼         ▼         ▼
              │                 │     RAG       LLM       Tools
              │                 │       │         │
              │                 │       ▼         ▼
              │                 │   Vector DB  Providers
              │                 │
              ▼                 ▼
         Application        Cache
              │
              ▼
       Audit / Usage / Cost
              │
              ▼
        Observability
10.39 Production Questions

For every AI system, we will ask:

What happens if the model provider is unavailable?

What happens if the model takes 60 seconds?

What happens if the client disconnects halfway through generation?

What happens if the model returns malformed JSON?

What happens if the model generates a dangerous tool call?

What happens if the context window is exceeded?

What happens if retrieval returns irrelevant documents?

What happens if the vector database is unavailable?

What happens if one tenant consumes the entire AI budget?

What happens if a provider suddenly increases latency?

What happens if token usage doubles?

What happens if an API key leaks?

What happens if a malicious document is inserted into the RAG corpus?

What happens if retrieved content contains prompt injection?

What happens if the model produces a confident but incorrect answer?

What happens if the same AI job is processed twice?

What happens if a worker crashes halfway through processing?

10.40 Phase 10 Milestone

By the end of Phase 10, you should be able to:

design AI APIs
understand model-provider APIs
reason about tokens
manage context windows
construct prompts systematically
design structured model outputs
implement streaming
understand SSE
understand WebSockets
design asynchronous AI jobs
build queue-based AI workers
implement model routing
design provider fallbacks
manage AI rate limits
control AI costs
design AI caching
instrument AI systems
trace AI requests
measure AI latency
track token usage
build evaluation systems
understand RAG
build document ingestion pipelines
understand chunking
generate embeddings
use vector databases
design retrieval pipelines
implement re-ranking
design tool-calling systems
distinguish workflows from agents
implement AI guardrails
threat-model AI applications
defend against prompt injection
secure tool execution
test AI systems
design multi-tenant AI platforms
reason about AI-specific failure modes

Most importantly:

You should be able to look at an AI requirement and derive the architecture instead of starting with an LLM framework.

Phase 10 Final Mental Model

The complete AI API should now look something like:

                         CLIENT
                           │
                           ▼
                    ┌─────────────┐
                    │ API Gateway │
                    └──────┬──────┘
                           │
                 ┌─────────┼─────────┐
                 ▼         ▼         ▼
          Authentication  Rate     Quota
                          Limit
                 │
                 └─────────┬─────────┘
                           ▼
                    ┌─────────────┐
                    │ API Service │
                    └──────┬──────┘
                           │
              ┌────────────┼─────────────┐
              ▼            ▼             ▼
         PostgreSQL      Redis          Queue
              │                          │
              │                          ▼
              │                       Worker
              │                          │
              │              ┌───────────┼───────────┐
              │              ▼           ▼           ▼
              │          Retrieval      LLM        Tools
              │              │           │           │
              │              ▼           ▼           ▼
              │         Vector DB    Providers   Services
              │
              ▼
         Persistent State
              │
              ▼
       Usage / Billing / Audit
              │
              ▼
        Observability
              │
              ▼
       Evaluation System

And the engineering loop becomes:

Requirement
    ↓
Threat Model
    ↓
API Contract
    ↓
Architecture
    ↓
Implementation
    ↓
Testing
    ↓
Evaluation
    ↓
Observability
    ↓
Failure Analysis
    ↓
Optimization
    ↓
Production

The ultimate goal of Phase 10 is not:

"I can build an AI chatbot."

It is:

"I can engineer a production AI system whose behavior, cost, latency, security, reliability, and failure modes I understand."
```
# Phase 11 — Production Architecture

> Building an API that works is one problem.
>
> Building a system that remains reliable, secure, observable, scalable, and maintainable under real production conditions is a completely different problem.

By this point, we understand:

```text
Computer Systems
      ↓
Operating Systems
      ↓
Networking
      ↓
HTTP
      ↓
APIs
      ↓
API Design
      ↓
Implementation
      ↓
Databases
      ↓
Reliability
      ↓
Scalability
      ↓
Distributed Systems
      ↓
Security
      ↓
AI APIs
Now we bring everything together.

The goal is to learn how to derive production architecture from requirements rather than memorizing diagrams.

Phase 11 Overview
Area	Focus
Production Thinking	From working software to production systems
Architecture	Decomposing systems into components
Reverse Proxies	Traffic routing and edge infrastructure
API Gateways	Centralized API concerns
Load Balancing	Distributing traffic
Stateless Services	Horizontal scalability
Service Discovery	Finding services dynamically
Caching	Reducing latency and load
Redis	Distributed caching and coordination
Queues	Asynchronous work
Workers	Background processing
Backpressure	Protecting overloaded systems
Rate Limiting	Controlling traffic
Horizontal Scaling	Adding capacity
Vertical Scaling	Increasing machine capacity
Replication	Multiple copies of state
Sharding	Partitioning state
Storage	Persistent data architecture
Multi-Tenancy	Supporting many customers safely
Configuration	Managing runtime behavior
Feature Flags	Controlling deployments
Architecture Tradeoffs	Making engineering decisions
Production Design	Designing complete systems
11.1 From Application to Production System

A local application may look like:

Client
  ↓
Application
  ↓
Database

A production system may look like:

                    Clients
                       │
                       ▼
                    CDN
                       │
                       ▼
                Load Balancer
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
       API #1       API #2       API #3
          │            │            │
          └────────────┼────────────┘
                       │
              ┌────────┼────────┐
              ▼        ▼        ▼
            Redis    Queue    Database
                       │
                       ▼
                    Workers

The question is not:

"Which architecture is best?"

The question is:

"What requirements force us toward this architecture?"

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.1.1	Application vs Production System			Not Started	
11.1.2	Production Requirements			Not Started	
11.1.3	Availability Requirements			Not Started	
11.1.4	Scalability Requirements			Not Started	
11.1.5	Reliability Requirements			Not Started	
11.1.6	Operational Requirements			Not Started	
11.2 Requirements → Architecture

We will learn to start with requirements.

For example:

10 million users
100,000 requests/sec
99.99% availability
p95 latency < 200ms
multi-region
tenant isolation
background processing

Then derive:

Requirements
      ↓
Constraints
      ↓
Architecture
      ↓
Components
      ↓
Data Flow
      ↓
Failure Modes
      ↓
Operational Model
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.2.1	Functional Requirements			Not Started	
11.2.2	Non-Functional Requirements			Not Started	
11.2.3	Capacity Requirements			Not Started	
11.2.4	Latency Requirements			Not Started	
11.2.5	Availability Requirements			Not Started	
11.2.6	Architecture Constraints			Not Started	
11.2.7	Architecture Derivation			Not Started	
11.3 Reverse Proxies

A reverse proxy sits between clients and backend services.

Client
  │
  ▼
Reverse Proxy
  │
  ├──── API Server
  ├──── API Server
  └──── API Server

It can handle:

TLS termination
routing
compression
buffering
connection management
access control
request limits

We will understand why reverse proxies exist rather than treating them as configuration magic.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.3.1	Reverse Proxy Fundamentals			Not Started	
11.3.2	Forward vs Reverse Proxy			Not Started	
11.3.3	TLS Termination			Not Started	
11.3.4	Request Routing			Not Started	
11.3.5	Connection Management			Not Started	
11.3.6	Proxy Timeouts			Not Started	
11.3.7	Proxy Failure Modes			Not Started	
11.4 API Gateways

An API gateway provides a centralized entry point.

                    Client
                       │
                       ▼
                ┌──────────────┐
                │ API Gateway  │
                └──────┬───────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
       Users       Documents      AI
       Service      Service      Service

Potential responsibilities:

authentication
authorization
rate limiting
routing
request transformation
observability
quotas

But centralized infrastructure can also become a bottleneck.

We will examine both sides.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.4.1	API Gateway Fundamentals			Not Started	
11.4.2	Gateway Responsibilities			Not Started	
11.4.3	Gateway Routing			Not Started	
11.4.4	Gateway Authentication			Not Started	
11.4.5	Gateway Rate Limiting			Not Started	
11.4.6	Gateway Observability			Not Started	
11.4.7	Gateway Failure Modes			Not Started	
11.5 Load Balancing

When one server cannot handle the workload:

Client
  ↓
Load Balancer
  ├── Server 1
  ├── Server 2
  ├── Server 3
  └── Server 4

We will understand:

why load balancing works
health checks
connection distribution
round robin
least connections
weighted routing
sticky sessions
failure handling
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.5.1	Load Balancing Fundamentals			Not Started	
11.5.2	Layer 4 Load Balancing			Not Started	
11.5.3	Layer 7 Load Balancing			Not Started	
11.5.4	Round Robin			Not Started	
11.5.5	Least Connections			Not Started	
11.5.6	Health Checks			Not Started	
11.5.7	Sticky Sessions			Not Started	
11.5.8	Load Balancer Failure			Not Started	
11.6 Stateless Services

Horizontal scaling works best when application instances are interchangeable.

              Load Balancer
                    │
       ┌────────────┼────────────┐
       ▼            ▼            ▼
    API #1        API #2        API #3
       │            │            │
       └────────────┼────────────┘
                    │
             Shared State

We will understand why storing important state only in local process memory creates scaling problems.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.6.1	Statelessness			Not Started	
11.6.2	Local Process State			Not Started	
11.6.3	Shared State			Not Started	
11.6.4	Sessions			Not Started	
11.6.5	Sticky Sessions vs Stateless Design			Not Started	
11.6.6	Stateless API Architecture			Not Started	
11.7 Service Discovery

In a distributed system, services need to locate one another.

API
 │
 │ Where is payment-service?
 ▼
Service Discovery
 │
 ├── payment-1
 ├── payment-2
 └── payment-3

We will understand:

static discovery
DNS-based discovery
service registries
dynamic discovery
health-aware discovery
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.7.1	Service Discovery			Not Started	
11.7.2	DNS Discovery			Not Started	
11.7.3	Service Registries			Not Started	
11.7.4	Dynamic Discovery			Not Started	
11.7.5	Health-Aware Routing			Not Started	
11.8 Caching

Caching reduces repeated expensive work.

Request
   │
   ▼
Cache
 ┌─┴─┐
Hit Miss
 │    │
 ▼    ▼
Data  Database

We will study:

cache-aside
read-through
write-through
write-back
TTL
invalidation
cache stampedes
stale data
cache consistency
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.8.1	Why Caching Exists			Not Started	
11.8.2	Cache-Aside			Not Started	
11.8.3	Read-Through Cache			Not Started	
11.8.4	Write-Through Cache			Not Started	
11.8.5	TTL			Not Started	
11.8.6	Cache Invalidation			Not Started	
11.8.7	Cache Stampede			Not Started	
11.8.8	Cache Consistency			Not Started	
11.9 Redis

Redis can be used for much more than caching.

Potential uses include:

Cache
Sessions
Counters
Rate Limits
Distributed Coordination
Queues
Short-Lived State

We will understand when each use is appropriate.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.9.1	Redis Fundamentals			Not Started	
11.9.2	Redis Data Structures			Not Started	
11.9.3	Redis as Cache			Not Started	
11.9.4	Redis Counters			Not Started	
11.9.5	Redis Rate Limiting			Not Started	
11.9.6	Redis Distributed Coordination			Not Started	
11.9.7	Redis Failure Modes			Not Started	
11.10 Queues

Queues decouple producers from consumers.

Producer
   │
   ▼
┌─────────┐
│  Queue  │
└────┬────┘
     │
     ▼
  Worker

This allows systems to absorb bursts and perform work asynchronously.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.10.1	Queue Fundamentals			Not Started	
11.10.2	Producers			Not Started	
11.10.3	Consumers			Not Started	
11.10.4	Queue Depth			Not Started	
11.10.5	Message Acknowledgement			Not Started	
11.10.6	Dead Letter Queues			Not Started	
11.10.7	Queue Failure Modes			Not Started	
11.11 Workers

Workers process asynchronous jobs.

API
 │
 ▼
Queue
 │
 ├── Worker 1
 ├── Worker 2
 └── Worker 3

We will study:

worker concurrency
job lifecycle
retries
idempotency
worker crashes
graceful shutdown
job visibility
dead-letter handling
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.11.1	Worker Architecture			Not Started	
11.11.2	Worker Concurrency			Not Started	
11.11.3	Job Lifecycle			Not Started	
11.11.4	Worker Retries			Not Started	
11.11.5	Worker Idempotency			Not Started	
11.11.6	Graceful Shutdown			Not Started	
11.11.7	Worker Failure Recovery			Not Started	
11.12 Backpressure

A system can receive work faster than it can process it.

Incoming Rate
     ↓
████████████████
     ↓
   Queue
     ↓
████
Processing Rate

If we don't control this:

Queue grows
   ↓
Memory grows
   ↓
Latency grows
   ↓
Timeouts
   ↓
Retries
   ↓
More load
   ↓
System failure

We will study how to stop this feedback loop.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.12.1	Backpressure Fundamentals			Not Started	
11.12.2	Queue Backlog			Not Started	
11.12.3	Concurrency Limits			Not Started	
11.12.4	Admission Control			Not Started	
11.12.5	Load Shedding			Not Started	
11.12.6	Backpressure Strategies			Not Started	
11.13 Rate Limiting

Rate limiting protects systems from excessive traffic.

Client
  ↓
Rate Limiter
  │
  ├── Allowed → API
  │
  └── Rejected → 429

We will study:

fixed windows
sliding windows
token bucket
leaky bucket
distributed rate limiting
per-user limits
per-IP limits
per-tenant limits
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.13.1	Rate Limiting Fundamentals			Not Started	
11.13.2	Fixed Window			Not Started	
11.13.3	Sliding Window			Not Started	
11.13.4	Token Bucket			Not Started	
11.13.5	Distributed Rate Limiting			Not Started	
11.13.6	Tenant Rate Limits			Not Started	
11.13.7	Rate Limit Headers			Not Started	
11.14 Horizontal Scaling

Horizontal scaling means adding more instances.

        Load Balancer
        /     |     \
       ▼      ▼      ▼
     API    API    API

We will examine:

when horizontal scaling works
bottlenecks
shared state
database limits
connection limits
coordination
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.14.1	Horizontal Scaling			Not Started	
11.14.2	Scaling Stateless Services			Not Started	
11.14.3	Scaling Workers			Not Started	
11.14.4	Scaling Queues			Not Started	
11.14.5	Scaling Bottlenecks			Not Started	
11.15 Vertical Scaling

Vertical scaling increases the resources of a machine.

2 CPU
 ↓
8 CPU
 ↓
32 CPU

We will understand:

CPU scaling
memory scaling
I/O scaling
limits of vertical scaling
cost tradeoffs
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.15.1	Vertical Scaling			Not Started	
11.15.2	CPU Scaling			Not Started	
11.15.3	Memory Scaling			Not Started	
11.15.4	I/O Scaling			Not Started	
11.15.5	Vertical vs Horizontal Scaling			Not Started	
11.16 Database Replication

A database can have multiple copies.

              Primary
             /       \
            ▼         ▼
       Replica 1   Replica 2

We will understand:

primary/replica architectures
read replicas
replication lag
failover
consistency implications
replica selection
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.16.1	Database Replication			Not Started	
11.16.2	Primary and Replica			Not Started	
11.16.3	Read Replicas			Not Started	
11.16.4	Replication Lag			Not Started	
11.16.5	Failover			Not Started	
11.16.6	Read-After-Write Consistency			Not Started	
11.17 Database Sharding

When one database cannot handle the workload:

                 Database
                    │
             Partition Key
          ┌─────────┼─────────┐
          ▼         ▼         ▼
       Shard A   Shard B   Shard C

We will study:

shard keys
data distribution
hotspots
cross-shard queries
resharding
tenant-based sharding
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.17.1	Sharding Fundamentals			Not Started	
11.17.2	Shard Keys			Not Started	
11.17.3	Data Distribution			Not Started	
11.17.4	Hot Shards			Not Started	
11.17.5	Cross-Shard Queries			Not Started	
11.17.6	Resharding			Not Started	
11.18 Storage Architecture

Production applications often use multiple storage systems.

                     Application
                          │
          ┌───────────────┼────────────────┐
          ▼               ▼                ▼
      Database          Cache           Object Store

We will understand which data belongs where.

Examples:

PostgreSQL → structured transactional data
Redis      → fast ephemeral state
Object     → large files
Queue      → asynchronous work
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.18.1	Storage Architecture			Not Started	
11.18.2	Transactional Storage			Not Started	
11.18.3	Object Storage			Not Started	
11.18.4	Blob Storage			Not Started	
11.18.5	Storage Lifecycle			Not Started	
11.18.6	Storage Tradeoffs			Not Started	
11.19 Multi-Tenancy

A production SaaS API often serves many organizations.

                Application
                     │
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
    Tenant A      Tenant B      Tenant C

We will study:

shared database
separate schemas
separate databases
tenant identifiers
tenant-scoped queries
authorization
tenant isolation
noisy neighbors
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.19.1	Multi-Tenancy Fundamentals			Not Started	
11.19.2	Shared Database			Not Started	
11.19.3	Schema Per Tenant			Not Started	
11.19.4	Database Per Tenant			Not Started	
11.19.5	Tenant Isolation			Not Started	
11.19.6	Noisy Neighbors			Not Started	
11.20 Configuration Management

Applications need configuration:

Database URL
API Keys
Feature Flags
Timeouts
Limits
Environment Settings

We will distinguish:

Code
Configuration
Secrets
Runtime State
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.20.1	Configuration Fundamentals			Not Started	
11.20.2	Environment Variables			Not Started	
11.20.3	Configuration Files			Not Started	
11.20.4	Secrets vs Configuration			Not Started	
11.20.5	Configuration Validation			Not Started	
11.20.6	Runtime Configuration			Not Started	
11.21 Feature Flags

Feature flags allow behavior to change without deploying new code.

Request
  ↓
Feature Flag
 ├── ON  → New Behavior
 └── OFF → Old Behavior

We will study:

release flags
operational flags
percentage rollouts
tenant-based rollout
kill switches
flag lifecycle
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.21.1	Feature Flags			Not Started	
11.21.2	Release Flags			Not Started	
11.21.3	Percentage Rollouts			Not Started	
11.21.4	Tenant-Based Rollouts			Not Started	
11.21.5	Kill Switches			Not Started	
11.21.6	Feature Flag Debt			Not Started	
11.22 Architecture Tradeoffs

There is rarely one universally correct architecture.

For every decision we will examine:

Requirement
    ↓
Assumptions
    ↓
Option A
    ↓
Option B
    ↓
Tradeoffs
    ↓
Failure Modes
    ↓
Operational Cost
    ↓
Decision

Examples:

Redis vs Database
Queue vs Synchronous Processing
Monolith vs Microservices
Cache vs No Cache
SQL vs NoSQL
Single Region vs Multi-Region
REST vs RPC
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.22.1	Architecture Tradeoffs			Not Started	
11.22.2	Complexity vs Scale			Not Started	
11.22.3	Cost vs Reliability			Not Started	
11.22.4	Consistency vs Availability			Not Started	
11.22.5	Operational Complexity			Not Started	
11.22.6	Build vs Buy			Not Started	
11.23 Monolith Architecture

We will not automatically assume microservices are better.

A well-designed monolith can be extremely effective.

             API
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
     Users  Orders  Billing
       │      │      │
       └──────┼──────┘
              ▼
           Database

We will understand:

modular monoliths
bounded modules
internal interfaces
shared database
deployment simplicity
scaling limitations
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.23.1	Monolith Fundamentals			Not Started	
11.23.2	Modular Monolith			Not Started	
11.23.3	Internal Boundaries			Not Started	
11.23.4	Monolith Scaling			Not Started	
11.23.5	Monolith Failure Modes			Not Started	
11.24 Microservice Architecture

Eventually systems may be decomposed:

              API Gateway
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
    Users       Orders       Billing
     Service      Service      Service
       │           │           │
       ▼           ▼           ▼
      DB          DB          DB

We will ask:

When is this decomposition actually justified?

Topics include:

service boundaries
ownership
communication
deployment independence
data ownership
distributed transactions
operational complexity
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.24.1	Microservice Fundamentals			Not Started	
11.24.2	Service Boundaries			Not Started	
11.24.3	Service Ownership			Not Started	
11.24.4	Service Communication			Not Started	
11.24.5	Distributed Data			Not Started	
11.24.6	Microservice Failure Modes			Not Started	
11.24.7	When Not to Use Microservices			Not Started	
11.25 Event-Driven Architecture

Instead of directly calling another service:

Service A
   ↓
Service B

we can publish an event:

Service A
   ↓
Event
   ↓
Message Broker
   ├── Service B
   ├── Service C
   └── Service D

We will study:

events
producers
consumers
event schemas
event versioning
ordering
retries
dead-letter queues
eventual consistency
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
11.25.1	Event-Driven Architecture			Not Started	
11.25.2	Events vs Commands			Not Started	
11.25.3	Event Producers			Not Started	
11.25.4	Event Consumers			Not Started	
11.25.5	Event Schemas			Not Started	
11.25.6	Event Ordering			Not Started	
11.25.7	Event Versioning			Not Started	
11.26 Production API Architecture

We will combine everything:

                           CLIENTS
                              │
                              ▼
                       ┌─────────────┐
                       │     CDN     │
                       └──────┬──────┘
                              │
                              ▼
                     ┌────────────────┐
                     │ API Gateway    │
                     └───────┬────────┘
                             │
                   ┌─────────┼─────────┐
                   ▼         ▼         ▼
               Auth       Limits     Routing
                   │         │         │
                   └─────────┼─────────┘
                             ▼
                    ┌────────────────┐
                    │ Load Balancer  │
                    └───────┬────────┘
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
           API #1        API #2        API #3
              │             │             │
              └─────────────┼─────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
      Redis              PostgreSQL           Queue
        │                   │                   │
        │                   │                   ▼
        │                   │                Workers
        │                   │                   │
        │                   │          ┌────────┼────────┐
        │                   │          ▼        ▼        ▼
        │                   │        AI API   Storage   Events
        │                   │
        ▼                   ▼
     Cache              Persistent State
                            │
                            ▼
                      Audit / Usage
11.27 Production Failure Scenarios

Architecture is incomplete until we understand failure.

We will repeatedly ask:

API instance dies
API #2
   X

What happens?

Database becomes slow
API
 ↓
Database
 ↓
Latency ↑

What happens to the rest of the system?

Redis disappears
API
 ↓
Redis
 X

Does the application fail completely?

Queue grows indefinitely
Queue
████████████████████████

What protects the system?

One tenant sends enormous traffic
Tenant A
██████████████████████████
Tenant B
██
Tenant C
██

How do we prevent a noisy neighbor?

Provider becomes unavailable
Application
     ↓
Provider
     X

Can we degrade gracefully?

11.28 Production Design Exercises

We will design systems before implementation.

Exercise 1 — URL Shortener

Requirements:

100M URLs
10K writes/sec
100K reads/sec
Very low read latency

Design:

Client
 ↓
API
 ↓
Cache
 ↓
Database

Questions:

What is cached?
How are IDs generated?
How do we scale reads?
What happens if the cache fails?
Exercise 2 — File Upload API

Requirements:

Large files
Millions of uploads
Asynchronous processing

Design:

Client
 ↓
API
 ↓
Object Storage
 ↓
Queue
 ↓
Workers

Questions:

Should files pass through the API server?
How do we process large files?
How do we retry failed processing?
How do we track job state?
Exercise 3 — Notification Platform

Requirements:

Email
SMS
Push
Millions of notifications

Design:

API
 ↓
Queue
 ├── Email Worker
 ├── SMS Worker
 └── Push Worker

Questions:

How do we retry?
How do we prevent duplicate messages?
How do we handle provider failures?
How do we rate-limit providers?
Exercise 4 — Multi-Tenant SaaS

Requirements:

10,000 organizations
Millions of users
Strict tenant isolation

Design:

Client
 ↓
Gateway
 ↓
Authentication
 ↓
Tenant Context
 ↓
API
 ↓
Database

Questions:

How is tenant identity established?
How is tenant isolation enforced?
What happens if a query forgets the tenant filter?
How do we handle large tenants?
Exercise 5 — AI Platform

Combine Phase 10 and Phase 11.

Client
 ↓
API Gateway
 ↓
Authentication
 ↓
Rate Limit
 ↓
Quota
 ↓
AI Service
 ├── Redis
 ├── PostgreSQL
 ├── Queue
 ├── Vector DB
 ├── Model Router
 └── Providers

Questions:

Which operations are synchronous?
Which are asynchronous?
Where does state live?
How do we isolate tenants?
How do we control cost?
How do we handle provider outages?
11.29 Projects
Project 1 — Production-Structured API

Take an existing API and add:

reverse proxy
PostgreSQL
Redis
health checks
rate limiting
structured configuration
logging
graceful shutdown
Project 2 — Horizontally Scaled API

Build:

             Load Balancer
              /    |    \
             ▼     ▼     ▼
           API   API   API
             \    |    /
              Database

Demonstrate that the application continues working when one instance disappears.

Project 3 — Queue-Based Processing

Build:

API
 ↓
Queue
 ↓
Workers
 ↓
Database

Implement:

retries
idempotency
dead-letter handling
job status
worker recovery
Project 4 — Distributed Notification System

Build:

             API
              │
              ▼
             Queue
        ┌─────┼─────┐
        ▼     ▼     ▼
      Email  SMS   Push
     Worker Worker Worker

Include provider failure handling.

Project 5 — Multi-Tenant SaaS Backend

Implement:

Organizations
Users
Roles
Projects
Resources
Usage
Quotas

with strict tenant isolation.

Project 6 — Production AI Platform

Combine the previous phases:

Gateway
   ↓
Authentication
   ↓
Authorization
   ↓
Rate Limits
   ↓
Tenant Quotas
   ↓
AI Service
   ├── Redis
   ├── PostgreSQL
   ├── Queue
   ├── Workers
   ├── RAG
   ├── Model Router
   └── AI Providers
11.30 Phase 11 Capstone
Design a Production-Grade SaaS Platform

Requirements:

10 million users
100,000 organizations
High API traffic
Background jobs
File uploads
AI workloads
Multi-tenancy
Strict authorization
Rate limiting
Usage quotas
Low latency
High availability

You will start with only the requirements.

No architecture will be given.

You must derive:

Requirements
      ↓
Capacity Estimates
      ↓
API Boundaries
      ↓
Data Model
      ↓
Service Boundaries
      ↓
Caching
      ↓
Queues
      ↓
Workers
      ↓
Scaling Strategy
      ↓
Failure Handling
      ↓
Security
      ↓
Observability
      ↓
Deployment Architecture
11.31 Architecture Review

For every architecture you design, we will review:

Correctness

Does it actually satisfy the requirements?

Scalability

What happens when traffic increases 10×?

Reliability

What happens when components fail?

Security

What can an attacker do?

Performance

Where are the bottlenecks?

Cost

What becomes expensive?

Operability

Can engineers actually operate this system?

Complexity

Are we introducing unnecessary machinery?

11.32 Phase 11 Milestone

By the end of Phase 11, you should be able to:

distinguish applications from production systems
derive architecture from requirements
understand reverse proxies
understand API gateways
design load-balanced services
build stateless APIs
understand service discovery
design caching strategies
use Redis appropriately
design queue-based systems
build background workers
implement backpressure
design rate limiting
scale services horizontally
understand vertical scaling
understand database replication
understand sharding
design storage architectures
design multi-tenant systems
manage configuration
use feature flags
evaluate architecture tradeoffs
compare monoliths and microservices
design event-driven systems
reason about distributed failures
design production AI infrastructure
perform capacity planning
identify system bottlenecks
design graceful degradation

Most importantly:

You should stop thinking of an API as a single server and start thinking in terms of systems, dependencies, traffic, state, failure, and operational constraints.

Phase 11 Final Mental Model

A production system should now be viewed as:

                         REQUIREMENTS
                              │
                              ▼
                     ┌─────────────────┐
                     │   ARCHITECTURE  │
                     └────────┬────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
       Clients              APIs               Workers
          │                   │                   │
          ▼                   ▼                   ▼
        CDN              Gateway              Queue
                              │                   │
                              ▼                   ▼
                       Load Balancer          Workers
                              │
                ┌─────────────┼─────────────┐
                ▼             ▼             ▼
             API #1        API #2        API #3
                │             │             │
                └─────────────┼─────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          ▼                   ▼                   ▼
        Redis             Database             Storage
                              │
                 ┌────────────┼────────────┐
                 ▼            ▼            ▼
             Replicas       Shards       Backups
                              │
                              ▼
                        Persistent State

                              │
                              ▼
                     ┌─────────────────┐
                     │ Observability   │
                     └─────────────────┘

                              │
                              ▼
                     ┌─────────────────┐
                     │ Failure Model   │
                     └─────────────────┘

                              │
                              ▼
                     ┌─────────────────┐
                     │ Operations      │
                     └─────────────────┘

And the core engineering loop becomes:

Requirement
    ↓
Estimate
    ↓
Design
    ↓
Implement
    ↓
Measure
    ↓
Load
    ↓
Break
    ↓
Observe
    ↓
Improve

The ultimate goal of Phase 11 is not:

"I know how to deploy an API."

It is:

"Given a set of requirements, I can derive a production architecture, explain every major component, identify its tradeoffs, predict its failure modes, and justify why the system is designed that way."
```
# Phase 12 — Deployment, Infrastructure & Cloud Engineering

> A production system is not complete when the code works.
>
> It is complete when the system can be built, deployed, configured, observed, scaled, upgraded, and recovered reliably.

Phase 11 taught us how to **design production architecture**.

Phase 12 focuses on the machinery required to **run that architecture in the real world**.

The goal is not to memorize cloud-provider commands.

The goal is to understand:

> **What infrastructure problem are we solving, why does it exist, and what is the simplest reliable way to solve it?**

---

# Phase 12 Overview

| Area | Focus |
|---|---|
| Linux | Understanding the production runtime |
| Processes | Managing application processes |
| Containers | Packaging applications |
| Docker | Building reproducible environments |
| Container Networking | Communication between containers |
| Container Storage | Persistent container data |
| Images | Building and distributing application images |
| Registries | Storing container images |
| Reverse Proxies | Production traffic routing |
| TLS | Secure communication |
| DNS | Production domain routing |
| CI/CD | Automated software delivery |
| Infrastructure as Code | Reproducible infrastructure |
| Configuration | Managing environments |
| Secrets | Protecting sensitive data |
| Environments | Dev/staging/production |
| Deployments | Safely releasing software |
| Rollbacks | Recovering from bad releases |
| Kubernetes | Container orchestration fundamentals |
| Cloud | Infrastructure primitives |
| Networking | VPCs, subnets, routing, firewalls |
| Compute | VMs, containers, serverless |
| Storage | Object, block, file storage |
| Autoscaling | Dynamic capacity |
| Managed Services | Using cloud infrastructure effectively |
| Disaster Recovery | Recovering from major failures |
| Cost | Understanding infrastructure economics |
| Operations | Running systems continuously |

---

# 12.1 Linux for Production

Most API infrastructure ultimately runs on Linux.

We will understand what is actually happening underneath:

```text
Application
    ↓
Process
    ↓
Linux
    ↓
Kernel
    ↓
CPU / Memory / Disk / Network
Topics include:

processes
signals
file descriptors
permissions
users
groups
environment variables
filesystems
sockets
ports
system resources
process limits
logs
services
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.1.1	Linux Process Model			Not Started	
12.1.2	Linux Users and Groups			Not Started	
12.1.3	File Permissions			Not Started	
12.1.4	Environment Variables			Not Started	
12.1.5	Signals			Not Started	
12.1.6	File Descriptors			Not Started	
12.1.7	Linux Networking			Not Started	
12.1.8	Resource Limits			Not Started	
12.1.9	Linux Troubleshooting			Not Started	
12.2 Process Management

A production application is ultimately a process.

Server
  │
  ├── API Process
  ├── Worker Process
  └── Monitoring Process

We will understand:

process lifecycle
parent/child processes
signals
graceful shutdown
process managers
worker processes
process supervision
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.2.1	Process Lifecycle			Not Started	
12.2.2	Parent and Child Processes			Not Started	
12.2.3	SIGTERM			Not Started	
12.2.4	SIGKILL			Not Started	
12.2.5	Graceful Shutdown			Not Started	
12.2.6	Process Supervision			Not Started	
12.2.7	Application Workers			Not Started	
12.3 Containers

Containers package an application with its runtime dependencies.

Conceptually:

Application
    +
Dependencies
    +
Runtime
    +
Configuration
        ↓
    Container

But containers are not lightweight virtual machines.

We will understand the actual Linux primitives involved.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.3.1	Why Containers Exist			Not Started	
12.3.2	Containers vs Virtual Machines			Not Started	
12.3.3	Linux Namespaces			Not Started	
12.3.4	Control Groups			Not Started	
12.3.5	Container Isolation			Not Started	
12.3.6	Container Lifecycle			Not Started	
12.3.7	Container Security			Not Started	
12.4 Docker

Docker provides tooling around containerized applications.

We will learn:

Dockerfile
    ↓
Image
    ↓
Container
    ↓
Application

And understand what each layer actually means.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.4.1	Docker Fundamentals			Not Started	
12.4.2	Dockerfile			Not Started	
12.4.3	Docker Images			Not Started	
12.4.4	Docker Containers			Not Started	
12.4.5	Docker Layers			Not Started	
12.4.6	Docker Build Context			Not Started	
12.4.7	Multi-Stage Builds			Not Started	
12.4.8	Container Entrypoints			Not Started	
12.4.9	Container Security			Not Started	
12.5 Container Networking

Containers need to communicate.

┌──────────────┐
│ API          │
│ Container    │
└──────┬───────┘
       │
       ▼
 Container Network
       │
       ├──────────────┐
       ▼              ▼
 PostgreSQL        Redis

We will understand:

container IPs
virtual networks
DNS
port mapping
bridge networking
service-to-service communication
network isolation
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.5.1	Container Networking			Not Started	
12.5.2	Bridge Networks			Not Started	
12.5.3	Container DNS			Not Started	
12.5.4	Port Mapping			Not Started	
12.5.5	Service-to-Service Communication			Not Started	
12.5.6	Network Isolation			Not Started	
12.6 Container Storage

Containers are generally ephemeral.

Container
   ↓
Deleted
   ↓
Local State Gone

Persistent state needs external storage.

Container
   │
   ▼
Persistent Volume
   │
   ▼
Storage

We will study:

volumes
bind mounts
ephemeral storage
persistent storage
application state
database storage
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.6.1	Ephemeral Container Storage			Not Started	
12.6.2	Volumes			Not Started	
12.6.3	Bind Mounts			Not Started	
12.6.4	Persistent Storage			Not Started	
12.6.5	Stateful Containers			Not Started	
12.6.6	Database Containers			Not Started	
12.7 Container Registries

Applications need somewhere to store container images.

Developer
    ↓
Build Image
    ↓
Container Registry
    ↓
Production
    ↓
Pull Image

We will understand:

image tags
immutable versions
registries
authentication
image promotion
image provenance
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.7.1	Container Registries			Not Started	
12.7.2	Image Tags			Not Started	
12.7.3	Immutable Image Versions			Not Started	
12.7.4	Registry Authentication			Not Started	
12.7.5	Image Promotion			Not Started	
12.8 DNS in Production

A user accesses:

api.example.com

DNS determines where that name resolves.

api.example.com
        ↓
      DNS
        ↓
IP / Load Balancer

We will understand:

DNS records
A records
AAAA records
CNAME
TTL
DNS caching
DNS propagation
service discovery
DNS failure modes
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.8.1	DNS Fundamentals			Not Started	
12.8.2	DNS Records			Not Started	
12.8.3	TTL			Not Started	
12.8.4	DNS Caching			Not Started	
12.8.5	DNS-Based Routing			Not Started	
12.8.6	DNS Failure Modes			Not Started	
12.9 TLS in Production

We already understand TLS conceptually.

Now we deploy it.

Client
  │
  │ HTTPS
  ▼
TLS Termination
  │
  ▼
Application

We will understand:

certificates
certificate authorities
certificate renewal
TLS termination
certificate rotation
HTTPS enforcement
secure internal communication
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.9.1	Production TLS			Not Started	
12.9.2	Certificates			Not Started	
12.9.3	Certificate Authorities			Not Started	
12.9.4	Certificate Renewal			Not Started	
12.9.5	Certificate Rotation			Not Started	
12.9.6	TLS Termination			Not Started	
12.10 CI — Continuous Integration

Every change should be automatically validated.

Developer
   ↓
Git Push
   ↓
CI
 ├── Tests
 ├── Lint
 ├── Type Check
 ├── Build
 └── Security Checks

We will understand why CI exists.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.10.1	Continuous Integration			Not Started	
12.10.2	Automated Testing			Not Started	
12.10.3	Linting			Not Started	
12.10.4	Type Checking			Not Started	
12.10.5	Build Validation			Not Started	
12.10.6	CI Pipelines			Not Started	
12.11 CD — Continuous Delivery & Deployment

After validation:

Git
 ↓
CI
 ↓
Build
 ↓
Artifact
 ↓
Deploy

We will distinguish:

continuous delivery
continuous deployment
automated deployment
approval gates
deployment environments
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.11.1	Continuous Delivery			Not Started	
12.11.2	Continuous Deployment			Not Started	
12.11.3	Deployment Pipelines			Not Started	
12.11.4	Approval Gates			Not Started	
12.11.5	Deployment Automation			Not Started	
12.12 Build Artifacts

We will treat builds as immutable artifacts.

Source Code
    ↓
Build
    ↓
Artifact
    ↓
Test
    ↓
Deploy

This avoids rebuilding different binaries/images for different environments.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.12.1	Build Artifacts			Not Started	
12.12.2	Artifact Immutability			Not Started	
12.12.3	Artifact Versioning			Not Started	
12.12.4	Artifact Promotion			Not Started	
12.13 Environment Management

Typical environments:

Development
     ↓
Testing
     ↓
Staging
     ↓
Production

We will understand what should and should not differ between environments.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.13.1	Development Environment			Not Started	
12.13.2	Testing Environment			Not Started	
12.13.3	Staging Environment			Not Started	
12.13.4	Production Environment			Not Started	
12.13.5	Environment Parity			Not Started	
12.13.6	Environment Promotion			Not Started	
12.14 Secrets Management

Secrets include:

Database Passwords
API Keys
Signing Keys
Cloud Credentials
TLS Private Keys

We will distinguish secrets from ordinary configuration.

Configuration → Application behavior
Secret        → Sensitive credential
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.14.1	Secret Management			Not Started	
12.14.2	Secret Injection			Not Started	
12.14.3	Secret Rotation			Not Started	
12.14.4	Secret Access Control			Not Started	
12.14.5	Secret Leakage Prevention			Not Started	
12.15 Infrastructure as Code

Instead of manually clicking through cloud dashboards:

Infrastructure
      ↓
Code
      ↓
Version Control
      ↓
Review
      ↓
Apply

We will understand why infrastructure should be reproducible.

Topics include:

declarative infrastructure
infrastructure state
plans
changes
dependencies
modules
drift
infrastructure review
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.15.1	Infrastructure as Code			Not Started	
12.15.2	Declarative Infrastructure			Not Started	
12.15.3	Infrastructure State			Not Started	
12.15.4	Infrastructure Plans			Not Started	
12.15.5	Infrastructure Modules			Not Started	
12.15.6	Infrastructure Drift			Not Started	
12.16 Cloud Computing Fundamentals

We will reduce cloud computing to primitives.

Compute
Storage
Networking
Identity
Databases
Messaging
Observability

The provider may change.

The underlying engineering concepts remain.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.16.1	Cloud Computing			Not Started	
12.16.2	Infrastructure as a Service			Not Started	
12.16.3	Platform as a Service			Not Started	
12.16.4	Managed Services			Not Started	
12.16.5	Serverless Computing			Not Started	
12.16.6	Shared Responsibility Model			Not Started	
12.17 Cloud Compute

Compute options may include:

Virtual Machine
      ↓
Container
      ↓
Managed Container
      ↓
Serverless Function

We will compare them.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.17.1	Virtual Machines			Not Started	
12.17.2	Managed Containers			Not Started	
12.17.3	Serverless Functions			Not Started	
12.17.4	Compute Scaling			Not Started	
12.17.5	Compute Tradeoffs			Not Started	
12.18 Cloud Networking

A production cloud system needs a private network.

                 VPC
                  │
       ┌──────────┴──────────┐
       ▼                     ▼
   Public Subnet        Private Subnet
       │                     │
   Load Balancer          API Servers
                             │
                             ▼
                         Database

We will study:

VPCs
subnets
routing
internet gateways
NAT
security groups
network ACLs
private networking
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.18.1	Virtual Networks			Not Started	
12.18.2	Subnets			Not Started	
12.18.3	Routing			Not Started	
12.18.4	Public vs Private Subnets			Not Started	
12.18.5	NAT			Not Started	
12.18.6	Security Groups			Not Started	
12.18.7	Network ACLs			Not Started	
12.19 Cloud Storage

We will distinguish:

Object Storage
Block Storage
File Storage

and understand when each is appropriate.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.19.1	Object Storage			Not Started	
12.19.2	Block Storage			Not Started	
12.19.3	File Storage			Not Started	
12.19.4	Storage Durability			Not Started	
12.19.5	Storage Availability			Not Started	
12.19.6	Storage Lifecycle Policies			Not Started	
12.20 Identity and Access Management

Infrastructure needs identities too.

Human
  ↓
Identity
  ↓
Permissions
  ↓
Resource

We will study:

users
roles
policies
service identities
least privilege
temporary credentials
workload identity
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.20.1	IAM Fundamentals			Not Started	
12.20.2	Users and Roles			Not Started	
12.20.3	Policies			Not Started	
12.20.4	Least Privilege			Not Started	
12.20.5	Service Identities			Not Started	
12.20.6	Temporary Credentials			Not Started	
12.21 Kubernetes Fundamentals

Only now do we introduce Kubernetes.

We already understand:

Containers
Networking
Load Balancing
Scaling
Service Discovery
Health Checks
Deployments

So Kubernetes becomes a solution to known problems rather than magic.

Conceptually:

                   Kubernetes
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
      Pods          Services       Deployments
        │              │              │
        ▼              ▼              ▼
    Containers      Networking      Rollouts
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.21.1	Why Kubernetes Exists			Not Started	
12.21.2	Kubernetes Architecture			Not Started	
12.21.3	Pods			Not Started	
12.21.4	Deployments			Not Started	
12.21.5	Services			Not Started	
12.21.6	ConfigMaps			Not Started	
12.21.7	Secrets			Not Started	
12.21.8	Health Probes			Not Started	
12.21.9	Resource Requests and Limits			Not Started	
12.21.10	Namespaces			Not Started	
12.22 Kubernetes Networking

We will understand:

Pod
 ↓
Service
 ↓
Ingress
 ↓
Load Balancer

Topics:

pod networking
service discovery
ClusterIP
NodePort
LoadBalancer
ingress
network policies
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.22.1	Pod Networking			Not Started	
12.22.2	Kubernetes Services			Not Started	
12.22.3	Service Discovery			Not Started	
12.22.4	Ingress			Not Started	
12.22.5	Network Policies			Not Started	
12.23 Kubernetes Scaling

We will understand what happens when demand increases.

Traffic ↑
   ↓
Horizontal Pod Autoscaler
   ↓
More Pods

We will distinguish:

Pod Scaling
Node Scaling
Application Scaling
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.23.1	Horizontal Pod Autoscaling			Not Started	
12.23.2	Vertical Pod Autoscaling			Not Started	
12.23.3	Cluster Autoscaling			Not Started	
12.23.4	Scaling Signals			Not Started	
12.23.5	Autoscaling Failure Modes			Not Started	
12.24 Kubernetes Deployments

We will understand:

Version 1
   ↓
Version 2
   ↓
Gradual Replacement

Topics:

rolling updates
rollout status
rollback
deployment strategies
readiness
termination
graceful shutdown
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.24.1	Rolling Deployments			Not Started	
12.24.2	Readiness Probes			Not Started	
12.24.3	Graceful Termination			Not Started	
12.24.4	Rollbacks			Not Started	
12.24.5	Deployment Failure Modes			Not Started	
12.25 Deployment Strategies

We will compare:

Rolling
Blue/Green
Canary
Recreate
Rolling
Old Old Old
 ↓
New Old Old
 ↓
New New Old
 ↓
New New New
Blue/Green
Blue  → Current
Green → New

Traffic switches:
Blue → Green
Canary
95% → Old
 5% → New

then

50% → Old
50% → New

then

100% → New
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.25.1	Rolling Deployment			Not Started	
12.25.2	Blue/Green Deployment			Not Started	
12.25.3	Canary Deployment			Not Started	
12.25.4	Deployment Strategy Tradeoffs			Not Started	
12.26 Database Migrations in Production

Database changes are more dangerous than application deployments.

We will study:

Old Application
      ↓
Migration
      ↓
New Schema
      ↓
New Application

and safer patterns such as:

Expand
   ↓
Migrate
   ↓
Switch
   ↓
Contract
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.26.1	Production Migrations			Not Started	
12.26.2	Backward-Compatible Schema Changes			Not Started	
12.26.3	Expand and Contract			Not Started	
12.26.4	Large Table Migrations			Not Started	
12.26.5	Migration Rollback Problems			Not Started	
12.27 Disaster Recovery

Eventually things go very wrong.

Examples:

Database corruption
Region outage
Accidental deletion
Credential compromise
Bad deployment
Storage failure

We will understand:

backups
restore
RPO
RTO
replication
failover
disaster recovery plans
recovery testing
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.27.1	Disaster Recovery			Not Started	
12.27.2	Backups			Not Started	
12.27.3	Restore Procedures			Not Started	
12.27.4	Recovery Point Objective			Not Started	
12.27.5	Recovery Time Objective			Not Started	
12.27.6	Failover			Not Started	
12.27.7	Recovery Testing			Not Started	
12.28 Multi-Region Architecture

Eventually one region may not be enough.

                 Global Traffic
                       │
             ┌─────────┴─────────┐
             ▼                   ▼
         Region A             Region B
             │                   │
          API + DB             API + DB

We will study:

active/passive
active/active
global routing
regional failover
replication
consistency
data residency
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.28.1	Multi-Region Architecture			Not Started	
12.28.2	Active/Passive			Not Started	
12.28.3	Active/Active			Not Started	
12.28.4	Global Traffic Routing			Not Started	
12.28.5	Cross-Region Replication			Not Started	
12.28.6	Multi-Region Failure Modes			Not Started	
12.29 Cost Engineering

Infrastructure has a cost.

We will learn to reason about:

Compute Cost
Storage Cost
Network Cost
Database Cost
Observability Cost
AI Cost
Operational Cost

A technically elegant architecture that costs 10× more than necessary may be a bad architecture.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.29.1	Cloud Cost Fundamentals			Not Started	
12.29.2	Compute Economics			Not Started	
12.29.3	Storage Economics			Not Started	
12.29.4	Network Costs			Not Started	
12.29.5	Database Costs			Not Started	
12.29.6	Cost Optimization			Not Started	
12.30 Production Operations

Running production is continuous work.

We will establish operational practices around:

deployments
incidents
alerts
on-call
runbooks
maintenance
capacity planning
incident response
postmortems
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
12.30.1	Production Operations			Not Started	
12.30.2	On-Call			Not Started	
12.30.3	Runbooks			Not Started	
12.30.4	Incident Response			Not Started	
12.30.5	Postmortems			Not Started	
12.30.6	Capacity Planning			Not Started	
12.31 Production Failure Exercises

We will deliberately break systems.

Exercise 1 — Kill an API instance
API #1
  X

API #2
API #3

Question:

Does traffic continue normally?

Exercise 2 — Kill Redis
API
 ↓
Redis
 X

Question:

Does the application degrade gracefully?

Exercise 3 — Slow the database
DB latency:
20ms → 2s

Questions:

What happens to API latency?
Do timeouts occur?
Do retries amplify the problem?
Does the queue grow?
Exercise 4 — Deploy a broken version
Version 1 → Healthy

Version 2 → Broken

Questions:

How do we detect it?
How quickly can we rollback?
Can we automatically stop the rollout?
Exercise 5 — Exhaust CPU
CPU
████████████████████ 100%

Questions:

Does autoscaling react?
What signal does it use?
What happens before new capacity arrives?
Exercise 6 — Lose a region
Region A
   X

Region B
   ✓

Questions:

Does traffic fail over?
What data is available?
What consistency guarantees remain?
12.32 Projects
Project 1 — Containerized API

Take the API from earlier phases and package it:

FastAPI
   ↓
Docker Image
   ↓
Container

Include:

non-root user
health checks
environment configuration
graceful shutdown
multi-stage build
Project 2 — Dockerized Production Stack

Build:

             Reverse Proxy
                  │
                  ▼
              API Server
              /        \
             ▼          ▼
         PostgreSQL    Redis

Everything runs through containers.

Project 3 — CI/CD Pipeline

Build:

Git Push
   ↓
Tests
   ↓
Lint
   ↓
Build Image
   ↓
Security Checks
   ↓
Push Registry
   ↓
Deploy
Project 4 — Kubernetes API

Deploy the API to Kubernetes.

Include:

Deployment
Service
Ingress
ConfigMap
Secret
Readiness Probe
Liveness Probe
Resource Limits
Project 5 — Auto-Scaling API

Create:

Load
 ↓
API Pods
 ↓
Metrics
 ↓
Autoscaler
 ↓
More Pods

Then generate load and observe scaling behavior.

Project 6 — Production Deployment Pipeline

Build:

Developer
    ↓
Git
    ↓
CI
    ↓
Container Build
    ↓
Registry
    ↓
Staging
    ↓
Tests
    ↓
Canary
    ↓
Production

Include automatic rollback.

12.33 Phase 12 Capstone
Build and Deploy a Production AI API

Take the AI platform from Phase 11.

Deploy:

                         Internet
                            │
                            ▼
                          DNS
                            │
                            ▼
                           CDN
                            │
                            ▼
                       Load Balancer
                            │
                            ▼
                       API Gateway
                            │
                  ┌─────────┴─────────┐
                  ▼                   ▼
               API Pods            Workers
                  │                   │
        ┌─────────┼─────────┐         │
        ▼         ▼         ▼         ▼
      Redis   PostgreSQL   Queue    AI APIs
                  │                   │
                  ▼                   ▼
               Storage            Model Providers

Deploy it using:

Docker
+
CI/CD
+
Infrastructure as Code
+
Cloud Infrastructure
+
Kubernetes
12.34 Final Production Checklist

Before considering the system production-ready, verify:

Application
 Graceful shutdown
 Health endpoints
 Configuration validation
 Structured logging
 Error handling
 Timeouts
Security
 HTTPS
 Secrets management
 Least privilege
 Authentication
 Authorization
 Network restrictions
 Dependency scanning
Infrastructure
 Containers
 Resource limits
 Load balancing
 Autoscaling
 Persistent storage
 Backups
Deployment
 CI
 Automated tests
 Image versioning
 Staging
 Production deployment
 Rollback strategy
 Database migration strategy
Observability
 Logs
 Metrics
 Traces
 Alerts
 Request IDs
 Health checks
Reliability
 Timeouts
 Retries
 Idempotency
 Rate limiting
 Backpressure
 Failure handling
 Disaster recovery
Operations
 Runbooks
 Incident response
 On-call process
 Backup restoration tested
 Capacity planning
 Cost monitoring
12.35 Phase 12 Milestone

By the end of Phase 12, you should be able to:

understand Linux as the production runtime
reason about application processes
understand containers from first principles
build production Docker images
understand container networking
manage container storage
use image registries
configure DNS
deploy HTTPS/TLS
build CI pipelines
build CD pipelines
manage build artifacts
separate environments
manage secrets safely
understand infrastructure as code
understand cloud primitives
design cloud networking
understand compute options
understand cloud storage
apply IAM principles
understand why Kubernetes exists
deploy applications to Kubernetes
configure Kubernetes networking
configure health checks
autoscale workloads
perform rolling deployments
understand blue/green and canary releases
safely handle database migrations
design disaster recovery
reason about multi-region systems
understand infrastructure costs
operate production systems
respond to incidents
recover from failures

Most importantly:

You should understand infrastructure as another engineering layer of the system, not as a collection of commands to memorize.

Phase 12 Final Mental Model

A production API is now:

                         USERS
                           │
                           ▼
                          DNS
                           │
                           ▼
                          CDN
                           │
                           ▼
                    Load Balancer
                           │
                           ▼
                     API Gateway
                           │
                  ┌────────┴────────┐
                  ▼                 ▼
              API Pods           Workers
                  │                 │
        ┌─────────┼─────────┐       │
        ▼         ▼         ▼       ▼
      Redis    Database    Queue   AI / Jobs
                  │
             ┌────┴────┐
             ▼         ▼
          Storage    Replicas


              INFRASTRUCTURE LAYER
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
      Docker       Kubernetes       Cloud
        │              │              │
        └──────────────┼──────────────┘
                       │
                       ▼
                 CI/CD Pipeline
                       │
                       ▼
                Production


              OPERATIONS LAYER
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
    Monitoring      Logging        Tracing
        │              │              │
        └──────────────┼──────────────┘
                       ▼
                 Incident Response
                       │
                       ▼
                  Recovery

And the complete engineering loop becomes:

Requirements
     ↓
Architecture
     ↓
Implementation
     ↓
Infrastructure
     ↓
Deployment
     ↓
Observe
     ↓
Operate
     ↓
Failure
     ↓
Recover
     ↓
Improve

The goal of Phase 12 is not:

"I know Docker, Kubernetes, and AWS."

It is:

"I understand how software moves from source code to a running production system, what infrastructure supports it, how it is deployed safely, and how engineers operate and recover that system when things go wrong."

```

# Phase 13 — Advanced API Engineering & System Design

> Phase 12 taught us how to deploy and operate production systems.
>
> Phase 13 focuses on the next level: **designing systems that remain correct, reliable, secure, observable, and maintainable as complexity and scale increase.**

At this point, you should already understand:

```text
Computer
   ↓
Operating System
   ↓
Networking
   ↓
HTTP
   ↓
API
   ↓
API Design
   ↓
Database
   ↓
Reliability
   ↓
Scalability
   ↓
Distributed Systems
   ↓
Security
   ↓
AI APIs
   ↓
Production Architecture
   ↓
Deployment & Infrastructure
Now we put everything together.

The goal is to move from:

"I can build and deploy an API."

to:

"I can reason about an entire distributed system and make defensible engineering decisions."

Phase 13 Overview
Area	Focus
System Design	Turning requirements into architecture
Requirements	Functional and non-functional requirements
Capacity Planning	Estimating system requirements
Architecture	Choosing system boundaries
Tradeoffs	Making explicit engineering decisions
Distributed Systems	Reasoning about failure and coordination
Consistency	Understanding data guarantees
Messaging	Designing reliable asynchronous systems
Event-Driven Architecture	Building around events
Data Architecture	Choosing data ownership and flow
Multi-Tenancy	Designing SaaS systems
API Governance	Maintaining APIs across teams
Compatibility	Evolving systems safely
Platform Engineering	Building internal developer platforms
Security Architecture	Security across system boundaries
Reliability	Designing for graceful degradation
Performance	Finding and removing bottlenecks
AI Systems	Designing production AI infrastructure
Cost Architecture	Balancing performance and economics
Technical Leadership	Making and communicating architecture decisions
Architecture Reviews	Evaluating system designs
Capstone	End-to-end production system design
13.1 What Is System Design?

System design is not:

"Draw some boxes and arrows."

It is the process of turning requirements into a system that satisfies constraints.

We will repeatedly use:

Requirements
     ↓
Constraints
     ↓
Assumptions
     ↓
Architecture
     ↓
Tradeoffs
     ↓
Failure Modes
     ↓
Operational Plan

The central question becomes:

Why does this architecture look the way it does?

13.2 Requirements Engineering

Before designing anything, we need to know what we're building.

We will distinguish:

Functional requirements

What the system does.

Example:

Users can upload documents.
Users can search documents.
Users can ask questions about documents.
Non-functional requirements

How the system must behave.

Example:

99.9% availability
p95 latency < 500ms
10,000 requests/second
Data encrypted at rest

We will study:

functional requirements
non-functional requirements
constraints
assumptions
dependencies
acceptance criteria
SLIs
SLOs
SLAs
Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
13.2.1	Functional Requirements			Not Started	
13.2.2	Non-Functional Requirements			Not Started	
13.2.3	Constraints			Not Started	
13.2.4	Assumptions			Not Started	
13.2.5	Acceptance Criteria			Not Started	
13.2.6	SLIs			Not Started	
13.2.7	SLOs			Not Started	
13.2.8	SLAs			Not Started	
13.3 Capacity Planning

Before building a system, estimate its scale.

For example:

10 million users
        ↓
1 million daily active users
        ↓
100,000 requests/minute
        ↓
~1,667 requests/second

We will learn to estimate:

requests per second
peak traffic
storage growth
database size
bandwidth
memory
CPU
queue throughput
concurrency

We will deliberately use approximate calculations.

The goal is not mathematical perfection.

The goal is:

Knowing whether your architecture is in the right order of magnitude.

Topics
Seq.	Topic	Start Date	Finish Date	Status	Practical Work
13.3.1	Traffic Estimation			Not Started	
13.3.2	Peak Traffic			Not Started	
13.3.3	Storage Estimation			Not Started	
13.3.4	Bandwidth Estimation			Not Started	
13.3.5	CPU Estimation			Not Started	
13.3.6	Memory Estimation			Not Started	
13.3.7	Capacity Headroom			Not Started	
13.4 Bottleneck Analysis

Every system has constraints.

Request
   ↓
API
   ↓
Database
   ↓
Cache
   ↓
External Service

One component eventually becomes the limiting factor.

We will learn to ask:

What is the bottleneck?

and:

What happens when the bottleneck reaches capacity?

Topics include:

CPU bottlenecks
memory bottlenecks
database bottlenecks
network bottlenecks
lock contention
queue bottlenecks
external API bottlenecks
13.5 Architecture Tradeoffs

There is rarely a universally correct architecture.

We will explicitly evaluate:

Option A
   ↓
Advantages
   ↓
Disadvantages
   ↓
Failure Modes
   ↓
Operational Cost
   ↓
Complexity

Examples:

SQL vs NoSQL
Sync vs Async
REST vs RPC
Cache vs Database
Queue vs Direct Call
Monolith vs Microservices
Strong Consistency vs Eventual Consistency

The goal is to stop asking:

"What is the best architecture?"

and start asking:

"Best for which requirements and constraints?"

13.6 Monoliths

We will challenge the idea that monolith = bad architecture.

A well-designed modular monolith can be extremely effective.

┌───────────────────────────────┐
│          Application          │
│                               │
│ Users │ Billing │ Documents   │
│       │         │             │
│       └─────────┴─────────────│
│              Database         │
└───────────────────────────────┘

We will study:

modular monoliths
internal boundaries
modules
dependency rules
transaction boundaries
extraction strategies
13.7 Microservices

Then we will understand why teams introduce service boundaries.

                 API Gateway
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
      Users         Billing       Documents
        │             │             │
        ▼             ▼             ▼
      DB A           DB B          DB C

We will examine:

service boundaries
ownership
service communication
data ownership
deployment independence
operational complexity
distributed transactions
service discovery

Most importantly:

Microservices are not automatically more scalable or more reliable.

13.8 Service Boundaries

A major system-design skill is deciding where boundaries belong.

We will study:

business capabilities
bounded contexts
ownership
coupling
cohesion
data ownership
transaction boundaries
deployment boundaries

We will ask:

Should this be another service, another module, or just another function?

13.9 Distributed Transactions

Once data lives across services:

Service A
   │
   ▼
Database A

Service B
   │
   ▼
Database B

A single business operation may span multiple systems.

We will study:

two-phase commit
distributed transactions
sagas
compensating actions
orchestration
choreography
transactional outbox

Example:

Create Order
     ↓
Reserve Inventory
     ↓
Charge Payment
     ↓
Create Shipment

What happens if payment succeeds but shipment creation fails?

That's the real problem.

13.10 Transactional Outbox

We will study the classic problem:

Database Write
      +
Message Publish

What happens if:

Database succeeds
      ↓
Application crashes
      ↓
Message never published

The transactional outbox pattern gives us a way to reason about this.

Application
    │
    ├──── Database Transaction
    │          │
    │          ├── Business Data
    │          └── Outbox Event
    │
    ▼
Outbox Processor
    ↓
Message Broker
13.11 Event-Driven Architecture

Instead of directly calling another service:

Service A
   ↓
Service B

we can publish an event:

Service A
   ↓
Event
   ↓
Message Broker
   ├──── Service B
   ├──── Service C
   └──── Service D

We will study:

events
commands
consumers
producers
brokers
topics
partitions
consumer groups
delivery guarantees
ordering
replay
13.12 Event Design

An event should represent something meaningful.

Example:

{
  "event_type": "document.processed",
  "event_id": "evt_123",
  "occurred_at": "2026-08-26T10:30:00Z",
  "document_id": "doc_456"
}

We will study:

event naming
event schemas
event versioning
event metadata
correlation IDs
causation IDs
schema compatibility
13.13 Message Delivery Semantics

We will deeply understand:

At-most-once
At-least-once
Effectively-once

Especially:

Why "exactly once" is much harder than it sounds.

We will explore:

duplicate messages
acknowledgements
retries
deduplication
idempotent consumers
poison messages
dead-letter queues
13.14 Ordering

Distributed systems often care about ordering.

Example:

Account Created
      ↓
Account Updated
      ↓
Account Deleted

What happens if events arrive:

Updated
Deleted
Created

We will study:

ordering guarantees
partition ordering
sequence numbers
timestamps
causal ordering
reordering
13.15 Consistency Models

We will go deeper than:

"Eventually consistent."

We will understand:

strong consistency
eventual consistency
read-after-write consistency
monotonic reads
causal consistency
session consistency

And ask:

What does the user actually need to observe?

13.16 Caching Architecture

Caching is not simply:

if cache:
    return cache

We will study:

cache-aside
read-through
write-through
write-behind
TTL
invalidation
cache stampede
cache penetration
cache avalanche
negative caching

The classic question:

How do you keep cached data correct?

13.17 Rate Limiting Architecture

We will move beyond simple middleware.

We will design rate limiting for:

User
API Key
Tenant
IP
Endpoint
Model
Organization

Algorithms include:

fixed window
sliding window
token bucket
leaky bucket

And we will consider:

distributed counters
Redis
fairness
burst traffic
quotas
enforcement points
13.18 Multi-Tenancy

Modern SaaS systems often serve many organizations.

                    SaaS API
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
     Tenant A       Tenant B       Tenant C

We will study:

Shared database
tenant_id
Separate schema
Tenant A → Schema A
Tenant B → Schema B
Separate database
Tenant A → DB A
Tenant B → DB B

And evaluate:

isolation
cost
scaling
security
migrations
noisy neighbors
13.19 Tenant Isolation

We will treat tenant isolation as a security boundary.

Questions:

Can Tenant A ever read Tenant B's data?

Can one tenant consume all system resources?

Can tenant-specific credentials cross boundaries?

Topics:

row-level isolation
authorization boundaries
resource quotas
tenant-aware caching
tenant-aware queues
tenant-aware observability
13.20 API Governance

As organizations grow, APIs multiply.

Team A → API
Team B → API
Team C → API
Team D → API

Without governance:

Different conventions
Different errors
Different authentication
Different versioning
Different documentation

We will study:

API standards
naming conventions
error formats
pagination standards
authentication standards
versioning
documentation
API review
13.21 API Evolution

APIs live for years.

We will study:

Version 1
   ↓
Version 2
   ↓
Version 3

without breaking existing clients.

Topics:

additive changes
breaking changes
field removal
field renaming
enum evolution
schema compatibility
deprecation
migration strategies
13.22 Backwards Compatibility

We will examine:

What does it actually mean for an API change to be backwards compatible?

Examples:

Adding an optional field

may be safe.

But:

Changing a field type

may break clients.

We will study:

request compatibility
response compatibility
semantic compatibility
behavioral compatibility
13.23 Platform Engineering

Large engineering organizations eventually need internal platforms.

Instead of every team independently solving:

Deployment
Observability
Authentication
Infrastructure
Secrets
Databases

a platform team provides standardized capabilities.

              Internal Platform
                     │
        ┌────────────┼────────────┐
        ▼            ▼            ▼
     Deploy       Observe       Secrets
        │            │            │
        └────────────┼────────────┘
                     ▼
                  Teams

We will study:

developer platforms
golden paths
internal APIs
service templates
self-service infrastructure
platform abstractions
13.24 Security Architecture

We will move beyond endpoint security.

Security becomes a property of the entire architecture.

User
 ↓
Identity
 ↓
Gateway
 ↓
Service
 ↓
Database
 ↓
Storage

Every boundary asks:

What is trusted here?

We will study:

trust boundaries
threat modeling
attack surfaces
privilege boundaries
identity propagation
service authentication
authorization architecture
secret management
data protection
13.25 Threat Modeling

For every major system:

Assets
  ↓
Threats
  ↓
Attack Surface
  ↓
Controls
  ↓
Residual Risk

We will study:

STRIDE
trust boundaries
threat actors
attack paths
abuse cases
mitigations
13.26 Zero Trust Architecture

We will examine the principle:

Never assume that network location automatically implies trust.

Instead:

Request
   ↓
Identity
   ↓
Authentication
   ↓
Authorization
   ↓
Policy
   ↓
Resource

We will apply this to:

service-to-service communication
internal APIs
cloud environments
multi-tenant systems
13.27 Performance Engineering

We will learn to approach performance scientifically.

Measure
   ↓
Profile
   ↓
Identify Bottleneck
   ↓
Change
   ↓
Measure Again

Topics:

latency
throughput
concurrency
CPU profiling
memory profiling
database profiling
network profiling
load testing
benchmarking
13.28 Tail Latency

Average latency can be misleading.

Example:

p50 = 50ms
p95 = 100ms
p99 = 2s

Most requests are fast.

But some users experience extremely slow requests.

We will understand:

p50
p90
p95
p99
p99.9
tail latency
coordinated omission
latency amplification
13.29 Performance at Scale

Consider:

Client
  ↓
API
  ↓
Service A
  ↓
Service B
  ↓
Database

If each dependency has latency:

50ms
+
100ms
+
200ms

the request may already be slow.

If dependencies are called sequentially:

A → B → C

latency accumulates.

If independent work can happen concurrently:

       ┌→ B
A ─────┤
       └→ C

we may reduce latency.

We will study these tradeoffs.

13.30 Backpressure

When producers are faster than consumers:

Producer
██████████████████
        ↓
      Queue
        ↓
Consumer
████

the queue grows.

Eventually:

Memory
   ↓
Full
   ↓
Failure

We will study:

bounded queues
admission control
load shedding
flow control
consumer scaling
queue limits
13.31 Graceful Degradation

A strong system does not always need to return the perfect response.

Instead:

Full Capability
      ↓
Dependency Failure
      ↓
Reduced Capability

Examples:

Recommendation service unavailable
        ↓
Return popular items
AI provider unavailable
        ↓
Fallback model
Analytics unavailable
        ↓
Continue core transaction

We will learn how to design this intentionally.

13.32 Dependency Management

Every external dependency introduces risk.

API
 │
 ├── Database
 ├── Redis
 ├── Payment Provider
 ├── Email Provider
 └── AI Provider

For each dependency we will ask:

What happens if it is slow?
What happens if it is unavailable?
Can we retry?
Should we retry?
Can we fallback?
Should we cache?
Can we operate without it?
13.33 AI System Architecture

We will now design AI systems as distributed systems.

Example:

                       Client
                          │
                          ▼
                         API
                          │
             ┌────────────┼────────────┐
             ▼            ▼            ▼
        Auth/Quota      RAG          Routing
                            │
                    ┌───────┼───────┐
                    ▼       ▼       ▼
                 Vector   Search  Documents
                    │
                    ▼
                  LLM
                    │
             ┌──────┴──────┐
             ▼             ▼
          Streaming     Validation
13.34 AI Provider Routing

A production AI system may have:

                AI Gateway
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
     Model A      Model B      Model C

We will study routing based on:

cost
latency
quality
availability
context window
capability
region
quota
13.35 AI Fallbacks

Example:

Primary Model
      │
      X
      ↓
Fallback Model
      │
      X
      ↓
Cached / Reduced Response

We will reason about:

provider failures
rate limits
model outages
quota exhaustion
fallback quality
retry storms
cost explosions
13.36 AI Cost Architecture

AI systems introduce a unique resource:

Tokens

We will study:

token budgets
context limits
cost per request
model selection
prompt compression
caching
batching
routing
quotas
tenant budgets
13.37 AI Observability

Traditional observability:

Latency
Errors
CPU
Memory

AI systems additionally require:

Tokens
Model
Prompt Version
Completion
Cost
Latency
Quality
Evaluation

We will design AI-specific telemetry.

13.38 RAG Architecture at Scale

We will move from:

Upload
 ↓
Chunk
 ↓
Embed
 ↓
Store

to:

             Document Ingestion
                     │
                     ▼
                 Processing
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
      Object Store          Metadata DB
          │
          ▼
      Chunking
          │
          ▼
     Embeddings
          │
          ▼
      Vector DB
          │
          ▼
       Retrieval
          │
          ▼
        Rerank
          │
          ▼
         LLM

We will consider:

ingestion pipelines
incremental updates
document versioning
deletion
re-indexing
retrieval quality
tenant isolation
vector database scaling
13.39 Long-Running Workflows

Some operations cannot finish inside a normal HTTP request.

POST /documents/process

Instead:

Request
   ↓
Create Job
   ↓
202 Accepted
   ↓
Queue
   ↓
Worker
   ↓
Processing
   ↓
Completed

We will design:

job state machines
queues
retries
checkpoints
cancellation
progress tracking
idempotency
recovery
13.40 Workflow State Machines

Instead of arbitrary status strings:

"processing"
"maybe_done"
"failed?"

we define explicit states:

PENDING
   ↓
RUNNING
   ↓
COMPLETED

RUNNING
   ↓
FAILED
   ↓
RETRYING
   ↓
RUNNING

We will study:

state transitions
valid transitions
invalid transitions
terminal states
retries
compensation
13.41 Architecture Documentation

A strong engineer should be able to communicate architecture.

We will learn to create:

architecture diagrams
sequence diagrams
component diagrams
deployment diagrams
data-flow diagrams
threat models
decision records
13.42 Architecture Decision Records

Important architecture decisions should be documented.

Example:

# ADR-007

Decision:
Use asynchronous processing for document ingestion.

Context:
Document processing can take several minutes.

Alternatives:
1. Synchronous HTTP request
2. Background thread
3. Durable job queue

Decision:
Use durable queue + worker.

Reason:
Supports retries, persistence, scaling, and recovery.

We will learn how to document:

context
decision
alternatives
tradeoffs
consequences
13.43 Design Reviews

You will regularly receive requirements.

You will design the system before seeing my answer.

For example:

Design a document processing platform for 10 million users.

You will provide:

Requirements
     ↓
Capacity
     ↓
API
     ↓
Data Model
     ↓
Architecture
     ↓
Failure Modes
     ↓
Scaling
     ↓
Security
     ↓
Observability
     ↓
Deployment

Then we critique it.

13.44 System Design Interview Skills

We will not optimize for memorized interview answers.

Instead, we will practice the underlying reasoning process.

A strong design discussion should look like:

Clarify Requirements
        ↓
Estimate Scale
        ↓
Define APIs
        ↓
Model Data
        ↓
Draw Architecture
        ↓
Identify Bottlenecks
        ↓
Identify Failure Modes
        ↓
Discuss Tradeoffs
        ↓
Improve Design
13.45 Advanced Failure Exercises

We will deliberately introduce failures.

Exercise 1 — Duplicate Event
PaymentSucceeded
PaymentSucceeded

Question:

Does the system charge the customer twice?

Exercise 2 — Out-of-Order Events
UserDeleted
UserUpdated

Question:

What state should the system end in?

Exercise 3 — Database Slowdown
DB:
20ms → 2s

Question:

How does the system behave under latency rather than complete failure?

Exercise 4 — Queue Explosion
Producer:
10,000 jobs/sec

Consumer:
2,000 jobs/sec

Question:

What happens after ten minutes?

Exercise 5 — AI Provider Outage
Provider A
    X

Question:

Can the AI platform continue operating?

Exercise 6 — Tenant Abuse
Tenant A
████████████████████

Question:

Can one customer consume all system resources?

Exercise 7 — Regional Failure
Region A
   X

Region B
   ✓

Question:

What happens to reads, writes, and in-flight requests?

13.46 Projects
Project 1 — Multi-Tenant SaaS API

Build:

Organizations
Users
Roles
Projects
Documents
Jobs
API Keys
Usage
Quotas

Include:

tenant isolation
RBAC
rate limiting
quotas
audit logs
Project 2 — Event-Driven Document Platform

Build:

Upload
  ↓
Document Service
  ↓
Outbox
  ↓
Message Broker
  ↓
Processing Workers
  ↓
Embeddings
  ↓
Vector DB
  ↓
Search

Include:

retries
idempotency
dead-letter queue
event versioning
observability
Project 3 — AI Gateway

Build:

Client
  ↓
AI Gateway
  ↓
Authentication
  ↓
Quota
  ↓
Model Router
  ├── Provider A
  ├── Provider B
  └── Provider C

Include:

model routing
fallbacks
rate limits
token budgets
cost tracking
streaming
provider health
Project 4 — Workflow Engine

Build a system capable of:

Create Job
   ↓
Run Step 1
   ↓
Run Step 2
   ↓
Run Step 3
   ↓
Complete

Support:

retries
timeouts
cancellation
checkpoints
recovery
idempotency
state transitions
13.47 Phase 13 Capstone
Design a Production-Scale AI Platform

You will receive requirements such as:

10 million registered users

1 million monthly active users

100,000 organizations

100 million documents

10,000 requests/sec peak

AI requests may take several minutes

Users require streaming responses

Documents must be searchable

Multiple AI providers must be supported

Customers have usage quotas

The system must tolerate provider failures

The platform must support multi-region deployment

You must design:

                    Global Users
                         │
                         ▼
                        DNS
                         │
                         ▼
                    Global Routing
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
           Region A              Region B
              │                     │
         ┌────┴────┐           ┌────┴────┐
         ▼         ▼           ▼         ▼
       API       Workers      API       Workers
         │         │           │         │
         └────┬────┘           └────┬────┘
              │                     │
       ┌──────┼──────┐       ┌──────┼──────┐
       ▼      ▼      ▼       ▼      ▼      ▼
      DB    Redis   Queue    DB    Redis   Queue
       │
       ▼
    Storage
       │
       ▼
   Vector DB
       │
       ▼
  AI Gateway
       │
   ┌───┼────┐
   ▼   ▼    ▼
 Model A B  C

But you will not start by drawing this.

You will start with:

Requirements
     ↓
Assumptions
     ↓
Capacity Estimates
     ↓
Constraints
     ↓
Architecture

Then justify every major component.

13.48 Phase 13 Final Review

By the end of Phase 13, you should be able to:

translate requirements into architecture
distinguish functional and non-functional requirements
estimate system capacity
identify bottlenecks
reason about tradeoffs
design modular monoliths
design microservices
define service boundaries
reason about distributed transactions
use transactional outbox patterns
design event-driven systems
understand message delivery semantics
reason about event ordering
understand consistency models
design caching systems
design distributed rate limiting
design multi-tenant systems
enforce tenant isolation
govern APIs across teams
evolve APIs safely
understand platform engineering
perform threat modeling
design trust boundaries
apply zero-trust principles
profile and optimize systems
reason about tail latency
design backpressure
design graceful degradation
manage external dependencies
design AI gateways
route between AI providers
design AI fallbacks
control AI costs
observe AI systems
design RAG systems at scale
design long-running workflows
model workflow state machines
document architecture decisions
conduct architecture reviews
defend engineering decisions
Phase 13 Final Mental Model

At this point, the engineering mindset becomes:

                    REQUIREMENTS
                         │
                         ▼
                    CONSTRAINTS
                         │
                         ▼
                  CAPACITY ESTIMATE
                         │
                         ▼
                    ARCHITECTURE
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
        APIs           Data          Infrastructure
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                   IMPLEMENTATION
                         │
                         ▼
                    DEPLOYMENT
                         │
                         ▼
                    OBSERVABILITY
                         │
                         ▼
                      FAILURE
                         │
                         ▼
                      RECOVERY
                         │
                         ▼
                      TRADEOFF
                         │
                         ▼
                     IMPROVEMENT

The final goal is no longer:

"Can you build an API?"

It is:

"Given ambiguous requirements, constraints, scale, failures, security concerns, and operational realities, can you design a system, explain your decisions, identify its weaknesses, and improve it?"

That is the level we are targeting.
```
# Phase 14 — Engineering Mastery & Architecture Judgment

> Phase 13 focused on advanced system design.
>
> Phase 14 is about turning that knowledge into **engineering judgment**.
>
> The goal is no longer simply to know technologies, patterns, or architectures.
>
> The goal is to become someone who can look at an unfamiliar system, understand it, challenge it, improve it, and make sound engineering decisions under real-world constraints.

---

# Phase 14 Overview

| Area | Focus |
|---|---|
| Engineering Judgment | Making decisions under uncertainty |
| Architecture Review | Critiquing existing systems |
| Legacy Systems | Understanding and modernizing old systems |
| Refactoring | Improving systems safely |
| Technical Debt | Managing engineering tradeoffs |
| Failure Analysis | Learning from incidents |
| Incident Response | Operating during production failures |
| Reliability | Designing resilient systems |
| Performance | Diagnosing real bottlenecks |
| Security | Thinking like an attacker and defender |
| Data | Understanding correctness and ownership |
| APIs | Long-term API evolution |
| Distributed Systems | Advanced failure reasoning |
| AI Engineering | Production AI system judgment |
| Testing Strategy | Testing for confidence |
| Developer Experience | Building systems engineers can use safely |
| Technical Leadership | Communicating technical decisions |
| Architecture Governance | Maintaining architectural consistency |
| Engineering Economics | Cost vs reliability vs complexity |
| Capstone | Full architecture assessment |

---

# 14.1 Engineering Judgment

Engineering is rarely:

```text
Problem
   ↓
Correct Answer
More often:

Problem
   ↓
Constraints
   ↓
Incomplete Information
   ↓
Possible Solutions
   ↓
Tradeoffs
   ↓
Decision

We will learn to distinguish:

facts
assumptions
constraints
opinions
tradeoffs
risks
unknowns

The key question becomes:

What do we know, what do we assume, and what could invalidate our decision?

14.2 Decision Making Under Uncertainty

Real systems rarely give us perfect information.

We will study:

incomplete requirements
uncertain traffic
unknown failure rates
evolving product requirements
changing infrastructure
unknown future scale
vendor dependencies

Instead of pretending uncertainty doesn't exist, we will explicitly document it.

Known
  ↓
Assumed
  ↓
Unknown
  ↓
Risk
  ↓
Mitigation
14.3 Architecture Review

We will learn how to review an existing architecture.

Given:

Client
  ↓
Gateway
  ↓
API
  ↓
Services
  ↓
Database
  ↓
Queue

we will ask:

Correctness
Can data become inconsistent?
Can requests be duplicated?
Can events be lost?
Reliability
What happens when dependencies fail?
What happens during partial failure?
Scalability
What is the bottleneck?
What happens at 10× traffic?
Security
What are the trust boundaries?
Can tenants access each other's data?
Operability
Can engineers diagnose failures?
Cost
What is unnecessarily expensive?
14.4 Architecture Smells

We will learn to identify architectural warning signs.

Examples:

Everything depends on everything.
One database transaction spans multiple services.
Every failure triggers a retry.
No timeout exists for external calls.
Critical state exists only in memory.
Nobody knows who owns the service.

These aren't automatically proof of bad architecture.

They are signals requiring investigation.

14.5 Legacy Systems

Real engineering often means working with systems you didn't build.

We will learn to approach legacy systems systematically.

Unknown System
      ↓
Observe
      ↓
Map
      ↓
Understand
      ↓
Measure
      ↓
Identify Risk
      ↓
Improve Incrementally

Topics:

legacy APIs
undocumented behavior
tightly coupled systems
old databases
brittle deployments
hidden dependencies
tribal knowledge
14.6 Reverse Engineering Systems

Given an unfamiliar codebase, we will learn to determine:

Entry Points
     ↓
Request Flow
     ↓
Business Logic
     ↓
Data Access
     ↓
External Dependencies
     ↓
Side Effects

We will practice answering:

"What actually happens when this endpoint is called?"

without relying solely on documentation.

14.7 Refactoring

Refactoring means improving internal structure without changing intended behavior.

We will study:

extracting modules
reducing coupling
improving cohesion
simplifying interfaces
dependency inversion
removing duplication
separating responsibilities
incremental refactoring

The rule:

Don't rewrite everything just because you can.

14.8 Safe Refactoring

Large refactors can introduce large risks.

We will use:

Understand
   ↓
Characterize Existing Behavior
   ↓
Add Safety Tests
   ↓
Make Small Change
   ↓
Verify
   ↓
Repeat

We will study:

characterization tests
feature flags
incremental migration
strangler pattern
dual writes
shadow traffic
rollback strategies
14.9 Strangler Architecture

A common legacy migration strategy:

              Client
                │
                ▼
             Gateway
                │
       ┌────────┴────────┐
       ▼                 ▼
   New Service       Legacy System
       │                 │
       └────────┬────────┘
                ▼
              Data

Over time:

Legacy
██████████████████

New
████

becomes:

Legacy
████

New
████████████████████

We will understand when this approach works and when it doesn't.

14.10 Technical Debt

Technical debt isn't simply:

"Bad code."

It can be:

deliberate
accidental
strategic
architectural
operational
documentation debt
testing debt
infrastructure debt

We will learn to distinguish:

Useful Shortcut
      vs
Dangerous Debt

and ask:

What interest is this debt accumulating?

14.11 Technical Debt Management

We will learn how to prioritize debt.

For each item:

Impact
+
Frequency
+
Risk
+
Cost of Fix
+
Future Growth

Example:

Small ugly function
       ↓
Low risk

Unreliable payment workflow
       ↓
High risk

Not all technical debt deserves equal attention.

14.12 Incident Management

Production systems fail.

We will learn how to respond when they do.

Detect
  ↓
Assess
  ↓
Contain
  ↓
Mitigate
  ↓
Recover
  ↓
Investigate
  ↓
Learn
  ↓
Improve

Topics:

incident detection
severity
incident command
communication
mitigation
rollback
escalation
recovery
14.13 Incident Response

Example:

Database latency
       ↓
API latency increases
       ↓
Timeouts increase
       ↓
Retries increase
       ↓
Database becomes worse
       ↓
System collapses

We will learn to identify these feedback loops.

The goal isn't merely:

"Fix the database."

It is:

Stop the cascading failure first.

14.14 Cascading Failures

One component fails:

Service A
   ↓
Service B
   X

Then:

Timeout
   ↓
Retry
   ↓
More Requests
   ↓
More Load
   ↓
More Timeout

We will study:

retry amplification
connection exhaustion
thread exhaustion
queue buildup
memory pressure
cascading timeouts
dependency collapse
14.15 Postmortems

After an incident:

What happened?
Why did it happen?
Why wasn't it detected?
Why wasn't it prevented?
Why wasn't recovery faster?

We will learn to write blameless postmortems.

A good postmortem focuses on:

System Conditions
      ↓
Failure Mechanism
      ↓
Detection
      ↓
Response
      ↓
Improvements

Not:

"Who made the mistake?"

14.16 Reliability Engineering

Reliability is not:

"The system never fails."

It is:

The system behaves acceptably despite failures.

We will study:

availability
durability
reliability
resilience
recoverability
fault tolerance
graceful degradation
14.17 Error Budgets

If a service has an SLO:

99.9% availability

then some amount of failure is expected.

We will understand:

SLO
 ↓
Error Budget
 ↓
Engineering Decisions

For example:

Should we spend this sprint improving reliability or shipping a feature?

Reliability becomes an engineering resource that can be managed.

14.18 Recovery Engineering

Failure isn't complete until recovery is considered.

We will study:

backups
restore procedures
disaster recovery
RTO
RPO
failover
data recovery
rollback
regional recovery

Important distinction:

Backup exists
     ≠
Backup can be restored

We will test recovery rather than assuming it works.

14.19 Disaster Recovery

We will design for:

Single-instance failure
Instance A
   X
Instance B
   ✓
Zone failure
Zone A
   X

Zone B
   ✓
Region failure
Region A
   X

Region B
   ✓

And ask:

What data is lost?

How long does recovery take?

14.20 Data Correctness

A system can be available and fast while still being wrong.

We will study:

invariants
consistency
validation
constraints
transactional correctness
duplicate prevention
reconciliation
auditability

Example:

Account Balance
    +
Transactions
    =
Correct State

What happens if those disagree?

14.21 Reconciliation Systems

Sometimes correctness is achieved by periodically comparing systems.

System A
   │
   │
   ▼
Compare
   ▲
   │
System B

We will study:

reconciliation jobs
consistency checks
drift detection
repair workflows
audit trails

This is especially important for:

payments
billing
inventory
financial systems
distributed workflows
14.22 API Lifecycle Management

An API may live for many years.

We will study:

Design
  ↓
Launch
  ↓
Adoption
  ↓
Evolution
  ↓
Deprecation
  ↓
Migration
  ↓
Retirement

Topics:

API ownership
documentation
versioning
deprecation
migration
compatibility
client communication
14.23 Contract Testing

Instead of only testing services individually:

Service A
   ↓
Service B

we verify their contract.

We will study:

consumer-driven contracts
schema validation
compatibility testing
integration boundaries
14.24 Testing Strategy

Testing isn't:

"Write lots of tests."

We will instead ask:

What uncertainty does this test remove?

Testing layers:

Unit
 ↓
Component
 ↓
Integration
 ↓
Contract
 ↓
End-to-End
 ↓
Load
 ↓
Failure

Each layer has a different purpose.

14.25 Property-Based Testing

Instead of testing only:

input = 5
output = 25

we test properties:

For every valid input:
result >= 0

We will study:

invariants
generators
shrinking
stateful testing
API property testing
14.26 Concurrency Testing

Concurrency bugs can be extremely difficult to reproduce.

We will investigate:

Request A
   │
   ├── Read
   │
Request B
   │
   ├── Read
   │
Request A
   │
   └── Write
   │
Request B
   │
   └── Write

Questions:

Which update wins?

Can data be lost?

Can a race condition occur?

14.27 Chaos Engineering

We will intentionally introduce failures.

Examples:

Kill instance
Add latency
Drop network packets
Make database unavailable
Exhaust resources

The goal:

Discover weaknesses before production does.

14.28 Developer Experience

Engineering systems should also be designed for the engineers who use them.

We will study:

local development
environment setup
documentation
tooling
service templates
debugging
test environments
deployment workflows
internal APIs

A system that is technically reliable but impossible to develop against is still expensive.

14.29 Golden Paths

Instead of forcing every engineer to understand infrastructure:

Developer
   ↓
Create Service
   ↓
Standard Template
   ↓
CI/CD
   ↓
Observability
   ↓
Deployment

We will learn how platforms can provide safe defaults without removing engineering flexibility.

14.30 Engineering Economics

Engineering decisions have costs.

We will evaluate:

Performance
Reliability
Complexity
Engineering Time
Infrastructure Cost
Operational Cost

Example:

Architecture A
Cheap
Simple
Less resilient

Architecture B
Expensive
Complex
Highly resilient

Neither is universally correct.

The correct decision depends on requirements.

14.31 Build vs Buy

We will learn how to evaluate:

Build
vs
Buy
vs
Open Source
vs
Managed Service

Questions:

Does this differentiate the product?
What is the operational burden?
What is the migration cost?
What happens if the vendor fails?
What happens if pricing changes?
Can we replace it later?
14.32 Vendor Lock-In

We will distinguish:

Useful Abstraction
      vs
Unnecessary Abstraction

We will study:

cloud lock-in
database lock-in
AI provider lock-in
proprietary APIs
portability
migration costs

The goal isn't to eliminate lock-in.

The goal is:

Know where you are locked in and whether that is acceptable.

14.33 AI Engineering Judgment

AI systems require additional reasoning.

We will examine:

Quality
+
Latency
+
Cost
+
Safety
+
Reliability
+
Observability

An architecture that maximizes model quality may be unacceptable if:

Cost = $10/request
Latency = 30 seconds

Likewise, the cheapest model may be unacceptable if quality is too low.

14.34 AI Evaluation

We will study:

offline evaluation
online evaluation
golden datasets
regression tests
human evaluation
automated evaluation
hallucination measurement
retrieval evaluation
prompt regression

The key principle:

AI systems must be evaluated, not merely tested for HTTP correctness.

14.35 AI Safety and Failure Handling

We will examine:

unsafe outputs
prompt injection
data leakage
tool misuse
excessive permissions
model hallucinations
unreliable tool calls
provider failures

Architecture should assume:

The model can be wrong.

14.36 AI Agents as Distributed Systems

An agent may look like:

User
 ↓
Agent
 ↓
Reasoning
 ├── Tool A
 ├── Tool B
 ├── Database
 └── External API
 ↓
Final Response

We will treat this as a distributed workflow.

Questions:

What if a tool fails?
What if the model loops?
What if a tool returns malicious data?
What if execution takes too long?
What if the same tool is called repeatedly?
14.37 Tool Authorization

An AI agent should not automatically have unrestricted access.

We will design:

Model
 ↓
Tool Request
 ↓
Policy
 ↓
Authorization
 ↓
Validation
 ↓
Execution

This separates:

What the model wants to do

from:

What the system allows it to do.

14.38 Architecture as a Living System

Architecture is not finished after deployment.

Real systems evolve:

Requirements
    ↓
Architecture
    ↓
Implementation
    ↓
Production
    ↓
Observations
    ↓
New Constraints
    ↓
Architecture Changes

We will learn to treat architecture as an evolving feedback loop.

14.39 Architecture Fitness Functions

Instead of relying only on opinions, we can define measurable properties.

Examples:

p95 latency < 500ms
No cross-tenant data access
Deployment < 15 minutes
Error rate < 0.1%

Architecture decisions can then be validated against these properties.

14.40 Final Engineering Framework

For any significant engineering problem, we will use:

1. Understand the Problem
          ↓
2. Clarify Requirements
          ↓
3. Identify Constraints
          ↓
4. State Assumptions
          ↓
5. Estimate Scale
          ↓
6. Define Correctness
          ↓
7. Design the Simplest Viable Architecture
          ↓
8. Identify Failure Modes
          ↓
9. Analyze Security
          ↓
10. Analyze Performance
          ↓
11. Analyze Operational Complexity
          ↓
12. Analyze Cost
          ↓
13. Identify Tradeoffs
          ↓
14. Define Observability
          ↓
15. Define Recovery
          ↓
16. Test the Design
          ↓
17. Revisit Assumptions
14.41 Capstone — Architecture Review

Instead of only building a system, you will receive an existing architecture.

Example:

                         Clients
                            │
                            ▼
                       API Gateway
                            │
                            ▼
                       API Service
                       /    |     \
                      /     |      \
                     ▼      ▼       ▼
                  Redis   PostgreSQL  LLM
                            │
                            ▼
                          Queue
                            │
                            ▼
                         Workers

You will be asked to identify:

architectural weaknesses
scaling bottlenecks
reliability risks
security risks
data consistency problems
observability gaps
cost problems
operational risks
unnecessary complexity

Then propose improvements.

14.42 Capstone — Production Incident

You will receive an incident such as:

09:00 — Normal traffic

09:07 — Database latency increases

09:08 — API latency increases

09:09 — Retries increase

09:10 — Queue depth increases

09:12 — Workers exhaust connections

09:14 — Error rate reaches 30%

09:16 — AI requests begin timing out

You must determine:

What happened?
Why did it cascade?
What should be done immediately?
What should be changed permanently?
14.43 Capstone — Legacy Migration

Given:

Large Monolith
      │
      ├── Users
      ├── Billing
      ├── Documents
      ├── Search
      └── Notifications

You must design a migration strategy toward:

Users
Billing
Documents
Search
Notifications

without:

taking the system offline
losing data
breaking clients
performing an unsafe big-bang rewrite
14.44 Capstone — AI Platform Review

You will review an AI platform supporting:

10M users
100K organizations
100M documents
Multiple model providers
Streaming
RAG
Tool calling
Background jobs
Multi-region deployment

You will evaluate:

Architecture
Data
APIs
Security
Reliability
Scalability
AI quality
Cost
Observability
Operations
14.45 Phase 14 Final Review

By the end of Phase 14, you should be able to:

reason under uncertainty
review unfamiliar architectures
identify architectural smells
understand legacy systems
reverse engineer unfamiliar codebases
refactor safely
manage technical debt
respond to production incidents
analyze cascading failures
write useful postmortems
design recovery strategies
reason about data correctness
build reconciliation systems
manage API lifecycles
design contract tests
create testing strategies
test concurrent systems
use chaos engineering
improve developer experience
design platform capabilities
evaluate build vs buy decisions
reason about vendor lock-in
evaluate AI systems
design AI evaluation strategies
secure AI agents and tools
use architecture fitness functions
conduct architecture reviews
perform production incident analysis
plan legacy migrations
defend architecture decisions
Phase 14 Final Mental Model

At the beginning of this curriculum:

How do I build an API?

Then:

How do I build a reliable API?

Then:

How do I scale an API?

Then:

How do I design a distributed system?

Now:

What system should we build?

Why?

What assumptions are we making?

What can fail?

How will we know?

How will we recover?

What will it cost?

How will it evolve?

What tradeoffs are we accepting?

The final engineering loop becomes:

             ┌──────────────────────┐
             │      PROBLEM         │
             └──────────┬───────────┘
                        ↓
                  REQUIREMENTS
                        ↓
                   ASSUMPTIONS
                        ↓
                    CONSTRAINTS
                        ↓
                    ARCHITECTURE
                        ↓
                  IMPLEMENTATION
                        ↓
                    PRODUCTION
                        ↓
                   OBSERVABILITY
                        ↓
                     FAILURE
                        ↓
                    INCIDENT
                        ↓
                    LEARNING
                        ↓
                  ARCHITECTURE
                    EVOLUTION
                        │
                        └───────────────↺

The ultimate goal is not to memorize architectures.

It is to develop the ability to say:

"Given these requirements and constraints, this is the design I would choose, these are the assumptions it depends on, these are its failure modes, these are the tradeoffs I'm accepting, and this is how I would know if the decision was wrong."

That is engineering judgment.
```

# Phase 15 — Principal-Level Engineering & Technical Leadership

> Phase 14 focused on engineering judgment: understanding systems, reviewing architectures, handling failures, and making defensible technical decisions.
>
> Phase 15 focuses on operating at the **highest level of individual engineering responsibility**.
>
> The goal is not to become a manager.
>
> The goal is to become an engineer who can take an ambiguous, high-impact technical problem and drive it from:
>
> **problem → strategy → architecture → execution → measurement → long-term evolution.**

---

# Phase 15 Overview

| Area | Focus |
|---|---|
| Technical Strategy | Connecting engineering decisions to business goals |
| Problem Framing | Finding the actual problem |
| Architecture Strategy | Designing systems for long-term evolution |
| Technical Leadership | Leading without authority |
| Engineering Planning | Turning architecture into execution |
| Roadmaps | Planning multi-quarter technical work |
| Prioritization | Choosing what matters |
| Risk Management | Identifying and reducing technical risk |
| Organizational Architecture | Designing systems around team boundaries |
| Team Topology | Aligning ownership and architecture |
| Platform Strategy | Building reusable engineering capabilities |
| Developer Productivity | Measuring and improving engineering effectiveness |
| Engineering Quality | Establishing sustainable quality standards |
| Technical Governance | Creating standards without bureaucracy |
| Migration Strategy | Safely evolving large systems |
| Organizational Scale | Engineering across many teams |
| Communication | Writing and presenting technical decisions |
| Mentorship | Multiplying engineering capability |
| AI Engineering Strategy | Building AI capabilities as a platform |
| Architecture Portfolio | Managing systems across their lifecycle |
| Long-Term Thinking | Designing for evolution |
| Final Capstone | End-to-end technical leadership exercise |

---

# 15.1 What Is Technical Leadership?

Technical leadership is not:

> "Being the person who knows the most."

It is the ability to help a team make better technical decisions.

A technical leader should be able to:

```text
Understand
   ↓
Clarify
   ↓
Reason
   ↓
Decide
   ↓
Communicate
   ↓
Execute
   ↓
Measure
   ↓
Improve
The goal is to increase the quality of engineering decisions around you.

15.2 Problem Framing

One of the most valuable engineering skills is recognizing that:

The stated problem may not be the actual problem.

Example:

"Our API is slow."

The real problem might be:

API latency
    ↓
Database query
    ↓
Missing index

or:

API latency
    ↓
External dependency
    ↓
Unbounded timeout

or even:

API latency
    ↓
Traffic pattern
    ↓
Inefficient product workflow

We will learn to ask:

What problem are we actually solving?
Who experiences it?
How often?
How expensive is it?
What happens if we do nothing?
15.3 Five Whys

We will practice repeatedly asking:

Why?
  ↓
Why?
  ↓
Why?
  ↓
Why?
  ↓
Why?

Example:

Requests are timing out.
        ↓
Why?
Database is slow.
        ↓
Why?
Too many queries.
        ↓
Why?
N+1 query pattern.
        ↓
Why?
Data access layer hides query behavior.
        ↓
Why?
Poor abstraction boundary.

Now we have a much more useful problem.

15.4 Technical Strategy

Engineering strategy connects:

Business Goal
      ↓
Product Requirements
      ↓
Technical Capabilities
      ↓
Architecture
      ↓
Execution

We will learn to distinguish:

Business goal

Increase enterprise adoption.

Product requirement

Support organization-level permissions.

Technical capability

Multi-tenant authorization model.

Architecture
Tenant
  ↓
Role
  ↓
Permission
  ↓
Resource

Technical work should ultimately connect back to an outcome.

15.5 Architecture Strategy

Architecture is not only about today's system.

We must consider:

Today
  ↓
6 months
  ↓
1 year
  ↓
3 years

But we should not blindly build for imaginary future scale.

We will study:

evolutionary architecture
architecture runway
future constraints
optionality
reversibility
irreversible decisions
strategic technical investments
15.6 Reversible vs Irreversible Decisions

Some decisions are easy to change:

Library choice

Some are expensive:

Database architecture

Some are extremely difficult:

Data ownership
Public API contract
Tenant isolation model

We will classify decisions by reversibility.

Low Cost to Change
        ↓
Decide Quickly
        ↓
High Cost to Change
        ↓
Investigate Carefully
15.7 One-Way vs Two-Way Doors

We will use a simple framework:

Two-way door

You can change your mind cheaply.

Choose A
   ↓
Try
   ↓
Choose B
One-way door

Changing later is extremely expensive.

Choose A
   ↓
Years of Migration

Engineering organizations should move quickly on reversible decisions and carefully on irreversible ones.

15.8 Technical Roadmaps

We will learn how to turn technical strategy into a roadmap.

Instead of:

Q1:
- Kubernetes
- Kafka
- Redis
- Microservices

we should express outcomes:

Q1:
Reduce deployment risk.

Q2:
Support 10× traffic.

Q3:
Reduce AI infrastructure cost by 30%.

Q4:
Improve regional resilience.

Technology becomes a means rather than the goal.

15.9 Engineering Planning

A technical initiative should answer:

Problem
   ↓
Goal
   ↓
Success Metric
   ↓
Scope
   ↓
Non-Goals
   ↓
Dependencies
   ↓
Risks
   ↓
Milestones
   ↓
Validation

We will practice creating engineering plans from ambiguous requirements.

15.10 Prioritization

Engineering teams have infinite possible improvements.

We will learn to prioritize using:

impact
urgency
risk
cost
effort
strategic value
reversibility
dependencies

A useful mental model:

Impact
  ×
Confidence
  ÷
Effort

But we will avoid treating any prioritization formula as absolute truth.

Judgment still matters.

15.11 Risk Management

We will identify:

Technical risk
Unknown scaling behavior
Operational risk
No recovery process
Security risk
Weak tenant isolation
Product risk
Architecture doesn't support required workflow
Organizational risk
No team owns the system

Risk management becomes:

Identify
   ↓
Estimate
   ↓
Prioritize
   ↓
Mitigate
   ↓
Monitor
15.12 Risk Registers

For major projects we will maintain:

Risk	Probability	Impact	Mitigation	Owner	Status
Database scaling	Medium	High	Load testing		
Provider outage	High	High	Fallback		
Migration failure	Medium	High	Rollback plan		
Data leakage	Low	Critical	Isolation testing		

The goal is to make hidden risks visible.

15.13 Architecture Ownership

A system without ownership eventually becomes:

Everyone
   ↓
Responsible
   ↓
Nobody

We will study:

service ownership
platform ownership
operational ownership
data ownership
incident ownership
documentation ownership

A healthy system should make ownership obvious.

15.14 Team Topology

Architecture and organization influence each other.

Example:

Team A
  ↓
Service A

Team B
  ↓
Service B

If both teams constantly need to coordinate:

Team A ←→ Team B

the architecture may reveal an organizational problem.

We will study:

team boundaries
ownership boundaries
cognitive load
platform teams
enabling teams
stream-aligned teams
team interaction patterns
15.15 Conway's Law

We will explore the principle that system architecture often reflects communication structures.

If:

Team A
Team B
Team C

communicate poorly, the resulting system may develop corresponding boundaries and coupling.

This leads to an important engineering question:

Are we designing the architecture, or is the organization accidentally designing it for us?

15.16 Organizational Scaling

As engineering organizations grow:

5 engineers
   ↓
20 engineers
   ↓
100 engineers
   ↓
500 engineers

communication complexity increases.

We will study:

ownership models
platform teams
technical standards
architecture reviews
documentation
internal APIs
dependency management
engineering-wide conventions
15.17 Platform Strategy

A platform should reduce repeated work.

Example:

                     Platform
                        │
       ┌────────────────┼────────────────┐
       ▼                ▼                ▼
   Deployment       Observability      Security
       │                │                │
       └────────────────┼────────────────┘
                        ▼
                     Teams

We will ask:

What should every team build themselves?

versus:

What should the platform provide?

15.18 Platform Abstraction

Too little abstraction:

Every team reinvents everything.

Too much abstraction:

Platform becomes restrictive.

We will seek:

Useful Defaults
+
Escape Hatches
+
Clear Ownership

A platform should make the correct path easier without making alternative paths impossible.

15.19 Developer Productivity

We will study engineering productivity through measurable signals.

Examples:

deployment frequency
lead time
change failure rate
recovery time
build duration
test duration
environment setup time
review latency

But we will also recognize:

Metrics can be gamed.

Therefore we should avoid simplistic measurements like:

Lines of code
Number of commits
Number of tickets closed
15.20 Developer Experience

A good developer experience should minimize unnecessary cognitive load.

Example:

Developer
   ↓
Create Service
   ↓
Standard Template
   ↓
CI/CD
   ↓
Observability
   ↓
Deployment

We will study:

local development
debugging
testing
documentation
onboarding
service templates
environment management
deployment tooling
15.21 Engineering Standards

Organizations need standards for areas such as:

API Design
Authentication
Logging
Observability
Security
Testing
Deployment

But standards can become bureaucracy.

We will learn to distinguish:

High-Value Standard
        vs
Low-Value Process

A good standard should exist because it reduces meaningful risk or repeated decision-making.

15.22 Technical Governance

Governance should answer:

Which decisions need consistency across the organization?

Examples:

API error format
authentication model
telemetry standards
secret management
production deployment requirements

We will study:

architecture review boards
RFC processes
technical standards
decision records
exception processes
15.23 RFCs

We will practice writing technical proposals.

Example:

# RFC-012

Title:
Introduce asynchronous document processing.

Problem:
Document processing may exceed HTTP request timeouts.

Goals:
- Reliable processing
- Retry support
- Progress tracking

Non-Goals:
- Real-time processing

Options:
1. Synchronous HTTP
2. Background worker
3. Durable workflow engine

Recommendation:
Option 2.

Risks:
- Queue operational complexity
- Eventual completion

Metrics:
- Processing success rate
- Processing latency

The objective is clear technical communication.

15.24 Technical Writing

A strong engineer should be able to explain complex systems clearly.

We will practice:

design documents
RFCs
ADRs
incident reports
migration plans
architecture reviews
technical proposals

A useful structure:

Context
Problem
Constraints
Options
Tradeoffs
Decision
Consequences
15.25 Communicating Architecture

A good architecture diagram should answer a question.

Bad:

Everything connected to everything.

Better:

Client
  ↓
Gateway
  ↓
API
  ↓
Queue
  ↓
Worker
  ↓
Database

We will learn to choose the right level of abstraction for the audience.

15.26 Executive-Level Technical Communication

Technical leadership sometimes requires explaining engineering decisions to non-engineers.

Instead of:

"We need to migrate to Kafka because our consumer group architecture has partition scalability limitations."

We might explain:

"Our current processing system cannot safely handle the traffic we expect next year. We need to invest in a more scalable processing architecture before growth makes reliability unacceptable."

Same technical reality.

Different audience.

15.27 Mentorship

A senior engineer shouldn't simply solve every difficult problem.

They should make others better at solving them.

We will study:

code review
architecture mentoring
design discussions
technical feedback
teaching
delegation
pairing
documentation

The goal:

You solve problem
        ↓
Team learns
        ↓
Team solves similar problem
        ↓
You solve harder problem
15.28 Code Review as Engineering

A code review is not:

"Looks good."

Nor is it:

"I would personally write this differently."

We will evaluate:

Correctness

Does it work?

Maintainability

Can someone understand it later?

Reliability

What happens when dependencies fail?

Security

Can this create vulnerabilities?

Performance

What happens at scale?

Operational behavior

Can we debug it?

15.29 Architecture Mentoring

When reviewing someone's architecture, instead of immediately saying:

"Use Kafka."

we should ask:

What problem are you solving?

What assumptions are you making?

What happens when the dependency fails?

What scale are you targeting?

Why is asynchronous processing necessary?

The objective is to improve reasoning rather than transfer opinions.

15.30 Delegation

Technical leadership requires choosing what not to personally do.

We will distinguish:

Tasks you must own
        vs
Tasks others can own
        vs
Tasks that should disappear

Good delegation includes:

clear outcome
context
constraints
authority
success criteria
feedback loop
15.31 Architecture Portfolio Management

Large organizations don't have one system.

They have hundreds.

We will learn to classify systems by:

Business Value
Technical Health
Operational Risk
Strategic Importance

For example:

System	Business Value	Technical Health	Action
Core API	High	Good	Invest
Legacy Billing	High	Poor	Modernize
Internal Tool	Low	Poor	Retire
Experimental AI	Medium	Experimental	Evaluate

This prevents engineering investment from being purely reactive.

15.32 System Lifecycle

Every system goes through:

Idea
 ↓
Prototype
 ↓
Production
 ↓
Growth
 ↓
Maturity
 ↓
Optimization
 ↓
Migration
 ↓
Retirement

We will learn that architecture should change as the system moves through these stages.

15.33 Sunset and Retirement

Engineers often focus on building.

But deleting systems is also engineering.

We will study:

deprecation
traffic analysis
dependency discovery
migration
data retention
client communication
shutdown
cleanup

A system that no longer provides value still has:

Infrastructure Cost
Maintenance Cost
Security Risk
Operational Cost
15.34 Large-Scale Migration Strategy

We will design migrations such as:

Old Database
      ↓
New Database

without downtime.

Possible techniques:

Dual Write
     ↓
Backfill
     ↓
Verify
     ↓
Shadow Read
     ↓
Switch Reads
     ↓
Switch Writes
     ↓
Retire Old System

We will examine when each step is safe.

15.35 Data Migration Correctness

Migration isn't complete because the new database contains rows.

We must verify:

Count
+
Checksums
+
Relationships
+
Business Invariants
+
Behavior

We will study:

reconciliation
checksums
backfills
migration validation
rollback strategies
15.36 AI Platform Strategy

AI capabilities are increasingly becoming platform capabilities.

Instead of every product implementing:

Authentication
Prompt Management
Model Routing
Token Accounting
Streaming
Observability

independently:

                 AI Platform
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
 Model Gateway    RAG Platform   Evaluation
      │              │              │
      └──────────────┼──────────────┘
                     ▼
                  Products

We will reason about when this centralization is useful.

15.37 AI Model Governance

We will study:

model selection
model approval
provider policies
prompt versioning
evaluation requirements
cost controls
safety controls
model retirement

The objective:

Treat models as production dependencies rather than magic APIs.

15.38 AI Platform Multi-Tenancy

A shared AI platform may serve:

Tenant A
Tenant B
Tenant C
Tenant D

We need:

tenant quotas
tenant budgets
model permissions
usage tracking
isolation
auditability
cost attribution
15.39 AI Cost Governance

We will design:

Request
  ↓
Tenant
  ↓
Model
  ↓
Token Usage
  ↓
Cost
  ↓
Budget

Then ask:

What happens when a customer exceeds their budget?

Possible strategies:

Reject
 ↓
Downgrade Model
 ↓
Throttle
 ↓
Queue
15.40 Engineering Principles

Throughout Phase 15 we will repeatedly return to:

Principle 1

Optimize for outcomes, not activity.

Principle 2

Make assumptions explicit.

Principle 3

Prefer simple systems until complexity is justified.

Principle 4

Understand failure before optimizing the happy path.

Principle 5

Make ownership explicit.

Principle 6

Automate repeated decisions.

Principle 7

Measure what matters.

Principle 8

Keep irreversible decisions deliberate.

Principle 9

Design for evolution, not perfection.

Principle 10

Teach reasoning, not just solutions.

15.41 Final Engineering Decision Framework

For major technical decisions:

                    PROBLEM
                       │
                       ▼
                 REQUIREMENTS
                       │
                       ▼
                  CONSTRAINTS
                       │
                       ▼
                  ASSUMPTIONS
                       │
                       ▼
                 POSSIBLE OPTIONS
                       │
              ┌────────┼────────┐
              ▼        ▼        ▼
            Cost     Risk     Complexity
              │        │        │
              └────────┼────────┘
                       ▼
                   TRADEOFFS
                       │
                       ▼
                    DECISION
                       │
                       ▼
                 IMPLEMENTATION
                       │
                       ▼
                    METRICS
                       │
                       ▼
                   FEEDBACK
                       │
                       └──────────↺
15.42 Capstone — Technical Strategy

You are given:

A growing startup

500 engineers

50+ services

10M users

Multiple AI products

Several legacy systems

Increasing infrastructure costs

Frequent incidents

Slow deployments

Inconsistent APIs

Duplicate platform infrastructure

Your task:

Create a 2-year technical strategy.

You must define:

Current State
      ↓
Problems
      ↓
Strategic Goals
      ↓
Technical Investments
      ↓
Architecture Evolution
      ↓
Platform Strategy
      ↓
Reliability Strategy
      ↓
Security Strategy
      ↓
AI Strategy
      ↓
Migration Strategy
      ↓
Success Metrics
15.43 Capstone — Architecture Review

You receive an architecture designed by another team.

You must:

Understand it.
Identify assumptions.
Identify failure modes.
Identify scaling constraints.
Identify security risks.
Identify operational problems.
Identify unnecessary complexity.
Propose alternatives.
Recommend a decision.
Explain the tradeoffs.

You are not allowed to redesign everything automatically.

The first question is:

What problem is the current architecture actually solving?

15.44 Capstone — Major Migration

Design a migration from:

Large Legacy Monolith
        +
Shared Database
        +
Synchronous Processing

toward:

Modular Services
        +
Owned Data
        +
Asynchronous Processing
        +
Modern Observability

Constraints:

No major downtime
No data loss
Existing clients must continue working
Migration must be incremental
Rollback must remain possible

You must provide:

Migration Phases
Data Strategy
API Strategy
Deployment Strategy
Rollback Strategy
Observability
Validation
Failure Handling
15.45 Capstone — AI Platform Leadership

Design an internal AI platform for:

100+ product teams

Multiple AI providers

Millions of AI requests/day

RAG workloads

Agent workloads

Streaming

Background jobs

Tenant-level quotas

Cost attribution

Central observability

You must determine:

What belongs in the platform?

What belongs in individual products?

What should be standardized?

What should remain flexible?

Where should teams have escape hatches?
15.46 Capstone — Production Incident Leadership

You are the technical lead during a major outage.

You have:

30% API error rate

Database saturation

Queue backlog

AI provider failures

Multiple teams deploying fixes

Conflicting hypotheses

Customer escalation

You must lead:

Incident Assessment
       ↓
Hypothesis Formation
       ↓
Mitigation
       ↓
Communication
       ↓
Coordination
       ↓
Recovery
       ↓
Root Cause Analysis
       ↓
Long-Term Improvements

The objective isn't to personally fix every component.

It is to create clarity and move the organization toward recovery.

15.47 Phase 15 Final Review

By the end of Phase 15, you should be able to:

frame ambiguous engineering problems
identify the actual problem behind symptoms
connect technical strategy to business outcomes
design evolutionary architectures
identify reversible and irreversible decisions
create technical roadmaps
prioritize engineering investments
manage technical risk
establish system ownership
reason about organizational architecture
understand Conway's Law
design effective platform teams
improve developer experience
establish useful engineering standards
design technical governance
write strong RFCs
communicate architecture to different audiences
mentor engineers through technical reasoning
conduct meaningful code reviews
review architectures without redesigning unnecessarily
plan large migrations
manage data migration correctness
manage system lifecycles
retire obsolete systems
build AI platform strategies
govern AI model usage
manage AI cost
design multi-tenant AI infrastructure
create engineering metrics
build technical strategies
lead major incidents
make decisions under uncertainty
balance cost, reliability, complexity, and speed
multiply engineering effectiveness through others
15.48 Final Mental Model

At the beginning of the journey:

How do I make an API?

Then:

How does the API actually work?

Then:

How do I design it?

Then:

How do I make it reliable?

Then:

How do I scale it?

Then:

How do I operate it?

Then:

How do I design distributed systems?

Then:

How do I reason about failures and tradeoffs?

Now:

What should we build?

Why?

What problem are we solving?

What assumptions are we making?

What are the alternatives?

What are the risks?

What should we standardize?

What should remain flexible?

What should the organization own?

What should the platform provide?

How will this architecture evolve?

How will we know whether it worked?

What happens when we're wrong?

The final progression becomes:

                  PROBLEM
                     │
                     ▼
                UNDERSTANDING
                     │
                     ▼
                REQUIREMENTS
                     │
                     ▼
                 STRATEGY
                     │
                     ▼
                ARCHITECTURE
                     │
                     ▼
                 EXECUTION
                     │
                     ▼
                 PRODUCTION
                     │
                     ▼
                OBSERVABILITY
                     │
                     ▼
                 FEEDBACK
                     │
                     ▼
               EVOLUTION
                     │
                     ▼
              ORGANIZATIONAL
                 LEARNING
                     │
                     └───────────────↺

The ultimate goal is no longer:

"I know how APIs, databases, distributed systems, cloud, and AI work."

It becomes:

"Give me an ambiguous engineering problem. I can understand it, identify the real constraints, design a solution, explain the tradeoffs, lead the implementation, operate it in production, learn from failures, and evolve the system as reality changes."

That is the level of technical leadership and engineering mastery this curriculum is ultimately building toward.
```
# Phase 16 — Engineering Mastery Capstone

> Phase 15 focused on technical leadership, strategy, organizational architecture, and driving large engineering initiatives.
>
> Phase 16 is the **final synthesis phase**.
>
> We stop learning isolated concepts and start proving that we can combine everything we've learned into complete engineering systems.
>
> The objective is simple:
>
> **Given an ambiguous real-world problem, design, implement, operate, debug, scale, secure, and evolve the system.**

---

# Phase 16 Overview

| Area | Focus |
|---|---|
| Requirements | Turning ambiguity into engineering requirements |
| System Modeling | Modeling the complete problem |
| Architecture | Designing the system |
| API Design | Designing external and internal contracts |
| Data | Modeling state and consistency |
| Distributed Systems | Handling failure and concurrency |
| Security | Designing trust boundaries |
| Reliability | Designing for failure |
| Scalability | Designing for growth |
| AI | Building production AI capabilities |
| Observability | Making systems understandable |
| Testing | Establishing confidence |
| Deployment | Shipping safely |
| Operations | Running the system |
| Incident Response | Handling failures |
| Cost | Managing infrastructure economics |
| Migration | Evolving systems safely |
| Documentation | Communicating decisions |
| Leadership | Defending and revising decisions |
| Final Project | End-to-end production system |

---

# 16.1 The Final Engineering Problem

You will receive a problem that is intentionally incomplete.

For example:

> Build a multi-tenant AI document platform for companies.

You will **not** immediately receive:

- database schema
- API specification
- architecture diagram
- infrastructure diagram
- technology choices
- scaling assumptions

You must discover what matters.

---

# 16.2 Requirements Discovery

Start with:

```text
Who are the users?

What are they trying to accomplish?

What are the critical workflows?

What must never happen?

What can fail?

What can be eventually consistent?

What requires strong consistency?

What are the security requirements?

What are the latency requirements?

What are the scale assumptions?
16.3 Functional Requirements

Define what the system must do.

Example:

Users can:
- create organizations
- upload documents
- search documents
- ask questions
- stream AI responses
- manage permissions
- view usage
16.4 Non-Functional Requirements

Define how the system must behave.

Examples:

Availability: 99.9%

API p95 latency: < 500ms

Document processing:
eventually completed

AI response:
stream within 2 seconds

Tenant isolation:
mandatory

Data durability:
high

Auditability:
required
16.5 Scale Modeling

Before architecture, estimate scale.

Example:

10M users
100K organizations
1M documents/day
10M API requests/day
5M AI requests/day

Then derive:

Requests / second
Storage growth
Database size
Queue throughput
Network bandwidth
LLM token volume

The objective is not perfect prediction.

The objective is identifying architectural constraints.

16.6 Workload Modeling

Different operations may have completely different characteristics.

Upload Document
      ↓
Large payload
      ↓
Low frequency

versus:

Search
  ↓
Small request
  ↓
High frequency

versus:

AI Generation
  ↓
High latency
  ↓
Expensive
  ↓
Potentially streaming

Architecture should reflect workload characteristics.

16.7 Domain Modeling

Identify:

User
Organization
Document
Collection
Permission
Job
Conversation
Message
Model
Usage

Then determine:

ownership
relationships
lifecycle
invariants
state transitions
16.8 State Machines

Some entities should be modeled explicitly as states.

Example:

UPLOADED
   ↓
PROCESSING
   ↓
PROCESSED

Failure:

PROCESSING
   ↓
FAILED
   ↓
RETRY

We will identify valid and invalid transitions.

16.9 API Contract

Design APIs before implementation.

Example:

POST /v1/documents
GET /v1/documents/{document_id}
DELETE /v1/documents/{document_id}

POST /v1/documents/{document_id}/process

POST /v1/chat/completions

GET /v1/jobs/{job_id}

For every endpoint determine:

request
response
errors
authentication
authorization
idempotency
consistency
timeout
rate limits
16.10 API Error Model

Define a consistent machine-readable error contract.

{
  "error": {
    "code": "DOCUMENT_NOT_FOUND",
    "message": "Document was not found.",
    "request_id": "req_123"
  }
}

We will distinguish:

Client Error
Server Error
Dependency Error
Transient Error
Permanent Error
16.11 Authentication and Authorization

Design:

Identity
   ↓
Authentication
   ↓
Authorization
   ↓
Resource Access

We will answer:

Who are you?

and:

What are you allowed to do?

separately.

16.12 Multi-Tenant Isolation

For:

Tenant A
Tenant B
Tenant C

we must guarantee:

Tenant A
   X
Tenant B's data

We will examine:

application-level isolation
database-level isolation
authorization checks
tenant-aware queries
storage isolation
cache isolation
vector database isolation
16.13 Data Architecture

Design:

PostgreSQL
   │
   ├── Users
   ├── Organizations
   ├── Documents
   ├── Permissions
   ├── Jobs
   └── Usage

Then determine:

indexes
constraints
transactions
isolation
ownership
migrations
connection pooling
16.14 Object Storage

Large documents should not necessarily pass through the database.

Consider:

Client
   │
   ▼
Object Storage
   │
   ▼
Document Metadata

We will reason about:

uploads
presigned URLs
content validation
storage lifecycle
deletion
retention
encryption
16.15 Background Processing

Long-running work becomes:

API
 ↓
Create Job
 ↓
Queue
 ↓
Worker
 ↓
Process
 ↓
Persist Result

The API can return:

202 Accepted

with:

{
  "job_id": "job_123",
  "status": "processing"
}
16.16 Idempotent Processing

A worker may receive the same job twice.

Therefore:

Job
 ↓
Worker A
 ↓
Worker B

must not corrupt state.

We will design:

idempotency keys
deduplication
state transitions
transactional updates
unique constraints
16.17 AI Pipeline

A production AI workflow may look like:

Client
  ↓
API
  ↓
Authentication
  ↓
Validation
  ↓
Authorization
  ↓
Prompt Construction
  ↓
Context Retrieval
  ↓
Model Router
  ↓
LLM
  ↓
Validation
  ↓
Streaming
  ↓
Persistence

Every step introduces possible failure.

16.18 RAG Architecture

For document retrieval:

Document
   ↓
Extraction
   ↓
Chunking
   ↓
Embedding
   ↓
Vector Database

Query:

Question
   ↓
Embedding
   ↓
Retrieval
   ↓
Reranking
   ↓
Context
   ↓
LLM

We will evaluate:

retrieval quality
chunking strategy
metadata filtering
latency
cost
freshness
16.19 AI Streaming

We will design:

Client
   ↑
   │
SSE / WebSocket
   ↑
API
   ↑
LLM Provider

We will handle:

partial responses
disconnects
cancellation
provider failures
reconnects
incomplete generations
16.20 Model Routing

A model gateway might choose:

Request
   ↓
Policy
   ↓
Model Router
   ├── Fast Model
   ├── High Quality Model
   └── Fallback Model

Decision criteria may include:

latency
cost
quality
context size
provider availability
tenant policy
16.21 AI Cost Controls

Track:

Tenant
 ↓
Request
 ↓
Model
 ↓
Tokens
 ↓
Cost

Then enforce:

Per-request limit
Per-user limit
Per-tenant limit
Daily budget
Monthly budget
16.22 Reliability Architecture

Every external dependency should raise questions:

What if it times out?

What if it returns 500?

What if it becomes slow?

What if it returns malformed data?

What if it becomes unavailable?

What if it succeeds but our response is lost?
16.23 Timeout Strategy

We will avoid arbitrary timeouts.

Instead:

Client Timeout
    >
API Timeout
    >
Dependency Timeout

Timeout budgets must be consistent across the request path.

16.24 Retry Strategy

For every retry:

Should we retry?

How many times?

After how long?

With what backoff?

With what jitter?

Is the operation idempotent?

We will explicitly identify retryable and non-retryable errors.

16.25 Circuit Breaking

If a dependency is failing:

API
 ↓
Dependency
 X

we may temporarily stop sending traffic.

Closed
  ↓
Failures
  ↓
Open
  ↓
Recovery Check
  ↓
Half Open
  ↓
Closed
16.26 Rate Limiting

We will design limits for:

IP
User
Organization
API Key
Endpoint
Model

Possible algorithms:

fixed window
sliding window
token bucket
leaky bucket

We will understand the tradeoffs.

16.27 Caching

We will identify:

What can be cached?

For how long?

Who owns invalidation?

What happens when stale?

What happens when Redis fails?

Caching should not become an accidental source of correctness bugs.

16.28 Observability

Every request should be traceable.

Example:

request_id
trace_id
user_id
tenant_id
endpoint
latency
status
dependency calls
model
token usage

We will build:

Logs
Metrics
Traces

as a coherent observability system.

16.29 Production Metrics

Track:

Traffic
Requests/sec
Latency
p50
p95
p99
Errors
4xx
5xx
Dependency failures
Saturation
CPU
Memory
Connections
Queue depth
AI
Tokens
Cost
Model latency
Generation failures
16.30 Testing Strategy

We will build a test pyramid:

          E2E
         /   \
      Contract
       /     \
 Integration
     /       \
    Unit Tests

Then add:

Load
Stress
Concurrency
Failure
Security
AI Evaluation
16.31 Load Testing

We will model realistic traffic.

Example:

Normal:
1,000 req/s

Peak:
5,000 req/s

Burst:
10,000 req/s

We will measure:

latency
error rate
throughput
saturation
recovery
16.32 Failure Testing

We intentionally break dependencies.

Database unavailable
Redis unavailable
Queue unavailable
LLM unavailable
Object storage unavailable
Network latency
Worker crash

Then verify system behavior.

16.33 Security Review

We will identify:

Trust Boundaries
Attack Surfaces
Sensitive Data
Privileged Operations
External Inputs
Dependencies

Then test:

authentication
authorization
injection
SSRF
CSRF
data leakage
tenant isolation
secrets
rate limits
16.34 Deployment Architecture

Example:

                    Internet
                       │
                       ▼
                    CDN/WAF
                       │
                       ▼
                  API Gateway
                       │
                       ▼
                 Load Balancer
                       │
            ┌──────────┼──────────┐
            ▼          ▼          ▼
          API        API        API
            │          │          │
            └──────────┼──────────┘
                       │
             ┌─────────┼─────────┐
             ▼         ▼         ▼
          Redis    PostgreSQL   Queue
                                  │
                                  ▼
                               Workers
16.35 Deployment Strategy

We will use:

CI
automated testing
image building
migrations
deployment
health checks
rollback

Possible strategies:

Rolling
Blue/Green
Canary
16.36 Database Migrations

Every schema change must consider:

Old Application
       +
New Application
       +
Old Schema
       +
New Schema

We will practice backwards-compatible migrations.

16.37 Zero-Downtime Migration

Example:

1. Add new column
2. Deploy compatible application
3. Backfill data
4. Start writing new field
5. Verify
6. Switch reads
7. Remove old field later

This avoids coupling deployment and migration into one dangerous operation.

16.38 Disaster Recovery

Define:

RTO
RPO

Then answer:

What happens if the primary region disappears?

We will design:

backups
replication
restore
failover
recovery testing
16.39 Cost Architecture

We will calculate:

Compute
+
Database
+
Storage
+
Network
+
Cache
+
Queue
+
AI inference
=
Total Cost

Then identify the largest cost drivers.

16.40 Architecture Tradeoff

We will compare alternatives.

Example:

Decision	Option A	Option B
Processing	Synchronous	Async
Database	Single	Distributed
AI	One provider	Multi-provider
Cache	None	Redis
Deployment	VM	Kubernetes

For each decision:

Benefits
Risks
Complexity
Cost
Operational burden
Reversibility
16.41 Documentation

The final system must include:

README
Architecture
API Specification
Database Model
Deployment Guide
Operations Guide
Incident Runbook
Security Model
ADR
Migration Plan
Testing Strategy

Documentation is part of the system.

16.42 Architecture Decision Records

For significant decisions:

# ADR-001

Decision:
Use asynchronous document processing.

Context:
Processing may take several minutes.

Alternatives:
Synchronous processing
Background workers
Workflow engine

Decision:
Background workers.

Tradeoffs:
More infrastructure complexity
Better reliability and scalability
16.43 Runbooks

For common incidents:

# Database Saturation

Symptoms:
- p95 latency increasing
- connection pool exhausted

Immediate actions:
1. Stop non-critical traffic.
2. Inspect active queries.
3. Reduce retry pressure.
4. Scale if appropriate.

Recovery:
...

Long-term fix:
...
16.44 Final System Review

Before declaring the system complete, ask:

Correctness
Does it produce the right result?
Reliability
What happens when things fail?
Security
What can an attacker do?
Scalability
What happens at 10×?
Observability
Can we understand failures?
Operability
Can engineers run it?
Cost
Can we afford it?
Evolution
Can we change it safely?
16.45 Final Capstone

Build a production-grade:

Multi-Tenant AI Platform

The system should support:

Users
Organizations
Authentication
Authorization
Documents
Document Processing
RAG
AI Chat
Streaming
Background Jobs
Usage Tracking
Rate Limiting
Model Routing
Caching
Observability
Audit Logs
16.46 Required Architecture

You should produce:

System Architecture
API Architecture
Database Architecture
AI Architecture
Security Architecture
Deployment Architecture
Observability Architecture
Failure Model
16.47 Required Deliverables

The repository should contain:

/docs
    architecture.md
    api.md
    database.md
    security.md
    reliability.md
    observability.md
    deployment.md
    ai.md

/adrs
    001-architecture.md
    002-database.md
    003-async-processing.md
    004-model-routing.md

/runbooks
    database.md
    queue.md
    llm-provider.md
    incident.md

/tests
    unit/
    integration/
    contract/
    load/
    failure/
16.48 Final Engineering Exercise

You will be given a requirement such as:

Build an API that allows organizations to upload documents and ask questions about them using AI.

You must go from:

Requirement
    ↓
Questions
    ↓
Assumptions
    ↓
Scale
    ↓
Domain Model
    ↓
API Contract
    ↓
Architecture
    ↓
Implementation
    ↓
Testing
    ↓
Deployment
    ↓
Observability
    ↓
Failure Testing
    ↓
Production Review
16.49 Final Architecture Defense

After designing the system, you must defend decisions such as:

Why PostgreSQL?

Why Redis?

Why a queue?

Why asynchronous processing?

Why SSE instead of WebSockets?

Why this database schema?

Why this consistency model?

Why this retry strategy?

Why this timeout?

Why this model router?

Why not microservices?

Why not Kubernetes?

Why not serverless?

Why not a managed vector database?

What happens if the LLM provider goes down?

What happens if Redis disappears?

What happens if the database is unavailable?

What happens if a job executes twice?

What happens if the client disconnects?

What happens if two users update the same document?

16.50 Final Failure Scenario

The system suddenly experiences:

10× traffic
+
Database saturation
+
Redis failures
+
Queue backlog
+
LLM provider latency
+
Worker crashes

You must explain:

What breaks first?

Why?

What cascades?

What protects the system?

What should degrade?

What should remain available?

How do we recover?

How do we prevent recurrence?
16.51 Final Architecture Evolution

After the system works, requirements change.

Now:

10M users
    ↓
100M users

Single region
    ↓
Multi-region

One model provider
    ↓
Multiple providers

Small documents
    ↓
Large documents

Simple RAG
    ↓
Agent workflows

You must evolve the architecture without blindly rewriting everything.

16.52 Final Engineering Judgment

For every major decision, document:

Problem
   ↓
Context
   ↓
Constraints
   ↓
Assumptions
   ↓
Options
   ↓
Tradeoffs
   ↓
Decision
   ↓
Consequences
   ↓
Metrics
   ↓
Revisit Conditions

The final question is:

What evidence would make you change your mind?

16.53 Final Review of the Entire Curriculum

At the beginning:

CPU
RAM
Process
Socket
Network

Then:

TCP
HTTP
API
API Contract

Then:

API Design
Databases
Reliability
Scalability
Distributed Systems
Security

Then:

AI APIs
RAG
Agents
Production Architecture
Observability
Testing
Deployment

Then:

Architecture
Technical Leadership
Strategy
Organizational Design
Engineering Economics

Finally:

Problem
 ↓
Requirements
 ↓
Architecture
 ↓
Implementation
 ↓
Production
 ↓
Failure
 ↓
Learning
 ↓
Evolution
16.54 Final Mental Model

The entire curriculum ultimately reduces to one loop:

                         ┌──────────────┐
                         │    PROBLEM   │
                         └──────┬───────┘
                                ↓
                         ┌──────────────┐
                         │ REQUIREMENTS │
                         └──────┬───────┘
                                ↓
                         ┌──────────────┐
                         │ ARCHITECTURE │
                         └──────┬───────┘
                                ↓
                         ┌──────────────┐
                         │IMPLEMENTATION│
                         └──────┬───────┘
                                ↓
                         ┌──────────────┐
                         │  PRODUCTION  │
                         └──────┬───────┘
                                ↓
                         ┌──────────────┐
                         │OBSERVABILITY │
                         └──────┬───────┘
                                ↓
                         ┌──────────────┐
                         │   FAILURE    │
                         └──────┬───────┘
                                ↓
                         ┌──────────────┐
                         │   LEARNING   │
                         └──────┬───────┘
                                ↓
                         ┌──────────────┐
                         │  EVOLUTION   │
                         └──────┬───────┘
                                │
                                └───────────↺

The final goal is not:

"I know how to build APIs."

It is not even:

"I know how to design distributed systems."

The goal is:

"I can take an ambiguous real-world problem, discover the requirements, make defensible technical decisions, build the system, operate it, understand its failures, measure its behavior, and evolve it as reality changes."

That is the culmination of the entire curriculum.
```
