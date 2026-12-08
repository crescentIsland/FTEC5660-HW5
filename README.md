# FTEC5660 Homework 5: A Self-Improving Analyst

An equity research desk answers questions about company annual reports in its
own **house style**. For example, it may always answer "the change in revenue"
as a percentage, or "growth over three years" as an average per year. The
house style is **not written down anywhere**. New analysts learn it by being
corrected.

In this homework your LLM analyst learns the house style the same way. You
build a **self-improving loop** (Pattern 16, Learning and Adaptation; Tutorial
11, Part 3):

```
   instructions ──► answer last quarter's questions ──► compare with the desk
        ▲                                                       │
        │ keep the new version only if it scores better         ▼
   new instructions ◄────────── an optimizer LLM reads the mistakes
```

**We grade your loop, not your instructions.** Task 1 runs your `improve()`
on a different desk (also a research desk, with the same kinds of questions)
whose house style is different. Rules you copy by hand from this desk's
answers will not help there: only a loop that really learns will.

## The data

`public_desk/` is the Harbour Equity Research desk:

| File | Questions | What it is for |
| --- | --- | --- |
| `learn.json` | 80 | last quarter's questions **with the desk's answers**: find the mistakes here |
| `check.json` | 100 | more answered questions: test a new version here before you keep it |
| `test.json` | 100 | new questions, used only at the end to print your score |

Each question is about a **real** table and its notes from a company's annual
report (from the TAT-QA dataset, see below). One item looks like this (shortened):

```json
{
  "id": "L000",
  "report": "TABLE\n | 2019 | 2018\nPackaging | 110 | 102\n...\n\nTEXT\n[1] ...",
  "question": "What was the average Packaging over 2018 and 2019?",
  "answer": 106.0
}
```

`answer` is always a number: an amount in the units of the table, or a
percentage written as a number (12.5 means 12.5%). An answer is **correct** if
it is within 0.5% of the desk's number (or within 0.01). So **do not round**:
3.0 for 3.0221 is wrong. Watch for optimizer rules like "round to one decimal".

## Setup

You need **Python 3.10 or newer** (on a Mac, the built-in `python3` may be 3.9:
install a newer Python, e.g. from python.org, and use `python3.12 -m venv .venv`).

```bash
git clone <your fork's url>
cd FTEC5660-HW5
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
echo "DEEPSEEK_API_KEY=your_key_here" > .env
python3 hw5.py --desk public_desk
```

The runner applies the learning loop, prints its final score on `test.json`,
and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per round of your loop,
- `results.csv`: every test question with your answer and the desk's answer.

A full run with a working loop takes about 5-15 minutes and about US$0.30-0.50
of DeepSeek credit.

## What you write

In `hw5.py`:

