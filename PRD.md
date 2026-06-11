# PRD — Team Polls App

## Product Thesis

A friction-free polling app for teams and casual groups. Anyone can create a poll with 2–5 options, share its link, vote once per browser, and watch live results update instantly with vote counts and animated percentage bars. No accounts. No sign-in walls. Just a clean, modern, single-page feel that works on mobile and desktop.

## Users & Job-to-be-Done

**Primary users**
- Team leads or facilitators who need a quick consensus in a Slack thread or meeting.
- Friends or community members deciding on a movie, restaurant, or event time.
- Anyone who wants a poll in under 10 seconds without creating an account.

**Job-to-be-done**
> When I need a quick group decision, I want to create a poll in seconds, share a link, and see live results so that I can reach consensus without wrestling with logins or spreadsheets.

## Success Criteria

1. Poll creation → live shareable URL in <10 seconds.
2. Voting works instantly on first visit with zero friction.
3. Results update live for all viewers.
4. Duplicate voting blocked per browser via cookie/localStorage fingerprint.
5. Works on mobile and desktop with smooth animations.

## Open Questions (resolved in this PRD)

- **How do we prevent duplicate votes without auth?** → Cookie/localStorage fingerprint; no auth required.
- **How do we get real-time results without a heavyweight backend?** → WebSocket or Server-Sent Events (SSE) via a lightweight Node/Express backend.
- **What is the visual style?** → Soft, warm minimalism with a distinctive serif display font pairing, generous whitespace, and a single accent color (coral).

## Journeys & Screens

### Journey 1 — Create a Poll (Creator)
1. **Home** — Clean landing with a centered “Create a Poll” CTA.
2. **Create Form** — Question input, 2–5 option inputs, “Add Option” (max 5), “Create Poll” submit.
3. **Poll Page** — Immediately after creation, user lands on the poll page. The page shows:
   - The question.
   - Options as clickable cards/buttons.
   - A “Share” section with copyable link.
   - Results accumulate live; after the creator votes, they see results.

### Journey 2 — Vote & Watch (Participant)
1. **Receive link** → open poll page.
2. **See options** → click one option.
3. **Instant transition** → results view with vote counts and animated percentage bars.
4. **Watch live** → bars grow/shrink as new votes come in via SSE.

### Journey 3 — Revisit a Poll
1. **Open saved link** → if already voted, jump straight to results with live updates.
2. **If not voted** → show voting UI.

## Screens & States

| Screen | Key Elements | States |
|--------|--------------|--------|
| Home | Hero text, CTA button, minimal nav | Default |
| Create Form | Question input, dynamic option inputs, submit button | Empty, validating, submitting, error |
| Poll Page | Question, option cards, share link, results bars | Voting, results, live-updating |
| 404 | Friendly message if poll ID is invalid | — |

## Competitor Landscape

| Product | URL | Strengths | Gaps we fill |
|---------|-----|-----------|--------------|
| **Fast Poll** | https://fast-poll.com/poll-maker/ | No login for voters, QR codes, real-time results | Requires email to save/manage polls; UI feels generic |
| **StrawPoll** | https://strawpoll.com/create/ | Multiple poll types, real-time push results, 2.3M users | UI is information-dense; meeting-poll overlap; feels like a platform rather than a single tool |
| **FreePollsApp** | https://freepolls.app | Under-10-second creation, anonymous, real-time | 100-vote free limit, 24h duration cap; upsells aggressively to Poll Pixie |
| **Poll Everywhere** | https://www.polleverywhere.com/app/microsoft-teams | Enterprise-grade, MS Teams integration, live presenter mode | Requires team/org setup, overkill for casual use |

## MVP Scope

### In Scope
- Create poll with 2–5 text options.
- Unique shareable URL per poll (`/poll/<short-id>`).
- Vote once per browser (cookie + localStorage fingerprint).
- Real-time results via SSE (Server-Sent Events).
- Results view with vote counts and animated percentage bars.
- Responsive design (mobile-first).
- Simple “copy link to clipboard” UI.

### Out of Scope
- User accounts or persistent creator dashboard.
- OAuth / social login.
- Poll editing or deletion after creation.
- Poll expiration / time limits.
- Image or media options.
- Anonymous vs. named vote toggle.
- QR code generation.
- Admin moderation.
- PWA / offline support.
- Advanced analytics beyond raw vote counts.

## Features

### F1 — Poll Creation
- Single text field for question.
- Two option fields by default; “Add Option” button (max 5 total).
- “Remove Option” on each row.
- Submit creates poll and redirects to poll page.

### F2 — Voting
- Option cards are large, tappable targets.
- Clicking an option immediately submits vote.
- If already voted in this browser, auto-show results.

### F3 — Live Results
- Results page shows each option with:
  - Vote count.
  - Percentage (relative to total votes).
  - Animated horizontal bar proportional to percentage.
