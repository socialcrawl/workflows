<div align="center">
  <img src="https://www.socialcrawl.dev/images/logo.png" alt="SocialCrawl" height="80">

  <h1>SocialCrawl Workflows</h1>

  <p><b>Social media research skills for your coding agent.</b><br>
  Ask what went viral, what people say about a brand, or how a competitor grows. Get back a finished report and every row of data behind it.</p>

  <p>
    <a href="https://www.npmjs.com/package/socialcrawl"><img src="https://img.shields.io/npm/v/socialcrawl?label=socialcrawl&color=ffd600&labelColor=000000" alt="npm version"></a>
    <a href="https://github.com/socialcrawl/workflows/actions/workflows/check.yml"><img src="https://github.com/socialcrawl/workflows/actions/workflows/check.yml/badge.svg" alt="check"></a>
    <a href="LICENSE"><img src="https://img.shields.io/github/license/socialcrawl/workflows?color=000000" alt="MIT licence"></a>
  </p>

  <p>
    <a href="#get-started">Get started</a> ·
    <a href="#skills">Skills</a> ·
    <a href="#example-runs">Example runs</a> ·
    <a href="https://www.socialcrawl.dev/docs">Docs</a> ·
    <a href="https://github.com/socialcrawl/cli">CLI</a>
  </p>

  <img src="assets/hero.png" width="860" alt="An agent is asked what went viral about AI coding tools this week. In front, the social-viral report it wrote: 104 posts read, 11 that broke out at 3 times or more their author's usual reach, on 5 of 6 platforms, for 61 credits. Behind it, a competitor-research report and a social-teardown report.">
</div>

## Get started

```bash
npx -y socialcrawl@latest init
```

This signs you in, with 100 free credits and no card, then installs all 14 skills into every agent it finds on your machine: Claude Code, Cursor, Codex, Gemini CLI and GitHub Copilot. Restart your agent, then ask it something:

```text
what went viral about AI coding tools this week?
```

The agent picks the matching skill, runs it and answers from the report. You can also name a skill: `/socialcrawl-viral AI coding tools`.

<details>
<summary><b>Other ways to install</b></summary>

| You want | Run |
| --- | --- |
| The skills only, choosing agents in a picker | `npx skills add socialcrawl/workflows` |
| Every skill in every agent, no questions (scripts, CI, agents) | `npx skills add socialcrawl/workflows --skill '*' --agent '*' -g -y` |
| One skill | `npx skills add socialcrawl/workflows --skill socialcrawl-viral` |
| This project only, not your whole machine | `npx -y socialcrawl@latest init --project` |
| The Claude Code plugin | `/plugin install socialcrawl-workflows --marketplace socialcrawl/workflows`<br>Before Claude Code 2.1.275: `/plugin marketplace add socialcrawl/workflows`, then `/plugin install socialcrawl-workflows@socialcrawl-workflows` |
| The newest versions | `npx skills update` |

Installed without `init`, a skill signs you in on its first run. It asks for your email and sends a link and a 6-digit code. It never asks you to paste a key into the chat.

</details>

## Skills

Every skill measures a post against its own author's earlier posts. A post "breaks out" when it reaches at least 3 times that author's usual reach, so a small creator's hit counts as much as a big brand's.

Each skill's full name is `socialcrawl-<name>`, so you call viral with `/socialcrawl-viral`. If you're not sure which one fits, ask [`/socialcrawl-workflows`](skills/socialcrawl-workflows/) in plain words and it picks one for you.

**Research a topic**

