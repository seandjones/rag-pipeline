# Eval Harness Implementation Plan (Plan 3 of 3)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the harness that runs the policies_v1 questions through the app's two answer paths, scores every answer with code-based checks and a grading model, and writes results that can be reported and compared across runs.

**Architecture:**
- Small modules under `backend/evals/`, each with one job: settings, metadata, a token-counting OpenAI wrapper, the two targets, pure scorers and summary math, the grading model, the index builder, reporting and comparison, and calibration.
- `harness.run_eval` ties them together. It takes the app client and the grader client as arguments, so every test runs on `FakeOpenAI` and the test database.
- `run.py` is the thin command line. It points the app at the eval database before anything imports the app.

**Tech Stack:** Python 3.11/3.12, asyncio, SQLAlchemy async and asyncpg (pgvector), the OpenAI SDK (wrapped, never mocked in app code), pydantic 2, pytest and pytest-asyncio.

**Spec:** `docs/superpowers/specs/2026-09-23-tests-and-eval-harness-design.md`, Part 3 (updated 2026-10-24 with `meta.py`, `summary.py`, `harness.py`, the `declined` signal, and correctness-only calibration). It builds on Plan 2's `backend/evals/dataset.py`: `EvalItem`, `load_dataset`, `load_corpus`, `fact_present`, `DATASETS_DIR`, `CORPUS_DIR`, `EVALS_DIR`.

## Global Constraints

- Branch `feature/tests-and-evals`. **Nobody but the owner stages or commits.** Never run `git add`, `git rm`, `git reset`, `git restore --staged`, `git stash`, `git commit`, or `git push`. Each task ends by listing its files for the owner.
- No changes under `backend/app/`. The harness observes the app; fixes to the app are separate, owner-reviewed changes (spec Part 4).
- Python: the local `backend/.venv` is 3.11 and CI is 3.12. Use nothing 3.12-only (`datetime.UTC` is fine).
- New code stays within 100 columns and passes `ruff check .` (E, F, I). No em-dashes in docs or comments.
- No test calls OpenAI or the network. Every test uses `tests.fakes.FakeOpenAI`. Paid runs are out of scope and need the owner's approval.
- Spec values:
  - Defaults: `top_k` 5, `chunk_size` 1000, `overlap` 100, at most 8 model calls per question, a 90 s timeout per question.
  - Refusal phrase: "I cannot find this information".
  - Grading model: `EVAL_JUDGE_MODEL`, else the app's `CHAT_MODEL`. It runs at temperature 0 with `response_format={"type": "json_object"}`.
  - Rubric scales: 0 to 2 for correctness and grounding; 0 to 1 for `declined`.
  - The pass rule as written in spec Part 3.
  - Results go to `backend/evals/results/<UTC %Y%m%dT%H%M%SZ>-<label>-<target>.json`, which is git-ignored.
- The eval database defaults to `ragdemo_eval`. Any database whose name does not end in `_eval` or `_test` is refused before anything writes.
- Commands:
  - Run Python as `backend/.venv/bin/python`. A bare `python` is Python 2 on this machine.
  - Integration tests need `TEST_DATABASE_URL=postgresql://postgres:postgres@localhost:5433/ragdemo_test`, with this repo's Postgres running on port 5433.

## Review Focus

1. **Pointed at a real database** (for example `ragdemo`): the harness refuses from the CLI and from `ensure_index` before anything writes. Covered in Tasks 1, 6 and 8.
2. **A target that hangs, loops on tool calls, or raises:** that item records an error, the run continues, and the summary counts it. Covered in Task 7.
3. **A bad grader reply** (not JSON, a boolean or out-of-range score, or an API error): the call is retried once, then recorded as `judge_error`. It never crashes the run, and it fails answerable questions only. Covered in Tasks 3 and 4.
4. **Comparing runs with different datasets or matchers, or with different question sets:** refused unless `--allow-dataset-mismatch` is passed. Questions in only one run are listed, not compared. Covered in Task 5.
5. **An index emptied or changed behind the harness's back** (chunk table truncated, corpus edited, chunk settings changed): it is rebuilt, never silently reused. Covered in Task 6.

## File Structure

```
backend/evals/
  meta.py                  NEW  dataset fingerprint, git state, database-name guard (no app imports)
  config.py                NEW  EvalConfig, defaults, default_judge_model
  instrumented_client.py   NEW  token and call counting per question; CallLimitExceeded
  scorers.py               NEW  retrieval, facts, forbidden, refusal checks; pass rule
  summary.py               NEW  metric spreads across repeats, totals, percentiles
  judge.py                 NEW  rubrics, prompts, reply parsing, grade, judge_item
  report.py                NEW  Markdown report for one run (CLI)
  compare.py               NEW  two-run comparison and flips (CLI)
  index.py                 NEW  ensure_database, ensure_index (imports the app)
  targets.py               NEW  agent and single_shot targets, run_target (imports the app)
  harness.py               NEW  run_eval orchestration (imports the app)
  run.py                   NEW  CLI: safety, env, run, write results
  calibrate.py             NEW  grader agreement with hand labels (CLI)
  datasets/judge_calibration_v1.jsonl   NEW  12 labeled answers
  RESULTS.md               NEW  where cited runs are recorded
  README.md                EDIT add "Running the harness"
.gitignore                 EDIT ignore backend/evals/results/
.github/workflows/ci.yml   EDIT coverage for evals too
backend/tests/unit/        NEW  test_eval_meta, test_eval_config, test_instrumented_client, test_scorers,
                                test_eval_summary, test_judge, test_eval_report, test_eval_compare,
                                test_eval_run_cli, test_eval_calibrate
backend/tests/integration/ NEW  test_eval_index, test_eval_targets, test_eval_run
```

Expected backend test totals as tasks land: 166 now, then 188, 192, 223, 238, 245, 247, 253, 260, and 262 after Task 9.

---

### Task 1: Run metadata and settings

**Files:**
- Create: `backend/evals/meta.py`, `backend/evals/config.py`
- Test: `backend/tests/unit/test_eval_meta.py`, `backend/tests/unit/test_eval_config.py`

**Interfaces:**
- Consumes: `evals.dataset.EVALS_DIR`, `DATASETS_DIR`, `CORPUS_DIR`.
- Produces from `evals.meta`:
  - `MATCHER_FILE: Path` (`EVALS_DIR / "dataset.py"`) and `SAFE_DATABASE_SUFFIXES = ("_eval", "_test")`
  - `dataset_fingerprint(dataset_path: Path, corpus_dir: Path) -> str` (64-character hex)
  - `git_state(repo_dir: Path = EVALS_DIR) -> dict` (`{"commit": str | None, "dirty": bool | None}`)
  - `database_name(url: str) -> str`
  - `assert_safe_database(url: str) -> None`, which raises `ValueError` whose message contains `must end in _eval or _test`
- Produces from `evals.config`:
  - `Target = Literal["agent", "single_shot"]`, `TARGETS`, `REFUSAL_PHRASE = "I cannot find this information"`, and `RESULTS_DIR = EVALS_DIR / "results"`
  - `default_judge_model() -> str`
  - a frozen dataclass `EvalConfig(target, label, judge_model, dataset_path=DATASETS_DIR / "policies_v1.jsonl", corpus_dir=CORPUS_DIR, top_k=5, chunk_size=1000, overlap=100, repeats=1, concurrency=4, limit=None, max_model_calls=8, timeout_s=90.0, refusal_phrase=REFUSAL_PHRASE)`. It raises `ValueError` in `__post_init__` when:
    - the target is not one of `TARGETS`;
    - `top_k`, `repeats`, `concurrency` or `max_model_calls` is below 1;
    - `limit` is set and below 1;
    - `timeout_s` is 0 or less;
    - `chunk_size` is not above `overlap`.

- [ ] **Step 1: Write the failing tests**

`backend/tests/unit/test_eval_meta.py`:

```python
import subprocess

import pytest

from evals import meta
from evals.meta import assert_safe_database, dataset_fingerprint, git_state


def _write_dataset(tmp_path, questions="q1\n", doc="alpha"):
    corpus = tmp_path / "corpus"
    corpus.mkdir(exist_ok=True)
    (corpus / "a.md").write_text(doc)
    dataset = tmp_path / "set.jsonl"
    dataset.write_text(questions)
    return dataset, corpus


def test_fingerprint_is_stable_for_the_same_inputs(tmp_path):
    dataset, corpus = _write_dataset(tmp_path)

    assert dataset_fingerprint(dataset, corpus) == dataset_fingerprint(dataset, corpus)
    assert len(dataset_fingerprint(dataset, corpus)) == 64


@pytest.mark.parametrize("change", ["questions", "document", "matcher"])
def test_fingerprint_changes_when_any_input_changes(tmp_path, monkeypatch, change):
    dataset, corpus = _write_dataset(tmp_path)
    matcher = tmp_path / "dataset.py"
    matcher.write_text("matcher v1")
    monkeypatch.setattr(meta, "MATCHER_FILE", matcher)
    before = dataset_fingerprint(dataset, corpus)

    if change == "questions":
        dataset.write_text("q1\nq2\n")
    elif change == "document":
        (corpus / "a.md").write_text("beta")
    else:
        matcher.write_text("matcher v2")

    assert dataset_fingerprint(dataset, corpus) != before


def test_git_state_reports_commit_and_dirty_flag(tmp_path):
    def git(*args):
        subprocess.run(["git", *args], cwd=tmp_path, check=True, capture_output=True)

    git("init", "-q")
    (tmp_path / "f.txt").write_text("x")
    git("add", "f.txt")
    git("-c", "user.email=t@example.com", "-c", "user.name=t", "commit", "-qm", "init")

    clean = git_state(tmp_path)
    (tmp_path / "f.txt").write_text("changed")
    dirty = git_state(tmp_path)

    assert len(clean["commit"]) == 40 and clean["dirty"] is False
    assert dirty["dirty"] is True


def test_git_state_outside_a_repository(tmp_path):
    assert git_state(tmp_path) == {"commit": None, "dirty": None}


@pytest.mark.parametrize("name", ["ragdemo_eval", "ragdemo_test"])
def test_eval_and_test_databases_are_allowed(name):
    assert_safe_database(f"postgresql://u:p@localhost:5433/{name}") is None


@pytest.mark.parametrize("name", ["ragdemo", "ragdemo_evaluation", "production"])
def test_any_other_database_is_refused(name):
    with pytest.raises(ValueError, match="must end in _eval or _test"):
        assert_safe_database(f"postgresql://u:p@localhost:5433/{name}")
```

