# Spring Music Modernization

**Hackathon Scenario 1 — Code Modernization ("The Monolith")**

## Participants

| Name | Role |
|------|------|
| Hubert Szczepanski | Dev / Architect |

## Scenario

Spring Music — a Spring Boot 2.4 app storing `Album` records across H2/MySQL/Postgres/MongoDB/Redis via profile switching. Modernized using the **Strangler Fig** pattern: extracting services incrementally while keeping the monolith functional.

## What We Built

_To be filled in as waypoints are completed._

## Challenges Attempted

| # | Waypoint | Status |
|---|----------|--------|
| 1 | The Stories — user stories & acceptance criteria | pending |
| 2 | The Patient — legacy monolith (BYO: Spring Music) | done |
| 3 | The Map — decomposition ADR, ranked seams | pending |
| 4 | The Pin — characterization tests before any changes | pending |
| 5 | The Cut — first extracted service with contract tests | pending |
| 6 | The Fence — anti-corruption layer + PreToolUse hook | pending |
| 7 | The Scorecard — eval harness for LLM-driven refactoring | pending |

## Key Decisions

_Link to ADRs in `/decisions` when created._

## How to Run It

```bash
# Monolith (in-memory H2, no external DB needed)
cd spring-music-master
./gradlew clean assemble
java -jar build/libs/spring-music-1.0.jar
# App runs on http://localhost:8080
```

_Update this section as new services are added._

## If We Had More Time

_To be filled in at the end._

## How We Used Claude Code

_To be filled in at the end — wins, surprises, patterns that worked._
