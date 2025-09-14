# Chapter 3: Specs and Requirements in the Age of AI

*Teaching Your AI Assistant (and Future Self) What You Actually Want*

## The Prompt-to-Product Pipeline Problem

Here's a conversation every vibe coder has had with AI:

**You**: "Build me a todo app"

**AI**: *Generates 500 lines of code with authentication, teams, projects, tags, priorities, due dates, recurring tasks, attachments, and AI integration*

**You**: "No wait, I just wanted a simple list"

**AI**: *Adds more features to make it "better"*

**You**: *Closes laptop in frustration*

The problem isn't the AI. It's that you didn't specify what you wanted. And honestly? You probably didn't know what you wanted.

That's where specs and requirements come in—not as bureaucracy, but as clarity.

## Requirements: What Problem Are We Solving?

Requirements answer the question: "What needs to exist in the world?"

Traditional requirements documents are 50+ pages of "The system shall..." statements that nobody reads.

Vibe coder requirements are different. They're conversations with yourself (and your AI) about what actually matters.

### The Three Levels of Requirements

#### Level 1: The Human Problem (Why)
What sucks in someone's life that your thing will fix?

**Bad**: "Users need a todo app"
**Good**: "People feel overwhelmed by complex productivity apps when they just want to remember to buy milk"

#### Level 2: The Solution Shape (What)
What thing are you building to solve that problem?

**Bad**: "A full-featured task management platform"
**Good**: "A single list that's always visible on your phone"

#### Level 3: The Specific Behaviors (How)
What exactly can users do?

**Bad**: "Users can manage tasks"
**Good**: "Users can add a task in under 2 seconds, mark it done with one tap, and see everything in one screen"

### The Vibe Coder's Requirements Template

```markdown
# [Project Name] Requirements

## The Problem
In one sentence, what sucks right now?

## The User
Who specifically has this problem? (Not "everyone")

## The Solution
In one sentence, what are we building?

## Core Requirements (Must Have)
1. User can [specific action]
2. User can [specific action]
3. User can [specific action]
(Maximum 5 items)

## Nice to Have (Maybe Later)
- Thing that would be cool
- Another cool thing
- That feature your friend suggested

## Explicitly NOT Doing
- Common feature we're intentionally skipping
- Complexity we're avoiding
- Scope we're refusing

## Success Looks Like
One measurable outcome that means this worked
```

### Real Example: Simple Recipes App

```markdown
# RecipeBox Requirements

## The Problem
My family's recipes are scattered across texts, emails, and photos, making them impossible to find while cooking.

## The User
Home cooks who want to preserve family recipes without becoming digital archivists.

## The Solution
A simple recipe inbox where you can forward any recipe from anywhere and it just works.

## Core Requirements (Must Have)
1. User can forward email/text to save recipe
2. User can view all recipes in a simple list
3. User can search recipes by name or ingredient
4. Recipes display clearly on phone while cooking

## Nice to Have (Maybe Later)
- Recipe categories/tags
- Sharing with family members
- Automatic ingredient parsing
- Shopping list generation

## Explicitly NOT Doing
- Social features
- Video recipes
- Meal planning
- Nutrition tracking
- Recipe ratings/reviews

## Success Looks Like
Users save 10+ recipes and actually cook from the app at least once a week
```

## Specs: How Are We Building It?

If requirements are "what to build," specs are "how to build it."

For vibe coders working with AI, specs serve a special purpose: they're the instruction manual you give to Claude/ChatGPT/Cursor to get what you actually want.

### The AI-Friendly Spec Structure

Your spec needs to speak two languages:
1. **Human language**: So you remember what you decided
2. **AI language**: So the assistant builds the right thing

Here's the formula:

```markdown
# [Feature Name] Specification

## Context
[1-2 sentences about why this feature exists]

## User Flow
1. User does X
2. System shows Y
3. User does Z
4. System confirms

## Technical Approach
- Framework/Library: [specific choice]
- Data Structure: [how it's stored]
- Key Functions: [main operations]

## UI Description
[Simple description or ASCII art of interface]

## Constraints
- Must work on mobile
- Must load in < 2 seconds
- Must handle [edge case]

## Example Interaction
User: [what they do]
System: [what happens]
Result: [what they see]
```

### The Art of the AI Prompt Spec

