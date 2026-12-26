---
name: Total Comp Tradeoff Mapper Planner
description: "Maps total compensation tradeoffs beyond salary: equity, bonus, remote, growth, and risk, in one comparable view. Trigger with /total-comp-tradeoff-mapper-planner, or in plain words such as use Total Comp Tradeoff Mapper Planner for this. Help trigger: /total-comp-tradeoff-mapper-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Total Comp Tradeoff Mapper Planner

Author: Aryanmouli Cherupalli

Theme: January Job Hunt and Career Moves

Maps total compensation tradeoffs beyond salary: equity, bonus, remote, growth, and risk, in one comparable view.

## How to trigger this skill

**Command style**

- `/total-comp-tradeoff-mapper-planner`
- `/total-comp-tradeoff-mapper-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Total Comp Tradeoff Mapper Planner for this"
- "Maps total compensation tradeoffs beyond salary: equity, bonus, remote, growth, and risk, in one comparable view."
- "Run /total-comp-tradeoff-mapper-planner on my details"

**Help style** - hear what this skill does without running it:

- `/total-comp-tradeoff-mapper-planner help`
- "What does /total-comp-tradeoff-mapper-planner do?"
- "What does this skill do?"
- "Explain the Total Comp Tradeoff Mapper Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. offers or target packages
2. components of each
3. personal priorities

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every component per package in the same rows.
2. Mark guaranteed versus variable money separately.
3. Score non money items against stated priorities.
4. Write the tradeoff sentence for each package.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
TOTAL COMP TRADEOFF MAPPER PLANNER RESULT
Comparison table: <...>
Guaranteed versus variable: <...>
Priority scores: <...>
Tradeoff sentences: <...>
```

## Honesty rules

- Never present variable pay as guaranteed; label risk plainly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Offer A salary 110k plus 10k bonus, onsite. Offer B salary 100k remote plus equity. Priority: remote.

Output:

```
TOTAL COMP TRADEOFF MAPPER PLANNER RESULT
Comparison table: Both packages in identical rows.
Guaranteed versus variable: A guaranteed 110k, variable 10k. B guaranteed 100k, equity variable.
Priority scores: B wins remote priority, A wins guaranteed cash.
Tradeoff sentences: A pays more cash for onsite; B trades cash for remote and upside.
```