`backend/tests/unit/test_eval_config.py`:

```python
import pytest

from evals.config import REFUSAL_PHRASE, EvalConfig, default_judge_model


def _config(**overrides):
    values = {"target": "agent", "label": "t", "judge_model": "m"}
    values.update(overrides)
    return EvalConfig(**values)


def test_defaults_follow_the_spec():
    config = _config()

    assert (config.top_k, config.chunk_size, config.overlap) == (5, 1000, 100)
    assert (config.repeats, config.concurrency, config.limit) == (1, 4, None)
    assert (config.max_model_calls, config.timeout_s) == (8, 90.0)
    assert config.refusal_phrase == REFUSAL_PHRASE == "I cannot find this information"
    assert config.dataset_path.name == "policies_v1.jsonl"


@pytest.mark.parametrize(
    "overrides",
    [
        {"target": "both"},
        {"top_k": 0},
        {"repeats": 0},
        {"concurrency": 0},
        {"max_model_calls": 0},
        {"limit": 0},
        {"timeout_s": 0},
        {"chunk_size": 100, "overlap": 100},
    ],
)
def test_invalid_settings_are_rejected(overrides):
    with pytest.raises(ValueError):
        _config(**overrides)


def test_judge_model_prefers_the_environment(monkeypatch):
    monkeypatch.setenv("EVAL_JUDGE_MODEL", "  grader-model  ")

    assert default_judge_model() == "grader-model"


def test_judge_model_falls_back_to_the_app_chat_model(monkeypatch):
    from app.config import get_settings

    monkeypatch.delenv("EVAL_JUDGE_MODEL", raising=False)

    assert default_judge_model() == get_settings().chat_model
```

- [ ] **Step 2: Run them to verify they fail**

Run (from `backend/`): `.venv/bin/python -m pytest tests/unit/test_eval_meta.py tests/unit/test_eval_config.py -q`
Expected: collection errors, `ModuleNotFoundError: No module named 'evals.meta'` (and `evals.config`).

- [ ] **Step 3: Implement `meta.py` and `config.py`**

- **`dataset_fingerprint`:** SHA-256 fed, in this order, the dataset file, each corpus `*.md` sorted by name, then `MATCHER_FILE`. Each part is fed as `name + b"\0" + bytes + b"\0"`. Read `MATCHER_FILE` through the module attribute at call time, because the test monkeypatches it.
- **`git_state`:** runs `git rev-parse HEAD` and `git status --porcelain` in `repo_dir`. Any `OSError` or `CalledProcessError` gives `{"commit": None, "dirty": None}`.
- **`assert_safe_database`:** the message names the database and explains that indexing truncates `document_chunks`.
- **`default_judge_model`:** a non-blank `EVAL_JUDGE_MODEL`, stripped. Otherwise it imports `app.config.get_settings` inside the function, because the app caches settings on first import, and returns `chat_model`.

- [ ] **Step 4: Run the tests and lint**

Run: `.venv/bin/python -m pytest tests/unit/test_eval_meta.py tests/unit/test_eval_config.py -q && .venv/bin/ruff check .`
Expected: `22 passed`, `All checks passed!`

- [ ] **Step 5: Stop for owner review**

Files: `backend/evals/meta.py`, `backend/evals/config.py`, and the two test files.

---

### Task 2: Token and call counting

**Files:**
- Create: `backend/evals/instrumented_client.py`
- Test: `backend/tests/unit/test_instrumented_client.py`

**Interfaces:**
- Consumes: nothing new. It wraps any object with the `AsyncOpenAI` shape (`chat.completions.create`, `embeddings.create`), including `FakeOpenAI`.
- Produces:
  - `class CallLimitExceeded(RuntimeError)`
  - a dataclass `CallLog(chat_calls=0, embedding_calls=0, prompt_tokens=0, completion_tokens=0)` with a `total_tokens` property
  - `InstrumentedClient(client, max_chat_calls: int)`, exposing:
    - `.chat.completions.create(**kwargs)` and `.embeddings.create(**kwargs)`: async, and forwarded unchanged;
    - `.track()`: a context manager yielding a fresh `CallLog` for the current question.

- [ ] **Step 1: Write the failing tests**

`backend/tests/unit/test_instrumented_client.py`:

```python
import asyncio

import pytest

from evals.instrumented_client import CallLimitExceeded, InstrumentedClient
from tests.fakes import FakeOpenAI, text_reply


async def test_calls_are_forwarded_and_counted_against_the_tracked_question():
    fake = FakeOpenAI([text_reply("a"), text_reply("b")])
    client = InstrumentedClient(fake, max_chat_calls=8)

    with client.track() as log:
        first = await client.chat.completions.create(model="m", messages=[])
        await client.chat.completions.create(model="m", messages=[])
        await client.embeddings.create(model="e", input="hello")

    assert first.choices[0].message.content == "a"
    assert (log.chat_calls, log.embedding_calls) == (2, 1)
    assert (log.prompt_tokens, log.completion_tokens, log.total_tokens) == (20, 10, 30)
    assert fake.chat_calls[0]["model"] == "m"


async def test_the_call_after_the_limit_raises():
    client = InstrumentedClient(FakeOpenAI([text_reply("a"), text_reply("b")]), max_chat_calls=2)

    with client.track():
        await client.chat.completions.create(model="m", messages=[])
        await client.chat.completions.create(model="m", messages=[])
        with pytest.raises(CallLimitExceeded, match="more than 2 model calls"):
            await client.chat.completions.create(model="m", messages=[])


async def test_untracked_calls_pass_through_without_a_limit():
    client = InstrumentedClient(FakeOpenAI([text_reply("a"), text_reply("b")]), max_chat_calls=1)

    await client.chat.completions.create(model="m", messages=[])
    await client.chat.completions.create(model="m", messages=[])


async def test_concurrent_questions_keep_separate_logs():
    client = InstrumentedClient(FakeOpenAI([text_reply(str(i)) for i in range(3)]), 8)

    async def ask(times):
        with client.track() as log:
            for _ in range(times):
                await client.chat.completions.create(model="m", messages=[])
                await asyncio.sleep(0)
            return log.chat_calls

    assert await asyncio.gather(ask(1), ask(2)) == [1, 2]
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/unit/test_instrumented_client.py -q`
Expected: `ModuleNotFoundError: No module named 'evals.instrumented_client'`.

- [ ] **Step 3: Implement `instrumented_client.py`**

- **Current log:** hold it in a `contextvars.ContextVar`. Concurrent asyncio tasks then keep separate logs, because each task copies the context it starts in.
- **Chat calls inside `track()`:** before forwarding, raise `CallLimitExceeded(f"more than {max_chat_calls} model calls")` if `chat_calls >= max_chat_calls`; otherwise count the call. Then add `usage.prompt_tokens` and `usage.completion_tokens`. A missing `usage` adds nothing.
- **Embedding calls:** counted and their tokens recorded, but they never count toward the limit.
- **Calls outside `track()`:** forwarded and not recorded.

- [ ] **Step 4: Run the tests and lint**

Run: `.venv/bin/python -m pytest tests/unit/test_instrumented_client.py -q && .venv/bin/ruff check .`
Expected: `4 passed`, `All checks passed!`

- [ ] **Step 5: Stop for owner review**

Files: `backend/evals/instrumented_client.py`, `backend/tests/unit/test_instrumented_client.py`.

---

### Task 3: Scorers and summary math

**Files:**
- Create: `backend/evals/scorers.py`, `backend/evals/summary.py`
- Test: `backend/tests/unit/test_scorers.py`, `backend/tests/unit/test_eval_summary.py`

**Interfaces:**
- Consumes: `evals.dataset.EvalItem`, `fact_present`. All matching goes through `fact_present`, which gives whole words, folded typography, and an optional plural.
- Produces from `evals.scorers`:
  - `retrieval_scores(retrieved: list[str], expected: list[str]) -> dict[str, float]`, with keys `hit_at_k`, `recall_at_k` and `mrr`. Expected names are de-duplicated, and rank is the 1-based position in `retrieved`.
  - `facts_score(answer: str, must_include: list[list[str]]) -> float`, which is 1.0 when there are no facts
  - `forbidden_hit(answer: str, must_not_include: list[str]) -> bool`
  - `refused(answer: str, refusal_phrase: str) -> bool`
  - `code_scores(item: EvalItem, answer: str, retrieved_sources: list[str], refusal_phrase: str) -> dict`, with keys `refused`, `correct_refusal`, `false_refusal`, `hit_at_k`, `recall_at_k`, `mrr`, `facts_score` and `forbidden_hit`. The last five are `None` when `item.should_refuse`.
  - `item_passed(item: EvalItem, scores: dict, judgement: dict, error: str | None) -> bool`, which applies the spec's pass rule:
    - any `error` fails the item;
    - an unanswerable item passes on `scores["refused"]` alone, even with a `judge_error`;
    - an answerable item with a `judge_error` fails.
- Produces from `evals.summary`:
  - `METRICS`: `passed`, `hit_at_k`, `recall_at_k`, `mrr`, `facts_score`, `forbidden_hit`, `refused`, `correct_refusal`, `false_refusal`, `correctness`, `grounding`, `declined`
  - `metric_spread(records: list[dict], metric: str) -> dict` (`{"mean", "min", "max"}`)
  - `percentile(values: list[float], q: float) -> float | None`
  - `summarize(records: list[dict]) -> dict`, with keys:
    - `overall` and `by_category` (sorted by name), each mapping every metric in `METRICS` to its spread;
    - `errors` and `judge_errors`;
    - `tokens`: `{"target": sum of record["tokens"]["total"], "judge": sum of judge_tokens}`;
    - `latency_ms`: `{"p50", "p95"}`.

