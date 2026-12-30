<p align="center">
  <img src="Docs/images/banner.webp" alt="Dhristi. AI that browses without seeing you. A demo page is shown beside its protected view, with the face, email and account number masked." width="100%">
</p>

# Dhristi

An AI agent that works in your browser usually sends pictures of your screen to a company's servers. Dhristi doesn't. A program on your own computer finds names, emails, numbers and faces, swaps each for a placeholder like `EMAIL#1`, and lets the AI plan with only that. Your browser puts the real details back and asks you before anything risky.

It's our entry for Smart India Hackathon 2026, problem SIH26171 from ISRO: on-device visual perception for browser agents.

[See the website and the 25-second demo](https://francisreubenr-rvu.github.io/sih-2026/)

> [!NOTE]
> This is a student prototype, not a finished product. Some goals aren't met yet, and they're listed below.

## How it works

```mermaid
flowchart LR
  A["Your page"] --> B["Find personal details<br/>on your computer"]
  B --> C["Swap each for<br/>a placeholder"]
  C --> D["Cloud AI plans<br/>the next step"]
  D --> E["Your browser checks<br/>the plan"]
  E --> F["You confirm<br/>anything risky"]
  F --> A
```

| Stays on your computer | Goes to the AI |
|---|---|
| Pictures of your screen | Which buttons and fields exist |
| Names, emails and what you typed | Where they sit on the page |
| Photos and faces | Placeholders such as `EMAIL#1` |

Fewer details isn't the same as anonymity. The layout of a page can still say something about it. [What leaves the device](Docs/what-leaves-device.md) covers this for the prototype.

## What we've measured

| Test | Result |
|---|---|
| Personal values found in 48 requests to a real cloud AI | [0](Benchmarks/results/e2e-v5-boundary-v02.json) |
| Time for each AI reply in those runs | 325 to 1219 ms |
| Our own release checks on 2 October 2026 | [14 pass, 1 fails, 5 still unknown](Benchmarks/release-status.json) |

These are small tests on made-up accounts.

**Still open:** the full loop is slower than the 200 ms target. We haven't yet tested with people outside the team, finished the accessibility review, or shown that the whole flow repeats reliably.

## Run it

There are two parts you can run. Start with the prototype, which needs only [Node.js](https://nodejs.org) 22 or newer.

**The prototype**, which masks a demo page in front of you:

```bash
git clone https://github.com/francisreubenr-rvu/sih-2026.git
cd sih-2026/Prototype
npm ci
node ../scripts/build-prototype.mjs
npm start          # open http://127.0.0.1:9041
```

**The browser extension with its local helper, the Warden**, which does the full loop:

1. Follow the [Warden's setup](warden/README.md). It needs Python and a Groq key, or Ollama to stay fully offline.
2. In Chrome, open `chrome://extensions`, turn on **Developer mode**, choose **Load unpacked** and pick the [`extension`](extension) folder.
3. Make a pairing code with `python pairing.py new`, and put the same code in the Warden's `.env` file and the extension's settings.

**The tests:**

```bash
cd Prototype && npm run test:ci
cd ../warden && pip install -r requirements-test.txt && python -m pytest test_warden.py
```

## Find your way around

```text
extension/     the browser side panel
warden/        the local helper that removes personal details
Prototype/     the first working demo, and its own test extension
Website/       the public site
Benchmarks/    test data, results and the release checks
Guardrails/    the rules a release has to meet
Docs/          decisions, decks, security and design notes
Wiki/          research, written up
Raw/           the sources behind it
scripts/       builds, checks and measurements
design/        shared colours
```

| To | Open |
|---|---|
| Present it | [Six-slide deck](Docs/submission-deck.pdf), [technical talk](Docs/pitch-deck.pdf) and [speaker notes](Docs/pitch-speaker-notes.md) |
| Understand the design | [Architecture](Docs/architecture.md) and [why redaction is local and planning isn't](Docs/decisions/brain-v5-local-redaction-cloud-planner.md) |
| Check the evidence | [Benchmarks](Benchmarks/README.md) and [guardrails](Guardrails/README.md) |
| See the sources | [Wiki](Wiki/source-index.md) |
| Carry on the work | [Current plan](PLAN.md), [context](CONTEXT.md), [open findings](ROAST.md) and [design rules](DESIGN.md) |

## Team

Gopreet, Hiranmayi, Varun, Koushaik, Francis and Niharika, B.Tech CSE at RV University.

The photo on the demo page is a public-domain NASA portrait, and the account is made up. This isn't an official SIH or ISRO project.
