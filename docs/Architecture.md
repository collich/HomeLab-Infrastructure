# Architecture

#### Current Architecture Version: V1

This document provides a comprehensive overview of the HomeLab infrastructure architecture. All architectural changes, including application updates and hardware modifications, will be documented here with version updates and change logs.

**Upcoming Changes**: Version 2 is currently in development to incorporate networking optimizations that will reduce latency through improved physical proximity of key infrastructure components.

## Architecture Diagrams

This section contains detailed diagrams and technical notes describing the infrastructure layout. These diagrams are living documents that will be updated to reflect infrastructure changes and improvements.

### Version 1 (V1)

The current architecture implements a hybrid cloud approach, utilizing two distinct nodes to balance security, accessibility, and resource management:

#### Public VM Node (Cloud VPS)

This node serves as the public-facing gateway, providing secure external access to the homelab services. It includes:

- **Tailscale (Route Acceptor)**: Accepts route advertisements from the local node, establishing a secure VPN tunnel for bidirectional communication
- **Nginx Proxy Manager (NPM)**: Acts as the reverse proxy, routing incoming HTTPS requests to appropriate backend services through the Tailscale tunnel
- **Komodo Periphery Agent**: Provides remote management capabilities for the public VM infrastructure
All components run within a dedicated Docker host

All components run within a dedicated Docker hosting network for network isolation and simplified management.

#### Local Node (MiniPC Server)

**Storage Layer:**

**SSD 1**: Hosts the operating system and application binaries
**SSD 2**: Provides dedicated storage for application data, user files, and backups

Docker Hosting Network:

- **Tailscale (Route Advertiser)**: Advertises only the hosting network IP addresses, maintaining security by not exposing the entire local network
- **Komodo Core**: Central management interface for orchestrating both local and remote Komodo Periphery agents
- **Komodo Periphery (Local)**: Local agent for container and service management
- Application Stack: Hosts the following self-hosted services:
  - **OpenCloud**: Personal cloud storage and collaboration platform
  - **Semaphore UI**: Web-based interface for Ansible automation and playbook management
  - **Glance**: Dashboard for monitoring and system overview
  - **Gitea**: Self-hosted Git repository management
  - **Immich**: Photo and video backup solution with AI-powered features

#### Architecture Flow

1. External users access services via HTTPS through the public internet
2. Nginx Proxy Manager on the Public VM receives requests and performs SSL termination
3. Traffic is routed through the Tailscale VPN tunnel to the Local Node
4. Tailscale on the Local Node forwards requests to the appropriate application containers
5. Applications access data storage on SSD2 as needed
6. Komodo Core provides centralized management for all infrastructure components across both nodes

#### DrawIO Diagram:

![Architecture Diagram V1](../diagrams/Architecture_V1.drawio.png)

Mermaid Diagram:

```mermaid
graph TB
    subgraph Internet["☁️ Internet"]
        Users["👥 Users"]
    end

    subgraph PublicVM["🖥️ Public VM (Cloud VPS)"]
        subgraph HostingNetworkPublic["🔷 Docker Hosting Network"]
            TS_Public["Tailscale<br/>(Route Acceptor)"]
            NPM["Nginx Proxy Manager<br/>(Reverse Proxy)"]
        end
        Komodo_Periphery_Public["Komodo Periphery<br/>(Agent Container)"]
    end

    subgraph LocalNode["🏠 Local Node (MiniPC Server)"]
        subgraph Storage["💾 Storage"]
            SSD1["SSD 1<br/>(OS & Apps)"]
            SSD2["SSD 2<br/>(Data)"]
        end
        
        subgraph HostingNetworkLocal["🔷 Docker Hosting Network"]
            TS_Local["Tailscale<br/>(Route Advertiser)<br/>Advertising Hosting IPs Only"]
            Komodo_Core["Komodo Core<br/>(Management UI)"]
            Komodo_Periphery_Local["Komodo Periphery<br/>(Local Agent)"]
            
            subgraph Apps["📦 Applications (Various Internal IPs)"]
                OpenCloud["OpenCloud"]
                Semaphore["Semaphore UI<br/>(Ansible)"]
                Glance["Glance"]
                Gitea["Gitea"]
                Immich["Immich"]
            end
        end
    end

    %% Connections
    Users -->|HTTPS| NPM
    NPM -->|Reverse Proxy| TS_Public
    TS_Public -.->|Tailscale VPN| TS_Local
    
    TS_Local ---|Access Apps| Apps
    
    Komodo_Core -->|Manages| Komodo_Periphery_Local
    Komodo_Core -.->|Manages via Tailscale| Komodo_Periphery_Public
    
    Komodo_Periphery_Local -->|Controls| Apps
    Komodo_Periphery_Public -->|Controls| HostingNetworkPublic
    
    Apps ---|Store Data| SSD2
    Komodo_Core ---|Runs On| SSD1
    Apps ---|Runs On| SSD1

    %% Styling
    classDef publicNode fill:#e1f5ff,stroke:#01579b,stroke-width:3px
    classDef localNode fill:#f3e5f5,stroke:#4a148c,stroke-width:3px
    classDef network fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef storage fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    classDef apps fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    
    class PublicVM publicNode
    class LocalNode localNode
    class HostingNetworkPublic,HostingNetworkLocal network
    class Storage storage
    class Apps apps
```

---

- *Created on*: 15 September 2025
- *Last Updated*: 19 January 2026
