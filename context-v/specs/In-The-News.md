---
title: "In The News"
lede: "Specification for a media coverage section with article display components, sidebar layout, and links to relevant press coverage of portfolio companies."
date_created: 2025-11-15
date_modified: 2026-12-28
status: Superseded
superseded_by: "[[Lasso-Self-Generating-Content-Farm-for-Content-Marketing]]"
status_note: "The work moved to Lasso, in ai-labs/lasso-agents. The page layouts below were never built."
category: Specifications
tags: [Media-Coverage, Articles, Portfolio, Press, Layout]
authors:
  - Michael Staton
site_uuid: 485d7251-d59c-40f0-98bf-370834fdbd69
hex_code: 9816tz
date_authored_initial_draft: 2025-11-15
date_authored_current_draft: 2025-11-15
publish: false
type: Specs
---

> [!note] Moved to Lasso on 2026-12-28
> The idea behind this page was an agent that crawls, scans and searches for media hits, and also monitors official posts across RSS and social media channels. That work now belongs to Lasso. Its spec has an Entity watcher that follows named companies, such as a firm's portfolio, through RSS, search and social. What Lasso's spec does not describe is a page on a firm's site that shows the results, which is what the layouts below were for.

Closable sidebar, expandable to full page.  


### Pages
Include a column on the left side of the portfolio/index.astro
Dedicated page at portfolio/media-coverage.astro

### Layouts
- Layout at layouts/articles/ArticlesList.astro
- Layout at layouts/articles/ArticlesList--Sidebar.astro

### Components
- ArticleDisplayRow--Wide.astro
- ArticleDisplayRow--Narrow.astro




[Forbes: How AI Is Ushering In A New Nuclear Age](https://www.forbes.com/sites/christopherhelman/2025/11/21/how-ai-is-ushering-in-a-new-nuclear-age/)