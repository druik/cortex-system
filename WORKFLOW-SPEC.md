# Cortex Workflow Spec (v0)

**Principle (non-negotiable):**

> **Nothing becomes ambient until it has passed through intent.**

Cortex is a **read-only ambient display**.
All decisions, interpretation, and prioritization happen elsewhere.

---

## 1. System Roles

### Cortex (Ambient Display)

- Passive
- Read-only
- Calm
- Reflects **approved decisions only**
- Never asks the user to think, choose, or triage

### Prefrontal (Active Thinking Space)

- Where decisions happen
- Where new items are reviewed, approved, or deferred
- Owns "today's plan"
- Explicitly separate from Cortex to protect cognitive boundaries

---

## 2. Intake Sources (v0)

### Supported in v0

- **Calendar events**
  - Source of truth: iCloud calendar (shared family calendar)
  - Automatically eligible for Cortex
  - Already encode time + intent

- **Tasks**
  - Manually added via companion or shortcut
  - Must be explicitly approved to appear in Cortex

### Explicitly out of scope (v0)

- Transcript-derived items (PLAUD, notes)
- Emails, texts, notifications
- System-generated nudges or coaching
- Any inferred urgency or cognitive scoring

These belong to **Prefrontal**, not Cortex.

---

## 3. Data Flow Overview

```
INTAKE SOURCES          PREFRONTAL                  CORTEX
(throughout day)        (active thinking)           (ambient display)

Calendar ─────────────→ (auto-approved) ──────────→ Today's Display
Manual Tasks ─────────→ Inbox ──→ Review ──→ Approve ──→ Today's Display
```

- Calendar events bypass companion approval (they are already approved by virtue of being scheduled).
- Tasks must be explicitly approved in the companion to appear in Cortex.

---

## 4. Item Model (v0)

All items surfaced to Cortex conform to this minimal model:

| Field | Type | Notes |
|-------|------|-------|
| `type` | `calendar` \| `task` | Source type |
| `title` | string | Display text |
| `start_at` | timestamp | Calendar only |
| `is_anchor` | boolean | Always visible regardless of capacity |
| `approved_date` | date \| null | Date this item was approved for; null = inbox |

### Approval mechanics

- `approved_date = NULL` → item lives in Prefrontal inbox only
- `approved_date = 2026-01-13` → item surfaces in Cortex on that date
- `approved_date = 'evergreen'` → item is always eligible (for recurring/standing items)

Calendar events are implicitly approved for their `start_at` date.

No urgency scores. No cognitive load estimates. No prioritization math.

---

## 5. What Cortex Displays (v0)

### Always visible

- **Current time**
- **Current date**
- **Capacity state** (Low / Moderate / High / Rest)

### Guaranteed (if exists)

- **Next calendar event**
  - Time + title only
  - Always visible regardless of capacity

### Conditional

- **Approved tasks for today**
  - Only tasks where `approved_date = today`
  - Filtered by capacity state:
    - Low: up to 3 tasks
    - Moderate: up to 5 tasks
    - High: up to 7 tasks
    - Rest: anchored tasks only
  - Anchored tasks (`is_anchor = true`) always surface first

### Never

- Inbox items
- Unapproved tasks
- Suggestions or recommendations
- Coaching language
- Metrics, streaks, or completion stats
- Counts of hidden items

---

## 6. Unplanned State

If no tasks have been approved for today, Cortex shows:

```
Yesterday you completed:
• Task A
• Task B
• Task C

Ready to plan today →
```

- Tapping "Ready to plan today →" opens Prefrontal
- This is the **only** call-to-action on the ambient display
- If no completions yesterday, show only "Ready to plan today →"

---

## 7. Refresh / Staleness Affordance (v0)

Cortex may show **one neutral affordance** to revisit the plan.

**Rule (single rule, no configuration):**

> If it is after **12:00 PM local time** and there exist **unreviewed inbox items** in Prefrontal, show:

```
Your plan may need a refresh →
```

**Constraints:**

- Not a notification or alert
- Not persistent or repeating
- Opens Prefrontal when tapped
- Does not appear in Rest capacity state

---

## 8. Non-Goals (Explicit)

Cortex v0 does **not**:

- Detect or infer urgency
- Calculate priorities
- Monitor productivity
- Encourage or reward completion
- Surface "important" items automatically
- Replace planning or decision-making
- Show how many items are hidden
- Create FOMO about unseen content

Cortex reflects decisions. It does not make them.

---

## 9. Architectural Decisions (v0)

### Prefrontal is separate

- Separate PWA / app from Cortex
- Shares the same Supabase database
- Separation is intentional to protect cognitive boundaries
- Merge is possible later, but not assumed

### Database ownership

- `tasks` table: shared, Prefrontal writes, Cortex reads
- `calendar_events_cache`: Cortex owns (via Shortcuts sync)
- `capacity`: shared, both can read, UI writes
- `daily_completions`: Cortex writes on task completion

---

## 10. Demo Seed Data

For development and demo purposes:

**Tasks:**
- 2-3 approved for today (mixed anchored/unanchored)
- 2-3 in inbox (unapproved)
- 1-2 approved for future dates

**Calendar:**
- 1 event today
- 1 event tomorrow

**Capacity:**
- Default to Moderate

This is for dev/demo only. Does not imply onboarding behavior.

---

*Last updated: 2026-01-13*
