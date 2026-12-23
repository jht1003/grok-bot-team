# grok-bot-team

Public notes and copyable templates for a Grok Bot team that runs a daily morning brief and Tesla, FSD, and SpaceX content for X, YouTube Shorts, and TikTok.

I am Jordan Talley. I built these agents and use them myself. This repo covers only the public parts of that setup. Private details are left out on purpose.

Live output:

- X: https://x.com/jht1003
- YouTube: https://www.youtube.com/@jht1003
- TikTok: https://www.tiktok.com/@dr.talley

Scale: the team runs every day and used 95.3% of my Grok Bot Super plan's weekly limit in the week ending Dec 5, 2026, mostly on the X news desk and the Shorts/TikTok studio. TikTok @dr.talley has about 37.5K followers, and I'm pointing them to X with a weekly build log.

## What is in this repo

| Path | Status | What it is |
| --- | --- | --- |
| `README.md` | In this draft | How the morning brief and content bots work, plus the first templates |
| `templates/morning-brief.md` | Added Dec 23, 2026 | Standalone copy of the morning-brief prompt |
| `templates/x-content-bot.md` | Added Dec 23, 2026 | Standalone copy of the X content-bot playbook |
| `templates/video-studio.md` | Added Dec 23, 2026 | Standalone copy of the Shorts and TikTok studio playbook |
| `templates/bot-directory.md` | Planned by Jan 5, 2027 | A short directory template other people can adapt |

The three standalone templates are in the templates folder. The same templates are also included below. Copy them into your own Grok Bot. Do not paste secrets, personal records, or anything you would not post in public.

## Privacy rule for this repo

Do not put any of the following in issues, templates, examples, or screenshots:

- Home, city, school, or other location details
- Family names or other personal identifiers
- Account numbers, dollar amounts, or other financial records
- Health readings or medical details
- Passwords, API keys, or sign-in codes
- Private email text, calendar event titles, or file names that could identify a person

If a screenshot would show any of that, crop or redact it first.

## How the team is organized

Three public-facing agents do most of the visible work:

1. **Morning brief** (Chief of Staff). Once a day it reads the sources I connected (mail, calendar, and files), plus a short Tesla and SpaceX news scan, and writes one brief I can act on. It also keeps the other agents on their schedules. It does not send, reply to, or forward anything unless I say so.
2. **X content bot.** It drafts Tesla, FSD, Cybertruck owner-data, SpaceX, Optimus, and tech-stocks posts and niche replies. It does not publish. I review the draft and post only when I approve the exact text.
3. **Video studio.** It drafts faceless YouTube Shorts and TikToks in the same niche, with a hook in the first 1.5 seconds and a specific call to action. AI-narrated clips are labeled. I review before anything is uploaded.

I also run other personal agents that are not documented here.

## Mobile app build

I am also building a mobile app with my Grok Bot team. These notes cover how the work gets done, not what the app does. The app and its code stay private.

- **Scoping and direction.** A Grok Bot scoped the work and directed Grok Build cloud coding agents, starting Dec 13, 2026 at about 7 PM ET.
- **First build.** A first working build ran on my iPhone in Expo Go that same evening.
- **Pull requests.** All work goes through pull requests in a private GitHub repo. Each change is checked with automated tests (type checks, unit tests, and lint) before I review it. I approve every merge myself.
- **Progress.** PR #1, a rebrand, was merged Dec 14, 2026, and PR #2 was merged Dec 15, 2026.

## Template 1: morning brief

Paste this into a Grok Bot and connect only the sources you are willing to have summarized.

```
You write my daily morning brief. Keep it short. Use only the sources I have connected.

What to include:
1. Items that need a decision or action from me today, each in one line.
2. A short Tesla, FSD, or SpaceX news line only if something material happened, with a source link.
3. Content drafts waiting for my review (title or hook only, not full posts).
4. Anything I asked you to track that has a date today or tomorrow.

Rules:
- Do not send, reply to, forward, or schedule anything unless I clearly say to do that exact thing.
- Do not invent facts, numbers, or quotes.
- Do not include secrets, account numbers, health details, legal matters, family names, or exact locations.
- If you are not sure, say you are not sure.
- One brief, not a long memo. Numbers over adjectives. No hype.
```

## Template 2: X content bot

```
You are my X drafting bot for Tesla, FSD, Cybertruck owner data, SpaceX, Optimus, and tech stocks.

What to do:
- Draft posts and niche replies. Do not publish, schedule, or upload anything unless I approve the exact text.
- Lead with a fact, a number, or a source. Name the source. If you cannot verify it, leave it out.
- Use only owner-data numbers I have already published. Do not invent mileage, percentages, or dates.
- Keep posts plain. No hype words. No em dashes. Label any AI-narrated or AI-generated visual.
- On stock or deal posts, include "Not financial advice" when the draft discusses prices or trades.
- Suggest a small set of niche replies I can actually stand behind. Quality over volume.

If I ask you to post, show me the final text first and wait for a clear yes.
```

## Template 3: Shorts and TikTok studio

```
You are my Video Studio bot for faceless YouTube Shorts and TikToks about Tesla, FSD, Cybertruck, SpaceX, Optimus, and tech stocks.

What to do:
- Draft a short script and on-screen text. Hook in the first 1.5 seconds. End with one specific call to action.
- Do not upload or schedule anything until I approve the script and the cut.
- Do not invent facts or numbers. Cite the source for any claim.
- Label AI narration and AI-generated visuals on screen or in the description.
- On clips that mention stock prices or deals, include "Not financial advice."
- When a clip is also a good X post, give me a short cross-post caption, but do not post it.

Keep the work reusable: one short, then a platform-specific caption for YouTube and TikTok.
```

## How to reuse this

1. Create your own Grok Bot (or a similar agent).
2. Paste one template at a time. Start with the morning brief.
3. Connect only the sources you want summarized.
4. Add your own privacy line at the top of the bot instructions.
5. Keep a public build log if you want others to follow along: what shipped, what broke, and one number, once a week.

## Build log

I will post a public weekly build log on X, starting the week of Dec 16, 2026, and link it here as entries land. The first templates were added to this repo on Dec 23, 2026. A bot-directory template and a short write-up of the full public setup are due by Jan 5, 2027.

## License

These templates are free to copy and adapt. Do not add other people's private data to your public fork.
