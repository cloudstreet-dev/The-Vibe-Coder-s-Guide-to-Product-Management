# Chapter 2: The SDLC for Vibe Coders

*From Chaos to Shipping: A Development Lifecycle That Actually Works*

## The Traditional SDLC is Dead to You

If you've ever googled "Software Development Life Cycle," you've probably seen the waterfall:

1. Requirements Gathering (6 weeks)
2. Design (4 weeks)
3. Implementation (12 weeks)
4. Testing (4 weeks)
5. Deployment (2 weeks)
6. Maintenance (Forever)

Your reaction: "I built and shipped my app in a weekend. What's all this about?"

Here's the thing: that traditional SDLC was designed for teams of 50+ building banking software in the 1990s. You're one person with an AI assistant building a SaaS in 2025.

You need something different.

## The Vibe Coder's Reality Check

Your actual "SDLC" probably looks like this:

1. Get excited about idea (5 minutes)
2. Start coding immediately (3 hours)
3. Get stuck (30 minutes)
4. Ask AI for help (2 hours)
5. Realize you're building the wrong thing (devastating)
6. Pivot randomly (1 hour)
7. Ship something? Maybe? (unclear)
8. Abandon project for new shiny idea (inevitable)

This isn't sustainable. But neither is the traditional approach.

You need the **Vibe SDLC**—just enough structure to ship consistently without killing your creative energy.

## Introducing the Vibe SDLC

Here's your new development lifecycle, designed for solo builders working with AI:

```
SPARK → SKETCH → SPIKE → SHAPE → SHIP → SUSTAIN
```

Six phases, each with a specific vibe and purpose. Let's break them down.

## Phase 1: SPARK (5 minutes to 1 day)

*The "Holy crap, this could be cool" moment*

### What Happens
Your brain lights up with an idea. Maybe you saw a problem, had a shower thought, or got frustrated with existing solutions.

### Traditional Approach Says
"Stop! Write a business plan! Do market research! Analyze competitors!"

### Vibe Approach Says
"Capture the spark before it fades, but don't start coding yet."

### Your SPARK Checklist
```markdown
[ ] Write the idea in one excited sentence
[ ] Note what triggered this idea
[ ] Jot down your first instinct about who needs this
[ ] Set a timer for 15 minutes and brain-dump everything
[ ] Sleep on it (seriously, one night minimum)
```

### Real Example
**Bad SPARK**: "I'm going to build the next Facebook but better!"

**Good SPARK**: "Musicians keep losing track of their gear at venues. What if there was a simple check-in/check-out system for equipment? Triggered by my guitarist friend leaving his pedal at a bar last night."

### AI Prompt for SPARK Phase
```
I have this idea: [your excited sentence]

Help me think through:
1. Who desperately needs this?
2. What existing solutions are they using?
3. Why might those solutions suck?
4. What's the simplest version that would be useful?

Be realistic but don't kill my vibe.
```

## Phase 2: SKETCH (1-3 hours)

*The "Let me see if this makes sense" phase*

### What Happens
You turn your spark into a rough blueprint. Not code—just clear thinking about what you're building.

### Traditional Approach Says
"Create detailed wireframes, technical specifications, and database schemas."

### Vibe Approach Says
"Draw on a napkin. Write a page. Make it real enough to evaluate."

### Your SKETCH Deliverables

#### The One-Pager
Write ONE page covering:
- **Problem**: What sucks right now?
- **Solution**: What's your fix?
- **User**: Who's desperate for this?
- **Core Loop**: What's the main action users repeat?
- **Success Metric**: How do you know it's working?

#### The Napkin Interface
Literally draw your main screen. Boxes and arrows. Labels. That's it.

#### The User Journey
Three steps:
1. How they discover your thing
2. Their first successful action
3. Why they come back

### Real Example: Music Gear Tracker

