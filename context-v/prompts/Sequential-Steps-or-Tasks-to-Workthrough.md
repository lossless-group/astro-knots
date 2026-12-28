---
title: "Sequential Steps or Tasks to Workthrough"
lede: "You can prompt your AI Assistant via chat, but it's hard to manage a complex series of tasks that way. Even harder to retrace your steps or share your work.  Thus, this recurring prompt."
date_authored_initial_draft: 2026-04-25
date_authored_current_draft: 2026-04-25
date_authored_final_draft:
date_first_published: 2026-04-26
date_last_updated: 2026-12-28
at_semantic_version: 0.1.0.0
augmented_with:
  - Claude Code (Claude Opus 4.6)
category: Recurring-Prompts
date_created: 2026-04-25
date_modified: 2026-12-28
status: Shipped
tags: [Astro-Knots, Sequential-Steps, Workflow-Management, Prompt-Engineering, Context-Vigilance]
authors:
  - Michael Staton
image_prompt: "An airplane engineer at the airport walking up to a sophisticated looking plane. He is doing a safety check, examining the aircraft systems. He is carrying an obscenely large clipboard with a really long checklist."
site_uuid: 2bdb7585-8a75-4611-81aa-1e12439f8c9a
hex_code: qijllf
publish: false
type: Prompts
---

# Today's sequence:

Three steps, please digest them as a product manager role.  

Then, switch to lead developer and work through it on YOLO mode. 

## 1. Create the dojo index page.
prompt_file: `/Users/mpstaton/code/lossless-monorepo/astro-knots/context-v/sitemap/dojo_index.md`

## 2. Create the "Venture Workflows: Areas of Venture" Section for the bottom of the dojo index page.
prompt_file: `/Users/mpstaton/code/lossless-monorepo/astro-knots/context-v/sitemap/layouts/sections/Section__Areas-of-Venture.md`

## 3. Discuss how best to go about porting the content from the background content file onto the FullStack site. 
prompt_file: `/Users/mpstaton/code/lossless-monorepo/astro-knots/context-v/prompts/Discuss-how-to-Publish-Long-Form-like-eBook.md`

> [!NOTE]
> Please use realtime web search IN ADDITION to your existing model knowledge base.  You're very smart and knowledgeable, but sometimes act overconfident and miss what a simple search would reveal. Combine them.

> [!NOTE]
> Put your discussion DIRECTLY into the file underneath my setup content. I will read through and discuss point by point.  

# Results

YOLO Mode on Claude Code (Claude Opus 4.7) followed the instructions without error.  Beautiful UI.  Excellent work.

# Quick Improvements

I want to control the "tags" you made for each card in the "Areas of Venture" grid.  You did pull that from the sub-sections, but those should be for the actual content pages.  Those tags should be "marketing" compelling, reasons to click, and also SEO (and now GEO)

I suspect each section should be its own Markdown file, and the display info in the card should be in the YAML.  

That way, they can render as articles and we can sequence them as the E-Book





