# ZENKU GitHub profile — design and content decisions

## Design source

This README now follows the visual language in the private `profile_portfolio` source and its ZENKU asset pack:

- The exact portfolio OpenGraph artwork is reused as the README masthead.
- Project cover artwork is reused from the portfolio's project folders; these are abstract 3D cover visuals, not application screenshots.
- Palette: near-black, graphite, deep indigo, cool grey, restrained violet lighting, and the pale lavender-white editorial surface used by the site chrome.
- Typography is expressed through hierarchy, whitespace, and compact uppercase section labels. The GitHub renderer does not load the portfolio's local Aeonik / IBM Plex Mono font files, so those fonts are not copied into this repository.
- No generic neon network motifs, badge walls, fabricated metrics, fake UI screenshots, or template-style skill charts.

## README-specific constraints

The portfolio uses a WebGL canvas and custom pointer behaviour. GitHub README rendering does not support that interaction model, so this page uses the actual portfolio artwork and project covers rather than pretending to reproduce the website's 3D interaction.

## Content and evidence

- Goboxd and Incident Response are labelled as team projects; their respective recognition is not presented as an individual award.
- LARA is labelled a prototype / architecture showcase in the iQOO Hackathon Productivity Track.
- Quantum Catalyst is labelled a research prototype; no quantum advantage is claimed.
- RelayX is an architecture-first, pre-implementation baseline. It is not described as shipped software.
- PAEORA is a research compendium / simulated UI prototype, not a clinically validated medical device.
- SQLab is described from its public repository: 17 PostgreSQL fault types and deterministic grading.
- Project artwork is explicitly identified as abstract portfolio art, not screenshots.
- Current programme titles are preserved: B.Tech CSE at SRM University-AP and BS (Foundation), Data Science and Applications at IIT Madras.

## Engineering narrative

The RelayX diagram is deliberately specific rather than a generic engineering-loop graphic. It shows the actual separation between:

1. Language-model interpretation of masked context.
2. Deterministic policy authorization.
3. Durable action and outbox persistence.
4. The TMS adapter as the only external write path, with the TMS remaining authoritative.

Human takeover, ambiguous write reconciliation, and the separation of consent from shipment state are shown as first-class design concerns.

## Activity animation

The scheduled GitHub Actions workflow uses the account's actual contribution calendar and publishes light and dark snake SVGs to the `output` branch. It does not create synthetic commits.

## Publication checklist

- [x] Public repository named `Praneeth0910`.
- [x] Root README committed.
- [x] ZENKU masthead and selected project art imported from the portfolio asset pack.
- [x] RelayX architecture illustration aligned to the portfolio palette.
- [x] Snake workflow succeeds and publishes both SVG variants.
