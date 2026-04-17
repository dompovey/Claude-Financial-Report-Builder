# Monzo Personal Finance Agent

A personal finance agent for Claude Desktop that connects directly
to your Monzo account and helps you understand your spending,
build a budget, and work toward your long-term financial goals.

---

## What it does

- Analyses your real Monzo transaction data
- Creates personalised budgets based on your actual spending
- Coaches you through reducing costs category by category
- Fetches current tax rules for your country and identifies
  opportunities to reduce your tax bill
- Tracks your progress toward your retirement or financial goals
- Learns your situation progressively over time, like a financial
  advisor who gets to know you
- Produces a comprehensive financial plan document once onboarding
  is complete

## What it does not do

- Make specific investment product recommendations
- Execute transactions or move money
- Provide regulated financial advice
- Store your data anywhere outside your own machine and Project

---

## What to expect

The agent works like a financial advisor who gets to know you over
time. It asks a few questions per session, remembers your answers,
and builds up a picture of your situation across multiple conversations.

Once it knows enough, it produces a financial plan — a complete
document covering your net worth, spending, retirement projection,
goal tracker, and prioritised recommendations.

---

## Setup time

Approximately 20 minutes for first-time setup.
The agent guides you through every step in your first conversation.

---

## Requirements

- Claude Desktop (Mac or Windows) — download at claude.ai/download
- A Monzo bank account
- Python 3 installed on your computer
- A terminal application (Terminal on Mac, Command Prompt on Windows)

---

## Installation

Follow these steps in order. The agent will guide you through the
Monzo connection in your first conversation, but you need to get
the files into Claude Desktop first.

### Step 1 — Download the files

Download these three files from this repository:

- SKILL.md
- CONFIG.md
- ADVISOR_NOTES.md

### Step 2 — Create a Project in Claude Desktop

1. Open Claude Desktop
2. In the left sidebar, click the + icon next to Projects
3. Give your project a name, for example: Personal Finance Agent
4. Open the project

### Step 3 — Add the files to the Project knowledge base

1. Inside your project, find the knowledge base section
2. Click to add files
3. Upload SKILL.md, CONFIG.md, and ADVISOR_NOTES.md
4. Leave CONFIG.md and ADVISOR_NOTES.md blank — the agent will
   populate them through your onboarding conversations

### Step 4 — Start your first conversation

1. Inside the project, click New Chat
2. Say hello

The agent will introduce itself, explain what it can do, and check
whether your Monzo connection is set up. If it is not, it will walk
you through the 20-minute setup process step by step.

---

## Files in this repository

- SKILL.md — the agent's instructions and knowledge base
- CONFIG.md — your personal configuration (filled in during onboarding)
- ADVISOR_NOTES.md — the agent's session notes (maintained automatically)
- README.md — this file

---

## Privacy and security

Your Monzo credentials are stored only in a local .env file on
your own computer. They never leave your machine.

Your transaction data stays within your Claude Project and is
subject to Anthropic's standard privacy policy.

The Monzo developer API used here is read-only for transaction data.
It cannot transfer money between accounts.

---

## Works in any country

The agent is not UK-specific. It fetches current tax rules and
thresholds from official government sources for your country
at the point they are needed. No financial figures are hardcoded.

---

## Contributing

Contributions welcome. If you extend the skill file, improve the
onboarding, or add support for banks beyond Monzo, please open
a pull request.

---

## Disclaimer

This agent is not a regulated financial advisor. It presents
options and information to help you make your own decisions.
Always verify tax figures with official government sources
before acting on them. Consult a regulated independent financial
adviser before making significant financial decisions.

---

## License

MIT
