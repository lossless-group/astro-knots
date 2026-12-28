---
title: "Maintain a Rigorous Test Suite: Tests Come First"
lede: "Agents write the test before the code, and no site goes live until a real browser has opened it. We went a long time without either."
date_authored_initial_draft: 2025-10-14
date_authored_current_draft: 2026-12-28
date_authored_final_draft: null
date_first_published: null
date_last_updated: 2026-12-28
at_semantic_version: 0.1.0.0
publish: false
status: Draft
augmented_with:
  - "Claude Sonnet 4 on Claude Code"
  - "Claude Code on Claude Opus 5.6"
category: Marketing-Site
date_created: 2025-10-14
date_modified: 2026-12-28
authors:
  - Michael Staton
image_prompt: "A busy intersection has convertibles coming from all sides, many in the wrong lanes. Each convertible has their backseat filled with software code, stacked on top of each other, often flying off the back of the car. There is a traffic policeman in the middle of the insersection, trying to direct traffic to assure there is not a wreck."
slug: maintain-a-rigorous-test-suite
tags: [Acceptance-Testing, Test-Driven-Development]
site_uuid: 3082223b-3908-4c3c-a7ca-5895341e1f44
hex_code: flt6ot
type: Specs
---

# Maintain a Rigorous Test Suite: Tests Come First

## Why Care?

For a long time we built Astro Knots sites with no tests. Agents write code quickly, and they are just as quick to say it works. In 2025 a marketing site went to production with sections that never appeared on the page. The build had passed.

This spec makes two changes:

1. **Tests come first.** An agent writes a failing test that describes the result, then writes the code that makes it pass.
2. **Every site has a minimum check.** Before a site goes live, a real browser opens the built version and confirms that it works.

## Where we are

Counted in December 2026, across the sites in `sites/`:

| What | Where |
|---|---|
| A full suite, unit and browser | `twf-next`: 37 unit test files and 35 browser test files |
| Browser checks on every push | `edviro-blog`: `scripts/check-browser.mjs` and `scripts/check-seo.mjs`, run by `.github/workflows/check.yml` |
| A few test files, run by hand | `cathode-site`, `client-portals-site`, `humain-web`, `hypernova-site`, `lossless-toolkit-site`, `thrifty-energy`, `twf_site` |
| No tests | The rest |

`edviro-blog` is the model for the minimum check, and `twf-next` is the model for a full suite.

## Tests come first

For anything with a right answer, the order is fixed:

1. **Turn the request into acceptance criteria.** Each one is a sentence someone could check by looking.
2. **Write a test for each criterion, and run it.** It has to fail, for the expected reason. A test that passes before the code exists proves nothing.
3. **Write the code** until the tests pass.
4. **Clean up**, with the tests still passing.
5. **Run everything** before pushing.

**Bugs work the same way.** Reproduce the bug in a failing test, then fix it. The test stays, so the bug can't quietly return.

### What gets a test first

| Work | Test first? |
|---|---|
| Logic: loaders, parsers, resolvers, sorting, filtering, date handling | Yes |
| Access: passcode gates, sign-in, anything private | Yes, including that the wrong person is refused |
| Forms and API routes | Yes, including bad input |
| Interactive components: menus, mode switchers, tabs, players | Yes, for the behavior |
| Any bug | Yes |
| A new design or a creative page | No. Spike it first, see below |
| Copy, images and content entries | No. The minimum check covers them |

### Spikes

We design new pages freely and bring them back into components once they're approved. Writing tests for a page that may be thrown away is wasted work, so a spike is exempt while it carries its `@spike` marker. When it's approved, tests that lock its behavior are the **first** step of the refactor, before any markup moves. The `spike-then-refactor-into-components` skill already describes that step.

### Rules for agents

- Show the failing run before the passing one.
- Never weaken, skip or delete a test to get a pass. If a test is wrong, say so and explain why before changing it.
- Test what a visitor sees or what a function returns, not how the code is arranged.
- Report the real result. "Tests pass" means they were run, and the output was read.

## The minimum check

Every site in scope passes this on its **built** output, at a phone width (390px) and a desktop width (1280px):

- [ ] The site builds, and `astro check` reports no errors
- [ ] Every page answers, and has exactly one main heading
- [ ] Every section on the home page is visible after scrolling to it, not just present in the HTML
- [ ] No errors in the browser console
- [ ] Every internal link leads to a page that exists
- [ ] Every image loads
- [ ] Nothing scrolls sideways
- [ ] No raw markdown such as `[[wikilinks]]` shows on a page
- [ ] It passes in each mode the site supports: light, dark and vibrant
- [ ] Gated pages refuse a visitor who has no access

Sections that never appeared are what started this spec, so the third item is the one never to drop. Content that fades in on scroll must also show for someone who prefers reduced motion.

## Tools

- **Playwright** for anything in a browser. It tests the built site and covers Safari's engine. The first draft compared six alternatives and came to the same answer.
- **Vitest** for logic and for rendering components. A site already using Node's built-in test runner can keep it.
- **One command:** `pnpm test` runs everything, on every site. `pnpm check:site` runs the minimum check alone.

The minimum check should be written once, with a small settings file per site (pages, sections, modes, gated paths), and copied in from `packages/` the way other shared patterns are.

## When a check fails

Proposed: **a failed check stops the site from going live.**

A failed GitHub workflow doesn't stop a host such as Vercel from deploying the same commit by default, and most of our work is pushed directly, without a pull request. So there are two places to enforce it:

1. **Before pushing.** The agent runs `pnpm test` and doesn't push a failure to a branch that deploys.
2. **Before the site changes.** The host waits for the check, or the check runs as part of the deploy. How to do this for each host is part of phase 1.

## Phases

1. **Build the shared check** from the `edviro-blog` scripts, try it on one active site, and prove that a failure really blocks a deploy.
2. **Teach the agents.** Put the test-first rule in the `astro-knots` skill and in `AGENTS.md`, so every session starts with it.
3. **New sites start with it.** Add the check to [[New-Site-Quickstart-Guide]].
4. **Active sites adopt it**, each one the next time it's worked on. Dormant sites wait until someone returns to them.

## Done when

- [ ] A section that is in the HTML but invisible fails the check
- [ ] A failing check has been shown to block a real deploy
- [ ] A new site has the check on its first day
- [ ] A bug fix arrives with the test that reproduces it
- [ ] An agent given a feature writes the failing test first, without being asked

## Open questions

- Which active site tries the shared check first?
- Should the check also fail on accessibility problems, or only report them to begin with?

## Related

- [[Continuous-Integration-for-Astro-Knots-Sites]]: how to set up automated checks. Where it says most sites don't need tests, this spec is the newer decision.
- [[Using-Test-Coverage-to-Constrain-AI]]: the earlier thinking on tests as guardrails for agents
- [[Maintain-Privacy-Gates-in-Three-Modes]]: what the access tests have to prove