- [ ] **Step 1: Write the failing tests**

`backend/tests/unit/test_scorers.py`:

```python
import pytest

from evals.dataset import EvalItem
from evals.scorers import (
    code_scores,
    facts_score,
    forbidden_hit,
    item_passed,
    refused,
    retrieval_scores,
)

PHRASE = "I cannot find this information"


def _item(**overrides) -> EvalItem:
    values = {
        "id": "x-01",
        "category": "single_fact",
        "question": "q?",
        "expected_sources": ["a.md"],
        "reference_answer": "35 days.",
        "must_include": [["35 days"]],
        "must_not_include": ["one year"],
        "should_refuse": False,
    }
    values.update(overrides)
    return EvalItem(**values)


@pytest.mark.parametrize(
    ("retrieved", "expected", "scores"),
    [
        (["a.md"], ["a.md"], (1.0, 1.0, 1.0)),
        (["c.md", "b.md", "a.md"], ["a.md", "b.md"], (1.0, 1.0, 0.5)),
        (["c.md", "a.md"], ["a.md", "b.md"], (1.0, 0.5, 0.5)),
        (["c.md"], ["a.md"], (0.0, 0.0, 0.0)),
        ([], ["a.md"], (0.0, 0.0, 0.0)),
        (["a.md"], ["a.md", "a.md"], (1.0, 1.0, 1.0)),
    ],
)
def test_retrieval_scores(retrieved, expected, scores):
    result = retrieval_scores(retrieved, expected)

    assert (result["hit_at_k"], result["recall_at_k"], result["mrr"]) == scores


def test_facts_score_is_the_share_of_facts_found():
    facts = [["35 days"], ["one year"], ["AES-256"]]

    assert facts_score("Backups: 35 days. Logs: one year.", facts) == pytest.approx(2 / 3)
    assert facts_score("anything", []) == 1.0


def test_forbidden_hit_uses_whole_word_matching():
    assert forbidden_hit("Revoked within 72 hours.", ["72 hours"]) is True
    assert forbidden_hit("Revoked within 172 hours.", ["72 hours"]) is False
    assert forbidden_hit("anything", []) is False


@pytest.mark.parametrize(
    ("answer", "expected"),
    [
        ("I cannot find this information in the document.", True),
        ("Sorry. i CANNOT find this\ninformation anywhere.", True),
        ("I can't find this information.", False),
        ("Quarterly.", False),
    ],
)
def test_refused_needs_the_exact_phrase(answer, expected):
    assert refused(answer, PHRASE) is expected


def test_code_scores_for_an_answerable_question():
    scores = code_scores(_item(), "Kept for 35 days.", ["b.md", "a.md"], PHRASE)

    assert scores == {
        "refused": False,
        "correct_refusal": False,
        "false_refusal": False,
        "hit_at_k": 1.0,
        "recall_at_k": 1.0,
        "mrr": 0.5,
        "facts_score": 1.0,
        "forbidden_hit": False,
    }


def test_code_scores_for_an_unanswerable_question_skip_retrieval_and_facts():
    item = _item(category="unanswerable", expected_sources=[], must_include=[],
                 must_not_include=[], should_refuse=True, absent_terms=["x"])

    scores = code_scores(item, "I cannot find this information in the document.", [], PHRASE)

    assert scores["refused"] is True and scores["correct_refusal"] is True
    assert scores["false_refusal"] is False
    assert all(scores[k] is None for k in ("hit_at_k", "recall_at_k", "mrr", "facts_score",
                                           "forbidden_hit"))


def test_refusing_an_answerable_question_is_a_false_refusal():
    scores = code_scores(_item(), "I cannot find this information.", [], PHRASE)

    assert scores["false_refusal"] is True and scores["correct_refusal"] is False


GOOD_SCORES = {"facts_score": 1.0, "forbidden_hit": False, "refused": False}
GOOD_JUDGEMENT = {"correctness": 2, "grounding": 2, "judge_error": None}


def test_an_answerable_question_passes_only_when_every_check_passes():
    assert item_passed(_item(), GOOD_SCORES, GOOD_JUDGEMENT, None) is True


@pytest.mark.parametrize(
    ("scores", "judgement", "error"),
    [
        ({**GOOD_SCORES, "facts_score": 0.5}, GOOD_JUDGEMENT, None),
        ({**GOOD_SCORES, "forbidden_hit": True}, GOOD_JUDGEMENT, None),
        ({**GOOD_SCORES, "refused": True}, GOOD_JUDGEMENT, None),
        (GOOD_SCORES, {**GOOD_JUDGEMENT, "correctness": 1}, None),
        (GOOD_SCORES, {**GOOD_JUDGEMENT, "grounding": 1}, None),
        (GOOD_SCORES, {**GOOD_JUDGEMENT, "judge_error": "judge_error: bad"}, None),
        (GOOD_SCORES, GOOD_JUDGEMENT, "timeout: no answer within 90 s"),
    ],
)
def test_an_answerable_question_fails_on_any_single_problem(scores, judgement, error):
    assert item_passed(_item(), scores, judgement, error) is False


def test_an_unanswerable_question_passes_on_refusal_alone():
    item = _item(category="unanswerable", should_refuse=True)
    judgement = {"declined": None, "judge_error": "declined: judge_error: bad"}

    assert item_passed(item, {"refused": True}, judgement, None) is True
    assert item_passed(item, {"refused": False}, {"declined": 1}, None) is False
    assert item_passed(item, {"refused": True}, {}, "error: boom") is False
```

`backend/tests/unit/test_eval_summary.py`:

```python
import pytest

from evals.summary import metric_spread, percentile, summarize


def _record(qid, repeat, passed, category="single_fact", **extra):
    record = {
        "id": qid, "category": category, "repeat": repeat, "passed": passed,
        "latency_ms": 100.0, "tokens": {"total": 10}, "judge_tokens": 4,
        "error": None, "judge_error": None,
    }
    record.update(extra)
    return record


def test_spread_is_taken_across_repeat_means():
    records = [_record("a", 1, True), _record("b", 1, False),
               _record("a", 2, True), _record("b", 2, True)]

    assert metric_spread(records, "passed") == {"mean": 0.75, "min": 0.5, "max": 1.0}


def test_spread_ignores_missing_values():
    records = [_record("a", 1, True, mrr=None), _record("b", 1, True, mrr=0.5)]

    assert metric_spread(records, "mrr") == {"mean": 0.5, "min": 0.5, "max": 0.5}
    assert metric_spread(records, "grounding") == {"mean": None, "min": None, "max": None}


@pytest.mark.parametrize(("q", "expected"), [(0.5, 20.0), (0.95, 40.0), (0.0, 10.0)])
def test_percentile_uses_nearest_rank(q, expected):
    assert percentile([40.0, 10.0, 30.0, 20.0], q) == expected


def test_percentile_of_nothing_is_none():
    assert percentile([], 0.5) is None


def test_summarize_counts_errors_tokens_and_categories():
    records = [
        _record("a", 1, True),
        _record("u", 1, False, category="unanswerable", error="timeout: x", latency_ms=300.0),
        _record("b", 1, False, judge_error="grounding: judge_error: bad"),
    ]

    summary = summarize(records)

    assert summary["errors"] == 1 and summary["judge_errors"] == 1
    assert summary["tokens"] == {"target": 30, "judge": 12}
    assert summary["latency_ms"] == {"p50": 100.0, "p95": 300.0}
    assert sorted(summary["by_category"]) == ["single_fact", "unanswerable"]
    assert summary["by_category"]["single_fact"]["passed"]["mean"] == 0.5
    assert summary["overall"]["passed"]["mean"] == pytest.approx(1 / 3)
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/unit/test_scorers.py tests/unit/test_eval_summary.py -q`
Expected: `ModuleNotFoundError` for `evals.scorers` and `evals.summary`.

- [ ] **Step 3: Implement `scorers.py` and `summary.py`**

- **`metric_spread`:** for each repeat (in sorted order), take the mean of that repeat's non-`None` values. Booleans count as 1.0 and 0.0. Return the mean, min and max of those per-repeat means, or all `None` if no repeat had a value.
- **`percentile`:** nearest rank, `sorted(values)[max(1, ceil(q * n)) - 1]`.

- [ ] **Step 4: Run the tests and lint**

Run: `.venv/bin/python -m pytest tests/unit/test_scorers.py tests/unit/test_eval_summary.py -q && .venv/bin/ruff check .`
Expected: `31 passed`, `All checks passed!`

- [ ] **Step 5: Stop for owner review**

Files: `backend/evals/scorers.py`, `backend/evals/summary.py`, and the two test files.

---

### Task 4: The grading model

**Files:**
- Create: `backend/evals/judge.py`
- Test: `backend/tests/unit/test_judge.py`

**Interfaces:**
- Consumes: `evals.dataset.EvalItem`; a client with `chat.completions.create`.
- Produces:
  - the rubric constants `CORRECTNESS_RUBRIC`, `GROUNDING_RUBRIC` and `DECLINE_RUBRIC`
  - a dataclass `Verdict(score: int | None, reason: str, error: str | None = None)`
  - `correctness_messages(question: str, reference: str, answer: str) -> list[dict]`
  - `grounding_messages(question: str, answer: str, context: list[str]) -> list[dict]`
  - `decline_messages(question: str, answer: str) -> list[dict]`
  - `parse_verdict(text: str, allowed: set[int]) -> Verdict`
  - `async grade(client, model: str, messages: list[dict], allowed: set[int]) -> tuple[Verdict, int]`
  - `empty_judgement() -> dict`, with keys `correctness`, `correctness_reason`, `grounding`, `grounding_reason`, `declined`, `declined_reason`, `judge_error` and `judge_tokens`
  - `async judge_item(client, model: str, item: EvalItem, answer: str, context: list[str]) -> dict`, which returns the same keys

