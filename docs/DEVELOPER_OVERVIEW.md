# RevealMe — Developer Overview

**Meet before you reveal.**  
Future by Fie · Social discovery concept

## 1. The opportunity

RevealMe explores a different sequence for social discovery. Instead of making a full profile photo the first thing another person sees, the interaction begins with a visually obscured identity. People connect and interact first; the reveal becomes a deliberate part of the experience.

**Core loop:** Discover → Connect → Interact → Reveal → Continue.

The central hypothesis is that putting conversation and interaction before full visual identity may create a different first-impression experience. This is a product hypothesis and still needs user research and market validation.

## 2. What exists today

The repository contains a public proof-of-concept and a separate application prototype under `demo/lovable-mvp/`.

The demo prototype includes:
- Landing page and concept explanation
- Onboarding, including an 18+ self-attestation
- Discover flow using fictional demo profiles
- Pass / Connect interactions
- Reveal sessions with prompt-based stages (0%, 25%, 50%, 75%, 100%)
- Simulated mutual connection and simple messaging
- Profile controls, privacy toggles, blocked list and demo reset
- Local report, block and end-session interactions

The prototype demonstrates the intended product flow. It does not provide a real social network or production user service.

## 3. Technical implementation

The application prototype is located in `demo/lovable-mvp/`.

| Area | Implementation |
|---|---|
| UI | React 19 + TypeScript |
| Application framework | TanStack Start / TanStack Router |
| Build tooling | Vite |
| Styling | Tailwind CSS v4 |
| Components | Radix UI-based component set and Lucide icons |
| Package manager | Bun 1.3+ with committed `bun.lock` |
| Tests | Vitest, Testing Library and jsdom |
| Quality | ESLint and Prettier |
| CI | GitHub Actions workflow for install, lint, test and build |

The prototype's README identifies key areas:
- `src/lib/reveal.ts` — reveal stages, blur mapping and mutual reveal rule.
- `src/lib/demo-data.ts` — fictional profiles, prompts and seeded demo interactions.
- `src/lib/store.tsx` — demo state persisted in browser `localStorage`.
- `src/routes/` — application screens.
- `src/components/` — shared interface components.

The repository also contains concept-level architecture, schema, privacy, security, safety and roadmap documents. These describe a possible future system; they are not evidence that the infrastructure has been implemented.

## 4. Important privacy and security limitation

**The current image blur is visual only, not a security boundary.** The full image reaches the browser and CSS applies the blur. A technically curious user can inspect the original asset through browser developer tools.

Other demo limitations:
- All other people are fictional demo profiles.
- State is stored locally in the current browser.
- There are no production user accounts or real multi-user sessions.
- Demo replies and reciprocal connection behaviour are simulated.
- Reports are stored locally and are not reviewed by a moderation team.
- Blocks only affect the current browser's demo state.
- The 18+ step is self-attestation, not age verification.

Do not use the prototype with real people, real private photos or sensitive personal data. Do not describe the current reveal mechanic as secure or privacy-protecting in production.

## 5. Production architecture — proposed, not built

The repository's architecture notes outline a future separation of:

**Authentication → Database → Private media storage → Server-side image processing → Access policies / RLS → API → Client**

A production implementation would need, at minimum:
- Server-authoritative reveal state and mutual-consent enforcement
- Authentication, account recovery and session security
- Private media storage with server-generated blurred variants
- Database access policies and separation of identity, media and moderation data
- Rate limiting, abuse prevention, reporting and moderation workflows
- Block, disconnect, deletion and data-export capabilities
- Auditing of sensitive reveal actions
- Privacy-by-design, retention rules and an appropriate GDPR assessment

The schema and architecture documents are design direction only. No production backend, database, authentication service, private storage or server-side reveal enforcement is included in the current prototype.

## 6. Suggested development path

### Phase 1 — Validate the interaction
- Test the reveal sequence with users.
- Evaluate whether the prompts and pacing feel natural and consensual.
- Identify coercion, harassment and unwanted-exposure risks.
- Refine the state model and user controls.

### Phase 2 — Establish secure reveal foundations
- Define a server-authoritative reveal state machine.
- Implement mutual consent and authorization tests.
- Serve only appropriately processed media variants.
- Add authentication, private storage and access policies.
- Design reporting, blocking, moderation and deletion workflows.

### Phase 3 — Controlled pilot
- Conduct privacy and security review.
- Complete legal and GDPR readiness work.
- Pilot with a limited, moderated user group.
- Measure safety, retention and interaction quality before broader launch.

These are proposed milestones, not existing capabilities or commitments.

## 7. Collaboration opportunities

RevealMe needs product-minded engineers who can help turn the interaction concept into a safe, testable system. Particularly relevant areas include:
- Frontend and interaction-state engineering
- Backend/API and database architecture
- Secure media handling and access control
- Trust, safety and moderation systems
- Privacy engineering and product research

A useful first technical discussion would be to design and test a server-authoritative reveal state machine, without treating the current CSS blur as a security feature.

## 8. Collaboration and rights

This repository is public for viewing and evaluation. **No open-source license is currently granted.** Public visibility does not grant permission to copy, redistribute, modify or commercially exploit the code, documentation, designs, names or other original materials.

The existing `CONTRIBUTING.md` describes the project as an “open” proof-of-concept and invites contributions. That wording conflicts with the collaboration terms in `COLLABORATION.md`, which require prior written agreement and state that no open-source license is granted. **The collaboration terms are the intended current permission boundary; the CONTRIBUTING wording should be reconciled before inviting external pull requests.**

Do not submit code, designs or other contributions before a collaboration arrangement has been agreed in writing. Ownership, licensing, confidentiality, compensation and commercial participation must be agreed separately before work begins.

See [Collaboration & intellectual property](../COLLABORATION.md). Third-party dependencies remain subject to their own licenses. This overview is informational and is not legal advice.
