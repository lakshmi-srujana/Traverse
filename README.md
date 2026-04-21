# Traverse

**A Humanitarian Operating System for Ethical and Resilient Exploration.**

Traverse is a functional prototype for real-time risk mitigation, universal accessibility, and sustainable rural revitalization. It reframes travel as a humanitarian operating layer: helping independent travelers, aid workers, and community partners move through the world with better safety intelligence, verified accessibility data, and mission-based cultural exchange.

The current product direction centers on three core modules:

- **Guardian**: safety, security, and emergency intelligence for volatile or data-scarce regions.
- **Inclusion**: AI-verified accessibility mapping to reduce travel-locking for people with mobility challenges.
- **Heritage**: skill-based matching between travelers and rural communities facing demographic or economic decline.

The magazine experience remains an optional narrative layer, while the functional core is organized around Guardian, Inclusion, and Heritage as a unified Humanitarian OS.

## Project Focus

Traverse combines live risk scoring, computer vision, accessibility verification, humanitarian routing, and rural mission matching into one exploration system.

**Primary goals**

- Provide high-fidelity safety signals before and during travel.
- Replace unreliable manual accessibility reviews with objective AI-assisted verification.
- Match traveler skills with real community needs in rural and heritage regions.
- Support ethical exploration through local protocols, emergency readiness, and human-centered data design.

## Guardian Module

**Objective:** Provide independent travelers and aid workers with real-time security intelligence in volatile or data-scarce regions.

The Guardian module is built around a dynamic Risk Assessment Engine that aggregates global travel advisories, regional news sentiment, and local telemetry into location-aware safety signals.

**Core features**

- **Sentinel Gauge:** A real-time UI component that visualizes a `Caution // Harmony` score from `1.0` to `5.0` for the user's current coordinates.
- **Safe Corridor Visualization:** A predictive routing layer designed for Mapbox that identifies Humanitarian Corridors, prioritizing routes with lower historical and real-time risk scores.
- **Emergency Protocol:** A high-visibility crisis mode with offline access to embassy contacts, medical nodes, and encrypted SOS/location-sharing telemetry.

**Current implementation**

- Mock risk scoring and advisory simulation live in [`traverse_backend.js`](./traverse_backend.js).
- Guardian data structures are defined in [`supabase_schema.sql`](./supabase_schema.sql), including `risk_metrics`, `safety_scores`, and `safe_corridors`.
- The Guardian interface is represented in [`guardian.html`](./guardian.html).

## Inclusion Module

**Objective:** Eliminate travel-locking for people with mobility challenges by replacing unreliable manual reviews with objective AI verification.

The Inclusion module is designed around a computer vision pipeline that analyzes user-contributed venue imagery and detects physical accessibility barriers.

**Core features**

- **Reality Scanner:** A web interface where users upload venue photos so the system can identify ramps, steps, doorway constraints, elevators, and related access signals.
- **Inclusion Score:** A weighted `0-10` metric assigned to locations based on AI detections, contributing to a verified global accessibility index.
- **Guardian Rank:** A contributor reputation system, such as `Silver Guardian`, that rewards travelers for verifying remote or under-mapped heritage sites.

**Current implementation**

- Mock computer vision detections live in [`traverse_backend.js`](./traverse_backend.js).
- Accessibility data is modeled through the `accessibility_nodes` table in [`supabase_schema.sql`](./supabase_schema.sql).
- The Inclusion interface is represented in [`inclusion.html`](./inclusion.html).

## Heritage Module

**Objective:** Combat the Ghost Village crisis by matching the professional skills of global travelers with the socio-economic needs of rural and declining communities.

The Heritage module treats travel as a form of human capital redistribution. Instead of only recommending places to visit, it recommends communities where the traveler can contribute meaningful skills.

**Core features**

- **Skill-Based Matchmaking:** A recommender layer that correlates a traveler's tech stack or professional expertise with mission nodes in rural regions.
- **Mission Invitations:** Card-based opportunities where travelers can stay, contribute, and participate in cultural immersion.
- **Sustainable Protocols:** Local community guidelines that help ensure traveler presence supports the ecosystem instead of disrupting it.

**Current implementation**

- Mock mission matching lives in [`traverse_backend.js`](./traverse_backend.js).
- Mission data is modeled through the `heritage_missions` table in [`supabase_schema.sql`](./supabase_schema.sql).
- The Heritage interface is represented in [`heritage.html`](./heritage.html).

## Technical Ecosystem

**Frontend**

- Static modular HTML surfaces for Guardian, Inclusion, Heritage, Magazine, and the main Traverse entry point.
- Glassmorphism-inspired visual styling and high-density data presentation.

**Backend and state**

- `traverse_backend.js` currently simulates the service layer that would later be migrated into Stitch-orchestrated services or Supabase Edge Functions.
- Mock services include risk scoring, accessibility detection, heritage mission matching, and safe corridor retrieval.

**Database**

- Supabase PostgreSQL schema for encrypted user profiles, contributor ranks, heritage mission logs, cached safety scores, safe corridors, and accessibility nodes.

**Intelligence**

- YOLOv8-oriented computer vision architecture for accessibility detection.
- LLM-based normalization path for travel advisories, regional news, and risk feeds.

**Security**

- AES-256 encryption is intended for SOS signaling and location-sharing telemetry.
- Row Level Security is enabled in the Supabase schema for primary tables.

## Repository Structure

```text
TRAVERSE/
├── index.html              # Main Traverse entry point
├── guardian.html           # Guardian safety and security interface
├── inclusion.html          # AI-verified accessibility interface
├── heritage.html           # Rural mission matchmaking interface
├── magazine.html           # Optional narrative and timeline layer
├── traverse_backend.js     # Mock service layer for prototype logic
├── supabase_schema.sql     # Supabase schema for core modules
└── logo.png                # Traverse visual identity asset
```

## Prototype Status

Traverse is currently a static front-end and mock-service prototype. The active next step is to harden the functional core by connecting real data services, database persistence, verified AI inference, and secure emergency workflows.

**Planned production path**

- Replace mock risk scoring with real travel advisories, regional news sentiment, and telemetry feeds.
- Connect Supabase reads/writes for risk metrics, accessibility nodes, mission logs, and contributor profiles.
- Integrate YOLOv8 inference for uploaded accessibility imagery.
- Add Mapbox-based safe corridor routing and crisis-state navigation.
- Implement encrypted SOS and emergency contact workflows.

## Vision

Traverse is not only a travel app. It is a humanitarian infrastructure concept for safer movement, verified inclusion, and more reciprocal forms of exploration.

Its purpose is to help people move through the world with awareness, dignity, and measurable local benefit.
