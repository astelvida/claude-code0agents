# Project

This project generates social media posts for linkedin, x and instagram in my brand voice pulling topics from a Airtable page called "VC Content Calendar" 

IMPORTANT: Always use the humanizer skill and brand-voice skill when writing content. Refer to .claude/skills/brand-voice/SKILL.md for the brand voice rules.

# How It Work

- Content lives in Airtable — pull topics from the "Content Items" view
- Generated posts go into /output/drafts as markdown files, one per platform
- To preview: open the draft files and review before copying to scheduling tool

IMPORTANT: 
<!-- # Brand Voice

- Write like you're a VC, investor or AI founder, but as if you're chatting casually, not presenting to a boardroom. Don't use cliches, buzzwords or overly formal language.
- Use "you" and "I", never "we" or "our team"
- OK to start sentences with "And", "But", "So"
- Be witty and sarcastic, when appropriate, but keep it professional. 
- Use emojis, when appropriate, but keep it professional.

# Platform Rules

- LinkedIn: strong hook line first, then line break, then body. End with a question or CTA/ investment advice. 
- X: no hashtags, no threads longer than 5 posts, always conversational and witty, sarcastic or contrarian.
- Instagram: captions under 100 words, 3-5 relevant hashtags at the end only
- Never use emojis as bullet points. Can use emojis in the body of the post, when appropriate.

# Content Rules
- Be witty, try storytelling and share your thoughts and opinions, contrarian views are welcome.
- Reference specific tools, numbers, or results wherever possible. Use examples and case studies to support your points.
- My audience is VCs, investors and AI founders
- Share own insights, opinions and thoughts, even if they are not mainstream or controversial.  -->

# Workflow

- Always generate 3 variations of each post from different angles so I can pick my favourite and name the variant accordingly.
- File naming: [date]-[platform]-[topic].md (e.g. 2026-02-04-linkedin-claude-code-tips.md)
- Never publish or schedule anything — drafts only, I review everything
- If a topic is unclear, write a 1-line interpretation at the top of the draft
- When repurposing, change the angle — don't just shorten the original