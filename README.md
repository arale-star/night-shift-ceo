# Night Shift CEO

A Claude skill that helps a small business find, answer and follow up with customers, even after the owner has gone to bed.

It covers 18 steps in 5 shifts:

| Shift | Steps |
|---|---|
| 1. Open the shop | Business OS, Google Business Profile, website, tracking |
| 2. Get seen | Facebook and Instagram, content machine, theme page, Meta ads |
| 3. Answer the door | WhatsApp agent, lead scoring, bookings |
| 4. Keep the lead warm | Follow-ups, CRM, daily pipeline check |
| 5. Grow from what you have | Reviews, referrals, weekly CEO review, review agent |

## Install

**Claude Code:** copy the skill folder into your skills directory.

```bash
mkdir -p ~/.claude/skills
cp -r skills/night-shift-ceo ~/.claude/skills/
```

**Claude app:** zip the `skills/night-shift-ceo` folder and upload it as a skill.

## Try it

- "Set up my business with Night Shift CEO"
- "Leads go quiet after I send the price. Fix my follow-up."
- "Run my weekly CEO review" (attach your numbers)

## What it does not do by itself

The skill plans, writes and guides. Live WhatsApp replies, bookings and ads also need your own accounts and an automation tool such as n8n.

## Credit

Based on the 18-step outline in [a TikTok post by @usamaakrm](https://www.tiktok.com/@usamaakrm/photo/7702410914712177928). The wording, scoring, prompts and platform-rule checks were written for this skill.

## License

[MIT](LICENSE)
