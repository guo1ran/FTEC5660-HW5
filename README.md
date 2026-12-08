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

The runner evaluates the final instructions on `test.json` and writes:

- `best_instructions.txt`: the instructions your loop kept,
- `history.csv`: one row per scored revision,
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
    A["Score initial instructions on check.json"] --> B{"Another attempt allowed?"}
    B -->|Yes| C["Sample learn.json mistakes or reuse cached sample"]
    C --> D["Optimizer proposes instructions"]
    D --> E["Score revision on check.json"]
    E --> F{"Higher check score?"}
    F -->|Yes| G["Keep revision and clear cached mistakes"]
    G --> B
    F -->|No| H["Keep current instructions and retry with cached mistakes"]
    H --> B
    B -->|No| I["Return best instructions"]
    C -->|No usable mistakes| I
    D -->|Empty reply| I
    I --> J["Runner scores test.json"]
```

I first score the initial instructions on the check set. To build feedback, I
score the current instructions on the learning set and take up to two wrong
numeric answers per question type. Each example includes the report, question,
analyst's answer, and reference answer. The optimizer uses those examples to
compare plausible formulas and checks the denominator, sign, units, elapsed
years, and precision before proposing a complete set of instructions. I keep
a revision only when its check accuracy is strictly higher. A rejected
revision leaves the current instructions in place, so the next attempt can
reuse the same mistakes and tell the optimizer what was already tried. The
loop stops after at most five attempts or earlier when it reaches a perfect
check score, has no usable mistakes, lacks enough model calls for another
round, or receives an empty optimizer response. The analyst reads one
question and report per call and returns a single numeric answer in JSON.

### Public desk results

```mermaid
xychart-beta
    title "Check accuracy by round"
    x-axis ["Initial", "Round 1", "Round 2", "Round 3"]
    y-axis "Accuracy (%)" 0 --> 100
    line [56, 66, 76, 99]
```

| Check evaluation | Accuracy | Decision |
| --- | ---: | --- |
| Initial instructions | 56% | Starting point |
| Round 1 | 66% | Kept |
| Round 2 | 76% | Kept |
| Round 3 | 99% | Kept |

The public test score rose from **55/100** with the starter instructions to
**100/100** after learning, an increase of **45 percentage points**. The full
run took **4.3 minutes**, and `improve()` used **723 model calls**. The candidate
scores come from [history.csv](history.csv).

### What the optimizer learned

The full learned prompt is in [best_instructions.txt](best_instructions.txt).
Here, `early` and `late` are the corresponding values in the question.

| Wording | Learned convention | Public test example |
| --- | --- | --- |
| “What was the change?” | Signed percentage change, `(late - early) / early × 100` | T009 uses 114 and 116 to get 1.7544%. |
| Multi-year “growth” | Compound annual growth rate, `((late / early)^(1 / n) - 1) × 100`, where `n` is the elapsed years | T005 uses 210,027 and 339,096 over two intervals to get 27.0644% per year. |
| “How did X as a share of Y change?” | Subtract the two years' shares and report the difference in percentage points | T004 returns about −0.4226 percentage points. |
| “By how much did X increase or decrease?” | Give the positive magnitude when the observed direction matches the wording, in the displayed table units | T003 returns 89 for a decrease from 1,826 to 1,737. |

The instructions preserve precision during intermediate calculations. One
line is too broad about zero values. A zero starting denominator can make
percentage growth undefined, while a zero ending value with a nonzero start
can still give a valid result. For example, a simple percentage change from
100 to 0 is −100%. That wording could also lead the model to return prose
where the runner expects a numeric JSON reply.

### Remaining error analysis

All 100 public test rows were marked correct in `results.csv`, so this run has
no observed test error to analyze. One useful near-miss is T003. A model that
reports signed change would return −89, but the desk asks for the magnitude of
the decrease and expects 89. The final analyst returned 89. The last check
score was 99%, so one check item was graded incorrect. The runner saves the
round's aggregate check score, which does not identify that item.

### Reflection

My first guideline is to decide how to judge an AI suggestion before looking
at its output. In this assignment, the optimizer could produce a convincing
formula, but I still needed to see whether it improved answers on questions
outside the examples it learned from. I would use the same principle when
asking AI to help with a spreadsheet or a report. A formula should survive a
manual check, and a factual claim should have a source I can verify.

My second guideline is to keep practicing the judgment I delegate. The model
can propose several interpretations of a financial question quickly. I should
still be able to explain why a change in share is measured in percentage
points, or why a decrease can be reported as a positive amount. Building
this loop made that division of work concrete. The model generates revisions,
and I decide what evidence counts, which metric to use, and when the result
is reliable enough for the task.