| Part | Must you change it? | What it is |
| --- | --- | --- |
| `improve(llm, llm_creative, learn, check, max_rounds)` | **yes** (`### YOUR CODE HERE`) | your self-improving loop; returns `(best_instructions, history)` |
| `INITIAL_INSTRUCTIONS` | optional | where the loop starts (do **not** write this desk's house style here) |
| `answer(llm, instructions, item)` | optional | how the analyst answers one question; e.g. ask for a formula and compute it with `calc()` |

`llm` (temperature 0) answers the questions. `llm_creative` (temperature 0.8)
is for your optimizer, which writes new instructions. Useful helpers, all
provided:

| Helper | What it does |
| --- | --- |
| `score(llm, instructions, items)` | answers every item, returns `(accuracy %, rows)`; each row has `id`, `question`, `report`, `model_answer`, `correct_answer`, `correct` |
| `mistake_text(row)` | one wrong row as text, ready for your optimizer prompt |
| `ask(llm, system, user)` | one model call, returns the reply text |
| `parse_json(text)`, `to_float(x)` | read the model's JSON reply / a number |
| `calc(formula)` | a safe calculator: `calc("(169.8 - 157.5) / 157.5 * 100")` |

Limits (set in `hw5.py`, the same when we grade): at most **5 rounds** and
**1,500 model calls** in `improve()`. After 1,500 calls the model returns empty
replies, so stop before that. One `score()` on `check.json` is 100 calls.

## Data source

The tables and their notes come from TAT-QA (Zhu et al., "TAT-QA: A Question
Answering Benchmark on a Hybrid of Tabular and Textual Content in Finance",
ACL 2021, <https://github.com/NExTplusplus/TAT-QA>), licence CC BY 4.0. The
questions and the desks' answers were written for this course.

## Homework 5 solution

### Learning loop

```mermaid
flowchart TD
    A[Score initial instructions on check] --> B[Answer learn with current best]
    B --> C[Sample mistakes across question phrasings]
    C --> D[Optimizer proposes revised instructions]
    D --> E[Score candidate on check]
    E --> F{Higher accuracy?}
    F -->|Yes| G[Keep candidate and refresh learn answers]
    F -->|No| H[Keep current instructions and reuse learn answers]
    G --> I{Continue?}
    H --> I
    I -->|Yes| B
    I -->|No| J[Score final instructions on test]
```

Each round shows the optimizer up to 18 errors, including the report, question,
predicted number, and expected number. The selector samples across question
phrasings and varies the examples by round. The optimizer compares plausible
formulas against the examples and proposes general rules. The analyst uses one
model call per question to select the operands and write a formula. The provided
calculator evaluates it, with the numeric reply as a fallback. A candidate
replaces the current version only when its check accuracy rises. The loop stops
after at most five rounds, at 100% check accuracy, when no usable mistakes
remain, or when the remaining call budget cannot cover another round.

### Public desk results

| Check accuracy | Score |
| --- | --- |
| Initial instructions | ███████████░░░░░░░░░ 56% |
| Round 1, candidate kept | ████████████████████ 100% |

The loop stopped after round 1 because the candidate answered all 100 check
questions correctly. The final instructions answered **99 of 100 test
questions (99.0%)**. Learning used 281 model calls, and the full run took
2.1 minutes. See [the round history](history.csv) and
[the final instructions](best_instructions.txt).

The optimizer learned to express ordinary changes as percentages relative to
the starting value, multi-year growth as a compound annual growth rate, and
changes in a share as percentage-point differences. The specific formulas
state the starting-year denominator and preserve the sign. One wording issue
is that the summary rule says “share” questions yield percentage points.
The specific rule correctly applies to a **change** in share. A single
year's share would instead be a percentage.

The remaining error was **T067**, which asked for the change in cash flows
from operating activities from 2018 to 2019. Applying the learned rule to
the two values gives `(47112 - 60710) / 60710 * 100 ≈ -22.3983`. The runner
recorded an empty answer, so the question received zero credit. The answer
function returns no value when it cannot obtain a finite number from either
the formula or the numeric fallback. The results file records the parsed
answer, so it does not establish which part of the model reply failed.

## Self-reflection

### Spell out what a good answer means

A question about a change in revenue can reasonably produce either an amount
or a percentage. I want to make the audience, units, and expected form of the
answer explicit when I know them. When the convention is unclear, I would ask
the AI to show how each interpretation changes the result. I can then choose a
convention and explain it to someone else.

### Treat feedback as evidence

A wrong number can come from a misread row, an arithmetic slip, or a different
interpretation of the question. I would ask the AI to trace its answer back to
the table and compare its formula with the expected result across several
examples. I would use separate questions to decide whether the proposed
correction generalizes.

### Keep decisions auditable and reversible

The learning loop lets me inspect what changed and return to an earlier
version. In my own work I would keep the relevant inputs, assumptions, and
validation results alongside any consequential AI-assisted decision. I would
delegate repetitive calculations and review the source figures and proposed
interpretation before sharing a result.

### Practice the judgment I want to keep

For a task I am still learning, I would solve a few examples myself and compare
my reasoning with the AI's. If I disagree with its result, I want to be able to
point to the exact row, sign, or assumption that explains the difference.
Building this agent gives me a concrete habit to carry forward. I can turn an
intuitive judgment about quality into a check another person can reproduce.
