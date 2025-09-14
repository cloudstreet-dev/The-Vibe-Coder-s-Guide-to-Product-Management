# Chapter 4: User Stories and Acceptance Criteria for Solo Builders

*Being Your Own Product Owner Without Developing Multiple Personalities*

## The User Story Identity Crisis

Traditional user stories were invented for teams where:
- Product owners write stories
- Developers implement them
- Testers verify them
- Everyone pretends to understand each other

You're all of these people. So when you write:

*"As a user, I want to log in, so that I can access my account"*

You're essentially talking to yourself. It feels stupid. Because it kind of is.

But here's the secret: User stories aren't about communication between people. They're about **forcing you to think from the user's perspective instead of the code's perspective**.

And that changes everything.

## Why Your Brain Needs User Stories

Your vibe coder brain defaults to thinking in features:
- "Add a login system"
- "Implement search"
- "Create a dashboard"

But users don't want features. They want outcomes:
- "Remember who I am so I don't re-enter everything"
- "Find that recipe I saved last month"
- "See if my business is failing"

User stories force the translation.

### The Vibe Coder's User Story Format

Forget the corporate template. Here's what actually works:

```
When [situation]
I want to [action]
So I can [outcome]
```

Examples:

❌ "As a user, I want authentication"
✅ "When I return to the app, I want to skip login, so I can start working immediately"

❌ "As an admin, I want user management"
✅ "When someone abuses the system, I want to ban them, so I can protect other users"

## The Solo Builder's Story Workshop

Since you can't have a "story planning meeting" with yourself (well, you could, but...), here's how to generate meaningful stories:

### The Day-in-the-Life Method

Write a narrative of someone using your app:

```markdown
Sarah wakes up. Opens RecipeBox to find pancake recipe.
Can't remember if it was "Grandma's" or "Mom's" pancakes.
Searches "pancake" - sees both.
Picks Grandma's.
Phone screen stays on while cooking.
Marks recipe as "Made it!" when done.
```

Extract stories:
1. When I can't remember exact recipe name, I want to search ingredients, so I can find it anyway
2. When cooking, I want the screen to stay on, so I can see the recipe
3. When I finish cooking, I want to mark recipes as made, so I can track favorites

### The Complaint Mining Method

Find complaints about existing solutions:

**Reddit post**: "I hate how Notion makes me navigate through 5 pages to find my daily todo"

**Your story**: When I open the app, I want to see today's todos immediately, so I can start working

### The "What Pisses Me Off" Method

Be honest about your own frustrations:

**Frustration**: "Every recipe site has a 5000-word life story before the actual recipe"

**Your story**: When I open a recipe, I want to see ingredients first, so I can start cooking immediately

## Acceptance Criteria: Definition of "Done" for One Person

Acceptance criteria answer: "How do I know this story is complete?"

For teams, this prevents arguments. For solo builders, this prevents endless tinkering.

### The Binary Test

Good acceptance criteria can be answered with YES or NO:

❌ "Login works well"
✅ "User can log in with email/password"

❌ "Search is fast"
✅ "Search returns results in under 2 seconds"

❌ "Design looks good"
✅ "Interface is readable on iPhone 12 screen"

### The Vibe Coder's AC Formula

For each story, write 3-5 checks:

```markdown
GIVEN [starting situation]
WHEN [action taken]
THEN [expected result]
```

Example:
```markdown
Story: Quick recipe search

AC1: GIVEN I have 10 saved recipes
     WHEN I search for "chicken"
     THEN I see only recipes containing "chicken" in title or ingredients

AC2: GIVEN no recipes match my search
     WHEN I search for "xyz123"
     THEN I see "No recipes found" message

AC3: GIVEN I'm typing a search
     WHEN I clear the search box
     THEN I see all recipes again
```

### The "Good Enough" Criteria

Perfect acceptance criteria for a vibe coder:

1. **It works** - The happy path functions
2. **It doesn't break** - Basic error handling exists
3. **It's usable** - Someone besides you can figure it out
4. **It's shippable** - You're not embarrassed to show it

That's it. Ship it.

## From Stories to Code: The AI Prompt Bridge

Here's the magic: Good user stories become great AI prompts.

### Traditional Approach
**Bad Prompt**: "Create a search feature"

**AI Result**: Elasticsearch integration with faceted search, filters, sorting, pagination, search history, suggested results...

### Story-Driven Approach
**Good Prompt Based on Story**:
```
User Story: When I can't remember exact recipe name,
I want to search ingredients, so I can find recipes

Build a simple search that:
- Searches recipe title and ingredients text
- Uses basic SQL LIKE matching
- Shows results as I type
- No pagination (show all matches)
- No advanced features

Acceptance Criteria:
- Searching "chicken" finds all recipes with "chicken"
- Clearing search shows all recipes
- Works on mobile keyboard
```

**AI Result**: Exactly what you need, nothing more

## The Story Prioritization Matrix for Solo Builders

You'll have 50 story ideas. You can build 5. Here's how to choose:

### The 2x2 Grid

```
         High User Value
              ↑
    [BUILD NOW]  |  [BUILD NEXT]
         Q1      |      Q2
    -------------|-------------
         Q3      |      Q4
    [MAYBE]      |  [NEVER]
              ↑
         Low User Value

    ← Easy        Hard →
       to Build    to Build
```

Place each story on the grid. Build Q1 first, always.

### The Real-World Example

**RecipeBox Stories on the Grid:**

**Q1 (Build Now - Easy + Valuable)**
- Save recipes by email
- Search by ingredient
- View recipe while cooking

**Q2 (Build Next - Hard + Valuable)**
- Share recipes with family
- Automatic ingredient parsing
- Shopping list generation