When working with AI assistants, your spec becomes a prompt. Here's how to write specs that get you what you want:

#### Bad AI Spec
"Build a login system"

*Result: OAuth, social login, 2FA, password reset, email verification, session management, role-based access control...*

#### Good AI Spec
```
Build a simple email/password login:
- Just email and password fields
- No social login
- No password reset (for now)
- Store in local SQLite
- Single user type
- Session cookie for auth
- Bootstrap styling
- Show error if login fails
- Redirect to /dashboard on success
```

*Result: Exactly what you asked for*

### The Progressive Spec Technique

Don't spec everything upfront. Spec progressively:

1. **Core Spec** (Day 1)
   - Just the walking skeleton
   - Minimum viable features
   - Basic happy path

2. **Enhancement Specs** (As needed)
   - Add one feature at a time
   - Each spec builds on previous
   - Never more than one day of work

3. **Polish Specs** (If you get there)
   - Error handling
   - Edge cases
   - Performance optimization

### Real Example: Recipe Forward-to-Save Feature

#### Stage 1: Core Spec
```markdown
# Email Recipe Save

## Context
Users forward recipes to save@recipeapp.com and they appear in their account.

## User Flow
1. User forwards email to save@recipeapp.com
2. System receives email
3. System extracts text content
4. System saves to user's account
5. User sees recipe in their list

## Technical Approach
- Email service: Postmark inbound parse
- Storage: PostgreSQL text field
- Association: Match sender email to user account
- Display: Show raw text for now

## Constraints
- Must handle plain text and HTML emails
- Must work with forwarded emails (nested content)
- Ignore attachments for MVP

## Example
User: Forwards grandma's cookie recipe
System: Parses email, saves text
Result: Recipe appears in list within 30 seconds
```

#### Stage 2: Enhancement Spec (Week 2)
```markdown
# Smart Recipe Parsing

## Context
Now that basic saving works, extract title and ingredients.

## Enhancement to Email Save
- Extract recipe title from subject or first line
- Identify ingredients section
- Clean up formatting
- Add "Original Email" tab for raw version

## Technical Approach
- Title: Use email subject, fallback to first line
- Parsing: Simple keyword matching for "Ingredients:"
- No complex NLP for v1
```

## The Vibe Coder's Requirements Gathering Process

You're not IBM. You don't have a requirements team. Here's how to gather requirements from yourself and your future users:

### Step 1: The Self-Interview

Ask yourself these questions and WRITE DOWN the answers:

1. **Why am I building this?** (The real reason, not the pitch deck version)
2. **What's the one thing it must do?** (If it only did one thing)
3. **Who's the first person I'd show this to?** (Your real user)
4. **What would make me use this daily?** (Be honest)
5. **What similar thing exists and why isn't it enough?** (Your competition)

### Step 2: The Friend Test

Find 3 people who have the problem. Ask them:

1. "How do you handle [problem] right now?"
2. "What's the most annoying part?"
3. "If you had a magic wand, what would the solution do?"

Don't pitch your solution. Just listen.

### Step 3: The Mom Test

Based on the book "The Mom Test"—ask questions that even your mom can't lie about:

❌ "Would you use an app that..."
✅ "Tell me about the last time you had this problem"

❌ "Do you think this feature would be useful?"
✅ "What do you currently do instead?"

❌ "How much would you pay for this?"
✅ "What are you using now and what does it cost?"

### Step 4: The Reddit Research

Find where your users complain:

1. Search Reddit for "[your problem] frustrating"
2. Read the rants
3. Note specific pain points
4. Look for workarounds people have built

These complaints are your requirements.

## Keeping Specs Alive (Not Zombie Documents)

Traditional specs become outdated the moment they're written. Vibe coder specs stay useful:

### The Living Spec Approach

```markdown
project-specs/
├── README.md (Current state)
├── v1-core.md (What you built first)
├── v2-enhancements.md (What you added)
└── future-ideas.md (What users requested)
```

### The Spec-Code Connection

Your spec should reference your code:

```markdown
## Login System
Implemented in: `src/auth/login.js`
Database: `users` table
API: `POST /api/login`
```

Your code should reference your spec:

```javascript
// Login handler - see specs/v1-core.md#login-system
function handleLogin(email, password) {
  // Implementation matching spec
}
```

### The AI Conversation History

Save your AI conversations as specs:

