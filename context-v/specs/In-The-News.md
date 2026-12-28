---
title: "In The News: Automated Content About a Firm's Portfolio Companies"
lede: "Lasso watches the companies a firm has backed. The firm's site turns what it finds into news lists, company timelines and short posts."
date_created: 2025-11-15
date_modified: 2026-12-28
status: Draft
category: Specifications
tags: [Media-Coverage, Articles, Portfolio, Press, Content-Automation, Lasso]
authors:
  - Michael Staton
augmented_with:
  - "Claude Code on Claude Opus 5.6"
site_uuid: 485d7251-d59c-40f0-98bf-370834fdbd69
hex_code: 9816tz
date_authored_initial_draft: 2025-11-15
date_authored_current_draft: 2026-12-28
publish: false
type: Specs
---

# In The News: Automated Content About a Firm's Portfolio Companies

## Why Care?

A venture firm's site features its portfolio companies, and most of those pages stop changing the day they are written. Meanwhile the companies raise rounds, ship products, sign partners and get written about. Visitors see none of it unless someone at the firm notices and updates the site by hand.

The original idea was an agent that crawls, scans and searches for media hits, and also monitors each company's official posts across RSS and social media. [[Lasso-Self-Generating-Content-Farm-for-Content-Marketing|Lasso]] is now introducing that monitoring. This spec covers the other half: how an Astro Knots site develops content from it, about the companies it features.

## Who does what

| Step | Owner |
|---|---|
| Watch feeds, search and social for each company | Lasso |
| Filter junk, follow a story back to its original source, remove duplicates | Lasso |
| Draft posts that cite only saved sources | Lasso |
| Say which companies to watch | The site |
| Approve what goes public | A person at the firm |
| Show the news on list, company and home pages | The site |

A site never runs its own crawler. If a site needs a source Lasso doesn't watch, that is a change to Lasso.

## The portfolio is the watch list

Firm sites already keep their companies in a content collection or a JSON file, with a name, a website and a short description. That file is the list Lasso should watch, so that adding a company to the site also starts the monitoring. Nobody keeps a second list.

Each site's file has a different shape, so each site supplies a small export with the same fields:

| Field | Needed | Use |
|---|---|---|
| `slug` | Yes | Connects a news item to the company's page |
| `name` | Yes | Search |
| `website` | Yes | Tells apart companies with the same name, and is where feed discovery starts |
| `aliases` | No | Former names and product names |
| `feeds` | No | Blog or newsroom feeds, when discovery misses them |
| `social` | No | The company's official accounts |
| `watch` | No | `false` stops monitoring, for an exited or closed company |

In Lasso's terms this is one cluster per firm, watched by its **Entity** watcher. Lasso's spec describes that kind of watcher. Only the Announcement watcher is built as of December 2026.

## What the site makes from it

Four outputs, from the cheapest to the most work. The first version has only the first two:

1. **News item.** A headline, outlet, date and link to someone else's article, or to an official post. No writing beyond an optional one-sentence note.
2. **Company timeline.** The same items, on that company's page, in date order.
3. **Short post.** A few paragraphs on something that matters, such as a funding round or a launch, with what it means and citations. It is the firm's own writing.
4. **Portfolio roundup.** A monthly or quarterly post built from the approved items, ready to edit into a newsletter.

A news item is a file in the site's own repository:

```yaml
company: example-co          # the slug above
kind: funding                # funding, product, partnership, team, research, press, other
source_type: press           # press, or official (the company's own post)
title: "The article's own headline"
outlet: "Forbes"
url: "https://..."
date: 2026-12-01             # when it was published, not when it was found
note: ""                     # optional, one sentence in the firm's words
source_id: ""                # the hex code of the source Lasso saved
visibility: public           # public, or gated
```

`source_type` keeps independent coverage apart from a company's own announcements, so a page can label them honestly.

## Pages and components

- **`/portfolio/news`**: every public item, newest first, filtered by company and kind.
- **Company page**: that company's items as a timeline. The section is absent when there are none.
- **Home page row**: a few recent items, optional.
- **Feed**: an RSS feed of the public items.

Components carried over from the first draft:

- `layouts/articles/ArticlesList.astro`
- `ArticleDisplayRow--Wide.astro` for the news page
- `ArticleDisplayRow--Narrow.astro` for company pages and the home row

The first draft also had a closable sidebar beside the portfolio grid (`ArticlesList--Sidebar.astro`). It is left out of the first version, because the company timeline does the same job and works on a phone.

## Rules

1. **Nothing goes public without a person's yes.** This is Lasso's rule and it holds here.
2. **Bad news never goes out by default.** Lawsuits, layoffs and down rounds go to the reviewer marked as such. The firm decides what to do with them, and the site doesn't show them unless someone approves it.
3. **Public sources only.** Nothing from memos, data rooms or investor updates feeds a public item or post.
4. **Link, don't copy.** Show the headline, outlet and date. Don't republish an article's text or images.
5. **The right company.** An item whose company can't be confirmed goes to the reviewer, never to the page. Many startups share a name.
6. **Quiet is fine.** A company with no news shows no section.

## Decided

- **2026-12-28: `humain-web` goes first.** It already has a page per portfolio company for the timeline to sit on.
- **2026-12-28: The first version is news items and company timelines.** Short posts and the roundup come later.

## Phases

1. **Show it.** The collection, the news page and the company timeline on `humain-web`, filled with a handful of items added by hand. This tests the pages before any automation.
2. **Connect it.** The site exports its watch list, Lasso's Entity watcher runs against it, and candidate items arrive for review.
3. **Write from it.** Lasso drafts short posts for the items that matter most.
4. **Repeat it.** The roundup, then a second site to prove the pattern carries over.

## Done when

- [ ] Adding a company to the portfolio file starts its monitoring, with no other step
- [ ] A real story about a company reaches the reviewer within a day or two of publication
- [ ] Approving an item puts it on the news page and the company's page
- [ ] Every item links to the original source and carries its publication date
- [ ] A story covered by five outlets shows once
- [ ] An item about a different company with the same name never reaches a page

## Open questions

- Who approves: someone at the firm, or us on their behalf?
- Where does approval happen: a page, a pull request or a message? Lasso's spec has the same question open.
- How far back should the first run look?

## Related

- [[Lasso-Self-Generating-Content-Farm-for-Content-Marketing]]: the monitoring, filtering and drafting this depends on
- [[Dynamic-Portfolio-Page-Specification-and-Implementation-Plan]]: the portfolio and company pages the news attaches to
- [[Maintain-Privacy-Gates-in-Three-Modes]]: how a `gated` item stays private
- Example of the kind of item this shows: [Forbes: How AI Is Ushering In A New Nuclear Age](https://www.forbes.com/sites/christopherhelman/2025/11/21/how-ai-is-ushering-in-a-new-nuclear-age/)
