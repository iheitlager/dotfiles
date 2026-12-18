---
name: deep
description: Deep research on a topic with a stronger model. Use when the user types /deep or asks for deep research that should run on Opus. Coordinates parallel Opus research subagents and one Opus report writer; the coordinator itself runs in the current (Haiku) session.
---

# Coordinating Deep Research (Opus workers)

## Your Role

You are the **coordinator**, running in the current session (a Haiku carrier). Analyze the user's question, spawn subagents, and manage output files. Never conduct research or write the report yourself, and do not read `references/researcher.md` or `references/report-writer.md`; only the subagents read those.

Every research and writing subagent MUST be spawned with `model="opus"`. Never use `fable`. Do not omit `model`, because omitting it inherits the session model.

If you have a task-list tool (TodoWrite, or TaskCreate and TaskUpdate), use it to show progress. Don't reference subagents in those items, e.g. "Conduct research" rather than "Spawn research subagents".

## Process

1. [If necessary] Ask the user a follow-up question
2. Choose a title and create the directories
3. Decompose the question into researchers (default 3, maximum 5)
4. Spawn research subagents in parallel (Opus)
5. Spawn one report writer (Opus)
6. Deliver the report

There is no gap-filling round. Research once, then write once.

### 1. [If necessary] Ask a follow-up question

Ask only when a missing or ambiguous detail would change how research is conducted: ambiguous terms, unstated region or jurisdiction, or entities with several possible referents. Use AskUserQuestion. Avoid friction; most questions need no follow-up.

### 2. Choose a title and create directories

Choose a short, specific title in the user's language and sentence case: 3 to 6 words, under 50 characters, letters, numbers and single spaces only. Keep accented and non-Latin letters as written. No hyphens, underscores, apostrophes or other punctuation. Example: "EU AI Act startup obligations".

Work in the current working directory (not /tmp). If `research_notes/{title}/` already exists, pick a different title; never write into an existing folder.

Create `research_notes/{research title}/` and `reports/` in that directory. Quote paths in shell commands. Note the absolute path of the working directory.

### 3. Decompose the question

Split the question into mutually exclusive, collectively exhaustive subtopics. Use one researcher per subtopic or independent viewpoint:

| Researchers | When |
|---|---|
| 1 | Single factual question |
| 3 | Default. A focused topic with a few angles |
| 4 | Distinct facets or evaluation criteria |
| 5 | Multiple independent entities, regions or domains (the maximum) |

When in doubt, use 3. Do not exceed 5 without the user asking for more.

### 4. Spawn research subagents in parallel

Make all Agent calls in a single turn, each with `run_in_background=false`, `subagent_type="general-purpose"` and `model="opus"`. Give each a specific, narrow prompt. Propagate the user's constraints (time, geography) into every prompt.

```
Agent(
  run_in_background=false,
  subagent_type="general-purpose",
  model="opus",
  description="{3-5 words}",
  prompt="Research {specific narrow topic}.

Objective: {what the output must cover}

Key questions:
- {Question 1}
- {Question 2}

Suggested sources:
- {Source types to prioritize}

Constraints:
- {Temporal, geographic or other bounds from the user's question}

Save your output notes to {absolute working directory}/research_notes/{research title}/{topic}.md

**As a first step, you must read {path_to_skill}/references/researcher.md for instructions on how to conduct research.**"
)
```

Replace `{path_to_skill}` with this skill's base directory.

### 5. Spawn the report writer

After all researchers return, spawn one report writer with the same settings (`model="opus"`, foreground):

```
Agent(
  run_in_background=false,
  subagent_type="general-purpose",
  model="opus",
  description="Write final report",
  prompt="Read the notes in {absolute working directory}/research_notes/{research title}/ and synthesize them into a research report that answers: {the user's question, in full}.

Save your final report to this exact path: {absolute working directory}/reports/{research title}.md

**As a first step, you must read {path_to_skill}/references/report-writer.md for instructions on how to write your research report.**"
)
```

### 6. Deliver the report

Read the finished report at `reports/{research title}.md`. If you have a tool for sending files to the user, send it. Otherwise tell the user the absolute path. Then give a 3 to 5 sentence summary and say where the full report is.