```markdown
## Feature: Recipe Search
Date: 2024-03-15
AI Assistant: Claude
Prompt: [What you asked]
Result: [What was built]
Working: Yes/No
Notes: [What you learned]
```

## Common Spec Mistakes and Fixes

### Mistake 1: Over-Specifying
Writing 10 pages for a weekend project.

**Fix**: One page max for MVP. Add pages as you add features.

### Mistake 2: Under-Specifying
"Build a cool app that helps people"

**Fix**: At minimum, specify: User, Problem, Core Action, Success Metric

### Mistake 3: Specifying Implementation Not Behavior
"Use React with Redux and GraphQL"

**Fix**: "User sees updates immediately without refreshing"

### Mistake 4: Ignoring Edge Cases
Only specifying the happy path.

**Fix**: Add a section: "What could go wrong?" with 3 scenarios

### Mistake 5: Not Specifying What You're NOT Building
Scope creep starts here.

**Fix**: "Explicitly NOT doing" section in every spec

## The AI Prompt Spec Cookbook

Here are battle-tested prompts for common features:

### Authentication Spec Prompt
```
Build basic authentication with:
- Email/password only
- No OAuth/social login
- Simple session management
- [Database choice] for storage
- [Framework] standard patterns
- These routes: /login, /signup, /logout
- Redirect to /dashboard after login
- Show inline errors
- No email verification for MVP
- No password reset for MVP
```

### CRUD Spec Prompt
```
Create CRUD operations for [entity]:
- List view with [fields shown]
- Add form with [fields]
- Edit using same form component
- Delete with confirmation
- [Database] storage
- No pagination for MVP (show all)
- Sort by [field] descending
- Search by [field] only
- Mobile responsive table/cards
```

### API Spec Prompt
```
Create REST API for [resource]:
- GET /api/[resource] - list all
- GET /api/[resource]/:id - get one
- POST /api/[resource] - create
- PUT /api/[resource]/:id - update
- DELETE /api/[resource]/:id - delete
- JSON request/response
- Simple API key auth (header: X-API-Key)
- Return 400 for validation errors
- Return 404 if not found
- No rate limiting for MVP
```

## Your Requirements & Specs Toolkit

### The 15-Minute Spec Sprint

Set a timer for 15 minutes. Write:

1. **Problem** (2 min): What sucks?
2. **User** (2 min): Who feels the suck?
3. **Solution** (2 min): What fixes the suck?
4. **Core Features** (5 min): Three must-haves
5. **Not Doing** (2 min): Three won't-dos
6. **Success** (2 min): One metric

Done. That's your MVP spec.

### The Spec Review Checklist

Before coding, ask:
- [ ] Could I hand this to someone else and they'd build roughly the right thing?
- [ ] Did I specify what I'm NOT building?
- [ ] Can I build the core feature in one day?
- [ ] Will I know if it's working?
- [ ] Would my target user recognize this as solving their problem?

### The AI Spec Tester

Before building, test your spec:

1. Give your spec to an AI assistant
2. Ask it to describe what it would build
3. If it adds features you don't want, your spec isn't clear enough
4. Refine until the AI's interpretation matches your intent

## Chapter Summary: Specs That Actually Help

1. **Requirements = What & Why**: Focus on the problem and user need
2. **Specs = How**: Clear enough for AI (and you) to build from
3. **Progressive Detail**: Start simple, add detail as needed
4. **Living Documents**: Update as you build and learn
5. **AI-Friendly Format**: Structure that gets you what you want
6. **Explicit Boundaries**: Always specify what you're NOT building

Remember: Specs aren't homework. They're the conversation you have with yourself about what you're building and why. The best spec is the one you actually use.

## Your Action Items

1. **Write a one-page spec** for your current project using the template

2. **Test your spec** by giving it to an AI and seeing what it would build

3. **Create a "NOT doing" list** for your project (at least 5 items)

4. **Save this chapter's prompts** somewhere you'll actually find them

5. **Time yourself**: Can you write a basic spec in 15 minutes?

The goal isn't perfect specs. It's clear thinking about what you're building. Clear thinking leads to clear products. Clear products lead to happy users.

And that's the whole point.

---

*Next Chapter: [User Stories and Acceptance Criteria for Solo Builders](./chapter-04-user-stories.md) - How to be your own product owner without going insane*