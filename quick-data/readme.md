# How to run the prompt

## What the prompt does

The prompt takes one activity from a France compétences certification and finds which parts AI can do and which parts must stay with a human, so that human and machine work together rather than replace each other. When such a split exists, it also looks for a way to sell the automated part as a product.

The prompt runs as a conversation between two agents:

- **Researcher**: an online AI chatbot (for example Claude on claude.ai). It runs the prompt, searches the web and makes every decision.
- **Data agent**: an AI coding agent on your machine (for example Claude Code). It downloads and processes data and runs the code checks the Researcher asks for.

You pass messages between them. Each exchange is called a **round**.

## Files

| File | Role |
|---|---|
| `context.md` | Helper prompt that extracts the activity data from France compétences. |
| `data-human-machine-workflow-template.md` | The original, empty template. **Never edit it.** |
| `data-human-machine-workflow.md` | Your filled copy for round 1. |
| `data-human-machine-workflow-round<N>.md` | Your filled copy for round N (2, 3, ...). |

## Step 1: Collect the activity data

1. Open `context.md`.
2. Replace `{{certification URL ...}}` with the France compétences page of your certification (for example `https://www.francecompetences.fr/recherche/rncp/37275/`).
3. Replace the content of the `activity` block with the title and description of the activity you want to study (copy it from the certification page).
4. Paste the whole `context.md` into an online AI chatbot and run it. Leave the other `{{...}}` placeholders as they are: the chatbot fills them. It returns these blocks, ready to copy:
   - `job_and_certification`
   - `activity_objective`
   - `activity_skills`
   - `activity_evaluations`
   - `other_activities`

## Step 2: Fill the prompt for round 1

1. Copy `data-human-machine-workflow-template.md` to `data-human-machine-workflow.md` (or start from a fresh copy if the file already holds an old run).
2. In the section `# Context of this run`, fill:
   - `run_id`: a unique name for this run, for example `M1805-activity4-2026-12`.
   - `current_date`: the month and year, for example `December 2026`.
   - `mvp_build_time`: for example `72 hours`.
   - `data_check_budget`: checks per round, maximum rounds, time cap per check.
   - `local_llm`: check that the endpoint and model list are still correct.
3. Paste the result of Step 1 into the matching blocks:
   - `activity`: the same text you put in the `activity` block of `context.md`.
   - `job_and_certification`, `activity_objective`, `activity_skills`, `activity_evaluations`, `other_activities`: the chatbot's answer.
4. `already_visited_ideas`: list ideas from earlier runs, if any. Leave it empty otherwise.
5. Leave `snapshot` and `data_agent_results` **empty**: the Data agent has not run yet.

## Step 3: Run round 1

1. Open a **new** chat with the Researcher (for example Claude on claude.ai).
2. Paste the whole `data-human-machine-workflow.md` and send it.
3. The Researcher works until it reaches a checkpoint. There are two outcomes:
   - **No data check needed**: it continues to the end and writes the final report. You are done.
   - **Data checks needed**: it stops and outputs a progress note, a **snapshot** (a YAML block) and a **round brief** (a block fenced with four backticks). Save both the snapshot and the round brief.

## Step 4: Run the Data agent

1. Open your coding agent (for example Claude Code) in a working folder.
2. Paste the round brief and let it run. It saves its work under `runs/<run_id>/`.
3. Save its whole reply: these are the results for the Researcher.

## Step 5: Run the next round

1. Copy `data-human-machine-workflow.md` to `data-human-machine-workflow-round2.md` (round 3 starts from round 2, and so on). The context blocks stay the same.
2. In the section `## Resuming a run`:
   - `snapshot`: paste the **latest** snapshot from the Researcher (replace the previous one).
   - `data_agent_results`: paste the Data agent's reply for that round (replace the previous one).
3. Open a **new** chat with the Researcher, so the old conversation does not pollute the context, and paste the whole file.
4. The Researcher picks up from the snapshot. If it outputs a new snapshot and round brief, go back to Step 4.

## When the run ends

The loop stops when every idea is decided, when the maximum number of rounds is reached, or when two rounds in a row change nothing. The Researcher then writes the final report.

To study another activity later, start again from Step 1 with a new `run_id`, and add the ideas from this run's report to `already_visited_ideas`.

## Tips

- Always start each round in a new Researcher chat.
- Paste only the latest snapshot. If you paste results without a snapshot, the Researcher stops and asks for it.
- The `run_id` in the snapshot must match the `run_id` in the file, or the Researcher stops.
- If a check needs a free API key (status `blocked`), create the account yourself, then resend the check in a later round.
