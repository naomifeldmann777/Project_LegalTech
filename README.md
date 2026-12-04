# Construction Contract Generator

A rule-based LegalTech prototype that turns the answers of a construction company
(the Contractor) about a house-building project for a private Client into the right
contract clauses, explains why each clause was chosen, and creates the construction
contract as a Word file. Swiss law: contract for work, Code of Obligations (CO / OR)
art. 363 ff. Contract language: English.

> **Academic prototype for seminar demonstration.** The generated contract may contain
> incomplete sections and requires completion and legal review before use. It is not
> legal advice. Use fictional data only.

**Status:** all five topics are built: price and payment, completion date and delay penalty,
acceptance and defects, liability, termination (33 questions, 14 clauses, 31 rules, 47 legal
citations). All texts are approved by the law student. Without a binding date, section 6 of
the contract says that no date and no penalty were agreed; every contract also contains the
building permit clause at the end of section 6.

No AI is used inside the app: every decision comes from a written rule in `data/rules.yaml`.
Every chosen clause shows its legal basis (articles and court decisions), and every error
and warning is marked LAW (required by law) or PRODUCT (a choice of this prototype).

---

## 1. Install (once)

You need Python 3.12. From the project folder:

```bash
python3.12 -m venv .venv            # create a virtual environment (skip if .venv already exists)
source .venv/bin/activate           # activate it (macOS / Linux); on Windows: .venv\Scripts\activate
pip install -r requirements.txt     # install the pinned libraries
```

## 2. Run the app

```bash
source .venv/bin/activate
streamlit run app.py
```

The browser opens at <http://localhost:8501>. The app guides you through 9 short steps
(one per section of `parameters.yaml`, then **Check and review**) with **Back** / **Next**; the sidebar lists every
step with its status (green tick, red mark with the number of errors, grey circle = not
finished) and lets you jump to any of them. Errors appear below the question: a wrong
answer at once, a missing answer once you have left its step. The last step, **Check and
review**, lists all errors per step with a **Go to this step** button; without errors it
shows **Download contract (Word)** and the **annotated contract**: the generated contract
like a sheet of paper, with every clause chosen by the rules highlighted and a **Why …?**
button that shows the answers it is based on, the reason and the legal basis. The tab
**Legal sources** lists every article and court decision the contract relies on; **Check on
Fedlex** loads the official text of each article from the federal law database and shows
whether it still reads the same today as in the version the contract is based on; for a
changed article it names the paragraphs that were removed, added or reworded, and a demo
switch simulates a change in the law (needs an internet connection; only the law's ID is
sent, never any answers).
Stop the app with `Ctrl+C`.

After changing a YAML file in `data/`, restart the app (the files are loaded once).

## 3. Run the tests

```bash
source .venv/bin/activate
python -m pytest -v
```

All tests must pass. They cover the data files (including typical YAML mistakes and the
safety flags), the placeholders and rounding, every rule of the engine, the test scenarios
P1–P33, the Word generator and the Fedlex check (with example law texts, no internet needed).

Quick check of the data files only (useful after editing a YAML file):

```bash
python data_loader.py
```

It prints `All data files are OK: ...` or a list of mistakes with file, rule and line.

---

## 4. Project structure

```
app.py                     entry point of the Streamlit app: draws one page from the parts in ui/
ui/                        the parts of the user interface (no rule logic):
  navigation.py            steps, progress bar, Back / Next, sidebar, when errors are shown
  questions.py             the questions of a step, the tables (milestones, annexes), messages
  review.py                last step: problems per step, summary, download, review screen
  contract_preview.py      the annotated contract ("Why ...?" for every chosen clause)
  legal_sources.py         the "Legal sources" tab and the Fedlex check
  citations.py             the legal basis lines (articles with links, court decisions)
  common.py                constants and small helpers used by several modules
  style.css                small changes to Streamlit's look
engine.py                  rule engine: answers in -> errors, warnings, selected and filled clauses out
checks.py                  the 5 special checks that rules.yaml refers to by name
placeholders.py            fills the {placeholders} of a clause; CHF / date formats; milestone rounding
generator.py               fills the Word template and returns the contract as bytes
law_check.py               checks on Fedlex whether the cited articles still read the same today
data_loader.py             reads the 4 YAML files and checks them for mistakes (also refuses a clause
                           whose safety flag is false)
data/
  sources.yaml             legal sources (S1, S2, S4, SPA, BGER) and citations: articles and court decisions
  parameters.yaml          the questions: types, allowed answers, help texts, when shown / required
  clauses.yaml             topics, slots, the clause texts, derived texts (VAT sentence, milestone rows)
  rules.yaml               the rules: R_ (errors), W_ (warnings), SEL_ (clause selection)
templates/
  make_template.py         builds the Word template from the law student's contract skeleton
  contract_template.docx   the Word template (generated; do not edit by hand)
tests/
  test_data_loader.py      the data files load; typical YAML mistakes are caught
  test_placeholders.py     formats, rounding (amounts add up exactly), derived texts
  test_engine.py           at least one test per rule, the conditions, the review records
  test_scenarios.py        runs every scenario file through the engine
  test_generator.py        real Word contracts for P1 and P2; refusal on errors
  test_law_check.py        the Fedlex check with example law texts (runs without internet)
  scenarios/               base_project.yaml + P1.yaml ... P33.yaml (expected results)
.streamlit/config.toml     colours of the app
requirements.txt           pinned library versions
```

