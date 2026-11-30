# CentralBrief

**Three-person team project · Macroeconomic data platform**  
**Technologies:** Python, FastAPI, PostgreSQL, Render, REST APIs, SwiftUI

[← Back to portfolio](../README.md) · [Portfolio website](../index.html#centralbrief)

## The problem

Economic data is distributed among official publications and can be difficult for non-specialists to interpret. CentralBrief aims to make macroeconomic indicators easier to discover, compare, and understand.

## High-level architecture

```text
Official BLS CPI / PPI / Labor APIs
                 |
                 v
         Scheduled Python ingestion
                 |
                 v
             PostgreSQL
                 |
                 v
            FastAPI backend
                / \
               /   \  authenticated structured reports
              v     v
       SwiftUI app   Deterministic analysis agent
              ^               |
              +---- Backend <-+ validated interpretation
```

### Engineering design

- Official data is ingested using Python and stored in PostgreSQL.
- FastAPI exposes structured report endpoints and acts as the trusted data boundary.
- The analysis agent interprets validated report JSON using **deterministic, rule-based logic**. This existing CentralBrief agent **does not require an LLM**.
- The agent is designed to communicate with the backend through a secured contract, not directly with PostgreSQL or the iOS client.
- Raw official data can remain available even if the analysis service is temporarily unavailable.
- The documented staging environment uses Render-hosted backend, database, and scheduled ingestion services.

## My role and current status

I am part of the three-person team. My responsibility is the Python analysis-agent workstream and its secure integration with the FastAPI backend, with some earlier login/register UI work. Other team members lead ingestion, database, core API, and broader iOS development.

The existing agent and backend integration design are implemented in the team repository. **End-to-end staging agent deployment and verification remain ongoing**, not a completed claim.

## Source-code availability

This is a team-owned private repository. Public material is restricted to high-level, non-sensitive architecture and my accurately attributed contribution.
