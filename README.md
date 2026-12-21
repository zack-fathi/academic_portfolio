# Academic Portfolio

I'm a graduate student at Georgia Tech pursuing an M.S. in Computer Science through the OMSCS program, specializing in Computing Systems. I previously earned my B.S. in Computer Science from the University of Michigan.

My interests lie in operating systems, distributed systems, computer networks, and cloud computing, with a particular focus on building backend services and large-scale software infrastructure.

Professionally, I work as an Associate Cloud Infrastructure Engineer at SITA, developing and maintaining cloud-based identity and access management services.

## Graduate Coursework & Projects

### CS 6210 — Advanced Operating Systems (AOS)
*Fall 2026*

- **CPU Scheduler:** Developed a dynamic CPU scheduler in C using KVM and libvirt to monitor virtual CPU utilization and balance workloads across physical CPUs.
- **Memory Coordinator:** Implemented a memory management system that dynamically reallocates memory across virtual machines based on guest and host memory utilization.
- **Synchronization Barriers:** Implemented and benchmarked dissemination and tournament barriers using OpenMP and MPI, including a hybrid shared-memory and distributed-memory implementation.
- **Distributed Store:** Developed an asynchronous, multithreaded gRPC service in C++ to handle concurrent client requests, communicate with multiple vendor services, and aggregate responses using asynchronous RPCs and completion queues.

**Technologies:** C, C++, Linux, KVM, libvirt, OpenMP, MPI, gRPC

### CS 6250 — Computer Networks (CN)
*Spring 2026*

- **Spanning Tree:** Implemented a distributed spanning tree algorithm in Python to prevent Layer 2 forwarding loops and adapt to network topology changes through decentralized message exchange.
- **Distance Vector Routing:** Implemented a distributed Bellman-Ford algorithm to compute least-cost network paths and handle negative-weight links and negative cycles.
- **SDN Firewall:** Developed a configurable software-defined networking firewall using Python, POX, and OpenFlow. Used Mininet and Wireshark to test network behavior and analyze TCP, UDP, and ICMP traffic.
- **BGP Hijacking:** Constructed simulated autonomous system topologies using Mininet and Quagga to investigate interdomain routing vulnerabilities, prefix advertisements, and routing convergence.
- **BGP Measurements:** Developed Internet measurement tools using CAIDA's PyBGPStream to analyze historical BGP data, routing table growth, AS-path evolution, announcement-withdrawal events, and remote-triggered blackholing (RTBH).

**Technologies:** Python, Linux, Mininet, OpenFlow, POX, Wireshark, tshark, Quagga, PyBGPStream

### CS 6200 — Graduate Introduction to Operating Systems (GIOS)
*Fall 2025*

- **Multithreaded File Server:** Implemented a TCP-based file server and client in C using an HTTP-like application-layer protocol. Utilized a boss-worker thread pool architecture, work queues, mutexes, and condition variables to support concurrent file transfers.
- **Proxy and Cache Server:** Developed an HTTP proxy using libcurl and a multithreaded cache server using shared-memory interprocess communication (IPC), with separate command and data channels and synchronization between processes.
- **Distributed File System:** Implemented a distributed file system in C++ using gRPC and Protocol Buffers, supporting remote file operations, weakly consistent client-side caching, server-managed write locks, and file synchronization across multiple clients.

**Technologies:** C, C++, Linux, POSIX Threads, TCP/IP Sockets, Shared Memory, IPC, libcurl, gRPC, Protocol Buffers, inotify

## Research & Academic Experience

### CS 8903 — Georgia Tech Educational Data Mining Lab (GTEDM)
*Summer 2026*

Contributed to the development of a cloud-based research dashboard designed to provide researchers with access to educational datasets and analytical tools.

The project involved:

- Cloud infrastructure and containerized application deployment.
- CI/CD pipelines and deployment automation.
- Cloud-based PostgreSQL database management.
- Full-stack application development using React and Flask.

**Technologies:** Python, React, Flask, PostgreSQL, Azure, Docker, GitHub Actions

## Technologies & Tools

| Category | Technologies |
|---|---|
| Languages | C, C++, Python, SQL |
| Systems Programming | Linux, POSIX, Pthreads, Shared Memory, IPC |
| Virtualization | KVM, libvirt |
| Parallel Computing | MPI, OpenMP |
| Networking | TCP/IP, BGP, Mininet, OpenFlow, POX, Wireshark |
| Distributed Systems | gRPC, Protocol Buffers |
| Cloud & Infrastructure | Azure, Docker, Kubernetes |
| Web & Databases | React, Flask, PostgreSQL |
| Development & CI/CD | Git, GitHub Actions |

---

*Coursework source code and repositories are kept private in accordance with Georgia Tech's academic integrity requirements.*
