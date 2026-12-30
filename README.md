# Engineering Portfolio

**Timur Khayretdinov — Software & Systems Engineer**

Software Engineering · Applied AI · Infrastructure · Systems Integration

I design, develop, deploy, and maintain software systems independently, combining application development, artificial intelligence, infrastructure engineering, and business process automation.

My experience includes over two years of professional engineering work, enterprise software platforms, self-hosted AI infrastructure, distributed networking, native Windows applications, and independent software products.

## Engineering Profile

- End-to-end ownership of software projects.
- Independent system design and architectural decision-making.
- Enterprise application development and business process automation.
- AI infrastructure, model serving, and retrieval-augmented generation.
- Linux and Windows infrastructure engineering.
- Network engineering, diagnostics, and performance optimization.
- AI-assisted software engineering with human oversight and technical validation.

## Contents

- [Commercial Engineering](#commercial-engineering-1)
  - [Enterprise ERP Platform](#01-enterprise-erp-platform)
  - [Enterprise RAG & AI Platform](#02-enterprise-rag--ai-platform)
  - [Rating & Data Enrichment Platform](#03-rating--data-enrichment-platform)
  - [Enterprise Learning Platform](#04-enterprise-learning-platform)
  - [High-Availability Infrastructure](#05-high-availability-infrastructure)
  - [Offline-First Android Application](#06-offline-first-android-application)
  - [Enterprise Systems Integration](#07-enterprise-systems-integration)
- [Independent Engineering](#independent-engineering-1)
  - [WindowsThreadOrchestrator](#08-windowsthreadorchestrator)
  - [SXRealms](#09-sxrealms)
  - [VPN Cascade & Network Infrastructure](#10-vpn-cascade--network-infrastructure)
  - [AI Code — Local AI Engineering Environment](#11-ai-code--local-ai-engineering-environment)
  - [Clippy](#12-clippy)
  - [YTMediaStudio](#13-ytmediastudio)
  - [Local Generative AI Lab](#14-local-generative-ai-lab)
  - [Hardware & Performance Engineering](#15-hardware--performance-engineering)
- [Technology Overview](#technology-overview)
- [Professional Opportunities](#professional-opportunities)

## Project Directory

### Commercial Engineering

| Project | Engineering Domain |
|---|---|
| Enterprise ERP Platform | Enterprise Architecture, Full-Stack |
| Enterprise RAG & AI Platform | Applied AI, LLM Infrastructure |
| Rating & Data Enrichment Platform | Data Engineering, Systems Integration |
| Enterprise Learning Platform | Full-Stack, Business Automation |
| High-Availability Infrastructure | DevOps, IT Operations |
| Offline-First Android Application | Mobile Engineering |
| Enterprise Systems Integration | Integration Engineering |

### Independent Engineering

| Project | Engineering Domain |
|---|---|
| WindowsThreadOrchestrator | Windows Internals, Rust |
| SXRealms | Full-Stack, Media Infrastructure |
| VPN Cascade | Networking, Infrastructure |
| AI Code | Local AI, Process Orchestration |
| [Clippy](https://github.com/s777enx/Clippy) | Native Windows Multimedia |
| [YTMediaStudio](https://github.com/s777enx/YTMediaStudio) | Desktop Software Engineering |
| Local Generative AI Lab | AI Deployment, Inference |
| Hardware & Performance Engineering | System Optimization, Diagnostics |

---

# Commercial Engineering

The following projects represent professional engineering work performed independently. Commercial source code, customer data, internal documentation, and confidential implementation details are not publicly disclosed.

## 01. Enterprise ERP Platform

**Domain:** Enterprise Software / Full-Stack Engineering / Systems Architecture

Designed and developed a comprehensive enterprise resource planning platform integrating operational management, workforce administration, business workflows, communication, and external services.

### Engineering Scope

- Multi-tenant application architecture.
- Role-based access control and tenant-level data isolation.
- Workforce scheduling, photo-based shift confirmation, and timesheet approval and export.
- Recruitment and personnel management workflows.
- CRM, procurement, inventory, and document management.
- Client-facing portals and reporting systems.
- Real-time messaging and notifications.
- Email, telephony, and external service integrations.
- Audit logging and administrative controls.

### Technical Highlights

- Transactional concurrency control using PostgreSQL advisory locks.
- Idempotent webhook processing and external event synchronization.
- Shared API contracts and runtime validation.
- S3-compatible object storage with access isolation and retention mechanisms.
- Real-time communication through SSE and WebSockets.
- Blue-green deployment mechanisms and transactional database migrations.

**Technologies:** TypeScript, React, Vite, Express, PostgreSQL, Drizzle ORM, Zod, TanStack Query, S3-compatible storage, Nginx, systemd, GitHub Actions.

---

## 02. Enterprise RAG & AI Platform

**Domain:** Applied AI / LLM Infrastructure / Systems Integration

Developed an enterprise AI ecosystem for document processing, knowledge retrieval, language model inference, and integration into existing business applications.

### Engineering Scope

- Document ingestion and text extraction.
- Document chunking and embedding generation.
- Semantic and lexical retrieval.
- Hybrid search and result fusion.
- Streaming language model responses.
- OpenAI-compatible model gateway.
- Self-hosted GPU inference infrastructure.
- Integration with Nextcloud through a custom application.
- Document lifecycle management and application-level access controls.

### Technical Highlights

- Hybrid retrieval combining vector similarity and BM25.
- Asynchronous database operations.
- Separation of retrieval, inference, and application layers.
- Streaming responses through Server-Sent Events.
- Containerized model-serving infrastructure.

**Technologies:** Python, FastAPI, SQLAlchemy, PostgreSQL, pgvector, LangChain, BM25, vLLM, Docker, PHP, JavaScript, Nextcloud.

---

## 03. Rating & Data Enrichment Platform

**Domain:** Full-Stack Engineering / Data Engineering / Systems Integration

Developed a platform for organizational data management, structured evaluation, rating aggregation, and external data enrichment.

### Engineering Scope

- Organizational catalogs and relationship modeling.
- Versioned rating factors and evaluation models.
- Evidence-based scoring and confidence constraints.
- Organizational and holding-level rating aggregation.
- Entity deduplication and identifier migration.
- Data collection, parsing, and normalization.
- Batch imports and enrichment workflows.
- Background task management, monitoring, and cancellation.
- Integration between data-processing and public-facing applications.

**Technologies:** TypeScript, React, Next.js, Express, PostgreSQL, Drizzle ORM, Zod, TanStack Query.

---

## 04. Enterprise Learning Platform

**Domain:** Full-Stack Engineering / Business Process Automation

Developed an internal educational and informational platform supporting employee training, interactive instructions, content management, and reporting.

### Engineering Scope

- Dynamic lesson creation and editing.
- Structured educational content.
- Interactive step-by-step training scenarios.
- Administrative content management.
- Image and document handling.
- Reporting and informational modules.
- Separation of lesson content from presentation logic.

**Technologies:** PHP, JavaScript, HTML, CSS, JSON, Composer.

---

## 05. High-Availability Infrastructure

**Domain:** Infrastructure Engineering / DevOps / IT Operations

Designed and deployed infrastructure supporting enterprise applications, with an emphasis on service availability, operational continuity, and maintainability.

### Engineering Scope

- Physical server selection and deployment.
- Linux server administration and system hardening.
- Containerized application environments.
- Kubernetes-based service orchestration.
- Application-level redundancy.
- Reverse proxy configuration and load balancing.
- Primary-replica database configuration.
- S3-compatible object storage replication.
- Monitoring, automated backups, and recovery procedures.
- Infrastructure troubleshooting and incident investigation.

**Technologies:** Linux, Docker, Kubernetes, k3s, Nginx, PostgreSQL, Redis, Bash, SSH, systemd.

---

## 06. Offline-First Android Application

**Domain:** Mobile Engineering / Backend Integration

Developed a corporate Android application for field operations under intermittent network connectivity.

### Engineering Scope

- Offline-first application functionality.
- Local persistence of collected data and media.
- Background synchronization after connectivity restoration.
- Integration with enterprise backend services.
- Photo reporting associated with operational tasks.
- Geolocation-based reporting.
- Server-side media management, moderation, and audit logging.

---

## 07. Enterprise Systems Integration

**Domain:** Systems Integration / IT Operations / Business Automation

Developed and maintained integrations between enterprise applications, external services, industrial equipment, and workstation infrastructure.

### Engineering Scope

- Accounting and warehouse management integrations.
- Industrial equipment and handheld terminal integration.
- Payment gateway integration.
- Telephony and communication services.
- External API and webhook automation.
- Nextcloud application development and customization.
- Raspberry Pi-based remote workstation infrastructure.
- Multi-monitor remote desktop configurations.
- USB and audio redirection.
- Windows Server administration.
- Application performance optimization.
- Network connectivity diagnostics.

**Technologies:** Python, PHP, JavaScript, REST APIs, Nextcloud, Redis, Nginx, PHP-FPM, OPcache, Docker, Raspberry Pi, FreeRDP, Windows Server, 1C.

---

# Independent Engineering

Personal software projects and infrastructure experiments developed to solve practical technical problems and explore system-level engineering.

## 08. WindowsThreadOrchestrator

**Status:** Private · Work in progress.

**Domain:** Windows Internals / Systems Programming / Performance Engineering

An experimental Windows application for observing thread scheduling behavior and managing thread placement through native operating system interfaces.

### Engineering Scope

- Event Tracing for Windows (ETW) telemetry.
- Process and thread inventory.
- CPU topology and SMT awareness.
- Thread priority management.
- Ideal Processor and CPU Sets management.
- Window-based telemetry aggregation.
- Thread identity and state validation.
- Transactional configuration changes.
- Recovery journal and independent restoration process.
- Synthetic workloads and telemetry replay.
- Native GUI, CLI, and CSV diagnostics.

### Technical Highlights

- Separation of platform-independent policy logic from Windows-specific execution.
- Non-blocking telemetry collection and event-loss tracking.
- Read-back verification of system changes.
- Conflict-aware restoration of modified thread properties.
- Recovery mechanisms designed to preserve external changes.

**Technologies:** Rust, Win32 API, ETW, Windows CPU Sets, QPC.

**Status:** Experimental implementation with historical synthetic workload and recovery tests. Gaming performance improvements have not been independently validated.

---

## 09. SXRealms

**Domain:** Full-Stack Engineering / Media Infrastructure

A privately maintained modular web platform combining user profiles, social functionality, media management, and background processing.

### Engineering Scope

- User profiles and social connections.
- Media galleries and visibility controls.
- Video upload, processing, and publication.
- Background media processing workers.
- Video metadata extraction and preview generation.
- HLS-related media processing.
- Media access authorization.
- WebSocket-based functionality.
- Telegram integration.
- Disk-aware media cleanup.

### Technical Highlights

- Separation of web requests, media authorization, and background processing.
- Independent media delivery layer.
- Dedicated video-processing lifecycle.
- Service-level deployment and process management.

**Technologies:** Python, Flask, Jinja2, SQLite, FFmpeg, FFprobe, WebSockets, Gunicorn, Nginx, systemd.

**Status:** Private · Closed source.

---

## 10. VPN Cascade & Network Infrastructure

**Domain:** Network Engineering / DevOps / IT Operations

Designed and maintained a multi-node private networking infrastructure with automated routing configuration, connectivity monitoring, and operational recovery mechanisms.

### Engineering Scope

- Multi-node traffic routing.
- Automated network configuration management.
- Dynamic route selection.
- Failover and failback behavior.
- Connection pooling and reuse.
- TCP connectivity and latency diagnostics.
- Automated health checks.
- Service monitoring and scheduled maintenance.
- Configuration verification and rollback procedures.

### Technical Highlights

- Separation of routing policy from transport configuration.
- Connection reuse for fixed routing paths.
- Preservation of dynamic routing behavior for new connections.
- Verification of configuration templates against generated runtime state.
- Controlled network experiments and rollback-oriented operational procedures.

**Technologies:** Linux, Xray, Nginx, systemd, Python, Bash, TCP/IP, JSON.

**Source Availability:** Private infrastructure. Operational configurations and access details are not disclosed.

---

## 11. AI Code — Local AI Engineering Environment

**Domain:** AI Infrastructure / Developer Productivity / Process Orchestration

Developed a local integration and orchestration environment for AI-assisted engineering workflows on Windows.

### Engineering Scope

- Local AI service orchestration.
- OpenAI-compatible API integration.
- Model request routing.
- Assistant and review service integration.
- MCP integration points.
- Automated startup and shutdown of local services.
- Child process lifecycle management.
- Local artifact tracking and cleanup.

### Technical Highlights

- Windows Job Objects for managing dependent processes.
- Separation of launcher, routing, and assistant services.
- Integration of local inference engines and external AI development tools.
- Path validation and application-managed artifact cleanup.

**Technologies:** Python, JavaScript, Node.js, Windows API, MCP, OpenCode, Hermes, Basalt.

Third-party inference engines, models, and AI clients are used as dependencies rather than presented as original implementations.

---

## 12. Clippy

[Source and releases](https://github.com/s777enx/Clippy)

**Domain:** Native Windows Development / Multimedia Engineering

A lightweight Windows utility for recording a selected screen region with system audio.

### Engineering Scope

- Global keyboard shortcuts.
- Interactive screen-region selection.
- Native screen capture.
- System audio recording.
- Audio and video timestamp management.
- H.264 and AAC encoding.
- MP4 container generation.
- System tray integration.
- Clip management and automatic retention.

### Technical Highlights

- Native Windows multimedia interfaces.
- Independent audio and video capture pipelines.
- Timestamp-based media synchronization.
- Atomic filename reservation.
- Application-owned file lifecycle management.

**Technologies:** Rust, Win32, GDI, WASAPI, Media Foundation, H.264, AAC.

---

## 13. YTMediaStudio

[Source and releases](https://github.com/s777enx/YTMediaStudio)

**Domain:** Desktop Software Engineering / Multimedia Integration

A Windows desktop application for retrieving media metadata and downloading authorized media in selectable formats and quality levels.

### Engineering Scope

- Media metadata retrieval.
- Format and quality selection.
- Asynchronous download operations.
- Progress reporting and application logs.
- Audio and video processing.
- Operation cancellation.
- Child process tree management.

### Technical Highlights

- Asynchronous integration with external command-line tools.
- Debounced metadata requests.
- Responsive desktop UI during background operations.
- Cancellation of multi-process media workflows.

**Technologies:** C#, .NET, WPF, yt-dlp, FFmpeg.

---

## 14. Local Generative AI Lab

**Domain:** AI Infrastructure / Model Deployment / Inference Engineering

A personal GPU-based environment for experimenting with locally hosted language models and generative AI systems.

### Engineering Scope

- Local language model deployment.
- Quantized model execution.
- GPU and system memory management.
- Model-serving configuration.
- OpenAI-compatible inference endpoints.
- Integration with AI coding assistants and agent frameworks.
- Local image generation environments.
- Inference troubleshooting and performance tuning.

**Technologies:** Qwen, GLM, Basalt, vLLM, OpenCode, Hermes, ComfyUI, SwarmUI, NVIDIA GPU infrastructure.

**Hardware Environment:** NVIDIA RTX 4080 16 GB, AMD Ryzen 7 9800X3D, 32 GB DDR5.

---

## 15. Hardware & Performance Engineering

**Domain:** Computer Systems / Hardware Diagnostics / Performance Optimization

Practical experience configuring, diagnosing, and optimizing desktop computers, workstations, and server hardware.

### Engineering Scope

- Hardware selection, assembly, and configuration.
- BIOS and UEFI configuration.
- CPU, GPU, and memory optimization.
- Precision Boost Overdrive and per-core Curve Optimizer tuning.
- Thermal and power management.
- Stability testing and workload analysis.
- Operating system diagnostics.
- Memory and resource utilization analysis.
- Driver and system configuration troubleshooting.
- Workstation optimization for gaming, development, and AI inference.

---

# Technology Overview

| Category | Technologies |
|---|---|
| Programming | Python, TypeScript, JavaScript, Rust, C#, PHP, SQL, Bash, PowerShell |
| Backend | FastAPI, Flask, Express, REST APIs, Webhooks |
| Frontend | React, Next.js, Vite, HTML, CSS, Jinja2 |
| Databases | PostgreSQL, SQLite, Redis, pgvector, Drizzle ORM, SQLAlchemy |
| Artificial Intelligence | LLMs, RAG, AI Agents, vLLM, LangChain, TEI, ONNX, MCP |
| Infrastructure | Linux, Windows Server, Docker, Kubernetes, k3s, Nginx, systemd |
| Networking | TCP/IP, DNS, SOCKS5, Reverse Proxies, Load Balancing |
| Windows Engineering | Win32, ETW, CPU Sets, WASAPI, Media Foundation, WPF |
| Multimedia | FFmpeg, FFprobe, HLS, H.264, AAC |
| Development Operations | Git, GitHub Actions, CI/CD, Monitoring, Backup and Recovery |

# Engineering Principles

- Understand the problem before selecting technologies.
- Design systems around practical requirements and operational constraints.
- Separate responsibilities across application and infrastructure layers.
- Consider failure scenarios, recovery, and maintainability.
- Validate technical decisions through testing and observable behavior.
- Use AI-assisted engineering tools while maintaining responsibility for architectural decisions, integration, and validation.
- Distinguish implemented functionality from experimental or planned capabilities.

# Confidentiality & Source Availability

Commercial projects are proprietary. Their source code, customer information, internal configurations, and confidential documentation are not included in this portfolio.

Independent projects may also remain closed-source for privacy, security, or personal ownership reasons.

Technical descriptions focus on engineering responsibilities, architectural concepts, implemented functionality, and available verification evidence.

# Professional Opportunities

Open to international employment and relocation in the following areas:

- Software Engineering
- Applied AI Engineering
- AI Infrastructure & LLMOps
- Backend & Full-Stack Development
- Systems Engineering
- DevOps & IT Operations
- Systems Integration
- Technical Automation

**English:** B2 (Upper-Intermediate)

**Mobility:** Open to international relocation and on-site employment.

**Work Authorization:** Visa sponsorship required.

# Contact

**Timur Khayretdinov**

- GitHub: [s777enx](https://github.com/s777enx)
- Email: [s777enx@gmail.com](mailto:s777enx@gmail.com)
