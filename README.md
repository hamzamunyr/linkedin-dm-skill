<div align="center">

# 💬 LinkedIn DM Skill for Claude

**Stop staring at a blank message box.**
Give Claude a prospect, get a LinkedIn message that sounds like you and actually gets replies.

![Claude Skill](https://img.shields.io/badge/Claude-Skill-D97757?style=for-the-badge)
![Templates](https://img.shields.io/badge/templates-300%2B-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)
![Sources](https://img.shields.io/badge/sources-14-2EA44F?style=for-the-badge)

**[Read the guide](https://hamzamunyr.github.io/linkedin-dm-skill/)**: what to send at each stage, with examples.

</div>

---

## ✨ What it does

You tell Claude who you're messaging and why. The skill:

1. **Works out the situation:** cold, just accepted, they posted, changed jobs, raised money, no reply, they replied "not now"...
2. **Picks the right template** from a library of 300+ proven messages.
3. **Fills it in for that one person** with real details, never made-up ones.
4. **Checks it against the rules** (length, tone, honesty, no pitch too early) before you see it.

```
You:    Write a connection note for Sarah, Head of Growth at Brightloop.
        She posted yesterday that their trial-to-paid rate dropped after a pricing change.

Claude: Hi Sarah, your post on the trial-to-paid drop after the pricing change was refreshingly honest.
        I work on the same problem from the onboarding side. Would be good to connect.

        Template: Expandi "content reference" note (176 characters)
```

## 📦 Install in Claude (2 minutes)

1. Download [`linkedin-dm.zip`](linkedin-dm.zip).
2. Open **claude.ai → Settings → Capabilities**, and make sure **Code execution** is on.
3. Under **Skills**, click **Upload skill** and choose the zip.
4. Start a chat and ask for a LinkedIn message. The skill loads on its own.

> **Tip:** the first time, Claude will ask about you (what you sell, who you sell to, your results). Answer once and every message after that uses it. You can also fill in the **About the sender** section in [`SKILL.md`](linkedin-dm/SKILL.md) before zipping.

## 🧭 What it can write

| Stage | Examples |
|---|---|
| 🤝 **Connection notes** | After their post, a job change, an event, a mutual, an alumni link, a blank request |
| 👋 **First message after accept** | A curiosity question, give-first, "who owns this?", a peer benchmark |
| 🎯 **Trigger openers** | 100 one-liners for a post, job change, funding, mutual or event, each with its follow-up |
| 🔁 **Follow-ups** | Day 3 value, Day 7 direct ask, Day 14 break-up, pattern interrupt, wrong person? |
| 📨 **InMail** | Question subject lines, senior execs, hiring signals, after a talk |
| 💬 **When they reply** | "Tell me more", "send info", "not now", "we already have someone", "yes" |
| 🧑‍💼 **By persona** | SDR/AE, recruiter, agency, founder, PR and podcasts, real estate and finance, job seeker |
| 🌐 **Beyond LinkedIn** | Reddit and X comments and DMs |

## 📜 The rules it follows

A few of the laws baked into every message:

- **The goal is a reply, not a sale.** The first message starts a conversation.
- **Problem first, never product first.** The opening line is about them.
- **Give before you ask.** An insight, an answer, a resource.
- **The signal picks the topic, not the opening line.** Never "I saw you viewed my profile."
- **Ask context questions, not intent questions.** "What are you using for X?" beats "Are you looking for X?"
- **One idea per message.** People are single-issue voters.
- **Never invent anything.** No fake mutuals, fake praise, fake scarcity or fake results.
- **Sound human.** No em dashes, no "I hope this finds you well", no "synergy".
- **Respect the limits.** 200-character notes, under 100-word DMs, 4 messages max, then stop.

Full rulebook: [`linkedin-dm/SKILL.md`](linkedin-dm/SKILL.md)

## 🗂️ Repo layout

```
.
├── linkedin-dm/
│   ├── SKILL.md        # The brain: rules, process, benchmarks, cheat sheet
│   └── templates.md    # The library: 300+ templates grouped by source
├── linkedin-dm.zip     # Ready-to-upload skill
└── README.md
```

## 🔧 Update the skill

Edit the files in `linkedin-dm/`, then rebuild the zip:

```bash
tar -a -c -f linkedin-dm.zip linkedin-dm
```

> On Windows, use `tar`, not `Compress-Archive`. PowerShell 5.1 can write backslash paths that Claude rejects.

Upload the new zip in Claude to replace the old version.

## 📚 Sources

Templates and rules are collected and adapted from public guides by FlyMSG, EarlyCustomers, ScaliQ, HeyReach, Salesbread, Salesforge, traxy, Expandi, Ghost, Gatling, B2BX, EfficusAI and other LinkedIn outreach writers. Promotional content was removed and every template was rewritten to follow the rules above. All credit for the original ideas goes to their authors.

## ⚠️ Use it responsibly

- Send every message **by hand** from your own account. No bulk sending, scraping or automation pods; they break LinkedIn's terms and risk your account.
- Only paste **public** profile and post text into Claude.
- If a template mentions a result, a mutual or a "small group", use it only when it's true.

## 👤 Author

Built by Hamza Munir, a GTM engineer at [The Pixel Serve](https://thepixelserve.com), which builds outbound lead generation systems for marketing agencies.

---

<div align="center">
Made to save your brain for the conversations that matter.
</div>