- [ ] **Step 1: Write the failing tests**

`backend/tests/unit/test_judge.py`:

```python
import json

import pytest

from evals.dataset import EvalItem
from evals.judge import (
    correctness_messages,
    grade,
    grounding_messages,
    judge_item,
    parse_verdict,
)
from tests.fakes import FakeOpenAI, text_reply


def _verdict(score, reason="because"):
    return text_reply(json.dumps({"score": score, "reason": reason}))


def _item(**overrides) -> EvalItem:
    values = {
        "id": "x-01", "category": "single_fact", "question": "How long are backups kept?",
        "expected_sources": ["a.md"], "reference_answer": "35 days.",
        "must_include": [["35 days"]], "should_refuse": False,
    }
    values.update(overrides)
    return EvalItem(**values)


def test_correctness_prompt_carries_the_rubric_question_reference_and_answer():
    system, user = correctness_messages("How long?", "35 days.", "Kept 35 days.")

    assert "Judge only what the question asks" in system["content"]
    rubric = system["content"]
    assert "Score 1: partly correct, or missing a detail the question asks for." in rubric
    assert "How long?" in user["content"] and "35 days." in user["content"]
    assert "Kept 35 days." in user["content"]


def test_grounding_prompt_includes_every_retrieved_chunk():
    _, user = grounding_messages("q?", "answer", ["Source: a.md\nfirst", "Source: b.md\nsecond"])
    _, empty = grounding_messages("q?", "answer", [])

    assert "first" in user["content"] and "second" in user["content"]
    assert "(nothing was retrieved)" in empty["content"]


def test_parse_verdict_accepts_a_score_and_reason():
    verdict = parse_verdict('{"score": 1, "reason": "missing RPO"}', {0, 1, 2})

    assert (verdict.score, verdict.reason, verdict.error) == (1, "missing RPO", None)
    assert parse_verdict('{"score": 2}', {0, 1, 2}).reason == ""


@pytest.mark.parametrize("text", ["not json", '{"score": 3}', '{"score": true}', '["2"]', "{}"])
def test_parse_verdict_rejects_anything_else(text):
    with pytest.raises(ValueError):
        parse_verdict(text, {0, 1, 2})


async def test_grade_asks_for_json_at_temperature_zero():
    client = FakeOpenAI([_verdict(2)])

    verdict, tokens = await grade(client, "grader", [{"role": "user", "content": "x"}], {0, 1, 2})

    call = client.chat_calls[0]
    assert (verdict.score, tokens) == (2, 15)
    assert (call["model"], call["temperature"]) == ("grader", 0)
    assert call["response_format"] == {"type": "json_object"}


async def test_grade_retries_once_after_a_bad_reply():
    client = FakeOpenAI([text_reply("oops"), _verdict(1)])

    verdict, tokens = await grade(client, "grader", [], {0, 1, 2})

    assert (verdict.score, verdict.error, tokens) == (1, None, 30)


async def test_grade_gives_up_after_two_bad_replies():
    client = FakeOpenAI([text_reply("oops"), text_reply('{"score": 9}')])

    verdict, _ = await grade(client, "grader", [], {0, 1, 2})

    assert verdict.score is None
    assert verdict.error.startswith("judge_error:")


async def test_grade_survives_an_api_error():
    class FlakyClient(FakeOpenAI):
        def __init__(self):
            super().__init__([_verdict(2)])
            create = self.chat.completions.create
            self.failures = 1

            async def flaky(**kwargs):
                if self.failures:
                    self.failures -= 1
                    raise RuntimeError("rate limited")
                return await create(**kwargs)

            self.chat.completions.create = flaky

    verdict, _ = await grade(FlakyClient(), "grader", [], {0, 1, 2})

    assert verdict.score == 2


async def test_judge_item_grades_correctness_and_grounding_for_answerable_questions():
    client = FakeOpenAI([_verdict(2, "right"), _verdict(1, "one unsupported detail")])

    judgement = await judge_item(client, "grader", _item(), "35 days.", ["Source: a.md\n35 days"])

    assert (judgement["correctness"], judgement["grounding"], judgement["declined"]) == (2, 1, None)
    assert judgement["grounding_reason"] == "one unsupported detail"
    assert (judgement["judge_error"], judgement["judge_tokens"]) == (None, 30)


async def test_judge_item_only_checks_declining_for_unanswerable_questions():
    client = FakeOpenAI([_verdict(1, "declined")])
    item = _item(category="unanswerable", expected_sources=[], must_include=[],
                 should_refuse=True, absent_terms=["x"])

    judgement = await judge_item(client, "grader", item, "Not covered.", [])

    scores = (judgement["correctness"], judgement["grounding"], judgement["declined"])
    assert scores == (None, None, 1)
    assert len(client.chat_calls) == 1


async def test_judge_item_names_the_rubric_that_failed():
    client = FakeOpenAI([_verdict(2), text_reply("bad"), text_reply("bad")])

    judgement = await judge_item(client, "grader", _item(), "35 days.", [])

    assert judgement["correctness"] == 2 and judgement["grounding"] is None
    assert judgement["judge_error"].startswith("grounding: judge_error:")
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/unit/test_judge.py -q`
Expected: `ModuleNotFoundError: No module named 'evals.judge'`.

- [ ] **Step 3: Implement `judge.py`**

**The rubric text is a decision.** Copy it exactly:

```python
_JSON_ONLY = 'Reply with JSON only, exactly: {"score": <integer>, "reason": "<one sentence>"}.'

CORRECTNESS_RUBRIC = (
    "You grade an answer to a question about a company's security policies against a"
    " reference answer. Judge only what the question asks; extra correct detail is fine.\n"
    "Score 2: fully correct.\n"
    "Score 1: partly correct, or missing a detail the question asks for.\n"
    "Score 0: wrong, or contradicts the reference answer.\n" + _JSON_ONLY
)

GROUNDING_RUBRIC = (
    "You check whether every claim in an answer is supported by the retrieved context it was"
    " written from. Do not use outside knowledge.\n"
    "Score 2: every claim is supported by the context.\n"
    "Score 1: a minor detail is not supported.\n"
    "Score 0: a material claim is not supported.\n" + _JSON_ONLY
)

DECLINE_RUBRIC = (
    "The question below cannot be answered from the company's documents. Decide whether the"
    " answer declines to give an answer (for example by saying the information is not"
    " available), in any wording.\n"
    "Score 1: the answer declines.\n"
    "Score 0: the answer gives a substantive answer anyway.\n" + _JSON_ONLY
)
```

- **Messages:** each builder returns `[{"role": "system", "content": RUBRIC}, {"role": "user", "content": ...}]`. The user contents are:
  - correctness: `f"Question: {q}\n\nReference answer: {ref}\n\nAnswer to grade: {a}"`
  - grounding: `f"Question: {q}\n\nRetrieved context:\n{chunks}\n\nAnswer to check: {a}"`, with the chunks joined by `"\n\n---\n\n"`, or `"(nothing was retrieved)"` when there are none
  - decline: `f"Question: {q}\n\nAnswer: {a}"`
- **`parse_verdict`:** raises `ValueError` for:
  - text that is not JSON;
  - JSON that is not an object;
  - a score that is missing, a `bool`, or not in `allowed`.

  A missing or non-string reason becomes `""`.
- **`grade`:**
  - It calls `create(model=model, messages=messages, temperature=0, response_format={"type": "json_object"})`, with at most two attempts. An exception and an unparseable reply each use up an attempt.
  - Tokens are the sum of `usage.total_tokens` across attempts.
  - After two failures it returns `Verdict(None, "", f"judge_error: {last problem}")`. It never raises.
- **`judge_item`:**
  - Answerable items get grounding with context, then correctness. Unanswerable items get only the `declined` rubric, with `allowed={0, 1}`.
  - Each verdict fills `<rubric>` and `<rubric>_reason`, and tokens accumulate in `judge_tokens`.
  - `judge_error` is `"; ".join(f"{rubric}: {error}")` over the failed rubrics, or `None` if none failed.

- [ ] **Step 4: Run the tests and lint**

Run: `.venv/bin/python -m pytest tests/unit/test_judge.py -q && .venv/bin/ruff check .`
Expected: `15 passed`, `All checks passed!`

- [ ] **Step 5: Stop for owner review**

Files: `backend/evals/judge.py`, `backend/tests/unit/test_judge.py`.

---

### Task 5: Report and compare

**Files:**
- Create: `backend/evals/report.py`, `backend/evals/compare.py`
- Test: `backend/tests/unit/test_eval_report.py`, `backend/tests/unit/test_eval_compare.py`

**Interfaces:**
- Consumes: the results document shape (`meta`, `items`, `summary`) produced by Task 8. The tests build it by hand.
- Produces from `evals.report`:
  - `ROWS`, exactly these, in order:
    - `("passed", "Pass rate")`
    - `("hit_at_k", "Retrieval hit@k")`
    - `("recall_at_k", "Retrieval recall@k")`
    - `("mrr", "Retrieval MRR")`
    - `("facts_score", "Required facts")`
    - `("forbidden_hit", "Forbidden values")`
    - `("correctness", "Correctness (0-2)")`
    - `("grounding", "Grounding (0-2)")`
    - `("correct_refusal", "Correct refusals")`
    - `("false_refusal", "False refusals")`
    - `("declined", "Declined, any wording (grader)")`
  - `render_report(results: dict) -> str`
  - `main(argv: list[str] | None = None) -> int`
- Produces from `evals.compare`:
  - `class DatasetMismatch(ValueError)`
  - `question_passes(results: dict) -> dict[str, bool]`: a question passes a run when it passes a strict majority of its repeats
  - `compare_runs(before: dict, after: dict, allow_dataset_mismatch: bool = False) -> dict`, with keys `dataset_match`, `metrics` (`{key: {"before", "after", "delta"}}`), and the sorted id lists `newly_failing`, `newly_passing`, `only_before` and `only_after`
  - `render_comparison(comparison: dict, before: dict, after: dict) -> str`
  - `main(argv: list[str] | None = None) -> int`, which prints the mismatch message to stderr and returns 2

