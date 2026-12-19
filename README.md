# Post-Quantum Cryptography with Hybrid Switching (PQCHS)

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![License: Proprietary](https://img.shields.io/badge/License-Proprietary-red.svg)
![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)
![Node 20+](https://img.shields.io/badge/node-20+-blue.svg)

## Overview

A robust, full-stack secure communication system integrating post-quantum cryptography (PQC) and simulated quantum key distribution (QKD). The architecture heuristically provisions security algorithms based on connection metadata, user priority, and simulated threat thresholds.

### Features
- Heuristic Security Routing based on Threat Levels
- Kyber-768 for Key Encapsulation (KEM)
- Dilithium-3 for Digital Signatures
- AES-256-GCM for Symmetric Encryption
- Simulated QKD Key Distribution
- Real-time messaging via WebSockets
- Dedicated Supervisor Dashboard

## Architecture

```mermaid
flowchart TB
    %% IEEE Standard Architecture Diagram representation
    subgraph Client_Tier ["Client Tier (External Network)"]
        UApp["User Application (React/Vite)"]
        SApp["Supervisor Application (React/Vite)"]
    end

    subgraph DMZ_Tier ["Gateway / Proxy Tier (DMZ)"]
        Nginx["Nginx 1.27 Proxy<br/><small>TLS Termination & Routing</small>"]
    end

    subgraph App_Tier ["Application Tier (Internal Network)"]
        FastAPI["FastAPI Backend<br/><small>Adaptive Hybrid PQC & QKD Routing</small>"]
    end

    subgraph Data_Tier ["Data Persistence Tier"]
        direction LR
        MongoDB[("MongoDB 7.0<br/><small>Document Store</small>")]
        Redis[("Redis 7.4<br/><small>Cache & PubSub</small>")]
    end

    %% Define communication interfaces (Flows)
    UApp -- "HTTPS/WSS<br/>(PQC Secured)" --> Nginx
    SApp -- "HTTPS/WSS<br/>(PQC Secured)" --> Nginx
    
    Nginx -- "HTTP/WS<br/>(Internal Routing)" --> FastAPI
    
    FastAPI -- "TCP<br/>(Data Access)" --> MongoDB
    FastAPI -- "TCP<br/>(State/Queue)" --> Redis

    %% Styling classes conforming to formal diagram standards
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px,color:#000;
    classDef proxy fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef backend fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;
    classDef data fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef client fill:#fce4ec,stroke:#880e4f,stroke-width:2px;
    classDef tier fill:none,stroke:#666,stroke-width:2px,stroke-dasharray: 5 5;

    class Nginx proxy;
    class FastAPI backend;
    class MongoDB,Redis data;
    class UApp,SApp client;
    class Client_Tier,DMZ_Tier,App_Tier,Data_Tier tier;
```

## Threat Analyzer & Cryptographic Dispatch

The system evaluates incoming message payloads and determines routing via an adaptive, resource-aware decision model:

1. **Normalized Security Demand (Eq. 1):**
   $$QTL(f) = w_1 S + w_2 I, \quad w_1 + w_2 = 1.0$$
   - $S \in [0.0, 1.0]$: Payload sensitivity score derived from file extension tiers and keywords.
   - $I \in [0.0, 1.0]$: Normalized sender authorization priority ($I_{raw} / 10.0$).
   - Default weights: $w_1 = 0.60, w_2 = 0.40$.

2. **Dynamic Switching Threshold (Eq. 4):**
   $$a(t) = \frac{A_K(t)}{K_{max}}, \quad \tau_{eff}(a) = \tau_{min} + (\tau_{max} - \tau_{min})(1 - a)$$
   - Adapts the threshold based on QKD reservoir availability $A_K(t)$ relative to capacity $K_{max} = 20$.
   - $\tau_{min} = 0.40, \tau_{max} = 0.80$. When keys are scarce ($a \to 0$), the threshold rises to conserve keys.

3. **Routing Decision & Critical Override (Eq. 5):**
   $$Switch(f) = \begin{cases} \text{QKD}, & QTL(f) \ge \tau_{eff}(a) \;\text{or}\; S \ge S_{crit} \\ \text{PQC}, & \text{otherwise} \end{cases}$$
   - Payloads with $S \ge S_{crit} = 0.85$ (e.g., credentials, certificates) automatically request the QKD-assisted path.

4. **Deadline-Bounded Priority Queue (Eq. 6-8):**
   - If QKD keys are exhausted, critical messages buffer in a Redis min-heap sorted by $\pi(f) = (-QTL(f), t_{arr}(f))$.
   - If wait time $t_{wait} = t_{now} - t_{arr} > T_{deadline}$ ($5.0\text{ s}$), messages are safely dropped and logged to telemetry to prevent unbounded delays.

5. **Defense-in-Depth Hybrid Key Derivation:**
   - On the QKD path, the session key combines the simulated QKD key and ML-KEM shared secret:
     $$K_{master} = \text{HKDF-SHA-256}(qkd\_key \parallel kem\_secret,\; context)$$
   - ML-DSA-65 digitally signs $(kem\_ct \parallel ct \parallel header)$ for end-to-end authenticity.

## Prerequisites
- Docker & Docker Compose
- Node.js 20+ (for local development)
- Python 3.11+ (for local development)

## Quick Start

1. **Clone the repository**
2. **Generate environment configuration**
   ```bash
   ./infra/scripts/generate_env.sh
   ```
3. **Start the infrastructure**
   ```bash
   make up
   ```
4. **Access Applications**
   - User Client: http://localhost:5173
   - Supervisor Dashboard: http://localhost:5174
   - API Docs: http://localhost:8000/docs
5. **Seed Demo Users**
   ```bash
   make seed
   ```

## Development Setup

Use the provided Makefile for convenience:
- `make dev-backend`: Run FastAPI backend locally
- `make dev-user`: Run User frontend locally
- `make dev-supervisor`: Run Supervisor frontend locally
- `make install`: Install all dependencies across services
- `make test`: Run pytest in backend container

## Technology Stack

| Service | Tech |
|---|---|
| Backend | Python, FastAPI, Motor (MongoDB), passlib |
| Frontend User | React, Vite, Tailwind CSS (optional) |
| Frontend Supervisor | React, Vite, Tailwind CSS (optional) |
| Database | MongoDB 7.0 |
| Cache/PubSub | Redis 7.4 |
| Proxy | Nginx 1.27 |

## Project Structure
```
pqc-secure-comm/
├── backend/                  # FastAPI Application
├── frontend-user/            # React User SPA
├── frontend-supervisor/      # React Supervisor SPA
├── infra/                    # Infrastructure configs
│   ├── mongo/
│   ├── nginx/
│   ├── redis/
│   └── scripts/
├── docker-compose.yml
├── Makefile
└── README.md
```

## Limitations, Security Scope & Out of Scope

> **Academic & Prototype Classification**: This project is an experimental prototype and simulation platform designed to study adaptive hybrid post-quantum cryptographic dispatch and key-pool throttling mechanisms. It is not an enterprise-certified E2EE consumer product.

1. **Simulated vs. Physical QKD**: Quantum Key Distribution (QKD) in this codebase is simulated via a background software daemon generating cryptographically secure 256-bit symmetric entropy into a Redis key pool. It does not employ physical optical fibers, single-photon detectors, or quantum channels (BB84 / E91 / decoy state protocols). Consequently, it does not provide physical Information-Theoretic Security against fiber-tapping adversaries without simulated trust assumptions.
2. **Server-Mediated Cryptographic Architecture**: Encryption lifecycle execution occurs server-side via the backend routing engine to enable threat analysis, priority queue buffering, and supervisor telemetry auditing. While all payloads undergo authentic ML-KEM-768 encapsulation, AES-256-GCM authenticated encryption, and ML-DSA-65 digital signatures, this is **not** an end-to-end zero-knowledge client architecture (the backend holds transient access to message context during evaluation).
3. **PQC Cryptographic Acceleration**: When `liboqs` (Open Quantum Safe) shared libraries are compiled on the host system, native C-level ML-KEM-768 and ML-DSA-65 primitives execute. In headless or lightweight containers without `liboqs`, the system operates in calibrated simulation mode matching exact NIST FIPS 203/204 byte lengths and structural invariants.
4. **Out of Scope**: Physical side-channel attacks (DPA/CPA) on host hardware, hardware security module (HSM) key isolation, and physical quantum repeater networks are out of scope.

## License & Copyright

Copyright © 2026 Akarsh Sujay Kumar, Akshithaa K Ballal, Ananya R, and Devraj M P. All rights reserved.

This project and all associated source code, algorithms, and documentation are proprietary software owned jointly by the authors listed above.

No individual or entity may copy, reproduce, duplicate, modify, distribute, publish, deploy, or commercially exploit this software in whole or in part without the prior written permission of all copyright holders.


See the [LICENSE](LICENSE) and [NOTICE](NOTICE) files for complete proprietary terms and conditions.

For licensing inquiries, academic citation, or authorized permissions:
- **Author**: Akarsh Sujay Kumar, Akshithaa K Ballal, Ananya R, and Devraj M P
- **Contacts**: `akarshsujaykumar.23is@saividya.ac.in`,`akshithaakballal.23is@saividya.ac.in`,`ananyar.23is@saividya.ac.in`,`devrajmp.23is@saividya.ac.in`