| Skill | Try asking | You get |
| --- | --- | --- |
| [**viral**](skills/socialcrawl-viral/) | what went viral about AI coding tools this week? | The posts that broke out on X, TikTok, Instagram, YouTube, Reddit and LinkedIn |
| [**pulse**](skills/socialcrawl-pulse/) | what are people saying about Notion this week? | This week against last week: volume, sentiment, questions, complaints, people switching |
| [**tiktok-marketing**](skills/socialcrawl-tiktok-marketing/) | what's working on TikTok for meal prep? | Break-out videos with their hooks, sounds, lengths and hashtags |
| [**instagram-marketing**](skills/socialcrawl-instagram-marketing/) | which reels went viral about home workouts? | Break-out reels with their hooks, music and lengths |
| [**youtube-marketing**](skills/socialcrawl-youtube-marketing/) | what titles work on YouTube for home espresso? | Break-out videos and Shorts, with their titles, lengths and opening lines |
| [**linkedin-marketing**](skills/socialcrawl-linkedin-marketing/) | who posts most about vector databases on LinkedIn? | The posts that land, and the people and companies who post most about it |
| [**x-marketing**](skills/socialcrawl-x-marketing/) | which tweets went viral about headless CMS? | Break-out posts, and the accounts that reposted and quoted them |
| [**reddit-marketing**](skills/socialcrawl-reddit-marketing/) | where should I answer on Reddit about invoice software? | The top threads, what people ask, and each subreddit's rule on promotion |

**Study a brand or an account**

| Skill | Try asking | You get |
| --- | --- | --- |
| [**presence**](skills/socialcrawl-presence/) | where is Linear on social media? | Its accounts on six platforms, each marked confirmed or not, with how active it is |
| [**competitor-research**](skills/socialcrawl-competitor-research/) | compare Supabase, Firebase and Neon on social | Share of voice on each platform, each brand's best post, what each audience complains about |
| [**teardown**](skills/socialcrawl-teardown/) | teardown of `@notionhq` | Its playbook: what breaks out, what its top posts share, when it posts, who amplifies it |

**Study one post**

| Skill | Try asking | You get |
| --- | --- | --- |
| [**video-teardown**](skills/socialcrawl-video-teardown/) | why did this TikTok work? *(paste the link)* | A storyboard of what is on screen and said, second by second, with its sound and comments |
| [**post-tracker**](skills/socialcrawl-post-tracker/) | is this video still growing? *(paste the link)* | Views, likes and comments at every reading, growth per hour, and a chart |

Each skill's page has its options, a full example report and the exact command it runs.

## Example runs

Each card is the summary of a real run. Click one to read the full report.

<table>
<tr>
<td width="50%" valign="top"><a href="skills/socialcrawl-viral/examples/report.md"><img src="skills/socialcrawl-viral/examples/card.svg" alt="social-viral card"></a><br><b>viral</b> · "AI coding tools"</td><td width="50%" valign="top"><a href="skills/socialcrawl-pulse/examples/report.md"><img src="skills/socialcrawl-pulse/examples/card.svg" alt="social-pulse card"></a><br><b>pulse</b> · "Notion"</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="skills/socialcrawl-competitor-research/examples/report.md"><img src="skills/socialcrawl-competitor-research/examples/card.svg" alt="competitor-research card"></a><br><b>competitor-research</b> · Supabase, Firebase, Neon</td><td width="50%" valign="top"><a href="skills/socialcrawl-teardown/examples/report.md"><img src="skills/socialcrawl-teardown/examples/card.svg" alt="social-teardown card"></a><br><b>teardown</b> · <code>@notionhq</code></td>
</tr>
</table>

<details>
<summary><b>9 more example runs</b></summary>