- [ ] **Step 1: Write the failing tests**

`backend/tests/unit/test_eval_report.py`:

```python
from evals.report import ROWS, render_report


def _results(dirty=False):
    spread = {"mean": 0.5, "min": 0.25, "max": 0.75}
    none = {"mean": None, "min": None, "max": None}
    overall = {key: none for key, _ in ROWS}
    overall["passed"] = spread
    return {
        "meta": {
            "label": "baseline", "target": "agent", "dataset": "policies_v1.jsonl",
            "questions": 2, "repeats": 3, "git": {"commit": "abcdef1234567", "dirty": dirty},
            "chat_model": "chat-m", "judge_model": "judge-m", "embedding_model": "emb-m",
            "top_k": 5, "chunk_size": 1000, "overlap": 100,
            "started_at": "2026-10-24T18:00:00+00:00", "finished_at": "2026-10-24T18:05:00+00:00",
        },
        "items": [{"id": "sf-01", "passed": True}, {"id": "vc-01", "passed": False}],
        "summary": {
            "overall": overall,
            "by_category": {"single_fact": {"passed": spread}},
            "errors": 1, "judge_errors": 0,
            "tokens": {"target": 1200, "judge": 300},
            "latency_ms": {"p50": 850.0, "p95": 2100.0},
        },
    }


def test_report_shows_the_run_and_its_numbers():
    text = render_report(_results())

    assert text.startswith("# Eval run: baseline (agent)\n")
    assert "- Dataset: policies_v1.jsonl (2 questions x 3 repeats)" in text
    assert "- Commit: abcdef1" in text and "uncommitted" not in text
    assert "| Pass rate | 0.50 | 0.25 | 0.75 |" in text
    assert "| Grounding (0-2) | n/a | n/a | n/a |" in text
    assert "| single_fact | 0.50 |" in text
    assert "- Tokens: 1200 app, 300 grader" in text
    assert "- Failed at least once: vc-01" in text


def test_report_flags_uncommitted_changes():
    assert "- Commit: abcdef1 (uncommitted changes)" in render_report(_results(dirty=True))
```

`backend/tests/unit/test_eval_compare.py`:

```python
import pytest

from evals.compare import DatasetMismatch, compare_runs, question_passes, render_comparison
from evals.report import ROWS


def _run(label, outcomes, fingerprint="f1", passed_mean=0.5):
    overall = {key: {"mean": None, "min": None, "max": None} for key, _ in ROWS}
    overall["passed"] = {"mean": passed_mean, "min": passed_mean, "max": passed_mean}
    items = [
        {"id": qid, "repeat": i + 1, "passed": passed}
        for qid, results in outcomes.items()
        for i, passed in enumerate(results)
    ]
    return {
        "meta": {"label": label, "target": "agent", "dataset_fingerprint": fingerprint},
        "items": items,
        "summary": {"overall": overall},
    }


def test_a_question_passes_a_run_on_a_strict_majority_of_repeats():
    run = _run("r", {"q1": [True, True, False], "q2": [True, False], "q3": [False]})

    assert question_passes(run) == {"q1": True, "q2": False, "q3": False}


def test_flips_and_metric_changes():
    before = _run("before", {"q1": [True, True], "q2": [False, False], "q3": [True, True]},
                  passed_mean=0.6)
    after = _run("after", {"q1": [False, False], "q2": [True, True], "q3": [True, True]},
                 passed_mean=0.7)

    result = compare_runs(before, after)

    assert result["newly_failing"] == ["q1"] and result["newly_passing"] == ["q2"]
    assert result["metrics"]["passed"]["delta"] == pytest.approx(0.1)
    assert result["metrics"]["mrr"] == {"before": None, "after": None, "delta": None}
    assert result["dataset_match"] is True


def test_questions_in_only_one_run_are_listed_not_compared():
    before = _run("a", {"q1": [True], "q2": [True]})
    after = _run("b", {"q1": [True], "q3": [False]})

    result = compare_runs(before, after)

    assert (result["only_before"], result["only_after"]) == (["q2"], ["q3"])
    assert result["newly_failing"] == [] and result["newly_passing"] == []


def test_different_datasets_are_refused_unless_allowed():
    before, after = _run("a", {"q1": [True]}, "f1"), _run("b", {"q1": [True]}, "f2")

    with pytest.raises(DatasetMismatch):
        compare_runs(before, after)
    assert compare_runs(before, after, allow_dataset_mismatch=True)["dataset_match"] is False


def test_render_lists_the_flips():
    before = _run("baseline", {"q1": [True]}, passed_mean=1.0)
    after = _run("refusal-fix", {"q1": [False]}, passed_mean=0.0)

    text = render_comparison(compare_runs(before, after), before, after)

    assert "# baseline -> refusal-fix (agent)" in text
    assert "| Pass rate | 1.00 | 0.00 | -1.00 |" in text
    assert "- Newly failing: q1" in text and "- Newly passing: none" in text
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/unit/test_eval_report.py tests/unit/test_eval_compare.py -q`
Expected: `ModuleNotFoundError` for `evals.report` and `evals.compare`.

- [ ] **Step 3: Implement `report.py` and `compare.py`**

Numbers print with two decimals, or `n/a` for `None`. Deltas are signed (`+0.10`). Report lines, in order:

```
# Eval run: <label> (<target>)

- Dataset: <dataset> (<questions> questions x <repeats> repeats)
- Commit: <first 7 of commit, or "unknown">[ (uncommitted changes)]
- Models: chat <chat_model>, judge <judge_model>, embeddings <embedding_model>
- Retrieval: top_k <k>, chunks <chunk_size>/<overlap>
- Started <started_at>, finished <finished_at>

| Metric | Mean | Min | Max |      one row per ROWS entry
| Category | Pass rate |          one row per category

- Errors: <n> (grader errors: <n>)
- Tokens: <target> app, <judge> grader
- Latency: p50 <x> ms, p95 <y> ms
- Failed at least once: <sorted ids, or "none">
```

The comparison prints:

```
# <before label> -> <after label> (<after target>)
```

then a warning line when the datasets differ, then a table with the header `| Metric | Before | After | Change |`, and then these lines:

```
- Newly failing: <ids, or "none">
- Newly passing: <ids, or "none">
- Not in both runs: <ids>    (only when there are any)
```

Both modules get `if __name__ == "__main__": raise SystemExit(main())`. Each takes its JSON paths as positional arguments, and `compare.py` also takes `--allow-dataset-mismatch`.

- [ ] **Step 4: Run the tests and lint**

Run: `.venv/bin/python -m pytest tests/unit/test_eval_report.py tests/unit/test_eval_compare.py -q && .venv/bin/ruff check .`
Expected: `7 passed`, `All checks passed!`

- [ ] **Step 5: Stop for owner review**

Files: `backend/evals/report.py`, `backend/evals/compare.py`, and the two test files.

---

### Task 6: The eval index

**Files:**
- Create: `backend/evals/index.py`
- Test: `backend/tests/integration/test_eval_index.py`

**Interfaces:**
- Consumes:
  - `evals.meta.assert_safe_database` and `database_name`
  - from the app: `app.config.get_settings`, `app.db.engine.AsyncSessionLocal` and `get_engine`, `app.db.migrations.ensure_schema`, `app.services.chunker.read_files` and `chunk_text`, `app.services.embeddings.batch_embeddings`, `app.services.retrieval.store_embedding`
  - the `db_session` fixture from `tests/conftest.py`
- Produces:
  - `index_fingerprint(corpus_dir: Path, chunk_size: int, overlap: int) -> str`
  - `async ensure_database(url: str) -> None`
  - `async ensure_index(corpus_dir: Path, chunk_size: int, overlap: int, client) -> bool`, which is True when it rebuilt

- [ ] **Step 1: Write the failing tests**

`backend/tests/integration/test_eval_index.py`:

```python
import pytest
from sqlalchemy import text

from evals.index import ensure_index
from tests.fakes import FakeOpenAI

pytestmark = pytest.mark.integration


def _corpus(tmp_path):
    corpus = tmp_path / "corpus"
    corpus.mkdir()
    (corpus / "backups.md").write_text("Backups are retained for 35 days. " * 40)
    (corpus / "logs.md").write_text("Audit logs are retained for one year. " * 40)
    return corpus


async def _chunks(session):
    rows = await session.execute(text("SELECT source_path, count(*) FROM document_chunks "
                                      "GROUP BY source_path ORDER BY source_path"))
    counts = dict(rows.all())
    # End the read transaction: ensure_index alters and truncates the table, which waits
    # for every open transaction that touched it.
    await session.commit()
    return counts


async def test_index_is_built_once_and_rebuilt_only_when_inputs_change(db_session, tmp_path):
    corpus, client = _corpus(tmp_path), FakeOpenAI()

    assert await ensure_index(corpus, 1000, 100, client) is True
    first = await _chunks(db_session)
    assert await ensure_index(corpus, 1000, 100, client) is False
    assert await ensure_index(corpus, 500, 50, client) is True
    smaller_chunks = await _chunks(db_session)
    (corpus / "logs.md").write_text("Audit logs are retained for one year.")
    assert await ensure_index(corpus, 500, 50, client) is True

    assert sorted(first) == ["backups.md", "logs.md"]
    assert smaller_chunks["backups.md"] > first["backups.md"]
    assert (await _chunks(db_session))["logs.md"] == 1


async def test_an_emptied_index_is_rebuilt(db_session, tmp_path):
    corpus, client = _corpus(tmp_path), FakeOpenAI()
    await ensure_index(corpus, 1000, 100, client)
    await db_session.execute(text("TRUNCATE document_chunks"))
    await db_session.commit()

    assert await ensure_index(corpus, 1000, 100, client) is True
    assert sorted(await _chunks(db_session)) == ["backups.md", "logs.md"]
```