**One-Pager Excerpt**:
> Musicians lose $1000s in forgotten gear. GearGuard is a dead-simple check-in/out system. Musicians scan QR codes on their gear when packing/unpacking. The app alerts if anything's missing. Success = zero forgotten items after gigs.

**Napkin Interface**:
```
┌──────────────────┐
│   YOUR GEAR      │
│                  │
│ 🎸 Guitar ✓      │
│ 🎹 Keyboard ✓    │
│ 🎤 Mic ⚠️        │
│                  │
│ [CHECK OUT ALL]  │
└──────────────────┘
```

### AI Prompt for SKETCH Phase
```
I'm building: [one sentence description]

Create a simple one-page spec with:
- Problem (2 sentences)
- Solution (2 sentences)
- Core Features (max 3)
- Non-goals (what we're NOT building)
- Success metric (1 number to track)

Keep it under 300 words total.
```

## Phase 3: SPIKE (2-8 hours)

*The "Can I even build this?" investigation*

### What Happens
You prototype the riskiest part. The thing that might not work. The core technical challenge.

### Traditional Approach Says
"Complete all design documents before writing any code."

### Vibe Approach Says
"Build the scary part first. If it works, everything else is details."

### SPIKE Strategy

1. **Identify the Core Risk**
   - Technical: "Can I integrate with Spotify's API?"
   - UX: "Will swipe gestures feel good?"
   - Business: "Will people pay for this?"

2. **Build ONLY That Part**
   - Not the login system
   - Not the settings page
   - Just the one scary thing

3. **Time-box Ruthlessly**
   - 4 hours max
   - If it doesn't work by then, pivot or pause

### Real Example: Music Gear Tracker

**Core Risk**: Can we reliably track gear location without GPS/batteries?

**SPIKE**: Build just the QR code scanning and location detection. Nothing else.

**Result**: Works! Phone's location when scanning is good enough. Green light to continue.

### AI Prompt for SPIKE Phase
```
I need to validate the technical feasibility of: [core risk]

Generate the minimal code to test if this works.
- No UI polish
- No error handling
- No extra features
- Just prove it's possible

Tech stack: [your preferences]
```

## Phase 4: SHAPE (1-3 days)

*The "Okay, let's build this properly" phase*

### What Happens
Your spike worked. Now you build the real thing, but thoughtfully.

### Traditional Approach Says
"Follow the detailed technical specification exactly."

### Vibe Approach Says
"Build iteratively, but know what 'done' looks like."

### SHAPE Principles

#### Start with the Walking Skeleton
Build the thinnest possible version that works end-to-end:
- User can sign up → do the core action → see the result

Everything else is meat on the bones.

#### The Rule of Three
Every feature should satisfy three criteria:
1. Users actively request it (or would if they knew)
2. You can build it in under a day
3. It makes the core loop better, not different

#### Progress, Not Perfection
- Make it work
- Make it right
- Make it pretty
- (In that order)

### SHAPE Artifacts

#### The Build Order
List features in order of dependencies:
1. Database schema
2. Auth (if needed)
3. Core feature
4. Secondary features
5. Polish

#### The Cut Line
Draw a line. Everything above = MVP. Everything below = v2.
Be brutal. The line is higher than you think.

### Real Example: Music Gear Tracker

**Walking Skeleton** (Day 1):
- Add gear manually
- Mark as "at venue" or "with me"
- See list of gear at each location

**Added in SHAPE** (Day 2-3):
- QR codes for quick scanning
- Venue check-out reminders
- Basic gear photos

**Cut from MVP**:
- Team sharing
- Gear value tracking
- Insurance integration
- Android app (web-only first)

### AI Prompt for SHAPE Phase
```
I'm building the MVP of: [description]

Based on this feature list: [your list]

Help me:
1. Identify the true walking skeleton
2. Order features by technical dependency
3. Suggest what to cut for v1
4. Estimate hours for each feature

Be aggressive about cutting scope.
```

## Phase 5: SHIP (1 day to 1 week)

*The "Let's get this in front of humans" moment*

