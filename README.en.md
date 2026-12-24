# Why is the line growing? · Simulate it before it happens

[![Why is the line growing? With 6 arrivals and 4 served per minute, 20 are waiting after 10 minutes](guia/assets/banner-en.jpg)](https://inematds.github.io/astra63-criatividade/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

A simple simulation for anyone who serves people, fills orders, or answers messages and wants to know how many will be left waiting. Choose how many arrive and how many can be served each minute, then watch the line grow over ten minutes. You’ll also find three test cases to check the math and a ready-to-use prompt for simulating your own line. All you need is a browser for the simulation and the AI tool you already use for your own line. This is part of INEMA’s series on GPT-6.3 Astra, OpenAI’s AI model.

## 📖 User guide

Read the full guide at **https://inematds.github.io/astra63-criatividade/guia/en/**

Open the simulation in your browser at https://inematds.github.io/astra63-criatividade/kit/

The simulation’s buttons and options are in Portuguese.

## 🎬 Video

[![20 orders stuck in 10 minutes. Why? (36 s, spoken in Portuguese)](videos/astra63-2s.jpg)](https://inematds.github.io/astra63-criatividade/videos/)

**[20 orders stuck in 10 minutes. Why? (36 s, spoken in Portuguese)](https://inematds.github.io/astra63-criatividade/videos/)**

## Start by pasting this prompt into your AI tool

```text
I want to simulate my line and make sure the math is right.

1. Ask me how many people or requests arrive, how many I can serve in that same amount of time, and how long my busiest stretch lasts. Wait for my answer.
2. Before using my numbers, run three ten-minute tests and show the result of each:
   a) 6 arrive and I serve 4 per minute: 40 served and 20 still in line;
   b) 6 arrive and I can serve up to 8 per minute: 60 served and 0 still in line;
   c) 0 arrive and I can serve up to 12 per minute: 0 served and 0 still in line.
   If any result differs, fix the math before moving on.
3. Make a table that shows how many arrived, how many were served, and how many are still in line at the end of each period. Anyone still in line carries over to the next period.
4. At the end, check that the number served plus the number still in line equals the total number of arrivals. Show the sum.
5. Tell me how many I need to serve per period to keep the line from growing, and how many more I could serve than actually arrive if I add staff.
6. End by saying what the math leaves out, such as people arriving in groups or leaving the line.
Use plain language.
```

## Limits

- The same number arrives every minute. Real lines have surges, delays, and people who give up waiting.
- The simulation accepts arrival and service rates from 0 to 12 per minute and runs for ten minutes.
- The 3D movement is purely visual and has no effect on the math.

## How much it costs

The guide and the kit are free. The simulation opens in your browser, with no account and no usage fees. To do the math for your line, you paste the prompt into the AI chatbot you already use, and that counts toward your plan's limit. If you're on a paid plan, check the price on the official website.

- **🧠 AI:** Your AI asks for your numbers, runs the three tests, and builds the table for your line. This uses up your plan's limit.
- **⚙️ Software, no AI:** The simulation runs entirely in your browser: it adds up what's left over each minute and draws the line. It doesn't call any AI and doesn't cost anything.

## What’s in the kit

This kit helps you see how many people or orders are still waiting and check that the numbers in your simulation add up. Here’s what you get:

**The main pieces**

- **[Waiting line simulation](kit/index.html)**: shows the line as dots over ten simulated minutes, using the rates you choose for how many orders come in and how many you handle, from 0 to 12 per minute.
- **[Ready-to-use prompt for your AI](README.en.md)**: asks your AI to get your numbers, run three tests, and make a table showing how many are still in line at the end of each period.
- **[The 3 tests for the math](guia/index.html)**: show the correct results for three cases so you can catch waiting orders that disappear, orders that never came in, or a line that drops below zero.

**What else is included**

- **[Playbook for building from scratch](PLAYBOOK.en.md)**: walks you through building the simulation in an empty folder, with the full code, a prompt for your AI, and the tests.
- **[Short video with captions](videos/index.html)**: explains in 36 seconds, with Portuguese narration, why the line grows and how bad math can make up 20 orders.

---

## Technical setup

You’ll need a browser. To run the simulation locally, you’ll also need `git` and Python 3. No API key is required.

```sh
git clone https://github.com/inematds/astra63-criatividade.git
cd astra63-criatividade
python3 -m http.server 8091 --bind 127.0.0.1
```

Open http://127.0.0.1:8091/kit/

| File | What it is |
|---|---|
| `kit/index.html` | The simulation, including arrivals, service, the line, and camera controls (in Portuguese) |
| `guia/` | This explanation in three languages |

Run all three test cases and compare your results with the table.

| Arrivals per minute | Service capacity per minute | Expected after 10 minutes |
|---|---|---|
| 6 | 4 | 40 served + 20 waiting |
| 6 | 8 | 60 served + 0 waiting |
| 0 | 12 | 0 served + 0 waiting |

## The process from start to finish

1. 🧠 Choose how many arrive and how many can be served · `kit/index.html`
2. ⚙️ Update the line each minute by adding arrivals and subtracting the number served, keeping the line at zero or above · same page
3. ⚙️ Check that the number served plus the number waiting equals the total number of arrivals · test table above
4. 🤖 Simulate your own line with your AI tool · prompt above
5. 🧠 Count what happens during your actual peak period and compare

[Build it from scratch with the PLAYBOOK](PLAYBOOK.en.md) · [Read OpenAI’s announcement about the model](https://openai.com/index/introducing-gpt-6-3-astra/)
