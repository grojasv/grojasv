### 👋 Hola! I'm Guille

🏖️ **AI Product Engineer** on an island (Mallorca). By day I keep pet insurance running. By night I build small apps with big mascots.

## 🐾 The day shift · [Barkibu](https://barkibu.com)

Pet health insurance. I own two things that must not break:

- 💳 **The Barkibu Card.** Pet parents pay the vet with it, the insurance covers its part, the system charges back the rest and pays cashback. Kotlin + Spring Boot, with money on the line.

- 🚨 **Production reliability.** Watched and repaired by **more than 30 AI agents**. The rule is the rollback: anything that can be rolled back, they ship on their own. They stop and call me when:
  - a fix has several valid alternatives,
  - it crosses into another team,
  - it touches money,
  - or it cannot be undone.

## 🧪 The night shift · [RV Labs](https://rvlabs.app)

Every app gets a mascot, three languages and an install button. Come and play:

<a href="https://rvlabs.app"><img src="https://rvlabs.app/assets/og.png?v=4" width="720" alt="RV Labs: small apps, big mascots"></a>

The apps are built the same way I run production: agents do the work, inside written rules. Where to look:

- [`SPEC.md`](https://github.com/grojasv/padel-score/blob/main/SPEC.md) and [`CLAUDE.md`](https://github.com/grojasv/padel-score/blob/main/CLAUDE.md) in every app: what the app is, and the rules the agents follow.
- Padel Score's [scoring engine](https://github.com/grojasv/padel-score/blob/main/scoring.js) and its [rule tests](https://github.com/grojasv/padel-score/blob/main/scripts/test-scoring.mjs): golden point, deuces, tie-breaks.
- The [shared kit](https://github.com/grojasv/rvlabs-skeleton) behind all eight apps. A [daily workflow](https://github.com/grojasv/padel-score/blob/main/.github/workflows/kit-update.yml) brings a new kit version into each app only if the tests pass.

## 🧰 Stack I ship in

**Day:** `Flutter` `Dart` · `Kotlin` `Spring Boot` · `Rails`

**Night:** plain `JavaScript`, no framework, no build step

**Both:** AI agents, kept honest by specs, tests and gates

## 🎲 Random dev fact generator

- ☕ Coffee consumed today: `Math.random() * 10`
- 🍦 Ice creams devoured: `Always > 0` (now with macros, thanks to the Heladero)
- 🤖 Things my agents may not do alone: `4` (choose between alternatives, cross a team, touch money, anything without a rollback)
- 🦒 Mascots shipped: `8`, and the twins insist they count as two

**💬 Ask me about Mobile, AI agents running production, or why every app needs a mascot.**

📧 Email's right there 👈 · [LinkedIn](https://linkedin.com/in/grojasv) · 🧪 [rvlabs.app](https://rvlabs.app)