**Q3 (Maybe - Easy + Less Valuable)**
- Recipe categories
- Favorite marking
- Print view

**Q4 (Never - Hard + Less Valuable)**
- Social features
- Nutrition calculation
- Meal planning

## The Story Evolution Pattern

Stories evolve as you build. That's not failure—it's learning.

### Version 1: The Naive Story
"When I open the app, I want to see my recipes, so I can pick one"

### Version 2: After Building
"When I open the app, I want to see recently used recipes first, so I can quickly remake favorites"

### Version 3: After User Feedback
"When I open the app weekday morning, I want to see quick breakfast recipes, so I can cook before work"

Each iteration gets more specific and valuable.

## The Solo Builder's Story Backlog

Don't use JIRA. Don't use Trello. Use a markdown file:

```markdown
# RecipeBox Stories

## Doing Now
- [ ] When searching, I want to see results as I type

## Up Next
- [ ] When cooking, I want ingredients checkable
- [ ] When sharing, I want a simple link

## Someday Maybe
- [ ] When meal planning, I want weekly view
- [ ] When shopping, I want ingredients grouped by store section

## Learned Not Needed
- [ ] ~~When browsing, I want infinite scroll~~ (Users prefer seeing all)
- [ ] ~~When cooking, I want voice commands~~ (Too complex, hands work fine)
```

## Common Solo Builder Story Mistakes

### Mistake 1: Writing Stories for Your Code
"As a system, I want to validate email format"

**Fix**: "When I mistype my email, I want immediate feedback, so I can fix it"

### Mistake 2: Bundling Multiple Stories
"User can login, reset password, change email, and manage profile"

**Fix**: Split into 4 separate stories, build one at a time

### Mistake 3: Vague Acceptance Criteria
"Search works properly"

**Fix**: "Search finds recipes containing the search term in title or ingredients"

### Mistake 4: Building Without Stories
"I'll just code and see what happens"

**Fix**: Write ONE story before coding, even if it's simple

## The Story-to-Ship Pipeline

Here's your workflow from idea to deployed feature:

### 1. Story Draft (2 minutes)
Quick version:
"When returning to app, I want to stay logged in, so I can start immediately"

### 2. Acceptance Criteria (3 minutes)
- Session persists for 30 days
- Logout button clears session
- Works after app restart

### 3. AI Prompt (1 minute)
"Build persistent session: 30-day cookie, logout clears it, survives restart"

### 4. Build (2 hours)
Code with AI assistance

### 5. Test (10 minutes)
Check each acceptance criterion

### 6. Ship (5 minutes)
Deploy and mark story complete

Total: Under 3 hours from idea to production

## The Psychology of Being Your Own Product Owner

### The Hat-Switching Technique

Literally use different modes:

**Product Hat** (Morning)
- Write stories
- Prioritize backlog
- Define acceptance criteria

**Developer Hat** (Afternoon)
- Build the top story
- Focus on implementation
- Don't question requirements

**User Hat** (Evening)
- Test what you built
- Note frustrations
- Create new stories

### The Weekly Review Ritual

Every Sunday, 15 minutes:

1. What stories did I complete?
2. What did users actually use?
3. What stories should I delete?
4. What's the ONE story for next week?

### The Story Graveyard

Keep a file of killed stories:

```markdown
# Stories I Thought I Needed But Didn't

- Complex permission system (No teams using app yet)
- Dark mode (Nobody asked)
- API (No integrations needed)
- Mobile app (Web works fine on phones)

Saved approximately 200 hours of work.
```

Review monthly. Feel smart about what you didn't build.

## Your Personal Story Toolkit

### The 5-Minute Story Generator

When stuck, ask yourself:

1. What did I just do manually that the app should handle?
2. What made me say "ugh" while using the app?
3. What feature would make me actually use this daily?
4. What do competitors do that I explicitly don't want?
5. What would make my mom able to use this?

### The Story Template File

Keep this handy:

```markdown
## Story:
When [situation]
I want to [action]
So I can [outcome]

## Acceptance Criteria:
- [ ] GIVEN [context] WHEN [action] THEN [result]
- [ ] GIVEN [context] WHEN [action] THEN [result]
- [ ] Edge case handled: [what could go wrong]

## Not Doing:
- [Complexity we're avoiding]

## AI Prompt:
[Single paragraph description for Claude/GPT]
```

### The Story Health Check

Before building any story, ask:

- Can I explain this to a non-technical friend?
- Would I use this feature this week?
- Can I build this in one day?
- Will I know when it's done?
- Is this the most important thing right now?

If any answer is no, rewrite or reprioritize.

## Chapter Summary: Stories for Humans (Which Includes You)

1. **Stories Force User Thinking**: Stop building features, start solving problems
2. **Acceptance Criteria Prevent Scope Creep**: Define "done" before starting
3. **Stories Become AI Prompts**: Good stories generate focused code
4. **Prioritization Beats Perfection**: Build high-value + easy first
5. **Solo Building Needs Structure**: Be your own product owner deliberately

User stories aren't about process. They're about remembering you're building for humans, including yourself.

## Your Action Items

1. **Write 5 stories** for your current project using the When/Want/So format

2. **Add acceptance criteria** to your next story before coding

3. **Create your backlog file** with three sections: Now, Next, Maybe

4. **Try the hat-switching technique** for one day

5. **Convert one story** into an AI prompt and see what gets built

Remember: Every feature started as someone's frustration. User stories capture that frustration and turn it into something buildable.

You're not writing stories for a corporation. You're writing them for the person who'll thank you when your app solves their problem.

That person might even be you.

---

*Next Chapter: [MVP and Iteration Strategies](./chapter-05-mvp-strategies.md) - Ship embarrassingly early, iterate shamefully often*