- SSE connection pushes updates to all connected clients.
- Smooth CSS transition on bar width when data changes.

### F4 — Share
- Copyable full URL displayed on poll page.
- One-tap “Copy Link” button with toast confirmation.

## Non-Functional Requirements

- **Latency:** Vote submission → result broadcast <500ms.
- **Uptime:** Backend should be stateless; poll data stored in a lightweight DB (SQLite acceptable for MVP).
- **Performance:** First contentful paint <1.5s on 3G.
- **Accessibility:** Keyboard-navigable options, aria-live for result updates, contrast ≥4.5:1.
- **Browser Support:** Latest Chrome, Safari, Firefox, Edge; mobile Safari.

## Acceptance Criteria

### AC-1: Create a Poll
**Given** I am on the home page  
**When** I enter a question, add 3 options, and click “Create Poll”  
**Then** I am redirected to a unique poll page URL  
**Verification:** Playwright navigates home → fills form → asserts URL matches `/poll/[a-z0-9]+`.

### AC-2: Vote Once
**Given** I am viewing a poll I have not voted on  
**When** I click an option  
**Then** my vote is recorded and the UI switches to results with an animated bar  
**Verification:** Playwright clicks option → asserts results container is visible → asserts bar element has width >0.

### AC-3: Duplicate Vote Blocked
**Given** I have already voted on a poll in this browser  
**When** I reload the page  
**Then** I see results immediately, not the voting UI  
**Verification:** Playwright votes → reloads → asserts voting UI is hidden and results are visible.

### AC-4: Live Results Update
**Given** Poll A is open in two browser contexts (voter + observer)  
**When** the observer votes on an option  
**Then** the voter’s bar widths update without a page reload  
**Verification:** Two Playwright contexts open same poll → one votes → other asserts bar width changes.

### AC-5: Responsive Layout
**Given** I open a poll on a 375px-wide viewport  
**When** I vote  
**Then** options and bars remain fully visible with no horizontal scroll  
**Verification:** Playwright with `viewport: {width: 375, height: 667}` → asserts no `window.scrollX` and bar within viewport.

## Ticket Seeds

| # | Title | Description | Estimate |
|---|-------|-------------|----------|
| T-1 | Scaffold Express + SSE backend | Set up Node/Express server with SQLite and an `/events` SSE endpoint. | S |
| T-2 | Poll creation API | `POST /api/polls` stores question/options, returns short ID. | S |
| T-3 | Vote API | `POST /api/polls/:id/vote` records vote, returns updated counts, broadcasts SSE. | S |
| T-4 | Frontend home + create form | React/Vite home page with dynamic option inputs and submit. | M |
| T-5 | Poll page (vote + results) | Renders voting UI or results; connects to SSE; animated bars. | M |
| T-6 | Duplicate vote guard | Cookie + localStorage check to skip voting UI if already voted. | S |
| T-7 | Share / copy link UI | Display URL and copy-to-clipboard with toast. | XS |
| T-8 | Responsive styling pass | Mobile-first CSS, accessibility checks (keyboard, contrast). | M |
| T-9 | Playwright happy-flow test | End-to-end: create → vote → live update across two contexts. | M |

## Design Guidance

### Visual Direction
- **Tone:** Warm, inviting minimalism — clean without feeling cold.
- **Aesthetic:** Generous whitespace, rounded cards (12px radius), soft shadows.
- **Color:** Warm off-white background (`#FDF8F3`), dark charcoal text (`#2D2A26`), coral accent (`#E85D4C`) for bars and CTAs.
- **Typography:** Display headings in a distinctive serif (e.g., *Playfair Display* or *Lora*), body in a crisp geometric sans (e.g., *Outfit* or *DM Sans*).
- **Animation:** Bars animate width with `cubic-bezier(0.4, 0, 0.2, 1)` over 400ms; option cards scale subtly on press (0.98); page transitions fade 150ms.

### Primary Happy-Flow Click-Path (Stage 3 Gate)
1. Navigate to `/`.
2. Click “Create a Poll”.
3. Type question “What’s for lunch?”.
4. Add 3 options: “Pizza”, “Sushi”, “Salad”.
5. Click “Create Poll”.
6. Assert redirect to `/poll/<id>`.
7. Click “Pizza” option.
8. Assert results view appears with bar chart.
9. Open a second browser context on same URL.
10. In second context, click “Sushi”.
11. In first context, assert “Sushi” bar grows.

## Notes

- No authentication means we accept that a determined user can bypass the one-vote limit by clearing cookies/using another browser. That is acceptable for MVP.
- The SSE endpoint must share a single broadcast channel per poll so all connected clients receive updates.
- SQLite is sufficient for MVP; if scale becomes an issue later, migrate to PostgreSQL.
