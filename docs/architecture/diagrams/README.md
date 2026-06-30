# Architecture Diagrams

This directory will contain architecture diagrams for MediLink OS.

## Purpose

Diagrams provide a visual reference for the system architecture, data model, workflows, and deployment topology. They complement the text-based architecture documentation and ADRs.

## Planned Diagrams

### Entity-Relationship Diagrams

The complete database schema with all entities, relationships, primary keys, foreign keys, and indexes. Generated from the Prisma schema or Mermaid definitions. Covers all 20+ entities and their relationships as specified in the database requirements.

### Sequence Diagrams

Interaction flows for key workflows:
- Patient check-in through consultation completion.
- AI Scribe transcript-to-SOAP-note pipeline.
- Lab order creation, processing, and result delivery.
- Billing claim lifecycle with AI audit.
- Consent grant, verification, and emergency bypass.

### Flow Diagrams

Business process flows for:
- Triage queue management with status transitions.
- Pharmacy dispensing workflow.
- Discharge process with bed turnaround.
- Kiosk check-in flow.
- Staff shift scheduling and attendance.

### Component Diagrams

System component relationships:
- Frontend application architecture (component tree, state management, routing).
- Backend service layer (domain services, dependencies, event bus).
- AI platform (model router, provider chain, caching).

### Deployment Diagrams

Infrastructure topology:
- Local development environment (Docker Compose).
- Staging and production deployment (containers, load balancers, managed services).
- Network boundaries and security groups.
- Data flow between services (web, API, database, Redis, Pusher, AI providers).

## Format

Diagrams will use Mermaid syntax embedded in Markdown files for version-controlled, text-based diagrams. External tools (draw.io, Excalidraw) may be used for complex diagrams, with source files committed alongside the rendered output.

## Creation Timeline

Diagrams will be created incrementally as each component is implemented:
- ER diagrams: during M4 (Database)
- Sequence diagrams: during M6-M14 (Domain modules)
- Component diagrams: during M6 and M7 (Backend Core, Frontend Foundation)
- Deployment diagrams: during M3 (Infrastructure)
