# GATE Progress Tracker 2027: Free, Open-Source GATE CS Study Planner

**A free, open-source web app to plan, time and track your GATE CS 2027 preparation.** See how much of the syllabus is done, how far behind or ahead you are, and what to study each day. Start a study timer, practise PYQs, and open an AI tutor with that day's lesson already written for you. No sign-up, no ads, no server. Your progress stays on your own device.

**[Open the tracker](https://codebymario.github.io/gate-progress-tracker/)** · Built by [AbhiHub](https://abhihub.edu.eu.org) · Made with the help of [Claude](https://claude.ai)

![GATE CS 2027 progress tracker dashboard showing today's mission, days to exam, backlog and burn-down chart](docs/dashboard-desktop.png)

## Why this GATE preparation tracker

Most GATE planners are a static PDF or a spreadsheet you have to maintain. This one does the work for you:

- **One decision a day.** The page opens on today's mission with a single button. Everything else is a tap away in the menu.
- **It records your time.** Press Start study session and the hours are added to that day when you stop.
- **It teaches with you.** One tap builds the day's lesson as a prompt and opens an AI tutor, so you start learning instead of searching for resources.
- **It keeps you honest.** A burn-down chart compares your actual progress with the plan, so a slipped day shows up the same day.
- **It keeps you going.** Streaks, achievement pop-ups and a progress ring reward finished days.

## Features

| Feature | What it does |
|---|---|
| Today's mission | Shows the day's topic, PYQ target and a Mark done button, with your oldest overdue days listed under it. |
| Study timer | Start, pause and stop a study session. Stopping adds the time to that day's hours. It survives a page reload and pauses itself if the page was closed. |
| Study with AI | A button on every day. It downloads that day's lesson as a Markdown file (for example `5-dec-pds.md`), copies it, and opens the AI you choose. |
| Study room | PYQ practice from [practicepaper.in](https://practicepaper.in/gate-cse/) inside the page, plus Claude, ChatGPT, Perplexity and Gemini tabs. |
| PYQ logging | After practising, add how many you tried and got correct. It updates that day's count and accuracy. |
| Achievements | A pop-up with confetti for streaks, 25/50/75% of the plan, PYQ counts, mocks, a target score, each subject cleared and the full syllabus. |
| Navigation | A sticky menu: Today, Study room, Days, Progress, Insights, Share, Settings. |
| Burn-down chart | Planned vs actual hours remaining, with a marker for today. |
| Weekly hours | Planned vs actual study hours for each week. |
| Mock score trend | Log full-mock scores and compare them with your target score (default 60). |
| All-days grid | One square per day: done, partial, skipped, overdue or upcoming. |
| Daily log | Hours studied, PYQs tried and correct, confidence out of 10, aptitude done, status and notes. |
| Mistake types | Tag errors as Concept, Calculation, Misread, Time or Silly, then see which kind costs you most. |
| Weak topics | Flags topics with PYQ accuracy under 60%, confidence of 5 or lower, or a partial or skipped status. |
| Subjects | Progress, hours left and marks weight for each subject. |
| Re-plan | Moves every unfinished day forward from today, and undoes it if you change your mind. |
| Share card | Draws a progress image for Instagram as a 4:5 post or a 9:16 story, in Navy, Amber or Light. |
| Backup | Export and import your progress as a JSON file. |

![GATE progress tracker on a phone](docs/dashboard-mobile.png)

## Study with AI

Every day has a **Study with AI** button. Pick a model and the tracker:

1. Builds that day's lesson as a Markdown prompt, named by date and subject (`20-dec-coa.md`).
2. Downloads the file and copies the text to your clipboard.
3. Opens the AI. If the site supports it, the prompt is already in the chat box.
4. Starts your study timer if it is not already running.

The prompt tells the AI to act as your GATE CS tutor and to teach one sub-topic at a time. It asks you one question at a time, waits for your answer, names your mistake type, and ends with a score and a list of weak topics. Mock days and final-revision days get their own instructions. If you have logged hours, accuracy, confidence or notes for that day, they are included so the tutor knows where you stand.

| Models | Opens with the prompt already filled in | You paste the prompt yourself |
|---|---|---|
| Global | ChatGPT, Claude, Perplexity, Grok, Microsoft Copilot, Mistral Le Chat | Gemini, DeepSeek, Meta AI |
| India | | Sarvam Indus, BharatGPT |

Browsers do not let a page type into another site, and sites that offer no pre-fill link cannot be filled automatically. For those, the prompt is on your clipboard when the site opens. Very long prompts are also pasted rather than pre-filled.

To add or remove models, edit the `AI_MODELS` list at the top of the script in `index.html`.

### The Study room

Open **Study room** from the menu.

- **PYQ practice** loads the topic-wise practice site inside the page. If it stays blank, the site does not allow embedding, so use the "Open in a new tab" link under it.
- **Claude, ChatGPT, Perplexity and Gemini** do not allow themselves to be shown inside other pages. They open in a side window next to the tracker, and picking another tab reuses that same window. Your browser may ask you to allow pop-ups the first time. On a phone they open as a normal tab.

## The GATE CS 2027 study plan

The built-in plan has **57 days from 3 December 2026 to 28 January 2027**: about 6 hours of study plus 30 minutes of aptitude each day. It covers the full syllabus, then full mock papers and final revision.

| Subject | Plan days | Average marks* |
|---|---|---|
| Programming and Data Structures | 6 | 12 |
| Algorithms | 5 | 9 |
| Computer Organization and Architecture | 4 | 9.5 |
| Operating Systems | 5 | 9.5 |
| Computer Networks | 3 | 8.5 |
| Engineering Mathematics | 3 | 8.5 |
| Theory of Computation | 3 | 6 |
| Databases | 3 | 6 |
| Digital Logic | 2 | 6 |
| Compiler Design | 2 | 5.5 |
| Discrete Mathematics | 1 | 4.5 |
| Mock tests and analysis | 14 | n/a |
| Final revision | 6 | n/a |

\*Average marks per subject across the official GATE 2026 CS-1 and CS-2 papers, 85 technical marks in total. This shows where marks live. It is not a score prediction.

### GATE 2027 dates

GATE 2027 is conducted by IIT Madras on 6, 7, 13, 14, 20 and 21 February 2027, and results are due on 19 March 2027. Your CS paper's slot is known only from your admit card. The tracker counts down to 6 February by default, and you can change the exam date in Settings.

## How to use it

1. Open the tracker and read today's mission.
2. Press **Start study session** (or **Study with AI**, which starts it for you).
3. Study, then press **Stop and save**. Your time is added to the day.
4. Tap **Mark done**. Open **Notes and log** to record PYQs and confidence.
5. If you fall behind, check **Days behind**, or use **Re-plan from today** in Settings.
6. Log your scores on the mock days to see your trend against your target.
7. Share your progress card, and export a backup every week.

## Your data and privacy

- Progress, timer and sessions are saved in your browser's local storage as you go. Nothing is uploaded to any server of ours.
- There are no accounts, tracking cookies or analytics scripts.
- The page loads fonts from Google Fonts. The PYQ practice site loads only when you open the Study room.
- **Study with AI sends data to the AI you choose, and only when you click it.** The lesson prompt can include your logged hours, accuracy, confidence and notes for that day. Do not write anything in your notes that you would not want to send to that AI.
- Clearing site data erases your progress, and the data does not move between devices on its own. Use **Export backup** and **Import backup** to move it.

## Run it yourself or host it on GitHub Pages

The whole app is one file, `index.html`, with no build step.

```bash
git clone https://github.com/CodeByMario/gate-progress-tracker.git
cd gate-progress-tracker
# open index.html in any browser, or serve it locally:
python3 -m http.server 8000
```

To publish it:

1. Push the files to a GitHub repository, with `index.html` in the repo root.
2. Go to **Settings → Pages** and deploy from the main branch.
3. Optional: to use your own domain, add a `CNAME` file containing only that domain, and update the canonical link, `og:url`, image links and `sitemap.xml`.

## Contributing

This project is open source, and you are welcome to change it. Fork it, adapt it for your own branch or exam, fix bugs or add features.

- **Report a bug or suggest a feature:** open an [issue](https://github.com/CodeByMario/gate-progress-tracker/issues).
- **Send a change:** fork the repository, make your edit in `index.html`, check it in a browser, and open a pull request with a short description.
- **Good first ideas:** plans for other GATE branches, more AI models, a Hindi interface, a dark/light theme switch, or a cleaner way to pick the PYQ topic.

Please keep the app a single file with no build step and no tracking, so it stays easy to host and to trust.

## Frequently asked questions

**What is a GATE progress tracker?**
It is a planner that shows how much of your GATE preparation is done and how much is left. This one covers a day-by-day GATE CS 2027 plan with study hours, PYQs, mock scores, backlog and streaks.

**Is it free?**
Yes. There is no sign-up and no payment.

**Does it work on mobile?**
Yes. It is built for small screens, and you can add it to your home screen from your browser menu.

**Do I need an account with an AI service for Study with AI?**
You use whichever AI site you already have access to. This tracker does not call any AI itself. It writes the prompt and opens the site for you, so you may need to sign in there.

**Why are some AI sites not shown inside the page?**
ChatGPT, Claude, Perplexity and Gemini block being embedded in other sites. They open in a side window instead.

**Can I use it for GATE branches other than CS?**
The plan and the marks weights are for GATE CS. The tracking tools work for any plan, but you would need to edit the task list in `index.html`.

**Can I change the plan?**
Yes. The 57 days are a list in the page's script. Edit the dates, titles and minutes, and keep each day's `id` the same so saved progress still matches.

**Will it predict my GATE score?**
No. The marks counter shows where marks sit in the paper. It is a motivation tool and not a forecast.

## Related searches

GATE progress tracker, GATE CS 2027 study planner, GATE preparation tracker, GATE daily study plan, GATE CS syllabus tracker, GATE PYQ tracker, GATE mock test score tracker, GATE 2027 timetable, GATE study timer, GATE AI tutor.

## About AbhiHub

[AbhiHub](https://abhihub.edu.eu.org) is an EdTech platform that builds tools around how students already study, so students do not have to adapt to the tool. This tracker is a free side project from the same team, built with the help of Claude, Anthropic's AI assistant.

## License

Released under the MIT License. See the `LICENSE` file.

If it helped you, star the repository and share it with a friend who is preparing for GATE.
