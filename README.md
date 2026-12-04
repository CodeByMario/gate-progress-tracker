# GATE Progress Tracker 2027: Free GATE CS Study Planner and Daily Tracker

**A free, open web app to plan and track your GATE CS 2027 preparation.** See how much of the syllabus is done, how far behind or ahead you are, and what you need to study each day to finish before the exam. No sign-up, no ads, no server. Your progress stays on your own device.

**[Open the tracker](https://codebymario.github.io/gate-progress-tracker)** · Built by [AbhiHub](https://abhihub.edu.eu.org)

![GATE CS 2027 progress tracker dashboard showing today's mission, days to exam, backlog and burn-down chart](docs/dashboard-desktop.png)

## Why this GATE preparation tracker

Most GATE planners are a static PDF or a spreadsheet you have to maintain. This one does the maths for you:

- **It shows the burden.** Hours left, days left, backlog in days and the hours per day you now need to catch up.
- **It keeps you honest.** A burn-down chart compares your actual progress with the plan line, so a slipped day is visible the same day.
- **It keeps you going.** Streaks, milestone badges, a "marks unlocked" counter and a progress ring reward finished days.
- **It is built for one decision a day.** The page opens on today's mission with one button, and everything else is a tap away.

## Features

| Feature | What it does |
|---|---|
| Today's mission | Shows the day's topic, PYQ target and a Mark done button, with your oldest overdue days listed under it. |
| Burn-down chart | Planned vs actual hours remaining, with a marker for today. |
| Weekly hours | Planned vs actual study hours for each week. |
| Mock score trend | Log full-mock scores and compare them with your target score (default 60). |
| All-days grid | One square per day: done, partial, skipped, overdue or upcoming. |
| Daily log | Hours studied, PYQs tried and correct, confidence out of 10, aptitude done, status and notes. |
| Mistake types | Tag errors as Concept, Calculation, Misread, Time or Silly, then see where marks leak. |
| Weak spots | Flags topics with PYQ accuracy under 60%, confidence of 5 or lower, or a partial or skipped status. |
| Subject board | Progress, hours left and marks weight for each subject. |
| Marks unlocked | Finishing a subject's days fills a counter out of 85 technical marks. |
| Milestones | Badges for streaks, PYQ counts, mocks, subjects cleared and the full syllabus. |
| Re-plan | Moves every unfinished day forward from today, and undoes it if you change your mind. |
| Share card | Draws a progress image for Instagram as a 4:5 post or a 9:16 story, in Navy, Amber or Light. |
| Backup | Export and import your progress as a JSON file. |

![GATE progress tracker on a phone](docs/dashboard-mobile.png)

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

GATE 2027 is conducted by IIT Madras on 6, 7, 13, 14, 20 and 21 February 2027, and results are due on 19 March 2027. Your CS paper's slot is known only from your admit card. The tracker counts down to 6 February by default, and you can change the exam date in Settings and tools.

## How to use it

1. Open the tracker and read today's mission.
2. Study, then tap **Mark done**. Open **Notes and log** to record hours, PYQs and confidence.
3. If you fall behind, check the backlog card, or use **Re-plan from today** in Settings and tools.
4. Log your scores on the mock days to see your trend against your target.
5. Share your progress card, or export a backup every week.

## Your data stays on your device

- Progress is saved in your browser's local storage as you type. Nothing is uploaded.
- There are no accounts, tracking cookies or analytics scripts. The only outside request is for the page fonts, which load from Google Fonts.
- Clearing site data erases your progress, and the data does not move between devices on its own. Use **Export backup** and **Import backup** to move it.

## Run it yourself or host it on GitHub Pages

The whole app is one file, `index.html`, with no build step.

```bash
git clone https://github.com/codebymario/gate-progress-tracker.git
cd gate-progress-tracker
# open index.html in any browser, or serve it locally:
python3 -m http.server 8000
```

To publish it:

1. Push the files to a GitHub repository, with `index.html` in the repo root.
2. Go to **Settings → Pages** and deploy from the main branch.
3. Optional: to use your own domain, add a `CNAME` file containing only that domain, and update the canonical link, `og:url`, image links and `sitemap.xml`.

## Frequently asked questions

**What is a GATE progress tracker?**
It is a planner that shows how much of your GATE preparation is done and how much is left. This one covers a day-by-day GATE CS 2027 plan with study hours, PYQs, mock scores, backlog and streaks.

**Is it free?**
Yes. There is no sign-up and no payment.

**Does it work on mobile?**
Yes. It is built for small screens, and you can add it to your home screen from your browser menu.

**Can I use it for GATE branches other than CS?**
The plan and the marks weights are for GATE CS. The tracking tools work for any plan, but you would need to edit the task list in `index.html`.

**Can I change the plan?**
Yes. The 57 days are a list in the page's script. Edit the dates, titles and minutes, and keep each day's `id` the same so saved progress still matches.

**Will it predict my GATE score?**
No. The marks counter shows where marks sit in the paper. It is a motivation tool and not a forecast.

## Related searches

GATE progress tracker, GATE CS 2027 study planner, GATE preparation tracker, GATE daily study plan, GATE CS syllabus tracker, GATE PYQ tracker, GATE mock test score tracker, GATE 2027 timetable.

## About AbhiHub

[AbhiHub](https://abhihub.edu.eu.org) is an EdTech platform that builds tools around how students already study, so students do not have to adapt to the tool. This tracker is a free side project from the same team.

If it helped you, star the repository and share it with a friend who is preparing for GATE.
