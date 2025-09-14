# The Vibe Coder's Templates & Checklists

*Copy, paste, customize, ship.*

## Quick Navigation

- [MVP Planning Template](#mvp-planning-template)
- [User Story Template](#user-story-template)
- [Weekly Sprint Checklist](#weekly-sprint-checklist)
- [Bug Report Template](#bug-report-template)
- [Feature Spec Template](#feature-spec-template)
- [Launch Checklist](#launch-checklist)
- [AI Prompt Templates](#ai-prompt-templates)
- [Metrics Dashboard Template](#metrics-dashboard-template)

---

## MVP Planning Template

```markdown
# [Project Name] MVP Plan

## Problem Statement
In one sentence: _______________

## Target User
Who desperately needs this: _______________

## Core Value Proposition
The ONE thing it does well: _______________

## MVP Features (Max 3)
1. [ ] _______________
2. [ ] _______________
3. [ ] _______________

## Explicitly NOT Doing
- _______________
- _______________
- _______________

## Success Metric
We win if: _______________

## Timeline
Start: _______________
Ship: _______________ (Max 1 week from start)
```

---

## User Story Template

```markdown
## Story: [Feature Name]

**When** [situation/context]
**I want to** [action]
**So I can** [outcome/benefit]

### Acceptance Criteria
- [ ] GIVEN [precondition] WHEN [action] THEN [expected result]
- [ ] GIVEN [precondition] WHEN [action] THEN [expected result]
- [ ] Edge case handled: [what could go wrong]

### Implementation Notes
- Tech approach: _______________
- Dependencies: _______________
- Time estimate: _______________

### Not Included
- [Scope we're avoiding]
```

---

## Weekly Sprint Checklist

```markdown
# Week of [Date]

## Monday - Plan
- [ ] Review last week's metrics
- [ ] Pick ONE main goal for the week
- [ ] Write user story for main feature
- [ ] Clear all urgent bugs

## Tuesday-Thursday - Build
- [ ] Build the ONE thing
- [ ] Test as you go
- [ ] Don't add scope
- [ ] Ask for feedback on core feature

## Friday - Ship
- [ ] Morning: Final testing
- [ ] Afternoon: Deploy
- [ ] Send update to users
- [ ] Note what to improve next week

## Retrospective
What worked: _______________
What didn't: _______________
Next week's focus: _______________
```

---

## Bug Report Template

```markdown
# Bug Report

## Summary
[One sentence description]

## Severity
[ ] S1 - Critical (app unusable)
[ ] S2 - Major (feature broken)
[ ] S3 - Minor (annoyance)
[ ] S4 - Trivial (cosmetic)

## Steps to Reproduce
1. _______________
2. _______________
3. _______________

## Expected Result
_______________

## Actual Result
_______________

## Environment
- Device: _______________
- Browser/OS: _______________
- User type: _______________

## Workaround
[If any exists]

## Fix Priority
[ ] Today
[ ] This week
[ ] Eventually
[ ] Won't fix
```

---

## Feature Spec Template

```markdown
# [Feature Name] Specification

## Context
[Why this feature exists - 1-2 sentences]

## User Flow
1. User does _______________
2. System shows _______________
3. User can _______________
4. Result: _______________

## Technical Approach
- Framework/Library: _______________
- Data structure: _______________
- API endpoints: _______________

## UI Description
[ASCII art or simple description]
```
┌────────────────┐
│                │
│   UI MOCKUP    │
│                │
└────────────────┘
```

## Constraints
- Must work on mobile
- Must load in < 2 seconds
- Must handle: [edge case]

## Success Criteria
- [ ] User can complete core action
- [ ] No errors in happy path
- [ ] Feels fast enough

## AI Implementation Prompt
"Build [feature] that [does X]. Keep it simple: [constraints]. Use [tech stack]."
```

---

## Launch Checklist

```markdown
# Launch Checklist

## Pre-Launch (Day Before)
- [ ] Core feature works
- [ ] Tested on phone
- [ ] Error tracking enabled
- [ ] Domain configured
- [ ] SSL certificate active

## Soft Launch (3 Friends)
- [ ] Send to 3 specific people
- [ ] Watch them use it (if possible)
- [ ] Fix critical issues
- [ ] Get permission to quote feedback

## Community Launch (Your Tribe)
- [ ] Post in ONE relevant community
- [ ] Respond to every comment
- [ ] Fix urgent bugs immediately
- [ ] Note feature requests

## Public Launch (If Ready)
- [ ] Write launch post (< 200 words)
- [ ] Pick ONE platform (PH, HN, Twitter)
- [ ] Launch early morning (8 AM EST)
- [ ] Stay online for 4 hours minimum
- [ ] Thank everyone who engages

## Post-Launch
- [ ] Send thank you to early users
- [ ] Fix top 3 issues
- [ ] Plan next iteration
- [ ] Celebrate (seriously, do this)
```

---

## AI Prompt Templates

### New Feature Prompt
```
I need to add [feature] to my [app type].

Current stack: [technologies]
Current functionality: [brief description]

Build a simple implementation that:
- Uses existing patterns in the codebase
- Adds minimal dependencies
- Can be built in one day
- Handles basic errors
- Works on mobile

Do NOT add:
- Complex architecture
- Unnecessary abstractions
- Features I didn't ask for
```

### Bug Fix Prompt
```
Bug: [what's broken]
Error message: [if any]
Expected behavior: [what should happen]
Current code: [paste relevant code]

Provide:
1. Most likely cause
2. Minimal fix
3. How to prevent this in future
```

### Test Generation Prompt
```
Generate tests for this function:
[paste function]

Create 3 tests:
1. Happy path
2. Common error case
3. Edge case

Use [testing framework].
Keep each test under 10 lines.
Focus on behavior, not implementation.
```

### Refactor Prompt
```
This code works but is messy:
[paste code]

Refactor to be:
- More readable
- More maintainable
- Same functionality
- No new dependencies

Explain the main improvements.
```

---

## Metrics Dashboard Template

```markdown
# [App Name] Metrics

## Daily Check (2 min)
Date: _______________

### Key Numbers
- Active users today: ___
- Core actions completed: ___
- Errors/crashes: ___
- New signups: ___

### User Pulse
- Latest complaint: _______________
- Latest compliment: _______________
- Most requested feature: _______________

## Weekly Review (15 min)
Week of: _______________

### Trends
- Week-over-week growth: ___%
- Retention (% returned): ___%
- Most used feature: _______________
- Least used feature: _______________

### Decisions
- What to build next: _______________
- What to fix: _______________
- What to ignore: _______________

## Monthly Reality Check
Month: _______________

### Big Picture
- Total active users: ___
- Revenue (if applicable): $___
- North Star metric: ___
- Trending: ↑ ↓ →

### Pivot or Persevere?
- Is core problem being solved? Y/N
- Are users growing? Y/N
- Am I still excited? Y/N

Decision: [ ] Keep going [ ] Pivot [ ] Sunset
```

---

## Quick Reference Cards

### The Vibe SDLC
```
SPARK → SKETCH → SPIKE → SHAPE → SHIP → SUSTAIN
(Idea)  (Plan)   (Test)  (Build) (Launch) (Maintain)
```

### Priority Matrix
```
         High Value
              ↑
    BUILD NOW | BUILD NEXT
    __________|__________
     MAYBE    |  NEVER
              ↑
         Low Value
    ← Easy        Hard →
```

### Bug Severity
```
S1: Everything's broken → Fix NOW
S2: Feature broken → Fix this week
S3: Annoying → Fix eventually
S4: Whatever → Maybe never
```

### Testing Priority
```
1. Money paths (payments)
2. Data paths (CRUD)
3. Auth paths (login)
4. Core feature
5. Everything else (maybe)
```

---

## One-Page Project Tracker

```markdown
# [Project Name] Tracker

## Current Status: [Planning/Building/Shipped/Maintaining]

## This Week's Goal
_______________

## Metrics That Matter
- North Star: _______________
- Current value: _______________
- Target: _______________

## User Stories Queue
### Doing Now
- [ ] _______________

### Up Next
- [ ] _______________
- [ ] _______________

### Someday Maybe
- _______________
- _______________

## Blockers
- _______________

## Recent Wins
- _______________

## Lessons Learned
- _______________

Last Updated: _______________
```

---

## The Emergency Pivot Template

When things aren't working:

```markdown
# Pivot Decision Framework

## Current Situation
- Users: ___
- Retention: ___%
- Growth rate: ___%
- Feedback theme: _______________

## Options
1. **Persevere**: Keep current direction
   - Pros: _______________
   - Cons: _______________

2. **Pivot Feature**: Change core functionality
   - New focus: _______________
   - Why it might work: _______________

3. **Pivot Audience**: Same product, different users
   - New target: _______________
   - Why they need it more: _______________

4. **Sunset**: Graceful shutdown
   - Timeline: _______________
   - User migration plan: _______________

## Decision
Choice: _______________
Reason: _______________
Next step: _______________
Deadline for results: _______________
```

---

## Remember

These templates are starting points, not rigid rules. Modify them to fit your style and needs.

The best template is the one you actually use.

Ship fast. Learn faster. Iterate always.

You've got this! 🚀