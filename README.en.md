<div align="center">

# Dating Decoder.skill

> *"Not here to teach you tricks. Here to help you see clearly."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![Skills](https://img.shields.io/badge/skills.sh-Compatible-green)](https://skills.sh)

<br>

**A dating subtext analysis tool built on pragmatics, attachment theory, and signaling game theory.**

<br>

Paste a conversation. Get the translation.<br>
Not dating advice. Not a PUA playbook. A framework that helps you see what's actually going on.

[See Examples](#examples) · [Install](#install) · [What Was Distilled](#what-was-distilled) · [Honesty Boundaries](#honesty-boundaries)

</div>

---

## Examples

```
User    ❯ I asked her to hang out this weekend and she said
          "I'm kinda busy rn, maybe next week?"

Decoder ❯
💬 Literal: She's busy this weekend, might be free next week.
🎯 Real intent: Likely a soft rejection. "Maybe next week" has no specific
   day = no commitment. If she wanted to see you, she'd counter-offer:
   "Can't this weekend — how about Tuesday?"
   A raincheck with no date is a polished "no."

📊 Signal strength: 3/10

🎯 Strategy: Don't chase. In a few days, send one specific invite
   ("Dinner Wednesday?"). Her response IS the answer.
   Another hedge = move on.

⚠️ Anxious attachment alert: You probably want to double-text
   "when are you free then?" — but the harder you push,
   the faster they pull away.
```

```
User    ❯ I sent three long texts about my day.
          He replied "lol nice." Then I sent another and he said "yeah."
          I always text first.

Decoder ❯
💬 Literal: "Acknowledged."
🎯 Real intent: He's phoning it in. "lol nice" is the lowest-effort
   response in the English language.

⚖️ Investment ratio: You 9 : Him 1 — severely asymmetric
📊 Signal strength: 2/10

🎯 Strategy: Stop texting. Wait 3-5 days.
   If he notices you're gone and reaches out — something's there.
   If he doesn't — that's your answer.

⚠️ The problem isn't your content. It's his investment level.
   You can't out-text someone into liking you.
```

```
User    ❯ She said "you're really nice" — what does that mean?

Decoder ❯
💬 Literal: She thinks you're a kind person.
🎯 Real intent: Depends entirely on context —

   After a confession → The Nice Guy Card. Translation:
   "You're great, but I don't feel that way." The "but" is coming.

   Unprompted in conversation → Could be genuine.
   Key: What did she do AFTER saying it?

⚠️ Not enough data. Tell me: what was the context?

⚠️ Anxious attachment alert: If you need a decoder ring
   for three words, the answer is usually not the one
   you're hoping for.
```

---

## Install

**Option 1: Skills CLI**
```bash
npx skills add YixiaJack/dating-decoder-skill
```

**Option 2: Manual**
```bash
git clone https://github.com/YixiaJack/dating-decoder-skill.git
# Copy SKILL.en.md (English) or SKILL.md (Chinese) to your Claude Code project
```

Then trigger in Claude Code:
```
> decode this
> what does this mean
> dating decoder
> translate this text
> analyze this conversation
```

---

## What Was Distilled

This Skill isn't vibes-based. Its analysis framework draws from four academic fields:

| Theory | Key Researchers | Role in This Skill |
|--------|----------------|-------------------|
| **Pragmatics** | H.P. Grice / J. Searle | Analyzing hedge words, indirect speech acts, and "what they actually meant" |
| **Attachment Theory** | J. Bowlby / M. Ainsworth | Identifying attachment styles from texting behavior patterns |
| **Relationship Dynamics** | J. Gottman | Diagnosing pursue-withdraw patterns and investment asymmetry |
| **Signaling Game Theory** | M. Spence / A. Zahavi | Distinguishing costly signals from cheap talk |

### Four-Layer Analysis

| Layer | Question It Answers |
|-------|-------------------|
| **Semantic Decoding** | What did they literally say vs. what do they actually mean? |
| **Relationship Dynamic Diagnosis** | Who's pursuing, who's withdrawing, is investment symmetric? |
| **Signal Quality Assessment** | Are their signals real (costly) or empty words (cheap talk)? |
| **Strategy Recommendations** | What are your options? What's the upside and risk of each? |

---

## Honesty Boundaries

**What it can do:**
- Decode dating conversation subtext using academic frameworks
- Identify investment asymmetry and pursue-withdraw dynamics
- Distinguish costly signals from cheap talk
- Provide theory-backed response options
- Flag manipulation and emotional abuse signals directly

**What it cannot do:**

| Dimension | Explanation |
|-----------|-------------|
| Single-message analysis | Low confidence — will proactively ask for more context |
| Personality diagnosis | Behavioral observation only, not a psych evaluation |
| Make decisions for you | Provides frameworks and data — you decide |
| Mind reading | All analysis is inference, not fact |

**A tool that doesn't tell you where it breaks down isn't worth trusting.**

---

## What It's NOT

| It's not | Why not |
|----------|--------|
| **A PUA playbook** | Teaches you to see clearly, not to manipulate |
| **A therapy replacement** | For serious mental health concerns, see a professional |
| **A fortune teller** | Doesn't predict the future — analyzes current signals |
| **A comfort machine** | "You deserve love" and "you're amazing" are banned phrases |
| **A relationship judge** | Doesn't judge you or them — provides analytical frameworks |

---

## Repository Structure

```
dating-decoder-skill/
├── SKILL.md                          # Core analysis framework (Chinese)
├── SKILL.en.md                       # Core analysis framework (English)
├── README.md                         # Documentation (Chinese)
├── README.en.md                      # Documentation (English) — this file
├── LICENSE                           # MIT
└── references/research/
    ├── pragmatics.md                 # Grice's maxims, indirect speech acts, hedging strategies
    ├── attachment.md                 # Four attachment styles, pursue-withdraw, anxious misreads
    ├── signaling.md                  # Costly signal vs cheap talk, investment asymmetry
    └── tension-and-boundaries.md     # Flirting vs politeness, rejection encoding, friendzone decode
```

---

## About the Author

GitHub: [@YixiaJack](https://github.com/YixiaJack)

---

## License

MIT — Use it, fork it, build on it.

---

<div align="center">

**Dating advice** tells you "you deserve love."<br>
**Dating Decoder** tells you what they actually mean.<br><br>
*Not here to teach you tricks. Here to help you see clearly.*

<br>

MIT License © [YixiaJack](https://github.com/YixiaJack)

</div>
