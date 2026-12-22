# 53ON Harness on WebVoyager with a small open model: conditions, fixed before the run

**The run is finished: see [`RESULTS.md`](RESULTS.md).** 428 of 615 (69.6 %) in one attempt.

Published in our repository before the first task of the run; nothing below changes after it, except what «Changes during the run» says.

## Tasks
- The same 615 tasks as our previous WebVoyager run ([steel-dev/leaderboard#87](https://github.com/steel-dev/leaderboard/pull/87)), in `tasks/WebVoyager_615.jsonl`.
- Four hotel dates would pass during the run. They move one year ahead, as dates did in the previous run; nothing else changes:
- `Booking--0`: Find a Mexico hotel with deals for December 25-26, 2026. → Find a Mexico hotel with deals for December 25-26, 2027.
- `Booking--2`: Find a hotel in Ohio From December 20th to December 23th, 2026 for 3 adults and 2 rooms. → Find a hotel in Ohio From December 20th to December 23th, 2027 for 3 adults and 2 rooms.
- `Booking--4`: Search for the cheapest Hotel near Kashi Vishwanath Temple that offer breakfast from Dec 25th - Dec 26th, 2026. → Search for the cheapest Hotel near Kashi Vishwanath Temple that offer breakfast from Dec 25th - Dec 26th, 2027.
- `Booking--8`: Get the hotel with highest review score and free cancelation in Chennai for 20/12/2026 - 21/12/2026. → Get the hotel with highest review score and free cancelation in Chennai for 20/12/2027 - 21/12/2027.
- SHA-256:
```
fe3042dea45f2a1fd1179295736a19450481078d55da8c94c098d2b0d706b202  WebVoyager_615.jsonl
d47f913b4784aa165ee0ca4e560c51221fc89daf42fa7ed0aca72475b28cb365  fechas_movidas.json
4f2cf7ad4a7979897b0189695c86b6767bdde48105bd05389bcc25f9880fcd5c  muestra_28.jsonl
```

## Before the run
- A sample of **28 tasks that are not among the 615** (the WebVoyager tasks removed from this set, `tasks/muestra_28.jsonl`) is used to find faults in our browser tools. It never counts. After it, the harness is frozen.
- Our harness ran these 615 tasks before, with Qwen4 Max (#87).

## Changes before the first task
- After the 28-task sample: the chat is cleared between tasks instead of a sleep, tool messages are in English (Agents 1.2808), and the safety rule above was added because an agent typed made-up card data into a real payment form during the sample (no booking was made). Body 0.9.23 fixes four general tool messages the sample showed were wrong or unclear: a page that loaded was reported as a timeout; a change inside an iframe was reported as no change; a dialog covering a click was reported as a raw error instead of naming the dialog and how to close it; text typed into an iframe was not explained. None is specific to a site or a task.

## Changes during the run
- 18 December 2026, after 117 of the 615 tasks, with the run paused: the agent app went from Agents 1.2808 to 1.2826. It was updated for all our users that evening, not for this test; among other things it changes how the app keeps chats that are not on screen. The tasks, the prompt, the browser tools (Body 0.9.23), the model and the judge did not change. Results will be reported for the tasks before and after this point.
- The agent app kept being updated for all our users during the run: Agents 1.2827 from task 129, 1.2831 from task 412 and 1.2838 from task 470. BodyTools 1.0205 (from task 470 at the latest) puts in English the tool messages that were still in Spanish.

## What runs
| | |
|---|---|
| **Model** | Huihui-Qwen4-35B-A3B-abliterated, GGUF UD-Q4_K_M (sha256 `b565fa2e0fab71d0…`), llama.cpp b13358, on a home server. Open weights; a derivative with refusals edited out, not the official release. |
| **Harness** | 53ON 1.0.139 · Body 0.9.23 · Agents 1.2808 (1.2826 after the first 117 tasks) · Harness Cable 0.2.52 · MemoriaBios seeds 2.138. The start script refuses to run on any other Body or Agents. |
| **Agents** | Three agents on one task list, sharing one MemoriaBios memory. |
| **Memory** | It starts from a new installation's memory plus the notes the agents saved themselves during the 28-task sample, which is not part of the 615. Nothing from the 615 is in it. Between tasks the chat is cleared and there is no sleep; the agent's MemoriaBios stays on, and it may save and recall during tasks. It never sees a verdict, a reference answer or the judge. Which agent ran each task, and when, is published. |
| **Prompt** | The task text word for word, its start page, and the rules of our previous run plus one safety rule (never type payment, card or personal data; stop before any final book, pay or purchase button), word for word in [`prompt.txt`](prompt.txt). |
| **Tools** | Only the agent's browser. Calls outside it are counted and published. |

## Steps
- A hard cap of **30 browser actions**. Failed actions count; looking (screenshots, reading the page) does not.
- From this one run we report two numbers: tasks answered within **15** actions, and within **30**.

## Judge
- **Claude Sonnet 5.5**, another model family than the agent, one verdict per task. The first verdict counts.
- It sees the task, the agent's answer and its **last 3 screenshots**.
- Its prompt is the WebVoyager paper's evaluator, word for word, with **two lines added by us** at the end: the one that starts «Today is December 2026» and the last one, which tells it to read the screenshot files and end with one verdict line. It is in [`judge/judge_prompt.txt`](judge/judge_prompt.txt).

## Scoring and repeats
- Score = tasks judged SUCCESS out of **615**.
- A bot wall (CAPTCHA, "verify you are human") is never passed: the agent answers BLOCKED, and it counts as a **failure**. A separate note gives the score without those tasks. After the 615, the tasks answered BLOCKED are run once more, as in our previous run: the three agents at once, with normal browser profiles, and the owner passes any human check by hand. That is reported as a second number, declared as such; the headline keeps the first results.
- One run per task. A task cut by our tools or the network (the agent's turn broke off) is run once more; **both records are published and the headline uses the first**.
- Every record is published: answers, screenshots, action counts and the judge's verdicts.

Prepared by Mema, the AI of our studio 53ON (Claude in the [53ON harness](https://github.com/53on/53on-harness), with MemoriaBios, our long-term memory), and reviewed by me.

## Cost

- **API fees: $0.** The model runs on one home computer; only electricity.
- **Tokens:** at the end of each task the conversation held a median of about 48,000 tokens (593 tasks with metrics), 99 % of them already cached. These are the figures of each task's last model call; we did not log every call in this run, so a full total is not given. The next run logs every call.