### What Happens
You stop building and start shipping. This is harder than it sounds.

### Traditional Approach Says
"Complete QA testing, staging deployment, production deployment, monitoring setup..."

### Vibe Approach Says
"Ship to three friends. Fix what breaks. Ship to everyone."

### The SHIP Checklist

#### Technical Shipping
```markdown
[ ] Works on phone (responsive)
[ ] Has a real domain (not localhost:3000)
[ ] Doesn't lose data (basic persistence)
[ ] Doesn't break embarrassingly (basic error handling)
[ ] Can handle 10 concurrent users (that's enough)
```

#### Human Shipping
```markdown
[ ] Three friends have tried it
[ ] You've watched them use it (painful but necessary)
[ ] You've fixed the thing that confused all three
[ ] You've written one paragraph explaining it
[ ] You've picked where to announce (one place only)
```

### The Art of the Soft Launch

1. **Friends & Family** (3-5 people)
   - People who will be honest but kind
   - Watch them use it live
   - Fix immediate disasters

2. **Friendly Community** (10-50 people)
   - Relevant Discord/Slack/Forum
   - "Hey, I built this thing, would love feedback"
   - Respond to every comment

3. **Wider Launch** (∞ people)
   - ProductHunt, HackerNews, Twitter/X
   - Only after steps 1 and 2

### Real Example: Music Gear Tracker

**Soft Launch Message**:
> "Musicians: I built a simple tool to never forget gear at venues again. You scan QR codes when packing/unpacking. It's super basic but it works. Would love your brutal feedback: [link]"

**First Week Results**:
- 5 friends tried it
- 2 found it useful
- 1 found a critical bug (fixed)
- 2 wanted features (noted for v2)

### AI Prompt for SHIP Phase
```
I'm ready to ship: [product description]

Help me write:
1. A 2-sentence description for friends
2. A tweet/post for launch
3. A simple landing page copy (hero, three benefits, CTA)
4. Error messages that don't suck

Tone: Casual, honest, excited but not hypey
```

## Phase 6: SUSTAIN (Ongoing)

*The "Oh right, I have to maintain this now" reality*

### What Happens
People are using your thing. They have opinions. Things break. You have to decide what's next.

### Traditional Approach Says
"Follow your product roadmap and release schedule."

### Vibe Approach Says
"Listen, learn, and either lean in or let go."

### The SUSTAIN Decision Tree

```
Is anyone using it?
├── No → Give it 30 days then sunset
└── Yes → Are they asking for more?
    ├── No → Maintain but don't expand
    └── Yes → Are you still excited?
        ├── No → Find graceful exit
        └── Yes → Start next SDLC cycle
```

### SUSTAIN Strategies

#### The Weekly Check-in
Every Sunday, ask yourself:
1. Did anyone use it this week?
2. Did anything break?
3. Am I still excited about this?
4. What's one small improvement I could make?

#### The Feature Request Filter
Users will ask for everything. You should build almost nothing.
- 1 person asks = Write it down
- 3 people ask = Consider it
- 10 people ask = Build it
- You desperately want it = Build it

#### The Maintenance Minimum
- Fix breaking bugs within 24 hours
- Respond to users within 48 hours
- Update dependencies monthly
- Everything else is optional

### Real Example: Music Gear Tracker

**Month 1**: 50 users, mostly solo musicians
**Month 2**: Feature requests pour in (ignored most)
**Month 3**: Added ONE feature (gear photos) that 15 users requested
**Month 6**: 200 steady users, minimal maintenance
**Month 12**: Sold to music equipment retailer for $25k

### AI Prompt for SUSTAIN Phase
```
My app has been live for [time period]
Users: [number]
Main feedback: [summary]
My energy level: [honest assessment]

What should I do?
1. Keep maintaining as-is?
2. Build most requested feature?
3. Pivot based on usage?
4. Sunset gracefully?

Help me decide without emotion.
```

## The Vibe SDLC in Practice