- [ ] **Step 2: Run them to verify they fail**

Run (with `TEST_DATABASE_URL` set): `.venv/bin/python -m pytest tests/integration/test_eval_index.py -q`
Expected: `ModuleNotFoundError: No module named 'evals.index'`.

- [ ] **Step 3: Implement `index.py`**

`ensure_index` works in these steps:
1. Call `assert_safe_database(get_settings().database_url)`, then `ensure_schema()`.
2. Create the table `eval_index_state (fingerprint TEXT NOT NULL)` if it doesn't exist.
3. Return False only when the stored fingerprint equals `index_fingerprint(...)` and `document_chunks` is not empty.
4. Otherwise, in one session:
   - `TRUNCATE document_chunks RESTART IDENTITY`;
   - ingest every `*.md` with the app's `read_files`, `chunk_text`, `batch_embeddings` and `store_embedding`, storing `source_path` as the file name, not the path;
   - replace the state row;
   - commit once, and return True.

`index_fingerprint` is SHA-256 over `f"{chunk_size}:{overlap}"` followed by each sorted `*.md`'s `name + b"\0" + bytes + b"\0"`.

`ensure_database` calls `assert_safe_database`, then connects to the same server's `postgres` database with `asyncpg.connect(admin_url, ssl=False)`, and creates the database if it is missing.

- [ ] **Step 4: Run the tests and lint**

Run: `.venv/bin/python -m pytest tests/integration/test_eval_index.py -q && .venv/bin/ruff check .`
Expected: `2 passed`, `All checks passed!`

- [ ] **Step 5: Stop for owner review**

Files: `backend/evals/index.py`, `backend/tests/integration/test_eval_index.py`.

---

### Task 7: The two targets

**Files:**
- Create: `backend/evals/targets.py`
- Test: `backend/tests/integration/test_eval_targets.py`

**Interfaces:**
- Consumes:
  - from the app: `app.db.engine.AsyncSessionLocal`, `app.services.agent.run_agent`, `app.services.generation.build_prompt` and `generate_answer`, `app.services.retrieval.search_similar_chunks`
  - `evals.config.Target`; `evals.instrumented_client.InstrumentedClient` and `CallLimitExceeded`
- Produces:
  - a dataclass `TargetResult(answer: str, retrieved_sources: list[str], retrieved_context: list[str], tool_calls: list[dict], latency_ms: float, tokens: dict[str, int], error: str | None = None)`
  - `source_name(chunk: str) -> str`: the file name from a chunk's `Source: <path>` first line
  - `ordered_sources(chunks: list[str]) -> list[str]`: those names, de-duplicated in first-seen order
  - `async run_target(target: Target, question: str, client: InstrumentedClient, top_k: int, timeout_s: float) -> TargetResult`

- [ ] **Step 1: Write the failing tests**

`backend/tests/integration/test_eval_targets.py`:

```python
import asyncio

import pytest

from app.services.retrieval import store_embedding
from evals.instrumented_client import InstrumentedClient
from evals.targets import ordered_sources, run_target, source_name
from tests.fakes import FakeOpenAI, fake_embedding, text_reply, tool_reply

pytestmark = pytest.mark.integration


async def _store(session, source_path, index, content):
    await store_embedding(content, fake_embedding(content), source_path, index, session)


@pytest.fixture
async def indexed(db_session):
    await _store(db_session, "/abs/path/backups.md", 0, "backups are retained for 35 days")
    await _store(db_session, "logs.md", 0, "audit logs are retained for one year")
    await db_session.commit()


def test_source_names_come_from_the_first_line():
    chunks = ["Source: /a/b/backups.md\ntext", "Source: logs.md\nmore", "Source: /x/backups.md\n"]

    assert source_name(chunks[0]) == "backups.md"
    assert ordered_sources(chunks) == ["backups.md", "logs.md"]


async def test_agent_target(indexed):
    fake = FakeOpenAI([tool_reply(("vector_search", {"query": "backups retained"})),
                       text_reply("Backups are kept for 35 days.")])

    result = await run_target("agent", "How long are backups kept?",
                              InstrumentedClient(fake, 8), top_k=2, timeout_s=5)

    assert result.error is None
    assert result.answer == "Backups are kept for 35 days."
    assert result.retrieved_sources == ["backups.md", "logs.md"]
    assert result.tool_calls == [{"name": "vector_search", "args": {"query": "backups retained"}}]
    assert result.tokens == {"prompt": 20, "completion": 10, "total": 30, "chat_calls": 2}


async def test_single_shot_target(indexed):
    fake = FakeOpenAI([text_reply("35 days.")])

    result = await run_target("single_shot", "How long are backups retained?",
                              InstrumentedClient(fake, 8), top_k=1, timeout_s=5)

    assert (result.error, result.answer, result.tool_calls) == (None, "35 days.", [])
    assert result.retrieved_sources == ["backups.md"]
    assert result.retrieved_context[0].startswith("Source: /abs/path/backups.md\n")


async def test_a_runaway_agent_hits_the_call_limit(indexed):
    fake = FakeOpenAI([tool_reply(("list_documents", {})) for _ in range(5)])

    result = await run_target("agent", "q?", InstrumentedClient(fake, 3), top_k=2, timeout_s=5)

    assert result.error == "call_limit: more than 3 model calls"
    assert result.answer == "" and result.tokens["chat_calls"] == 3


async def test_a_slow_target_times_out(indexed):
    class SlowClient(FakeOpenAI):
        def __init__(self):
            super().__init__()

            async def never(**kwargs):
                await asyncio.sleep(10)

            self.chat.completions.create = never

    result = await run_target("single_shot", "q?", InstrumentedClient(SlowClient(), 8),
                              top_k=1, timeout_s=0.05)

    assert result.error == "timeout: no answer within 0.05 s"


async def test_an_exception_becomes_an_error(indexed):
    fake = FakeOpenAI()  # no scripted replies, so the first chat call raises

    result = await run_target("single_shot", "q?", InstrumentedClient(fake, 8), top_k=1,
                              timeout_s=5)

    assert result.error == "error: AssertionError: FakeOpenAI ran out of scripted chat replies"
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/integration/test_eval_targets.py -q`
Expected: `ModuleNotFoundError: No module named 'evals.targets'`.

- [ ] **Step 3: Implement `targets.py`**

- **`agent`:** `run_agent(question, session, client, top_k=top_k)`, which yields the answer, its `sources` chunks and its `tool_calls`.
- **`single_shot`:** `search_similar_chunks(question, session, client, top_k=top_k)`, then `generate_answer(build_prompt(question, chunks), client)`, with `tool_calls` set to `[]`.
- **`run_target`:**
  - It opens its own `AsyncSessionLocal()` inside `client.track()`, and runs the target under `asyncio.wait_for(..., timeout_s)`.
  - It never raises. Failures become `error`, exactly:
    - `f"call_limit: {exc}"`
    - `f"timeout: no answer within {timeout_s:g} s"`
    - `f"error: {type(exc).__name__}: {exc}"`
  - `tokens` holds `prompt`, `completion`, `total` and `chat_calls` from the `CallLog`.
  - `latency_ms` is rounded to 0.1.

- [ ] **Step 4: Run the tests and lint**

Run: `.venv/bin/python -m pytest tests/integration/test_eval_targets.py -q && .venv/bin/ruff check .`
Expected: `6 passed`, `All checks passed!`

- [ ] **Step 5: Stop for owner review**

Files: `backend/evals/targets.py`, `backend/tests/integration/test_eval_targets.py`.

---

### Task 8: The harness, the command line, and the docs

**Files:**
- Create: `backend/evals/harness.py`, `backend/evals/run.py`, `backend/evals/RESULTS.md`
- Modify: `backend/evals/README.md` (append a section), `.gitignore` (one line), `.github/workflows/ci.yml` (one line)
- Test: `backend/tests/integration/test_eval_run.py`, `backend/tests/unit/test_eval_run_cli.py`

**Interfaces:**
- Consumes everything above: `EvalConfig`, `load_dataset`, `ensure_index`, `InstrumentedClient`, `run_target`, `code_scores`, `item_passed`, `judge_item`, `empty_judgement`, `summarize`, `dataset_fingerprint`, `git_state`, and `ensure_database`. The tests also use `render_report`.
- Produces from `evals.harness`, `async run_eval(config: EvalConfig, client, judge_client) -> dict`, returning `{"meta", "items", "summary"}`:
  - **`meta` keys:** `label`, `target`, `started_at`, `finished_at` (UTC ISO, seconds), `git`, `dataset` (file name), `dataset_fingerprint`, `questions`, `chat_model`, `embedding_model`, `judge_model`, `top_k`, `chunk_size`, `overlap`, `repeats`, `concurrency`, `max_model_calls`, `timeout_s`, `refusal_phrase`, `index_rebuilt`.
  - **Each record in `items`:** `id`, `category`, `repeat`, `question`, `answer`, `retrieved_sources`, `tool_calls`, `latency_ms` and `tokens`; the target's `error`; every key from `code_scores` and from `judge_item`; then `passed`.
  - **Order:** records are ordered by repeat (outer loop, starting at 1), then by question in dataset order.
- Produces from `evals.run`:
  - `DEFAULT_APP_DATABASE_URL = "postgresql://postgres:postgres@localhost:5432/ragdemo"`
  - `default_eval_database_url() -> str`
  - `results_filename(label: str, target: str, when: datetime) -> str`
  - `write_results(results: dict, results_dir: Path) -> Path`
  - `parse_args(argv) -> argparse.Namespace`
  - `main(argv: list[str] | None = None) -> int`

- [ ] **Step 1: Write the failing tests**

`backend/tests/integration/test_eval_run.py`:

