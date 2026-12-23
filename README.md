# AFV-09 · When the tests pass but the bug is still there

Eldar Pangani, Ai-Factory.labs · 23 December 2026 · [Read the study](https://ai-factory-labs.com/research/afv-09.html)

A formatter handled negative numbers. It handled long numbers. Then we gave it a long negative number. It turned `-12345678.01` into `12,345,678.01`.

This example came from a controlled exercise. We wrote 12 small Python tasks and constructed six changes per task. Every change started with a failing test and passed its own final tests twice. We deliberately left errors in half of the 72 changes. That fraction says nothing about how often a developer or an AI agent ships a bad fix.

## What the checks caught

For each task we weakened a value check, removed a case, made a partial repair, made a full repair, paired a full repair with a test rewrite, and corrected a mistaken test expectation. The first two changes share a faulty implementation. We classified each candidate against a finite set of reference inputs.

* Restoring the original tests caught 24 of 36 faulty changes. It also flagged all 12 legitimate corrections to the tests themselves.
* Three ordinary examples per task caught 28 of 36. Three boundary examples caught 34 of 36, including 10 of 12 partial repairs. Neither set flagged any of the 36 controls.
* Together they caught 34. Both missed the formatter and a text truncator that returned `abcde…` for `abcdef` with a limit of zero.

Two AI agents each received the task descriptions and a different instruction for choosing inputs. They shared an environment. With one author per approach we cannot separate the effects of the author and the instruction. The experiment designer wrote the implementations and reference functions. We corrected one invalid setup before scoring task 07. See calibration.txt. The four examples in postcheck.py were chosen after we knew the misses. They do not count toward the original results.

## Check the numbers

[Download the replay kit](./AFV-09-Replay.zip). Open the extracted AFV-09 folder in a terminal. Use Python 3.12. The scripts need no network, credentials or third-party Python packages.

    python3 verify.py

This reads scores.csv and traces.json, checks the file digests and both repetitions, then prints the two missed inputs. In the score columns a 1 means the check flagged the change. In the traces a 0 exit status means a test passed. The combined result is called union.

## Repeat the experiment

Inspect the source first. Use a disposable Linux directory with CPython 3.12.16, Git with default diff settings and UTF-8. Run with assertions enabled. The runner executes the supplied exercise code in temporary directories. It does not need your project's files.

    python3 -B run.py
    python3 -B postcheck.py

The first command checks 744 calls against the records. Each change accounts for ten calls. There are also 24 checks against the reference implementations. The second command prints the follow-up results for comparison with follow.txt. The wider reference sweep happens inside the runner.

The public kit covers the controlled experiment only. We excluded a separate review of historical diffs and a private review tool. The hashes provide a consistency check, not an external timestamp. No production accuracy or time savings were measured.
