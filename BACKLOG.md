# Cortex System Backlog

## Current Sprint

### Cortex (Display)
- [x] Basic ambient display (time, date, capacity)
- [x] Task list with capacity filtering
- [x] Task completion with undo
- [x] Task anchoring (long-press to pin)
- [x] Calendar sync via iOS Shortcuts
- [x] Next calendar event display
- [ ] Filter tasks by `approved_date = today`
- [ ] Unplanned state ("Ready to plan today →")
- [ ] Daily completions tracking
- [ ] Rest mode = anchors only (currently shows 1 task)

### Prefrontal (Planning)
- [x] Basic UI scaffold (Plan Today / Inbox tabs)
- [ ] Connect to Supabase (shared database)
- [ ] Fetch real tasks from inbox
- [ ] Approve tasks for today
- [ ] Yesterday's completions from `daily_completions`
- [ ] "Accept Plan" writes `approved_date` to tasks

---

## Backlog

### Data Model
- [ ] Add `approved_date` column to tasks table
- [ ] Create `daily_completions` table
- [ ] Migrate existing tasks (set approved_date for completed)

### Cortex Features
- [ ] Refresh affordance (after 12PM + inbox items)
- [ ] Deep link to Prefrontal
- [ ] Calendar drill-down views (day → week → month)
- [ ] Tap calendar event → open source app

### Prefrontal Features
- [ ] Quick capture via iOS Shortcut
- [ ] Task creation in app
- [ ] Defer task to future date
- [ ] Mark task as evergreen
- [ ] Edit/delete tasks
- [ ] Suggested tasks (based on patterns)

### Integrations
- [ ] Apple Reminders two-way sync
- [ ] Todoist integration
- [ ] Things 3 integration
- [ ] Notion integration

### Polish
- [ ] Apply design spec to Prefrontal
- [ ] Apply design spec to Cortex (typography sizes)
- [ ] Loading states
- [ ] Error handling UI
- [ ] Empty states

### Infrastructure
- [ ] Deploy Prefrontal to Vercel
- [ ] Custom domain for both apps
- [ ] Environment variable management

---

## Out of Scope (v0)

- Transcript-derived items (PLAUD, notes)
- Email/text/notification intake
- Urgency detection or scoring
- Productivity metrics or streaks
- Multi-user support
- Light mode

---

## Completed

- 2026-01-13: Calendar event display on Cortex
- 2026-01-13: iOS Shortcuts calendar sync endpoint
- 2026-01-13: Prefrontal UI scaffold
- 2026-01-12: Task anchoring with long-press
- 2026-01-12: Undo toast on task completion

---

*Last updated: 2026-01-13*
