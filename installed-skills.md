# Installed Skills

Location: `~/.claude/skills/` (session container, may be lost when the session ends).
Installed on 2026-12-13 via DeepSkill (`deep-skill-finder`). Community skills have not been reviewed line by line.

## Finder

| Skill | Version | What it does |
|---|---|---|
| deep-skill-finder | 1.3.6 | Searches the DeepSkill/Meyo community for skills matching a task, installs them, and collects feedback. Source: github.com/wheelry/deep-skill-finder |

## Weekly recommendation picks (motion, Shopify, language, misc.)

| Skill | Version | What it does |
|---|---|---|
| motion-foundations | 1.0.0 | Motion tokens, spring presets, reduced-motion and SSR-safe animation for React/Next.js (`motion/react`). |
| shopify-helper | 2.0.0 | Shopify store setup, theme customization, products, SEO, app recommendations, launch checks. |
| language-learning | 1.0.0 | AI language tutor: conversation, vocab, grammar, flashcards (100+ languages incl. Arabic). |
| understand-knowledge | 0.0.1 | Builds an interactive knowledge graph from a Karpathy-pattern LLM wiki. |
| herdr-throwaway-repro | 0.0.1 | Creates and drives a disposable Herdr session for isolated reproductions. |

## Shorts / YouTube picks

| Skill | Version | What it does | Notes |
|---|---|---|---|
| youtube | 1.0.1 | Search YouTube, channel info, video details, transcripts (YouTube Data API v3 or yt-dlp). | |
| tube-cog | 1.0.15 | AI YouTube content creation (videos, Shorts, thumbnails, scripts) via CellCog. | Uses external service CellCog. |
| ai-social-media-content | 0.1.5 | Images, videos, reels, shorts, captions, hashtags for TikTok/Instagram/YouTube/X. | Uses external generation tools. |
| captions-and-clips-from-youtube-link | 1.3.1 | Turns YouTube videos into captioned short clips. | Sends URLs to makeaiclips.live; needs `MAKEAICLIPS_API_KEY`. |
| short | 1.0.0 | Generates images with FLUX models via inference.sh. | Image-only; not a Shorts video tool. |

## Already present (not installed by DeepSkill)

| Skill | What it does |
|---|---|
| session-start-hook | Creates SessionStart hooks for Claude Code cloud sessions. |

## Scheduled task

- **Weekly skill recommendations**: Mondays 09:00 Africa/Cairo, fresh session each time, push notification, never auto-installs.
- Trigger id: `trig_01TgoNUpeofrR9Zn5bYamcJ9`
- Allowed host added to environment: `www.deepskill.market`
