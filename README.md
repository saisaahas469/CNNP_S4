# Computer Networks and Network Programming (25CS2208E)

![Course](https://img.shields.io/badge/Course-25CS2208E-blue)
![University](https://img.shields.io/badge/KL%20Deemed%20to%20be%20University-CSE--1-indigo)
![Academic%20Year](https://img.shields.io/badge/2026--2027-Even%20Sem%20%7C%20Sec%205-teal)
![Stack](https://img.shields.io/badge/Stack-C%20%7C%20Python%20%7C%20Linux%20%7C%20Wireshark-orange)
![MOOCs](https://img.shields.io/badge/Aligned-Coursera%20%7C%20Cisco%20CCNA-success)

This repository contains the **Skilling**, **Project**, and **MOOC's Certifications** records for **Computer Networks and Network Programming (`25CS2208E`)** at **K L Deemed to be University** (Department of Computer Science and Engineering – 1, KLBCH).

---

## Course Overview

**Computer Networks and Network Programming** is a 12-week, project-based engineering course following an *inside-out* progression from physical transmission and packet measurement to transport protocols, routing, switching, network security, and QoS. Students build and operate a programmable campus internetwork (**SETU-LINK**), implement a network protocol stack in C (**SETU-STACK**), and engineer predictable network performance under contention (**SETU-EDGE**).

The course incorporates industry-aligned MOOCs:
- **Coursera — Computer Networking** (`coursera.org/learn/computer-networking`)
- **Cisco Networking Academy — CCNA** (`netacad.com/courses/ccna`)

### Course Details

| Attribute | Details |
| :--- | :--- |
| **Course Title** | Computer Networks and Network Programming |
| **Course Code** | `25CS2208E` |
| **L-T-P-S Structure** | `2-0-0-4` |
| **Credits** | `3` |
| **Pre-requisite** | `25MT1002E` – Discrete Mathematics |
| **Academic Session** | 2026–2027, Even Semester (Section 5) |
| **Course Coordinator** | Dasari Alekhya |
| **Team Members** | Saahas Vaddi (`2520030256`) · `2520030429` · `2520030495` |

---

## Repository Structure

```text
.
├── Skill/
│   ├── 2520030256/
│   │   ├── skill-1/        # Encapsulation Builder & Packet Capture
│   │   ├── skill-2/        # Three-Point Capture Analysis
│   │   ├── skill-3/        # Queueing Curve, Little's Law & Buffer Analysis
│   │   ├── skill-4/        # Percentiles, BDP & Buffer Analysis
│   │   ├── skill-5/        # Socket Walkthrough, Backlog & HTTP Framing
│   │   ├── skill-6/        # DNS Resolution & Web Page Load Analysis
│   │   ├── skill-7/        # I/O Model Comparison & Memory Budget Analysis
│   │   ├── skill-8/        # Level-Triggered & Edge-Triggered I/O, Backpressure
│   │   ├── skill-9/        # TCP State Machine, Sequence Numbers & Reassembler
│   │   ├── skill-10/       # RTO Estimation & Loss Recovery
│   │   ├── skill-11/       # Slow Start, AIMD Convergence & Buffer Sizing
│   │   └── skill-12/       # Mathis Model & TLS 1.3
│   ├── 2520030429/
│   └── 2520030495/
├── Project/
├── MOOC's certifications/
│   ├── 2520030256/
│   ├── 2520030429/
│   └── 2520030495/
└── README.md
```

---

## Lab Records Index

### Skilling Experiments — `2520030256` (`Skill/2520030256/`)

| Skill | Experiment | Summary | Files | CO |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Encapsulation Builder** | Analyze the overhead introduced by protocol headers and determine how encapsulation affects network efficiency. | [Skill 1.pdf](./Skill/2520030256/skill-1/Skill%201.pdf) · [Skill1Qs.pdf](./Skill/2520030256/skill-1/Skill1Qs.pdf) · [skill 1.pcapng](./Skill/2520030256/skill-1/skill%201.pcapng) | `CO1` |
| **2** | **Three-Point Capture** | Analyze packet captures from three points in a network path to understand packet flow and identify performance differences. | [Skill Lab-2-Ans.pdf](./Skill/2520030256/skill-2/Skill%20Lab-2-Ans.pdf) · [Skill Lab-2-Qs.pdf](./Skill/2520030256/skill-2/Skill%20Lab-2-Qs.pdf) | `CO1` |
| **3** | **Queueing Curve, Little's Law & Buffer Analysis** | Identify the queueing threshold (knee), examine buffer behavior, and experimentally validate Little's Law. | [SKILL EXP-3.pdf](./Skill/2520030256/skill-3/SKILL%20EXP-3.pdf) · [Skill Lab-3-Ans.pdf](./Skill/2520030256/skill-3/Skill%20Lab-3-Ans.pdf) | `CO1` |
| **4** | **Percentiles, BDP & Buffer Analysis** | Establish network performance baselines, introduce network impairments, and analyze latency percentiles to identify misleading measurements. | [CNNP skill-4.pdf](./Skill/2520030256/skill-4/CNNP%20skill-4.pdf) | `CO1` |
| **5** | **Socket Walkthrough, Backlog & HTTP Framing** | Examine socket communication and connection backlogs, implement HTTP message framing, and investigate framing-related errors. | [CNNP skill-5.pdf](./Skill/2520030256/skill-5/CNNP%20skill-5.pdf) | `CO2` |
| **6** | **DNS Resolution & Web Page Load Analysis** | Trace the DNS resolution process, examine caching behavior and TTL values, and analyze their impact on web page loading. | [CNNP skill-6.pdf](./Skill/2520030256/skill-6/CNNP%20skill-6.pdf) | `CO2` |
| **7** | **I/O Model Comparison & Memory Budget Analysis** | Compare `fork`, `thread`, `select`, and `epoll` server I/O models under a common workload and evaluate PSS memory consumption and latency. | [CNNP skill-7.pdf](./Skill/2520030256/skill-7/CNNP%20skill-7.pdf) | `CO2` |
| **8** | **Level-Triggered & Edge-Triggered I/O, Backpressure** | Examine `EPOLLIN` and `EPOLLET` event handling, implement watermark-based `EPOLLOUT` backpressure, and diagnose a silent partial-read fault. | [CNNP skill-8.pdf](./Skill/2520030256/skill-8/CNNP%20skill-8.pdf) | `CO2` |
| **9** | **TCP State Machine, Sequence Numbers & Reassembler** | Implement and analyze TCP connection states, 32-bit sequence number wrap-around arithmetic, and out-of-order segment reassembly. | [CNNP skill-9.pdf](./Skill/2520030256/skill-9/CNNP%20skill-9.pdf) | `CO2` |
| **10** | **RTO Estimation & Loss Recovery** | Estimate retransmission timeout (RTO) using RFC 6298, implement Fast Retransmit/Fast Recovery, and validate the stack under packet loss. | [CNNP skill-10.pdf](./Skill/2520030256/skill-10/CNNP%20skill-10.pdf) | `CO2` |
| **11** | **Slow Start, AIMD Convergence & Buffer Sizing** | Analyze TCP Slow Start and AIMD congestion control, observe multi-flow fairness convergence, and evaluate bottleneck buffer-sizing trade-offs. | [CNNP skill-11.pdf](./Skill/2520030256/skill-11/CNNP%20skill-11.pdf) | `CO2` |
| **12** | **Mathis Model & TLS** | Predict TCP throughput using the Mathis model, configure authenticated TLS 1.3 communication with OpenSSL, and compare against measured performance. | [CNNP skill-12.pdf](./Skill/2520030256/skill-12/CNNP%20skill-12.pdf) | `CO2` |

### Project (`Project/`)

- *Pending upload*

### MOOC's Certifications (`MOOC's certifications/`)

| Student ID | Folder | Status |
| :--- | :--- | :--- |
| `2520030256` | [MOOC's certifications/2520030256](./MOOC's%20certifications/2520030256) | *Pending upload* |
| `2520030429` | [MOOC's certifications/2520030429](./MOOC's%20certifications/2520030429) | *Pending upload* |
| `2520030495` | [MOOC's certifications/2520030495](./MOOC's%20certifications/2520030495) | *Pending upload* |
