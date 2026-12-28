# AI visibility check

A free skill for Claude Code. It checks whether ChatGPT, Claude and Perplexity can reach and read a website, then tells you what to fix first.

It's one text file. It has no scripts, it doesn't change anything and it doesn't send anything to us.

## Install

```bash
npx skills add seppez89/ai-visibility-check
```

Or copy the `skills/ai-visibility-check` folder into `~/.claude/skills/`.

Then ask Claude:

> Run the AI visibility check on example.com.au

## What you get

- One sentence that says whether AI tools can read the site.
- Up to five fixes, most important first, with where each problem was seen.
- All 15 checks marked Pass, Fix or Couldn't check.

It can't promise a ranking or a mention in ChatGPT. Nobody can.

## Free tools that go with it

No sign-up, and they run in your browser.

- [robots.txt builder for AI crawlers](https://www.essetech.com.au/kits/free/robots-txt-for-ai-crawlers/)
- [llms.txt generator](https://www.essetech.com.au/kits/free/llms-txt-generator/)
- [The same checklist, to do by hand](https://www.essetech.com.au/kits/free/aeo-audit-checklist/)
- [Claude Code SEO skills compared, free and paid](https://www.essetech.com.au/kits/free/claude-code-seo-skills/)

## The paid version

Our [SEO and AEO kit](https://www.essetech.com.au/kits/claude-seo-aeo-skills-pack/) adds three more skills and working checkers that test twelve crawlers, every sitemap page and your structured data. This free skill works fine without it.

Made by [Essetech](https://www.essetech.com.au) in Adelaide. MIT licence.
