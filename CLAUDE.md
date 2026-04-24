# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Layout

This is a hackathon modernization project. The legacy monolith lives in `spring-music-master/`. New extracted services should be created as sibling directories at this level (e.g., `album-service/`, `catalog-service/`).

```
room2-anthropic-hackhaton/
├── CLAUDE.md                  # this file — project-level conventions
├── README.md                  # living submission doc — keep updated
├── presentation.html          # living slide deck — keep updated
├── spring-music-master/       # legacy monolith — do not refactor internals
│   └── CLAUDE.md              # monolith-specific context
└── <new-service>/             # extracted services go here
    └── CLAUDE.md              # service-specific context (create when extracting)
```

## Modernization Goals

The target architecture is **Strangler Fig**: new services intercept traffic incrementally while the monolith remains functional. Every commit must keep both the monolith and any extracted service passing their own tests.

The single domain object is `Album` (title, artist, releaseYear, genre, trackCount). All new service APIs must use this same shape — the monolith's field names must not leak into new service public contracts.

## Boundary Rule

**Do not cross the seam.** New services must not import or depend on `org.cloudfoundry.samples.music.*` packages. Any shared types must be redefined or placed in a shared library, not referenced from the monolith source tree.

## Living Documentation — Update as You Work

After every meaningful piece of work, update these three files before moving on:

### `README.md`
- Add completed waypoints to the "Challenges Attempted" table (change status to `done`)
- Add any key architectural decisions to "Key Decisions"
- Update "How to Run It" if new services or steps were added

### `presentation.html`
- Add or update the slide that corresponds to what was just built
- Each waypoint gets its own slide: title, what was done, one key insight or code snippet
- Keep the deck in sync — it is generated incrementally, not at the end

### `CLAUDE.md` files
- Update `spring-music-master/CLAUDE.md` if monolith internals or test commands change
- Create `<new-service>/CLAUDE.md` when a new service is extracted (use the monolith one as a template)
- Update this root file if the repo structure changes
