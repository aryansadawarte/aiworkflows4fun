# Lunchbreak Chef agent

A Claude Project that works as a content assistant for my small Instagram food account, [@lunchbreakchef1](https://www.instagram.com/lunchbreakchef1/).

## The problem

I shoot short overhead cooking videos, and my goal is to get them past 5,000 views. Doing that well means keeping track of what I've tried, what's trending and what worked, and starting from scratch in every chat loses all of that.

## How it works

- **Project instructions** set its role: content strategist and creative partner for a lunchbreak-cooking account.
- **Memory access** lets it keep context across sessions, like past video ideas, shooting setup notes (window light as the key light, locked exposure and white balance), what performed and my growth goal. Each session builds on the last.
- **vidIQ connector** gives it live data for trend research, outlier videos in the niche and title and hook ideas.

## Guardrails

- **Credit budget.** vidIQ credits are only spent on this account's work. Free methods are used for anything else.
- **No sign-in.** It doesn't sign in to my Instagram for research. It uses public data and connector analytics only.
- **Nothing posts automatically.** It drafts ideas, captions and shot lists, and I decide what goes live.

## What I learned

Memory changes what an agent is useful for. Without it, every chat is generic advice. With it, the assistant can track progress against a goal and avoid suggesting things I've already tried.
