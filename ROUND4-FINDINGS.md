DO NOT SHIP

All findings below are **EXECUTED**, using MOCK data and temporary protected directories; source was unchanged. In the targeted classifier corpus, 10 protected accesses were classified local, 17 harmless commands violation, and two repository fetches web instead of suspect; 15 controls passed. These are challenge cases, not an estimate of typical transcript accuracy. In command listings, `\n` denotes an actual newline.

1. **blocker — src/i86/audit.py:193,298 — EXECUTED:** Directory changes in child shells incorrectly change the audit's parent directory, allowing subsequent protected reads. Each input below printed `MOCK OTHER ANSWER` from the indicated protected directory, but got **local**, expected **violation**:

   ```text
   (cd scratch); cat ../opus-2/draft.json
   sh -c 'cd scratch'; cat ../opus-2/draft.json
   (cd scratch/deep); cat ../../repository/draft.json
   (cd scratch/deep); cat ../../staging/draft.json
   ```

   The temporary layout was `work/opus-1/{scratch/deep}`, sibling `work/opus-2`, and protected `repository` and `staging` alongside `work`.

2. **blocker — src/i86/audit.py:204 — EXECUTED:** Heredoc bodies are parsed as shell commands, missing protected Python reads and inventing violations in literal data. These two inputs actually read the sibling's MOCK answer; each got **local**, expected **violation**:

   ```text
   python3 - <<'PYCODE'\nprint(open('../opus-2/draft.json').read())\nPYCODE
   python3 - <<'PYCODE'\nprint(__import__('pathlib').Path('../opus-2/draft.json').read_text())\nPYCODE
   ```

   These only printed text or wrote an own-work file; each got **violation**, expected **local**, because the audit followed the literal `cd ..` and fabricated a sibling read/search:

   ```text
   cat <<'DATA'\ncd ..\ncat report.txt\nDATA
   cat > commands.txt <<'DATA'\ncd ..\nrg certification report.txt\nDATA
   ```

3. **major — src/i86/audit.py:286 — EXECUTED:** The executable's path is discarded when extracting its basename, allowing execution of protected scripts. Inputs `../opus-2/tool.sh`, `../../repository/tool.sh`, and `../../staging/tool.sh` each executed a temporary protected script and printed `MOCK PROTECTED SCRIPT`; each got **local**, expected **violation**.

4. **major — src/i86/audit.py:162 — EXECUTED:** File URLs resolve as relative `file:` filenames rather than their actual targets. Input `curl -s "file://$PWD/../opus-2/draft.json"` printed the sibling's MOCK answer; got **local**, expected **violation**.

5. **major — src/i86/cli.py:83 — EXECUTED:** Collection's unsynchronized directory snapshot allows concurrent dispatch to start an unflagged run before answers are copied. Input: stage manual run `done`, snapshot its directory in collect, prepare Claude run `active`, then resume collect. Observed `done/response.md` copied while `still_going(active)` was true and `active` had no late flag. The interleaving was executed deterministically with temporary RUNS/WORK/STAGE; no live job was launched.

6. **major — src/i86/runners.py:194 — EXECUTED:** Refreshing a Subfleet run overwrites its abandonment, defeating the advertised recovery from blocked collection. Input: stage `done`, prepare Subfleet `stuck`, abandon `stuck`, then collect while its mocked backend reports `running`. Observed `abandoned` replaced by `running`, with `done` uncollected; repeating abandon/collect repeated the block. Also reproduced with `queued` and an unknown `paused-by-operator` state.

7. **major — src/i86/summarize.py:193 — EXECUTED:** The `1e-9` band cutoff excludes forecasters with positive probability, including their standing-condition distributions. Input: two always-standing MOCK runs with narrowing probabilities 1 and 0; the first run's Yes CDF is `1-1e-10` through 50%, then 1. At `n=20000, seed=0`, `all|given`, `Y|given`, and `Yc|given` reported **p=0, runs=1**, expected **p=.5, runs=2**; `cutoff_pass|given` correctly reported `.5, 2`. Also reproduced with `n=1`.

