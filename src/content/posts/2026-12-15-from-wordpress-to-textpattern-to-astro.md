---
title: "From WordPress to Textpattern to Astro (and llms.txt)"
date: "2026-12-15"
slug: "from-wordpress-to-textpattern-to-astro"
year: "2026"
month: "12"
day: "15"
categories:
  - "web"
  - "technology"
excerpt: "How a forced exit from WordPress led through Textpattern, a 55-minute Laravel experiment, and finally to Astro on GitHub Pages—complete with llms.txt for AI readers."
---

In November 2024, I wrote [Goodbye WordPress!](/2024/11/24/goodbye-wordpress/) after watching the Automattic and WP Engine licensing fallout play out in public. After more than a decade on WordPress, the platform no longer felt like neutral ground.

Two years later, *The Big Fat Geek* is running on **Astro**, hosted statically on GitHub Pages, with zero databases, zero PHP runtime, and a dedicated `llms.txt` entry point for AI agents. Getting here took two detours that taught me what I actually want out of a personal publishing stack.

## Detour 1: Textpattern and the Textile Tax

My first stop after WordPress was **Textpattern**. It is lean, well-maintained, and backed by a small community that genuinely cares about the craft of publishing.

In practice, two things wore me down:

1. **Textile friction.** Every note I take, every architecture doc at work, and every prompt I write lives in Markdown. Switching mental gears to Textile—a different syntax for links, headings, and lists—felt like unnecessary drag every time I wanted to publish a quick thought.
2. **Server and database maintenance.** Even a lightweight PHP CMS still means a server to patch, a database to back up, and PHP versions to keep an eye on. For a blog that has been running since 2008, I wanted less operational surface area, not a smaller version of the same chore.

## Detour 2: The 55-Minute Laravel Experiment

In January 2026, I tested Google’s Antigravity by building a barebones Laravel blog from scratch in under an hour, which I documented in [Antigravity and the One-Hour Laravel Blog](/2026/01/25/antigravity-and-the-one-hour-laravel-blog/).

As an experiment in AI-assisted scaffolding, it worked brilliantly. As a long-term home for my own writing, it had the exact same flaw as WordPress and Textpattern: it still required a running server and a database. Building a custom admin panel is fun for an afternoon; maintaining one for the next five years is not.

<div class="callout">

**The realization:** For a personal blog, a database is mostly a liability. My posts do not need relational queries at request time—they need version control, portability, and zero runtime maintenance.

</div>

## Landing on Astro and GitHub Pages

Moving to **Astro** turned the entire site into a static repository:

- **Markdown as the source of truth.** Every post lives in `src/content/posts/` with a strict Zod schema in `src/content.config.ts`. No WYSIWYG quirks, no Textile translation, no database exports.
- **Git as the CMS.** Editing a post is a `git commit`. Branching, reviewing drafts (`draft: true`), and rolling back mistakes work the exact same way as the rest of my engineering workflow.
- **Zero server maintenance.** `astro build` compiles the site—including `@astrojs/rss` and `@astrojs/sitemap`—into plain HTML and CSS served directly from GitHub Pages behind `kidakaka.com`.

## Designing for a New Kind of Reader: `llms.txt`

Once the site was plain Markdown and static HTML, a second shift became obvious: **humans are no longer the only ones reading technical blogs.**

Developers routinely ask Claude, ChatGPT, Gemini, or Perplexity to look up an architecture pattern, summarize a post, or pull context into a coding session. Fighting that with paywalls or aggressive bot blocks makes little sense for a public technical journal.

So instead of blocking crawlers, I went the other direction:

- **`robots.txt`** explicitly allows major AI crawlers (`GPTBot`, `ChatGPT-User`, `ClaudeBot`, `Google-Extended`, `PerplexityBot`).
- **`/llms.txt`** provides a clean, curated Markdown index of the site’s core themes, featured essays, and category archives so an agent can orient itself in a single fetch without scraping navigation chrome.
- **`/llms-full.txt`** exposes deeper context for agents that want the full picture.

It mirrors the exact pattern I have been advocating for in [The Git-Backed Brain](/2026/05/31/the-git-backed-brain/) and [Memory-as-Code](/2026/11/20/memory-as-code-why-we-open-sourced-manthan-mcp/): **if you want AI systems to reason accurately about your work, give them clean, deterministic Markdown—not noisy HTML soup.**

## What Owning the Stack Feels Like

Between 2008 and 2026, this blog has survived multiple CMS eras, theme rewrites, and hosting migrations. Moving to Astro is the first time the publishing pipeline feels invisible. There is no plugin update waiting for me on a Sunday morning, no database to nurse, and no markup translation between my notes and the published page.

Just a repo, Markdown files, and a build step.
