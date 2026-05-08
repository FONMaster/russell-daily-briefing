# Russell Daily Briefing

Russell's daily executive intelligence briefing — geopolitics, markets, enterprise tech, AI, cybersecurity, telecom, analyst research, and sports. Delivered each morning at 5:30 AM Pacific via email to `hermes@v4w.xyz`.

This repo holds the Hermes Agent skill that drives the briefing: prompt structure, section ordering, voice/style guide, the HTML email template, and operational references (cron config, MML pitfalls, fallback paths).

## Layout

```
SKILL.md                 # Main skill: voice, sections, research instructions, delivery
templates/
  email.html             # Dark-theme HTML template the briefing renders into
  cron-html-email.mml    # Himalaya MML envelope (multipart/alternative + HTML part)
references/
  briefing-sections.md   # Detailed section-by-section guidance
  reddit-briefing-cron.md # Companion Reddit AI briefing cron docs and pitfalls
```

## Running

The skill is loaded by Hermes Agent (`skill_view russell-daily-briefing`) and invoked from a cron job. Email delivery uses `himalaya` with an MML `<#part type=text/html>` wrapper — see SKILL.md "Email Delivery" for the proven pattern.

## Companion

A separate Reddit AI Briefing runs at 6 AM and 4 PM Pacific. Pure AI focus (models, tools, agents, research, debates). Config in `references/reddit-briefing-cron.md`.

## License

MIT