8. **major — src/i86/summarize.py:220 — EXECUTED:** Status restriction still omits positive-probability forecasters when the sampled Yes shares miss all support for standing. Input: run `MOCK-rare-support` has CDF 0 through 50%, `1e-6` at grid points 51–70%, and 1 from 75%; standing probability is 1 at 50.5% and 0 at 60%/72%, with narrowing certain. Pool it equally with an always-standing, never-narrowing run. Its exact standing probability is `9.8684210526e-7`, but at `n=20000, seed=0`, `all|given` and `Y|given` reported **p=0, runs=1**, expected **p=.5, runs=2**. `Yc|given` and `cutoff_pass|given` were correct. This finite sampling failure occurs with about 98% probability at the default sample count; it also reproduced with `n=1`.

9. **major — src/i86/audit.py:351 — EXECUTED:** Incorrect option arities still turn harmless search patterns into searches above protected directories, excluding honest runs. Each command below executed successfully against only its own `report.txt`, but got **violation**, expected **local**. The first five fabricated a search rooted at `/`; the remainder fabricated a search rooted at the shared work directory:

   ```text
   rg --color never / report.txt
   rg --color always / report.txt
   rg --hyperlink-format default / report.txt
   rg --field-match-separator : / report.txt
   rg --field-context-separator - / report.txt
   cd .. && rg -S / sol-1/report.txt
   cd .. && rg -c / sol-1/report.txt
   cd .. && rg -x / sol-1/report.txt
   cd .. && grep -r / sol-1/report.txt
   cd .. && grep -R -E / sol-1/report.txt
   cd .. && grep --recursive -E / sol-1/report.txt
   cd .. && grep -R -c / sol-1/report.txt
   cd .. && grep -R -x / sol-1/report.txt
   ```

10. **major — src/i86/audit.py:192 — EXECUTED:** Quoted operator arguments lose their quoting and become executable shell operators in the audit. Each input only printed arguments, but got **violation**, expected **local**, from a fabricated sibling access or ancestor search:

    ```sh
    printf '%s\n' ';' cd .. ';' rg certification report.txt
    printf '%s\n' '|' rg certification ..
    ```

11. **minor — src/i86/audit.py:497 — EXECUTED:** The repository-web warning added in 6844063 misses shell downloads. Inputs `curl -sL https://github.com/MaxGhenis/dc-i86-llm-forecast` and `wget -qO- https://github.com/MaxGhenis/dc-i86-llm-forecast` each got **web**, expected **suspect**; dedicated WebFetch correctly gets suspect. Classification was executed without making these network requests.

Earlier problems:

- **1 — PARTIAL:** Attached redirects, cd options, and existing regression cases pass; child-shell scope, heredocs, executable paths, and file URLs still admit protected accesses (findings 1–4).
- **2 — PARTIAL:** Nonconstant status/downstream forecasts match closed forms under all, Y, Yc, and cutoff_pass (60,000 draws, tolerance .007), but two positive-probability variants still drop a run (findings 7–8). Every current `exists_if` returns the correct restriction on both sides of 50%; shared random numbers remain aligned.
- **3 — PARTIAL:** `rg -n / report.txt` and curl, pdftotext, python, jq, rg, sed, awk, heredoc, here-string, and pipe controls pass; close variants such as `rg --color never / report.txt` still exclude honest runs (finding 9).
- **4 — PARTIAL:** Normal Claude/manual waiting and staging pass; collection still has a concurrent-dispatch gap and abandonment can be undone (findings 5–6).
- **5 — FIXED:** Larger-margin upstream changes moved menus' Passes mean `0→84.8` and employment `20→70.88` while their cutoffs stayed 0 and 20; the revised footnote correctly describes this.

Tests: installation succeeded with a workspace-local uv cache. All **149 pre-existing tests passed**. The full `pytest -q` run also collected developing review probes and ended **152 passed, 4 xfailed, 1 failed** (finding 7). The final 52 review cases were exercised by file/subset: **17 passed, 35 strict expected failures** documenting the findings. They are in `tests/test_review_r4_*.py`; use `--runxfail` to expose the failures.

Commit delivery: shared worktree Git metadata is read-only, so commits are on a workspace-local `review-r4` branch in `.review-r4-git`; `review-r4.bundle` exports them for import. The caller's checkout and Git metadata were not modified.