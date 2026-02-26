# HomeOrganizer: A Deterministic Asset Reasoning Engine

HomeOrganizer is a high-performance personal asset management ecosystem that bridges local physical archives with cloud-side cognitive intelligence. Built on a "Privacy-First" philosophy, it implements a decoupled architecture to enable complex reasoning over local data without compromising user sovereignty.

---

## Technical Architecture: The Tri-Layer Shield

The system is engineered using a three-tier protection model to ensure request sanitization and token isolation:

### 1. Edge Client (Android / Kotlin)
*   **Reactive Core**: Built with Jetpack Compose and hardware-accelerated persistence via Room (SQLite).
*   **Orchestration**: A proprietary **Function-Calling Handler** that executes search intents strictly within the device sandbox.
*   **Visual Intelligence**: Deep integration with on-device processing units for high-speed document indexing.

### 2. Middleware Gateway (Cloudflare Edge)
*   **Token Isolation**: Acts as a serverless "Black Box" to eliminate client-side API key exposure.
*   **Payload Sanitization**: Automated filtering of JSON artifacts to ensure compliance with strict inference schemas.
*   **Dynamic Routing**: On-the-fly model switching between Gemini 2.5 Flash and Pro series.

### 3. Neural Core (Gemini 2.5 series)
*   **Stateless Inference**: High-level reasoning for household categorization and spatial logic.
*   **Contextual RAG**: A customized Retrieval-Augmented Generation flow providing real-time situational awareness.

---

## Visual Preview

| Smart Dashboard | Sovereign Agent Chat | Secure Local Search |
| :--- | :--- | :--- |
| <img src="assets/dashboard.png" width="260"> | <img src="assets/chat.png" width="260"> | <img src="assets/search.png" width="260"> |

---

## Strategic Innovations

### Privacy-Preserving Function Calling
Unlike standard RAG implementations that require uploading entire document indices to the cloud, HomeOrganizer generates a **Search Intent** via the LLM. The actual data retrieval occurs locally. Only relevant data snippets are returned to the model for final synthesis—ensuring your database never leaves your device.

### Zero-Trust Data Flow
All external telemetry and inference requests are mediated through a secure serverless gateway (`api.homeorg.work`), providing a cryptographic barrier between your local environment and external AI providers.

---

## Project Status & Roadmap

*   **Current Version**: v1.0.0-Stable
*   **License**: GNU General Public License v3.0
*   **Deployment**: Cloudflare Shield Active

**Upcoming Implementations**:
- End-to-End Encrypted Multi-device Synchronization.
- Computer Vision based dynamic floor-plan mapping.

---

## Intellectual Property & Source Availability

This repository serves as a **Showcase and Architectural Portfolio**. 

**Notice on Source Access**:
While the high-level system design is public, the core implementation logic and proprietary gateway scripts are maintained in a **Private Repository** to protect the author's technical trade secrets. Unauthorized commercial reproduction of the Cloudflare-Gemini middleware orchestration is restricted.

---

Copyright (c) 2026 [您的名字/ID]. All rights reserved.