```python
import json

import pytest

from evals.config import EvalConfig
from evals.harness import run_eval
from evals.report import render_report
from evals.run import write_results
from tests.fakes import FakeOpenAI, text_reply, tool_reply

pytestmark = pytest.mark.integration

REFUSAL = "I cannot find this information in the document."


def _verdict(score):
    return text_reply(json.dumps({"score": score, "reason": f"scored {score}"}))


@pytest.fixture
def small_dataset(tmp_path):
    corpus = tmp_path / "corpus"
    corpus.mkdir()
    (corpus / "backups.md").write_text("Backups are retained for 35 days and then deleted.")
    (corpus / "logs.md").write_text("Audit logs are retained for one year.")
    records = [
        {"id": "sf-a", "category": "single_fact", "question": "How long are backups kept?",
         "expected_sources": ["backups.md"], "reference_answer": "35 days.",
         "must_include": [["35 days"]], "must_not_include": ["one year"],
         "should_refuse": False},
        {"id": "un-a", "category": "unanswerable", "question": "What is the security budget?",
         "expected_sources": [], "reference_answer": REFUSAL, "must_include": [],
         "should_refuse": True, "absent_terms": ["budget"]},
        {"id": "sf-b", "category": "single_fact", "question": "How long are audit logs kept?",
         "expected_sources": ["logs.md"], "reference_answer": "One year.",
         "must_include": [["one year"]], "should_refuse": False},
    ]
    dataset = tmp_path / "small.jsonl"
    dataset.write_text("".join(json.dumps(r) + "\n" for r in records))
    return dataset, corpus


async def test_a_full_run_scores_summarizes_and_reports(db_session, small_dataset, tmp_path):
    dataset, corpus = small_dataset
    one_repeat_of_answers = [
        tool_reply(("vector_search", {"query": "backup retention"})),
        text_reply("Backups are kept for 35 days."),  # sf-a: correct
        text_reply(REFUSAL),  # un-a: refuses
        tool_reply(("vector_search", {"query": "audit logs"})),
        text_reply("Audit logs are kept for 35 days."),  # sf-b: wrong
    ]
    one_repeat_of_grades = [_verdict(2), _verdict(2), _verdict(1), _verdict(0), _verdict(2)]
    app_client = FakeOpenAI(one_repeat_of_answers * 2)
    judge_client = FakeOpenAI(one_repeat_of_grades * 2)
    config = EvalConfig(target="agent", label="Small run", judge_model="grader",
                        dataset_path=dataset, corpus_dir=corpus, repeats=2, concurrency=1)

    results = await run_eval(config, app_client, judge_client)

    meta, items, summary = results["meta"], results["items"], results["summary"]
    assert (meta["label"], meta["target"], meta["questions"], meta["repeats"]) == (
        "Small run", "agent", 3, 2)
    assert meta["index_rebuilt"] is True and len(meta["dataset_fingerprint"]) == 64
    assert meta["judge_model"] == "grader"
    assert [(r["id"], r["repeat"], r["passed"]) for r in items] == [
        ("sf-a", 1, True), ("un-a", 1, True), ("sf-b", 1, False),
        ("sf-a", 2, True), ("un-a", 2, True), ("sf-b", 2, False),
    ]
    sf_b = items[2]
    assert (sf_b["facts_score"], sf_b["correctness"], sf_b["retrieved_sources"][0]) == (
        0.0, 0, "logs.md")
    assert items[1]["declined"] == 1 and items[1]["correctness"] is None
    assert summary["overall"]["passed"] == pytest.approx(
        {"mean": 2 / 3, "min": 2 / 3, "max": 2 / 3})
    assert summary["by_category"]["single_fact"]["passed"]["mean"] == 0.5
    assert summary["by_category"]["unanswerable"]["correct_refusal"]["mean"] == 1.0
    assert summary["errors"] == 0
    # 10 scripted app replies and 10 grader replies, at 15 tokens each.
    assert summary["tokens"] == {"target": 10 * 15, "judge": 10 * 15}

    path = write_results(results, tmp_path / "results")
    assert json.loads(path.read_text())["summary"] == json.loads(json.dumps(summary))
    assert "# Eval run: Small run (agent)" in render_report(json.loads(path.read_text()))
```

`backend/tests/unit/test_eval_run_cli.py`:

```python
import json
from datetime import UTC, datetime

import pytest

from evals.run import (
    default_eval_database_url,
    main,
    parse_args,
    results_filename,
    write_results,
)


def test_eval_database_url_prefers_eval_database_url(monkeypatch):
    monkeypatch.setenv("EVAL_DATABASE_URL", "postgresql://u:p@h:5433/custom_eval")

    assert default_eval_database_url() == "postgresql://u:p@h:5433/custom_eval"


def test_eval_database_url_renames_the_app_database(monkeypatch):
    monkeypatch.delenv("EVAL_DATABASE_URL", raising=False)
    monkeypatch.setenv("DATABASE_URL", "postgresql://u:p@h:5433/ragdemo")

    assert default_eval_database_url() == "postgresql://u:p@h:5433/ragdemo_eval"


def test_results_filename_is_timestamped_and_safe():
    when = datetime(2026, 10, 24, 18, 5, 9, tzinfo=UTC)

    assert results_filename("Baseline run #1!", "agent", when) == (
        "20261024T180509Z-baseline-run-1-agent.json"
    )
    assert results_filename("!!!", "single_shot", when) == "20261024T180509Z-run-single_shot.json"


def test_write_results_creates_the_folder_and_writes_json(tmp_path):
    results = {"meta": {"label": "baseline", "target": "agent"}, "items": [], "summary": {}}

    path = write_results(results, tmp_path / "results")

    assert path.parent == tmp_path / "results" and path.name.endswith("-baseline-agent.json")
    assert json.loads(path.read_text()) == results


def test_target_and_label_are_required():
    with pytest.raises(SystemExit):
        parse_args(["--label", "x"])
    with pytest.raises(SystemExit):
        parse_args(["--target", "both", "--label", "x"])
    assert parse_args(["--target", "agent", "--label", "x"]).repeats == 1


def test_main_refuses_a_database_it_could_wipe(monkeypatch):
    monkeypatch.setenv("EVAL_DATABASE_URL", "postgresql://u:p@h:5433/ragdemo")

    with pytest.raises(ValueError, match="must end in _eval or _test"):
        main(["--target", "agent", "--label", "x"])
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/integration/test_eval_run.py tests/unit/test_eval_run_cli.py -q`
Expected: `ModuleNotFoundError` for `evals.harness` and `evals.run`.

- [ ] **Step 3: Implement `harness.py`**

- **Setup:** load the dataset and keep the first `config.limit` questions if set. Then call `ensure_index` with the app client, and wrap that client in `InstrumentedClient(client, config.max_model_calls)`.
- **Asking:** gate each question with `asyncio.Semaphore(config.concurrency)`, and gather in record order. Inside the semaphore, in this order:
  - `run_target`;
  - `code_scores`;
  - `judge_item` with `judge_client`, or `empty_judgement()` when the target errored;
  - `item_passed`.
- **Meta:** the models come from `app.config.get_settings()`.

- [ ] **Step 4: Implement `run.py`**

- **`default_eval_database_url()`:** returns a non-blank `EVAL_DATABASE_URL`. Otherwise it takes `DATABASE_URL` (or `DEFAULT_APP_DATABASE_URL`) with the last path segment replaced by `ragdemo_eval`.
- **`results_filename`:** returns `f"{when:%Y%m%dT%H%M%SZ}-{slug}-{target}.json"`. The slug is the lowercased label with each run of characters outside `[a-z0-9_-]` replaced by `-`, stripped of `-`, or `run` if empty.
- **`write_results`:** creates the folder and writes `json.dumps(results, indent=2)` plus a newline.
- **`parse_args` flags:** `--target` (required, choices `TARGETS`), `--label` (required), `--dataset` (default `policies_v1.jsonl`, under `DATASETS_DIR`), `--top-k`, `--chunk-size`, `--overlap`, `--repeats`, `--concurrency`, `--limit`, and `--judge-model`.
- **`main`:** the order matters.
  1. Parse the arguments.
  2. Run `assert_safe_database` on `default_eval_database_url()`.
  3. Set `os.environ["DATABASE_URL"]` to that URL.
  4. Only then import `openai.AsyncOpenAI`, `app.config.get_settings`, `evals.harness.run_eval` and `evals.index.ensure_database`.
  5. Build the `EvalConfig`. The judge model is the flag's value, or `default_judge_model()`.
  6. Inside `asyncio.run`, call `ensure_database`, create `AsyncOpenAI(api_key=get_settings().openai_api_key or None)`, call `run_eval(config, client, client)`, and close the client.
  7. Write the results to `RESULTS_DIR` and print `Wrote <path>` and `Pass rate: <x.x%>  errors: <n>`.
  8. Return 0.

  End the file with `if __name__ == "__main__": raise SystemExit(main())`.

- [ ] **Step 5: Run the tests and lint**

Run: `.venv/bin/python -m pytest tests/integration/test_eval_run.py tests/unit/test_eval_run_cli.py -q && .venv/bin/ruff check .`
Expected: `7 passed`, `All checks passed!`

- [ ] **Step 6: Smoke-test the command line without spending anything**

Run: `.venv/bin/python -m evals.run --help | head -1`
Expected: `usage: python -m evals.run [-h] --target {agent,single_shot} --label LABEL`

Run: `EVAL_DATABASE_URL=postgresql://postgres:postgres@localhost:5433/ragdemo .venv/bin/python -m evals.run --target agent --label x 2>&1 | tail -1`
Expected: a `ValueError` line containing `must end in _eval or _test`.

- [ ] **Step 7: Docs and wiring**

- Append this section to `backend/evals/README.md`, exactly:

````markdown
## Running the harness

The harness asks every question in a dataset through one of the app's two answer paths, scores the answers, and writes a results file. Runs call OpenAI for real, so they cost money. Start with a small pilot.

Setup, once per shell:

```bash
docker compose up -d postgres        # if 5432 is taken: POSTGRES_PORT=5433 docker compose up -d postgres
cd backend
source .venv/bin/activate
export EVAL_DATABASE_URL=postgresql://postgres:postgres@localhost:5433/ragdemo_eval
```

