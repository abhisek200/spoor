# 🔍 spoor - See What Your AI Is Doing

[![Download spoor](https://img.shields.io/badge/Download-spoor-blueviolet?style=for-the-badge&logo=github)](https://github.com/abhisek200/spoor)

spoor is a small, friendly tool that keeps a record of everything your AI assistants do on your computer. It watches the conversations, counts how many words (tokens) were used, measures how long each answer took, and turns all of that into a simple cost estimate — all stored safely on your own machine.

---

## 🧭 What Is spoor?

If you use AI helpers such as coding assistants, chatbots, or agent tools, you have probably wondered: how much is this actually costing me? Which assistant is slowest? Where did all my usage go this week?

spoor answers those questions. It runs quietly in the background, listens for activity from your AI tools, and writes a tidy record into a single file on your computer. Then it shows you a clear dashboard — no spreadsheets, no cloud accounts, no sign-up forms.

Everything stays on your device. There is no server to configure, no account to create, and nothing is uploaded anywhere. You get one small program and one file that holds your history. That is the whole idea.

Think of it as a fitness tracker, but for your AI usage. It does not change how your tools work — it simply observes and reports.

---

## ✨ Key Features

**Complete activity history** — Every request your AI tools make is recorded with a timestamp, so you can look back at any day and see exactly what happened.

**Token counting** — See how many tokens went in and how many came back out. Tokens are the units AI models charge for, so this is the number that matters most.

**Speed tracking** — Each answer is timed from start to finish. Spot the slow tools and the fast ones at a glance.

**Cost estimates** — spoor converts token counts into money, so you always know roughly what a session cost.

**Agent trace inspection** — When an AI agent performs a chain of steps, spoor lays the whole chain out in order, so you can follow what it did and where it went.

**One file, one program** — Your entire history lives in a single database file. Copy it, back it up, or delete it whenever you like.

**Works offline** — Once it is running, spoor does not need the internet at all.

**Self-hosted by design** — Nothing leaves your computer. Ever.

---

## 📥 Download spoor

Visit this link to download the application:

**https://github.com/abhisek200/spoor**

[![Download spoor](https://img.shields.io/badge/Get_spoor-here-success?style=for-the-badge&logo=github)](https://github.com/abhisek200/spoor)

The page will open in your browser. Look for the download section and follow the instructions shown there to get the file onto your Windows computer.

---

## 🚀 Getting Started on Windows

Getting spoor running takes just a few minutes. Follow these steps in order and you will be finished before your coffee goes cold.

**Step 1 — Open the download page**

Click this link: https://github.com/abhisek200/spoor. It will open in your default web browser. If your browser asks whether to keep the page open in a new tab, either is fine.

**Step 2 — Save the file**

Use the download section on that page. Windows may show a message asking whether you trust the file. Since you came here from this guide, you can confirm and continue.

**Step 3 — Put it somewhere sensible**

Create a folder such as Documents\spoor and keep the downloaded file there. This makes it easy to find later and keeps your database file next to the program.

**Step 4 — Run it**

Double-click the file. Windows may show a blue "Windows protected your PC" panel. If it does, click "More info" and then "Run anyway". This panel appears for many small, independent tools and is not a sign of a problem.

**Step 5 — Leave it running**

spoor works best when it stays open in the background. You can minimise the window. It will keep collecting activity while you use your AI tools as normal.

---

## 🛠️ Your First Run

The very first time you start spoor, it creates a small file on your computer. This file is your database — the place where all your activity history is stored. It starts empty and fills up as you use your AI tools.

You do not need to set anything up. You do not need to choose a folder. spoor picks a sensible default location automatically and remembers it every time you start again.

If you want your history somewhere else later, you can simply move the file and point spoor at the new location. Your data remains yours.

Open the dashboard in your browser to see it fill up in real time. Within a minute or two of normal AI use, you should see your first entries appear.

---

## 📊 Reading the Dashboard

The dashboard is designed so you can understand it without any technical background. Here is what each part tells you.

**The overview** shows your totals for the day and the week: how many requests were made, how many tokens were used, and what the estimated cost adds up to. This is the quick "am I on track?" glance.

**The activity timeline** is a list of every request, newest first. Each row shows the time, the tool that made the request, how long it took, and the token count.

**The traces view** is for when an AI agent takes several steps to finish a job. Instead of one row, you see the whole chain laid out in order, so you can follow exactly what happened and how long each step took.

**The cost view** converts tokens into money using standard pricing for the model involved. These are estimates — useful for spotting trends and catching surprises, not for bookkeeping.

**The latency view** ranks your tools by speed. If one feels sluggish, this is where you will see it confirmed.

You can filter by date range, by tool, or by model. Nothing is hidden and nothing is locked behind a paid tier.

---

## 🔐 Privacy and Your Data

Your AI usage can reveal a lot about what you are working on. spoor treats that seriously.

Nothing is sent to any server. There is no telemetry, no analytics, no crash reporting, and no account system. The program talks only to your local files.

Your history lives in one SQLite file. That means you can inspect it, back it up to an external drive, or delete it entirely with a single action. There is no hidden copy anywhere else.

Because it is self-hosted and local-first, spoor keeps working even if the internet goes down, and it keeps working if the project ever stops being maintained. Your data does not disappear when someone else's server does.

---

## 🧩 Why Local-First Matters

Cloud observability tools are convenient, but they require you to send your prompts and responses to a third party. For personal projects, work code, or anything sensitive, that is often a deal-breaker.

spoor takes the opposite approach. It gives you the same clarity — traces, tokens, latency, cost — without the data ever leaving your machine. One small program. One file. No subscriptions, no seats, no limits on how long you keep your history.

For individuals, it is simply the easiest way to understand what your AI tools are doing. For teams who need to keep things private, it removes the biggest reason to avoid observability altogether.

---

## 🧯 Troubleshooting

**Nothing appears in the dashboard.** Make sure spoor is still running in the background, then use one of your AI tools for a minute. Activity only appears after a request has been made.

**Windows shows a security panel when I run it.** Click "More info" and then "Run anyway". This is normal for small independent applications that have not paid for a commercial certificate.

**The file disappeared.** Check the folder you saved it in. If you moved it, Windows shortcuts may point to the old location — recreate the shortcut.

**I want to start fresh.** Close spoor, delete the database file, and start it again. A new, empty file is created automatically.

**I want my history on another computer.** Copy the database file to the same relative location on the other machine. Your history comes with it.

---

## 🌱 Getting the Most Out of spoor

Run it every day. The value comes from the trend, not from a single session. After a week you will know which tools you actually reach for, which ones are quietly expensive, and where the slow spots are.

Check the cost view once a week. Small per-request costs add up fast when an agent makes dozens of calls to finish a task.

Use the traces view when something feels off. It is the fastest way to see whether an agent looped, retried, or did far more work than you expected.

Back up the database file occasionally. It is a single file — a copy takes a second and preserves months of history.

---

Keywords: claude-code, github-copilot, go, golang, llm, llm-observability, llm-observability-dashboard, local-first, monitoring, observability, opentelemetry, otlp, self-hosted, sqlite, tracing