<table>
<tr>
<td width="50%" valign="top"><a href="skills/socialcrawl-tiktok-marketing/examples/report.md"><img src="skills/socialcrawl-tiktok-marketing/examples/card.svg" alt="tiktok-marketing card"></a><br><b>tiktok-marketing</b> · "AI coding tools"</td><td width="50%" valign="top"><a href="skills/socialcrawl-video-teardown/examples/report.md"><img src="skills/socialcrawl-video-teardown/examples/card.svg" alt="video-teardown card"></a><br><b>video-teardown</b> · an Instagram reel</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="skills/socialcrawl-presence/examples/report.md"><img src="skills/socialcrawl-presence/examples/card.svg" alt="social-presence card"></a><br><b>presence</b> · "Linear"</td><td width="50%" valign="top"><a href="skills/socialcrawl-instagram-marketing/examples/report.md"><img src="skills/socialcrawl-instagram-marketing/examples/card.svg" alt="instagram-marketing card"></a><br><b>instagram-marketing</b> · "AI coding tools"</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="skills/socialcrawl-youtube-marketing/examples/report.md"><img src="skills/socialcrawl-youtube-marketing/examples/card.svg" alt="youtube-marketing card"></a><br><b>youtube-marketing</b> · "AI coding tools"</td><td width="50%" valign="top"><a href="skills/socialcrawl-x-marketing/examples/report.md"><img src="skills/socialcrawl-x-marketing/examples/card.svg" alt="x-marketing card"></a><br><b>x-marketing</b> · "AI coding tools"</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="skills/socialcrawl-linkedin-marketing/examples/report.md"><img src="skills/socialcrawl-linkedin-marketing/examples/card.svg" alt="linkedin-marketing card"></a><br><b>linkedin-marketing</b> · "AI coding tools"</td><td width="50%" valign="top"><a href="skills/socialcrawl-reddit-marketing/examples/report.md"><img src="skills/socialcrawl-reddit-marketing/examples/card.svg" alt="reddit-marketing card"></a><br><b>reddit-marketing</b> · "headless CMS"</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="skills/socialcrawl-post-tracker/examples/report.md"><img src="skills/socialcrawl-post-tracker/examples/card.svg" alt="post-tracker card"></a><br><b>post-tracker</b> · a YouTube video</td><td width="50%"></td>
</tr>
</table>

</details>

Every run writes a folder you keep:

```text
socialcrawl-runs/social-viral-ai-coding-tools-2026-11-27/
├── report.html      the report with charts, one page, works offline
├── report.md        the same report as text, for your agent or a doc
├── card.svg         the summary card, like the ones above
├── data/*.csv       every row the run read
├── responses.jsonl  every API response, with its request id
└── evidence.json    each claim and the requests behind it
```

## How a run works

- A run prints its price, then runs, with no approval step. It never spends more than its budget or your balance. If your balance is short, it reads what the balance covers and says what it left out.
- Each figure in the report links to the API request that produced it. A count the run could not read shows as unknown, never as zero.
- Each skill also runs without an agent, as one command of the [SocialCrawl CLI](https://github.com/socialcrawl/cli):

  ```bash
  npx -y socialcrawl@latest social-viral "AI coding tools"
  ```

  Add `--plan` for a free quote that spends nothing, or `--deep` to read more.

## What it never does

- Post, like, follow, comment or message. It only reads public posts.
- Name an account under 10,000 followers, unless it is a company, a founder, a verified account or the one you asked about. It describes the account instead, and your `data/` folder keeps every row.
- Take your key in the chat, or print it.
- Add a number the run did not read.

## The SocialCrawl family

| Repository | What it is | Install |
| --- | --- | --- |
| **socialcrawl/workflows** | These skills: one finished research task each | `npx -y socialcrawl@latest init` |
| [socialcrawl/cli](https://github.com/socialcrawl/cli) | The command the skills run: API calls, scoring and the report | `npx -y socialcrawl@latest` |
| [socialcrawl/skills](https://github.com/socialcrawl/skills) | The API skill: raw data from any endpoint, one call at a time | `npx skills add socialcrawl/skills` |
| [socialcrawl/mcp](https://github.com/socialcrawl/mcp) | The MCP server, for agents that call tools | see its README |

The workflow skills and the API skill install side by side. No two share a name.

## Contributing

Each skill lives in `skills/socialcrawl-<task>/` with a `SKILL.md` for the agent, a `README.md` for people and a real run in `examples/`. Run `node --test scripts/check.test.mjs && node scripts/check.mjs` before you push. The workflow code and its tests live in [socialcrawl/cli](https://github.com/socialcrawl/cli). See [CONTRIBUTING](https://github.com/socialcrawl/.github/blob/main/CONTRIBUTING.md).

## Licence

MIT