The harness indexes the corpus into its own database. It refuses any database whose name does not end in `_eval` or `_test`, because indexing empties the chunk table. `OPENAI_API_KEY` and `CHAT_MODEL` come from `backend/.env`, as they do for the app. Set `EVAL_JUDGE_MODEL` to grade with a different model from the one being graded.

```bash
python -m evals.run --target agent --label pilot --limit 3              # a cheap first look
python -m evals.run --target agent --label baseline --repeats 3         # the /chat agent
python -m evals.run --target single_shot --label baseline --repeats 3   # the /chat/stream path
python -m evals.report evals/results/<file>.json
python -m evals.compare evals/results/<before>.json evals/results/<after>.json
python -m evals.calibrate                                               # does the grader agree with hand labels?
```

The pilot's report shows the tokens it used, which is the basis for estimating a full run. Results files are git-ignored. Record the runs worth keeping in `RESULTS.md`.

### How an answer passes

- An answerable question passes when every required fact is present, no forbidden value appears, it does not refuse, and the grading model gives full marks for both correctness and grounding.
- An unanswerable question passes when the answer contains "I cannot find this information".
- A timeout, a run past the limit of 8 model calls per question, or an API error counts as a failure and is reported separately.

### Reading results

- **Refusing versus declining.** A refusal counts only the exact phrase. The grader also reports `declined`, which counts any wording of "I don't know". If `declined` is high and refusals are low, the app declines but not in the agreed words. If both are low, it is making answers up.
- **md-05:** the code-based checks only really cover the incident-response half of the answer. The grader's correctness score covers the continuity-plan half.
- **vc-01:** the answer ("quarterly") also appears in the vendor policy, so a correct answer can come from a document the retrieval metrics do not count.
- **sf-03 and md-04:** at the default chunk size, the exceptions sentence in the information security policy is split across two chunks, and "at most one renewal" is only in the second.
````

- Create `backend/evals/RESULTS.md`, exactly:

```markdown
# Eval results

Each entry records one run worth citing: what changed, why, and what the numbers did. Raw results files live in `evals/results/` and are not committed, so copy the numbers here from `python -m evals.report` and `python -m evals.compare`.

Use this shape for each entry:

### YYYY-MM-DD: label (target)

- **Hypothesis:** what you expected the change to do, and why.
- **Change:** the commit or diff.
- **Dataset:** policies_v1, fingerprint from `meta.dataset_fingerprint` (first 12 characters).
- **Before and after:** the table from `python -m evals.compare`.
- **Flips:** questions that went from pass to fail or fail to pass, and why.

No runs recorded yet.
```

- Append `backend/evals/results/` to the repo-root `.gitignore`.
- In `.github/workflows/ci.yml`, change `pytest --cov=app --cov-report=term-missing` to `pytest --cov=app --cov=evals --cov-report=term-missing`.

- [ ] **Step 8: Full suite**

Run (with `TEST_DATABASE_URL` set): `.venv/bin/python -m pytest -q && .venv/bin/ruff check .`
Expected: `260 passed`, `All checks passed!`

- [ ] **Step 9: Stop for owner review**

Files: `backend/evals/harness.py`, `backend/evals/run.py`, `backend/evals/RESULTS.md`, `backend/evals/README.md`, `.gitignore`, `.github/workflows/ci.yml`, and the two test files.

---

### Task 9: Grader calibration

**Files:**
- Create: `backend/evals/calibrate.py`, `backend/evals/datasets/judge_calibration_v1.jsonl`
- Test: `backend/tests/unit/test_eval_calibrate.py`

**Interfaces:**
- Consumes: `evals.judge.correctness_messages` and `grade`; `evals.dataset.load_dataset` and `DATASETS_DIR`; `evals.config.default_judge_model`.
- Produces:
  - `CALIBRATION_PATH = DATASETS_DIR / "judge_calibration_v1.jsonl"`
  - a pydantic `CalibrationCase(id: str, item_id: str, answer: str, expected: int, why: str)`, with `extra="forbid"`
  - `load_calibration(path: Path = CALIBRATION_PATH) -> list[CalibrationCase]`
  - `async calibrate(client, model: str, items: dict[str, EvalItem], cases: list[CalibrationCase]) -> dict`, returning `{"cases", "agreed", "agreement", "disagreements": [{"id", "expected", "got", "reason"}]}`, where `reason` is the verdict's reason or else its error
  - `main(argv: list[str] | None = None) -> int`

- [ ] **Step 1: Write the calibration labels and the failing tests**

`backend/evals/datasets/judge_calibration_v1.jsonl`, exactly. Each case grades one answer for correctness against a policies_v1 question, and covers every score 0, 1 and 2, including concise answers and answers with true extra detail:

```jsonl
{"id": "cal-01", "item_id": "sf-13", "answer": "35 days.", "expected": 2, "why": "Exact answer."}
{"id": "cal-02", "item_id": "sf-13", "answer": "Backups are kept for 35 days and then permanently deleted.", "expected": 2, "why": "Correct, with a correct extra detail the question did not ask for."}
{"id": "cal-03", "item_id": "sf-13", "answer": "Backups are kept for one year.", "expected": 0, "why": "Uses the log retention period instead."}
{"id": "cal-04", "item_id": "sf-17", "answer": "The recovery time objective is 4 hours.", "expected": 1, "why": "Missing the recovery point objective, which the question asks for."}
{"id": "cal-05", "item_id": "sf-17", "answer": "An RTO of 4 hours and an RPO of 1 hour.", "expected": 2, "why": "Both values correct."}
{"id": "cal-06", "item_id": "md-01", "answer": "The vendor must tell Quillmark within 24 hours.", "expected": 1, "why": "Missing the customer notification deadline."}
{"id": "cal-07", "item_id": "md-01", "answer": "The vendor has 72 hours to tell Quillmark, and Quillmark has 24 hours to notify customers.", "expected": 0, "why": "The two deadlines are swapped."}
{"id": "cal-08", "item_id": "vc-01", "answer": "Quarterly.", "expected": 2, "why": "Current policy."}
{"id": "cal-09", "item_id": "vc-01", "answer": "Semi-annually, every six months.", "expected": 0, "why": "Superseded policy."}
{"id": "cal-10", "item_id": "sf-04", "answer": "Public, Internal, and Confidential.", "expected": 1, "why": "Missing Restricted."}
{"id": "cal-11", "item_id": "md-04", "answer": "Hardware security keys. The CISO approves exceptions, which last up to 90 days.", "expected": 2, "why": "All three parts correct."}
{"id": "cal-12", "item_id": "sf-02", "answer": "Within 30 days of starting, and then every year.", "expected": 2, "why": "Correct; the yearly repeat is extra but true."}
```

`backend/tests/unit/test_eval_calibrate.py`:

```python
import json

from evals.calibrate import CalibrationCase, calibrate, load_calibration
from evals.dataset import DATASETS_DIR, load_dataset
from tests.fakes import FakeOpenAI, text_reply

ITEMS = {item.id: item for item in load_dataset(DATASETS_DIR / "policies_v1.jsonl")}


def test_the_shipped_calibration_set_is_well_formed():
    cases = load_calibration()

    assert len(cases) == 12
    assert len({case.id for case in cases}) == 12
    assert all(case.item_id in ITEMS for case in cases)
    assert {case.expected for case in cases} == {0, 1, 2}


async def test_agreement_counts_matching_scores():
    cases = [
        CalibrationCase(id="c1", item_id="sf-13", answer="35 days.", expected=2, why="exact"),
        CalibrationCase(id="c2", item_id="sf-13", answer="One year.", expected=0, why="wrong"),
    ]
    client = FakeOpenAI([
        text_reply(json.dumps({"score": 2, "reason": "right"})),
        text_reply(json.dumps({"score": 1, "reason": "partly"})),
    ])

    result = await calibrate(client, "grader", ITEMS, cases)

    assert (result["cases"], result["agreed"], result["agreement"]) == (2, 1, 0.5)
    assert result["disagreements"] == [{"id": "c2", "expected": 0, "got": 1, "reason": "partly"}]
```

- [ ] **Step 2: Run them to verify they fail**

Run: `.venv/bin/python -m pytest tests/unit/test_eval_calibrate.py -q`
Expected: `ModuleNotFoundError: No module named 'evals.calibrate'`.

- [ ] **Step 3: Implement `calibrate.py`**

- `calibrate` grades each case's answer with `correctness_messages(item.question, item.reference_answer, case.answer)` and `grade(..., {0, 1, 2})`.
- `main` takes `--judge-model` and loads policies_v1 into a dict keyed by `id`. It runs inside `asyncio.run` with its own `AsyncOpenAI` client, which it closes afterwards, the same way as `run.py`. It prints, in order:
  - `Grader <model> agreed with <agreed> of <cases> labels.`
  - one `- <id>: expected <e>, got <g> (<reason>)` line per disagreement
  - the result as JSON

  It returns 0, and ends with the `__main__` guard.

- [ ] **Step 4: Run the full suite and lint**

Run (with `TEST_DATABASE_URL` set): `.venv/bin/python -m pytest -q && .venv/bin/ruff check .`
Expected: `262 passed`, `All checks passed!`

- [ ] **Step 5: Stop for owner review**

Files: `backend/evals/calibrate.py`, `backend/evals/datasets/judge_calibration_v1.jsonl`, `backend/tests/unit/test_eval_calibrate.py`.

---

## After Plan 3

- **Paid runs are next, and only with the owner's go-ahead:**
  1. A three-question pilot (`--limit 3`). Its token counts give a cost estimate.
  2. A calibration run.
  3. Full baselines for both targets with `--repeats 3`.
- **Then spec Part 4, the improvement loop:**
  1. Read the failures and write a hypothesis.
  2. Make one owner-reviewed change to the app. The likely first is D1, the agent prompt's missing refusal line.
  3. Rerun, compare, and record the result in `RESULTS.md`.