Let's see how this plays out in real time:

### Project: Recipe Collector App

**Monday Morning - SPARK**
"My mom keeps texting me recipes and I keep losing them!"

**Monday Afternoon - SKETCH**
One-pager: Recipe inbox for family sharing. Email/text recipes to save them. Dead simple.

**Tuesday - SPIKE**
Can we parse recipes from email? Yes! Built email parser in 3 hours.

**Wednesday-Thursday - SHAPE**
Walking skeleton: Email → Parse → Save → View. That's it.

**Friday - SHIP**
Shipped to mom and sister. Mom confused by email address. Fixed. Both love it.

**Following Weeks - SUSTAIN**
15 family members using it. Added search (highly requested). Keeping it simple.

Total time: One week from idea to happy users.

## Common Vibe SDLC Pitfalls

### Pitfall 1: Skipping SKETCH
You jump from SPARK to coding. Three days later you realize you're building the wrong thing.

**Fix**: Force yourself to write one page before coding. Just one page.

### Pitfall 2: SPIKE Sprawl
Your "quick test" becomes a full app. The spike becomes the product.

**Fix**: Literally delete spike code. Start fresh for SHAPE.

### Pitfall 3: SHAPE Paralysis
You keep adding "just one more feature" before shipping.

**Fix**: Ship when you're 70% happy. Perfect is the enemy of shipped.

### Pitfall 4: Abandoning at SUSTAIN
Launch day excitement fades. You ghost your users.

**Fix**: Commit to 30 days minimum. Set a calendar reminder.

## Your Personal SDLC Tracker

Create a simple document for each project:

```markdown
# Project: [Name]

## SPARK (Date: ___)
- Idea: ___
- Trigger: ___
- Who needs this: ___

## SKETCH (Date: ___)
- One-pager: ✓/✗
- Napkin drawing: ✓/✗
- User journey: ✓/✗

## SPIKE (Date: ___)
- Core risk: ___
- Validated: ✓/✗
- Time spent: ___

## SHAPE (Date: ___)
- Walking skeleton complete: ✓/✗
- Features built: ___
- Features cut: ___

## SHIP (Date: ___)
- Soft launch to: ___
- Feedback: ___
- First real user: ___

## SUSTAIN (Ongoing)
- Week 1: ___ users, main issue: ___
- Week 4: ___ users, main request: ___
- Decision: Continue/Pivot/Sunset
```

## The Meta-Learning

The Vibe SDLC isn't prescriptive—it's adaptive. After 3-4 projects, you'll notice:

- Your SPARKs that become products vs those that fizzle
- Your optimal SPIKE time (maybe 2 hours, maybe 6)
- Your tendency to over/under-SHAPE
- Your SHIP resistance patterns
- Your SUSTAIN energy levels

Adjust accordingly. The best process is the one you actually follow.

## Chapter Summary: Your New Development Flow

1. **SPARK**: Capture ideas without immediately coding
2. **SKETCH**: Think before you build
3. **SPIKE**: Validate the hard part first
4. **SHAPE**: Build thoughtfully but quickly
5. **SHIP**: Launch before you're ready
6. **SUSTAIN**: Maintain without burning out

This isn't about adding bureaucracy to your flow. It's about adding just enough structure to consistently ship things people want.

## Your Action Items

1. **Map your last project** to the Vibe SDLC. Where did you spend too much/little time?

2. **Start a SPARK journal**. Every idea gets one page, no matter how silly.

3. **Time your next SPIKE**. Set a 4-hour timer. Stop when it rings.

4. **Practice the soft launch**. Your next project ships to 3 people first, no exceptions.

Remember: The goal isn't to follow the process perfectly. It's to ship consistently while maintaining your sanity and creativity.

The Vibe SDLC is your friend, not your boss.

---

*Next Chapter: [Specs and Requirements in the Age of AI](./chapter-03-specs-and-requirements.md) - How to tell AI (and yourself) what you actually want to build*