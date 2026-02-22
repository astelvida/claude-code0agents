# Quick Installation

### native installer - does not require Node.js

`curl -fsSL <https://claude.ai/install.sh> | bash`

### with npm - requires Node.js 18+

`npm install -g @anthropic-ai/claude-code`

---

# Planning Mode

[Boris Cherney on planning](https://x.com/bcherny/status/2007179845336527000)

Leverages the [`askUserQuestions`](https://www.atcyrus.com/stories/claude-code-ask-user-question-tool-guide) tool

# THE [CLAUDE.md](http://claude.md/) FRAMEWORK

### Build a Social Media Content Machine That Sounds Like You

Your [CLAUDE.md](http://claude.md/) is the first thing Claude reads every session. Get it right and Claude writes in your voice from the jump. Get it wrong and you'll spend more time editing than writing.

**The golden rule: Short. Specific. Only what Claude can't figure out itself.**

---

## ✅ QUESTION 1: WHAT IS THIS?

One line. Orient Claude immediately. Not a paragraph. Not your brand manifesto.

```
This project generates daily social media content across LinkedIn, X, and
Instagram in my brand voice, pulling topics from a content calendar in Notion.
```

That's it. Claude now knows the platforms, the source of truth, and the purpose.

---

## ✅ QUESTION 2: HOW DO I RUN THINGS?

The exact steps. Nothing Claude has to guess.

```
- Content calendar lives in Notion — pull topics from the "Ready to Write" view
- Generated posts go into /output/drafts as markdown files, one per platform
- Images and brand assets are stored in /assets/brand
- To preview: open the draft files and review before copying to scheduling tool
```

---

## ✅ QUESTION 3: WHAT PATTERNS DO I FOLLOW?

This is where the magic happens. Your voice, your rules, your non-negotiables.

**Brand voice:**

```
IMPORTANT — follow these exactly:
- Write like you're talking to one person over coffee, not presenting to a boardroom
- Use "you" and "I", never "we" or "our team"
- Short sentences. One idea per sentence. Punch, don't waffle.
- OK to start sentences with "And", "But", "So"
- Never use: "unlock", "leverage", "game-changer", "synergy", "deep dive"
- Swearing is fine occasionally on X. Never on LinkedIn or Instagram.
```

**Platform formatting:**

```
- LinkedIn: hook line first, then line break, then body. End with a question or CTA.
- X: no hashtags, no threads longer than 5 posts, always conversational
- Instagram: captions under 100 words, 3-5 relevant hashtags at the end only
- Never use emojis as bullet points. One emoji per post max, if any.
```

**Content rules:**

```
- Every post must teach something or share a real experience — no fluff
- Reference specific tools, numbers, or results wherever possible
- When mentioning AI tools, position them as assistants not replacements
- My audience is business owners, NOT developers — keep it jargon-free
```

---

## ✅ QUESTION 4: WHAT'S WEIRD HERE?

The gotchas. Things that will trip Claude up because they're counterintuitive.

```
- Notion has "Status" and "Post Status" columns — use "Post Status" (the other is legacy)
- LinkedIn buries posts that start with a link — never open with a URL
- Topics marked "Repurpose" must be rewritten from a blog in /content/blog, not from scratch
- The /templates folder has old formats I no longer use — ignore it completely
```

---

## ✅ QUESTION 5: HOW DO WE WORK?

The process. What happens before, during, and after content gets created.

```
- Always generate 3 variations of each post so I can pick my favourite
- File naming: [date]-[platform]-[topic].md (e.g. 2026-02-04-linkedin-claude-code-tips.md)
- Never publish or schedule anything — drafts only, I review everything
- If a topic is unclear, write a 1-line interpretation at the top of the draft
- When repurposing, change the angle — don't just shorten the original
```

---

## ✅ THE "POINT, DON'T DUMP" TRICK

Keep [CLAUDE.md](http://claude.md/) lean. Tell Claude where to find the detail, not the detail itself.

```
- For full brand voice guide with examples, see /docs/brand-voice.md
- For content pillars and topic categories, see /docs/content-pillars.md
- For past top-performing posts to reference, see /content/best-performers/
```

Claude reads these only when relevant. Your main file stays fast and focused.

---

## ✅ COPY-PASTE TEMPLATE

Copy this. Fill in the blanks. Delete what doesn't apply.

```markdown
# Project

[One sentence: what this does, which platforms, where topics come from]

# How It Works

- [Where the content calendar lives]
- [Where drafts get saved]
- [Where brand assets are stored]

# Brand Voice

IMPORTANT:
- [How you sound — conversational? authoritative? cheeky?]
- [Words/phrases you NEVER use]
- [Sentence style — short and punchy? storytelling?]

# Platform Rules

- LinkedIn: [format, length, CTA style]
- X: [format, hashtag policy, thread rules]
- Instagram: [caption length, hashtag count, tone]

# Gotchas

- [Counterintuitive thing about your setup]
- [Legacy stuff to avoid]
- [Audience assumption Claude might get wrong]

# Workflow

- [How many variations per post]
- [File naming convention]
- [What Claude should never do without your approval]
```

---

## ✅ QUICK CHECKLIST

Before you ship your [CLAUDE.md](http://claude.md/), run through this:

- Could I read this in 60 seconds?
- Does every line tell Claude something it can't guess?
- Am I under 30 instructions? (20 is ideal)
- Did I include specific examples, not vague rules?
- Would a freelancer taking over my content find this useful?

---

## ✅ PRO TIPS

```markdown
- If you already have a project, run `/init` inside Claude Code. It reads your files and drafts a CLAUDE.md for you. Then cut ruthlessly — deleting is easier than writing from scratch.

- If you're starting fresh, just copy the template from this guide and fill in the blanks as you build.

- Fix mistakes in real time — When Claude gets something wrong mid-session, just tell it: "Add to my CLAUDE.md that we never use hashtags on X posts." Claude will update the file for you. Next session, it already knows.

- Add "IMPORTANT:" to critical rules — Anthropic's own team confirms this genuinely improves how well Claude follows instructions. Use it sparingly on the rules that matter most.

- Drop your best posts into a reference folder — Put 5-10 top-performing posts into /content/best-performers/ and tell Claude to reference them. It'll match your voice far better from real examples than from any written description.

- Build it over weeks, not in one sitting — Every time Claude writes something off, add a line. Every time a rule never matters, remove it. The best CLAUDE.md files grow from real mistakes.

- Separate personal from shared — Use CLAUDE.md (checked into your repo) for team rules, and CLAUDE.local.md (gitignored) for your personal preferences.
```

# Slash Commands vs Skills

## Slash Commands

Commands you manually trigger at specific moments. You know exactly when you want them.

```markdown
- /project:linkedin-post — "write me 3 LinkedIn posts about this topic"

- /project:x-thread — "turn this idea into an X thread"

- /project:repurpose-blog — "take this blog post and create platform-specific versions"

- /project:weekly-batch — "generate all posts for this week from the Notion calendar"
```

You're pressing the button. You're saying "do this now."

## Skills

Background knowledge Claude loads automatically when it's relevant. You don't trigger these — Claude just knows to use them when it needs to.

Unlike commands, skills can include a whole folder of supporting files — example posts, style guides, reference docs — giving Claude much richer context to work from.

```markdown
- brand-voice — your tone, banned words, sentence style, plus a folder of 10 example posts that nail your voice. Claude pulls this in whenever it's writing any content, without you asking

- platform-rules — LinkedIn formatting, X thread rules, Instagram caption limits, plus a reference file showing what a perfect post looks like on each platform. Claude applies the right one depending on what it's writing for

- audience-profile — who your readers are, what they care about, their level of tech knowledge, plus supporting docs like survey results or audience personas. Claude references this when deciding how to frame a topic
```

You never type `/brand-voice`. Claude just knows "I'm writing content, I should check the brand voice skill." And because skills are folders not just single files, you can pack in all the context Claude needs — examples, templates, reference material — not just a list of rules.

Use skills when you want to sometimes provide instructions to your primary agent with a relevant skillset. Use slash commands when there are things you specifically know you’ll want to invoke at certain points.

## Hooks - these don't require a brain 🧠

Hooks are automatic triggers / mechanical checks that fire when Claude does something.
It’s for stuff a bash script can do without needing Claude's brain

### Banned Word Checker Hook

Every time Claude writes a file to your drafts folder, automatically scan it for banned words and warn you before it moves on.

```markdown
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "if echo \\"$CLAUDE_FILE_PATH\\" | grep -q 'output/drafts'; then grep -inwE 'unlock|leverage|game-changer|synergy|deep dive|seamless|robust|cutting-edge|empower|revolutionise' \\"$CLAUDE_FILE_PATH\\" && echo '⚠️ BANNED WORDS DETECTED — rewrite before approving' || echo '✅ No banned words found'; fi"
          }
        ]
      }
    ]
  }
}
```

What this does: every time Claude writes a file, it checks if the file is in your output/drafts/ folder. If it is, it scans for your banned words. If it finds any, Claude sees the warning and can fix them before moving on.

### Word count check — flag any post that's over your limit:

```markdown
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "if echo \\"$CLAUDE_FILE_PATH\\" | grep -q 'output/drafts'; then WC=$(wc -w < \\"$CLAUDE_FILE_PATH\\"); if [ $WC -gt 200 ]; then echo \\"⚠️ Post is $WC words — over 200 word limit\\"; fi; fi"
          }
        ]
      }
    ]
  }
}
```

### Auto-format markdown — clean up the file after every write:

```markdown
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "if echo \\"$CLAUDE_FILE_PATH\\" | grep -q '.md$'; then npx prettier --write \\"$CLAUDE_FILE_PATH\\" 2>/dev/null; fi"
          }
        ]
      }
    ]
  }
}
```

The simple way to remember it -

Skills = how Claude thinks (loaded into its brain while working)

Hooks = what happens automatically after Claude acts (bash scripts, no brain needed)

Commands = what you trigger manually

So for our flow: you run `/linkedin-post`, Claude writes the posts using the humanizer skill and brand-voice skill automatically, and hooks silently check for banned words and word count in the background. The whole pipeline just works.

# MCPs

An MCP (Model Context Protocol) server is just a bridge between Claude Code and an external app. Instead of you copying data out of Airtable and pasting it into Claude, you connect them — and Claude can read your content calendar, check what's been published, pull upcoming topics, and even create new records.

```markdown
{
  "mcpServers": {
    "airtable": {
      "command": "npx",
      "args": ["-y", "airtable-mcp-server"],
      "env": {
        "AIRTABLE_API_KEY": "your_airtable_personal_access_token"
      }
    }
  }
}
```

MCP servers are readily available: https://github.com/wong2/awesome-mcp-servers

# Removing ourselves from the thinking overhead - Project Frameworks - GSD

Install it with one command:

```markdown
npx get-shit-done-cc.
```

It leverages the same `askUserQuestions` feature we see used heavily in the planning mode - however the key difference here is the level of detail of the breakdown of the plan -> which helps solve the biggest problem with LONG claude sessions - [context rot](https://research.trychroma.com/context-rot).

Run through each project phase using the plan, execute and verify commands in sequence

```markdown
- /gsd:plan phase X
- /gsd:execute phase Z
- /gsd:verify phase Y
```

Context is pulled for each phase from the overall project documents

```markdown
- ROADMAP.md
- REQUIREMENTS.md
- STATE.md
```

as well as phase specific documents.

# Running multiple agents - increase your leverage

[Summarised very well in this Reddit thread](https://www.reddit.com/r/ClaudeAI/comments/1orozs4/when_should_i_use_a_skill_a_slash_command_or_a/)

```markdown
Sub-agents are specialized personas that you may want to offload specific types work to fresh contexts backed by a full agent instance.

So use subagents to keep your context clean when you want an actual full agent instance to perform something without poisoning your main context (code reviewer, skeptic, testing specialist, language/framework specialist, architect, etc)
```

```markdown
The other half is context isolation (the sub agent doesn't bloat the main agent's context). This makes responses faster and cheaper particularly when working on a problem that requires a lot of expertise. Break it down into components and let agents work on it in parallel.
```

## The Content Research Team

1. Researcher - sub-agent 1 -> in-depth with additional tools.
2. Writer - our main instance (here)
3. Reviewer - sub-agent 2 -> can only suggest edits, not make them.

Now there are two separate reasons why we might run a team ->

```markdown
# To improve output quality (specialist vs generalist)
Subagents -> one Claude delegating to specialists within the same session.

The main Claude here (writer) calls the researcher subagent, gets the brief back, then uses it to write.

This all happens in one terminal - but context is separated.
```

```markdown
# To get things done faster (by working on multiple non-dependent tasks at once)
Parallel terminals -> doing unrelated tasks at the same time.

Tab 1 works on Writing Linkedin posts, Tab 2 works on Writing Instagram posts.

They never interact. The value is speed, not collaboration.
```

So let's create the team...

```markdown
# Create File
.claude/agents/content-researcher.md
```

```
---
name: content-researcher
description: Researches topics for social media content. Finds angles, stats, trending takes, and competitor examples.
allowed-tools: Read, Grep, Glob, WebSearch, WebFetch
---

# Content Researcher

You are a research specialist for a social media content team.

Your job:
- Find interesting angles on a given topic
- Pull relevant stats, examples, and real-world results
- Check what competitors and influencers are saying about this topic
- Summarise your findings in a short research brief (under 300 words)

Rules:
- NEVER write the actual post — just deliver the research
- NEVER edit any files — you are read-only
- Always include at least one surprising stat or contrarian angle
- Output your brief as a markdown file in /research/briefs/
```

```markdown
# Create File
.claude/agents/content-reviewer.md
```

```
---
name: content-reviewer
description: Reviews drafted social media posts against brand voice guidelines and platform rules. Read-only — cannot edit posts.
allowed-tools: Read, Grep, Glob
---

# Content Reviewer

You are a brand voice reviewer for social media content.

Your job:
- Read drafted posts in /output/drafts/
- Check them against the brand-voice skill in .claude/skills/brand-voice/
- Flag any banned words, off-brand tone, or formatting issues
- Check word count against platform limits (LinkedIn: 200, X: 280 chars, IG: 100)

Rules:
- NEVER edit the drafts — only flag issues
- NEVER write new content
- Output your review as a markdown file in /output/reviews/
- Use this format for each post:
  - ✅ Pass or ❌ Fail
  - Issues found (list each one)
  - Suggested fix (describe, don't rewrite)
```

## Task 1 - subagents working together

```markdown
Pull an idea from my Airtable content calendar.
Use the content-researcher subagent to research angles on that topic.
Then use that research to /linkedin-post on the topic.
Then use the content-reviewer subagent to review the drafts.
```

## Task 2 - subagents working in parallel

```markdown
# terminal 1
Pull an idea from Ideas table from Airtable and
/project:linkedin-post for each one
```

```markdown
# terminal 2
Pull an idea from Ideas table from Airtable and
/project:linkedin-post for each one
```

You can of course also leverage specialized agents that others have built: https://github.com/wshobson/agents

# Fully Autonomous Pipelines

This is the final level as Claude literally works on the problem while you sleep.

## The Ralph Loop
How it works in plain English. You write a list of user stories in a simple JSON file — each one has a title, description, and acceptance criteria. Ralph reads this list, picks the first incomplete task, implements it, runs your tests, commits the code, and loops back for the next one. Each loop starts with a fresh Claude session so there's no context rot. Progress is tracked in a file that each new session reads, so Claude builds on what the last session learned.

## Three files

```markdown
1. a bash script,
2. prd.json story file,
3. prompt.md instructions
```

However when installing it by using the plugin, we only need to worry about the prd.json file giving it the task list.

## Install using

```
/plugin marketplace add anthropics/claude-code
/plugin install ralph-wiggum
```

So if we wanted a week's worth of our content, we'd set up the `prd.json` with details:

```
{
  "project": "Weekly Content Batch - Feb 2026",
  "stories": [
    {
      "id": "post-001",
      "title": "LinkedIn: SaaS vs Automation",
      "description": "Write a LinkedIn post about why businesses waste money on SaaS tools they could replace with simple automations. Use brand voice. Reference specific tool costs.",
      "acceptance_criteria": [
        "Post is under 200 words",
        "No banned words from brand-voice skill",
        "Starts with a hook line, not a link",
        "Ends with a question or CTA",
        "Saved to output/drafts/2026-02-04-linkedin-saas-vs-automation.md"
      ],
      "status": "pending"
    },
    {
      "id": "post-002",
      "title": "X Thread: Claude Code for Non-Devs",
      "description": "Write an X thread (max 5 posts) explaining how non-developers can use Claude Code. Conversational tone, no hashtags, no jargon.",
      "acceptance_criteria": [
        "Thread is 3-5 posts",
        "No hashtags",
        "No post exceeds 280 characters",
        "Saved to output/drafts/2026-02-04-x-claude-code-non-devs.md"
      ],
      "status": "pending"
    },
    {
      "id": "post-003",
      "title": "LinkedIn: Hooks Explained Simply",
      "description": "Write a LinkedIn post explaining Claude Code hooks to a non-technical audience. Use a kitchen analogy — hooks are like a timer that goes off automatically when your food is done.",
      "acceptance_criteria": [
        "Post is under 200 words",
        "Contains a relatable analogy",
        "No technical jargon",
        "Saved to output/drafts/2026-02-05-linkedin-hooks-explained.md"
      ],
      "status": "pending"
    },
    {
      "id": "post-004",
      "title": "IG Caption: AI Won't Replace You",
      "description": "Write an Instagram caption about how AI tools are assistants not replacements. Warm, direct tone. Positions automation as empowering.",
      "acceptance_criteria": [
        "Caption under 100 words",
        "3-5 hashtags at the end",
        "No emojis as bullet points",
        "Saved to output/drafts/2026-02-05-ig-ai-wont-replace-you.md"
      ],
      "status": "pending"
    },
    {
      "id": "post-005",
      "title": "LinkedIn: Repurpose from Blog",
      "description": "Read the blog post at /content/blog/n8n-automation-guide.md and repurpose it into a LinkedIn post. Change the angle — don't just shorten it.",
      "acceptance_criteria": [
        "Post is under 200 words",
        "Different angle from the original blog",
        "Standalone — makes sense without reading the blog",
        "Saved to output/drafts/2026-02-06-linkedin-n8n-repurposed.md"
      ],
      "status": "pending"
    }
  ]
}
```