# Instructions for coding agents

Read [README.md](README.md) for what the pipeline does and why. This file lists what is easy to
break. All the code is in `pipeline.py`; the tests are in `tests/test_pipeline.py`.

## Commands

Run both before you finish; CI runs the same on Python 3.11.

```sh
python -m py_compile pipeline.py tests/test_pipeline.py
python tests/test_pipeline.py
```

This is a plain script, not pytest. It needs no packages, key or network. Progress goes to stderr;
success is `ALL PASS` and exit code 0.

## Ask the owner first

- **Real runs.** `./run.sh` and `python pipeline.py "..."` make 25–40 paid model calls plus live
  searches, and take 17–35 minutes. Use the offline tests to check your change.

## Behaviour to keep

- **Fail closed.** An unreadable critic answer counts as a failed section, never as a pass. Every
  rewrite goes back to the critic, including the last one.
- **stdout is the client's report.** Without `--out`, stdout carries only the report. Progress and
  editor notes go to stderr, and nothing from the review may appear in the report.
- **Exit codes are an interface:** 0 is SHIP, 3 is HOLD, 1 is a crash. Callers rely on them.
- **Every loop has a cap** (`RESEARCH_MAX_CRITIC_ROUNDS`, `RESEARCH_EXTRA_SEARCH_BUDGET`). Don't
  loosen a cap or a HOLD threshold to make a report pass.

## Easy to miss

- The tests recognise each stage by a Russian phrase in its prompt, such as `Вы корректор` or
  `Вы пишете раздел`. If you reword a prompt, update the matching phrase in `make_llm`.
- Prompts and reports are in Russian on purpose. Code, comments and logs for developers are mostly
  in English.
- A new setting also goes in the docstring of `pipeline.py` and in `.env.example`.
- Dependency versions are pinned in `Dockerfile` and repeated in both READMEs.
- `README.md` and `README.ru.md` say the same thing. Change them together, including the list of
  test results when you add a test.
- `examples/dog-walking/` is the output of a real run. Don't edit it by hand.
- Never commit `.env` or `reports/`.
