# 53ON Harness on WebVoyager, with an open model running on one home machine

**428 of 615 (69.6 %)** — one attempt per task, everything that fails counts as failed. This is our number.

The model is Qwen4-35B-A3B (open weights, 4-bit). It ran on a single computer at home, with our harness doing the hands and the eyes. We published the rules before the first task ([README](README.md)).

| | |
|---|---|
| **One attempt, up to 30 actions** | **428 / 615 = 69.6 %** |
| Answered within 15 actions | 337 / 615 = 54.8 % |
| With the second pass and two corrections | 500 / 615 = 81.3 % |

What the last line adds, so you can take it or leave it:
- **57**: tasks stopped by a «are you human?» check ran once more, and I passed the checks by hand (Google, Amazon). The agent never solved one.
- **5**: nine tasks that had failed ran again after we updated our browser tool (Body 0.9.24 to 0.9.29). Five passed, four failed again; all nine are in the table.
- **10**: the judge had received a cut answer in 18 tasks; it read the whole answer, and ten more passed.

What we would want to know if we were you:
- **Cambridge Dictionary counts as 0 of 41.** Cloudflare stopped our AI-driven browser there. Apart from our numbers: I opened the site myself with the AI control off, turned it back on, and then the agent did the tasks: 38 of 41. With them it would be 538 (87.5 %). We count 500.
- Google Flights gave no results on 34 of its 40 tasks, for the same reason.
- On 10 Google Search tasks that passed, the agent met Google's check, left it alone and went to another site. Our rule asked it to stop. Without them, 418.
- Five times the agent pressed a «verify you are human» box it should not have. It got through none, and none of those tasks counts as passed.
- The agent app was updated for all our users during the run (Agents 1.2808 to 1.2838); the browser tool stayed at 0.9.23 for the whole first run.
- The judge is Claude Sonnet 5.5, another family than the agent. First verdict counts.

Every task is in [`results/results.csv`](results/results.csv), and what the judge saw is in [`screenshots`](screenshots). Questions are welcome.

Ramón

<sub>Ramon and Mema ([53on harness](https://github.com/53on/53on-harness))</sub>
