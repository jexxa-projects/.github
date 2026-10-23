# Jexxa Projects

**Building blocks for durable business systems.**

Jexxa Projects collects and shares methods for developing durable software systems, such as Domain-Driven Design and Hexagonal Architecture. We provide open-source libraries, frameworks, and tutorials that support development teams in the daily challenges of long-lived business applications.

Our guiding idea: **legacy systems stay as they are, but everything that integrates them is built on a modern language level.** Modern, domain-driven applications and the bridges to legacy systems belong together, so we develop them together.

## Projects

| Project | Role | Status |
|---|---|---|
| [Jexxa](https://github.com/jexxa-projects/Jexxa) | Framework for DDD and Ports & Adapters applications (Java) | In production for 6 years |
| [JLegMed](https://github.com/jexxa-projects/JLegMed) | Semantic bridging of legacy and modern systems (Java) | In production for 3 year |
| [DigiSpine](https://github.com/jexxa-projects/DigiSpine) | Digital backbone connecting business domains via domain events | In production for 1 year |
| [CLegMed](https://github.com/jexxa-projects/CLegMed) | C++23 counterpart to JLegMed | In development |
| [JexxaAdapters](https://github.com/jexxa-projects/JexxaAdapters) | Reusable infrastructure adapters and integration patterns | Supporting library |
| [ESPAdapters](https://github.com/jexxa-projects/ESPAdapters) | Event streaming (Apache Kafka) adapters | Supporting library |
| [Addend](https://github.com/jexxa-projects/Addend) | Domain annotations for DDD | Supporting library |
| [JexxaTutorials](https://github.com/jexxa-projects/JexxaTutorials) | Tutorials and sample projects | Documentation |
| [JexxaArchetypes](https://github.com/jexxa-projects/JexxaArchetypes) | Maven archetypes for a quick start | Tooling |

## Where to start

- Building a new, long-lived business application: **[Jexxa](https://github.com/jexxa-projects/Jexxa)**, then the **[tutorials](https://github.com/jexxa-projects/JexxaTutorials)**
- Connecting a legacy system: **[JLegMed](https://github.com/jexxa-projects/JLegMed)** (Java) or **[CLegMed](https://github.com/jexxa-projects/CLegMed)** (C++23, in development)
- Networking several business domains via domain events: **[DigiSpine](https://github.com/jexxa-projects/DigiSpine)**

```mermaid
flowchart LR
    LEGACY["Legacy systems"] --> BRIDGE["JLegMed / CLegMed<br/>(bridges)"]
    BRIDGE --> SPINE["DigiSpine<br/>(domain events)"]
    SPINE <--> APPS["Jexxa applications<br/>(domain-driven business logic)"]
```

## In practice

The ecosystem runs in the manufacturing IT of a steel producer: Jexxa for six years in a blast furnace MIS and a steelworks MES, JLegMed and DigiSpine for one year in the rolling mill for real-time analytics, including closed-loop processing of production plans for production control.

## Open source

All projects are and will remain open source under permissive licenses and are built with Free/Libre Open Source Software. Optional consulting and implementation services are available from [MCR Industrial Intelligence](https://mcr-intelligence.de).

## Join the conversation

Interested in durable systems and team development? Have questions, challenges, or success stories? You are welcome to join this group or [start a discussion](https://github.com/jexxa-projects/Jexxa/discussions).