## 5. How it works

```
data/*.yaml ──> data_loader.py ──> knowledge
                                       │
answers (app.py) ──> engine.evaluate(answers, knowledge)
                        step 0  ignore inactive and unknown answers
                        step 1  input errors      R_SCOPE, R_REQUIRED, R_PRICE, R_PAY, R_DATE,
                                                  R_PEN_01, R_PEN_02, R_LIAB_VALUE, R_TERM       (uses checks.py)
                        step 2  warnings          W_PRICE, W_FIXED, W_CONSUMER, W_PEN, W_PERMIT,
                                                  W_LIAB, W_CURE                                 (uses checks.py)
                                -> stop here if step 1 found an error
                        step 3  select clauses    SEL_ rules
                        step 4  fill placeholders                                                (uses placeholders.py)
                        step 5  final checks      R_CROSS (one clause per slot)
                     ──> result: can_generate, errors, warnings, selected_clauses (review records), ...
                                       │
                     generator.generate_contract(result, answers) ──> contract.docx
                     law_check.check_citations(...)  ──> Fedlex (only when "Check on Fedlex" is clicked)
```

The legal knowledge is in the YAML files, not in the Python code: clause texts, rules,
questions and sources change in YAML. Only a clause that needs a new place in the contract
(a new slot in the Word template) or a new kind of special check needs a small change in
Python (`templates/make_template.py` or `checks.py`, see section 6). When the law changes,
the Fedlex check shows which cited articles are affected.

---

## 6. How to change or add legal content

Always: edit the YAML file → `python data_loader.py` → `python -m pytest -v` → restart the app.
Every YAML entry has a comment; copy an existing entry and change it.

### Change a clause text
1. Edit `text` of the clause in `data/clauses.yaml` (only with the law student's approval).
2. Raise its `version` (e.g. `"1.0"` → `"1.1"`).
3. Every `{placeholder}` in the text must be listed in `inputs`.

### Add a clause
1. `data/clauses.yaml`: add the clause with `id`, `topic`, `slot`, `title`, `version`, `text`,
   `inputs`, `citations`, `basis_note` and the six `metadata` flags. All six flags must be
   `true`: a clause that does not keep one of the protected legal positions stops the app.
2. `data/rules.yaml`: add exactly one selection rule with the ID `SEL_` + clause ID,
   `type: select`, `step: 3`, `clause`, `when` and `reason`.
3. If the clause goes into a new place of the contract, add the slot to `slots:` in
   `clauses.yaml` and a `{{ slot_name }}` to `templates/make_template.py`, then run
   `python templates/make_template.py`.
4. New citations go into `data/sources.yaml`.

### Add a simple error or warning
Add a rule to `data/rules.yaml` with `type` (`error` / `warning`), `step` (1 = error,
2 = warning), `category` (LAW / PRODUCT), `citations`, `message` and one or more `cases`.
A condition compares one answer with a value, for example:

```yaml
cases:
  - when: {field: contract_price, op: at_most, value: 0}
    field: contract_price
```

Operators: `equals`, `not_equals`, `less_than`, `at_most`, `greater_than`, `at_least`,
`one_of`, `is_empty`, `is_filled`; combine with `all`, `any`, `not`. No Python code is needed.
A check that has to go through a table or count things needs a small function in
`checks.py` (listed in `CHECKS` at the end of the file) that the rule names with `check:`.

### Add a court decision
1. `data/sources.yaml`: add a citation with `source: BGER`, the `article` it interprets, a
   `label`, a one-sentence `summary` and its own `url`.
2. Add its ID to the `citations` of the clause or rule. If it only concerns one case of a
   rule, put `citations: [ID]` on that case instead.

The review screen and the messages then show the sentence and a "See court decision" link.
Decisions never appear in the contract.

### Add a question
Add a field to `data/parameters.yaml` (`id`, `section`, `type`, `question`, `required`,
optional `help_text`, `active_when` and `default_from` (another field whose answer fills the
clause gap when this one has none). The app shows it automatically in the step of its
section. A new section in `sections:` becomes a new step (`title`, optional `intro`). Use `enum_list` when
the user may choose several answers; a derived text then needs `join_with` in `clauses.yaml`.

### Add a test scenario
Copy a file in `tests/scenarios/`, give it the next ID (e.g. `P34.yaml`), list the answers
that differ from `base_project.yaml` and the `expected` result. Write amounts in quotes
(`"100000.00"`). `python -m pytest tests/test_scenarios.py -v` runs it.

---

## 7. Deploy online (Streamlit Community Cloud)

1. Push the code to GitHub.
2. Go to <https://share.streamlit.io>, sign in with GitHub and choose **Create app**.
3. Repository `naomifeldmann777/Project_LegalTech`, the branch to publish, main file `app.py`;
   under **Advanced settings** choose Python **3.12**. Click **Deploy**.
4. Share the app URL. Every push to that branch updates the app automatically.

Use fictional data only: what is typed into the hosted app is processed on Streamlit's servers.

---

## 8. Documents and team

The legal specification (legal handoff), the diagrams (flowcharts, ER diagram), the
10-week plan, the contract skeleton, the law student's decision packet and proposals, and
the team's decision list (the IDs D1–D42 in the comments) are kept by the team outside
this repository.

Team: one law student and two business informatics students (master course, Legal Tech).
