# DC Initiative 86: independent agentic forecasts

DC votes on Initiative 86 on November 3, 2026. If it passes, the measure bans force-feeding birds and
the sale of "fattened bird liver products" in DC from July 1, 2027. This repository asks several AI
forecasters, each working alone with web search, what follows if it passes and if it fails. It then
pools their answers through a causal map.

The question behind it: does a small animal-welfare win make bigger reforms likelier (a stepping stone),
or does it release the pressure? The same map also covers what opponents care about: restaurant sales
and jobs, liver pâté, lawsuits, and a congressional rider.

## Design

**A causal map, in the spirit of Metaculus's Radiant.** `graph/graph.yaml` defines 24 nodes, 22 of
them forecast questions with an absolute unit and a resolution source; two are derived by rule. The
vote sets the scenario. If it passes, one question gives the sale ban's status on 2028-12-01 as
exclusive options, the first that holds: repealed by the Council, barred by Congress, blocked by a
court, standing without the CFO's section 8(b) certification, or standing and certified. A single
question keeps those outcomes from being drawn independently of each other. The map records whether
the certification was made; it does not decide which provisions section 8(a) delays until then. The
status feeds the direct outcomes: menus, sales tax collections, employment, and ducks force-fed. The
vote and Denver's same-day foie gras measure feed the political spillovers.

**Conditional forecasts at vote-share cells.** Every forecaster gives each node at certified Yes shares
of 42%, 49.5%, 50.5%, 60% and 72%. There are two exceptions: nodes that exist only if it passes take
only the passing shares, and nodes that the ban's status, not the margin, mainly drives (the direct
outcomes, and a few spillovers) take only 49.5% and 50.5%. Where a node depends on another node, the
forecaster also conditions on that node's outcome: menus in December 2028, for example, if the
measure failed, if it passed and was removed, if it stands without certification, or if it stands
certified. Only pairs of cell and state that can occur are asked (no "removed" at 49.5%), 98 answers
in all.

**Absolute distributions.** Quantities take five quantiles in their own units, such as establishments,
votes, dollars, jobs or birds. Yes/no questions take probabilities, and the ban's status takes a
probability for each option. The Yes share takes a full cumulative distribution.

**The cutoff contrast.** Comparing the 49.5% and 50.5% cells separates what passing changes from what
a large margin reveals about voters. This paired within-run design follows the paired legal-state arms
of Thesis's bill lane.

Denver votes the same day, so DC's result cannot cause Denver's. The simulator interpolates Denver's
question across 50% and holds it at 50% in both cutoff arms.

**Pooling.** `src/i86/simulate.py` runs a Monte Carlo through the map for each forecaster, and every
draw keeps one forecaster's answers together. Each condition is its own simulation, with the Yes share
drawn from the forecaster's distribution truncated to that condition, so every forecaster gets the same
number of draws under "fails" however unlikely it thinks failing is. The pooled summary then weights
each forecaster's own conditional distribution equally. Pooling the raw draws of one simulation instead
would let the forecasters who expect it to pass dominate the "passes" column. Questions defined only
under a condition (the ban standing, say) report both the conditional probability and the joint one.
The conditional comes from a further simulation. When the condition turns on one node (the ban's
status), that node is drawn only from the values that satisfy it. The ban's status depends on nothing
but the Yes share, so the chance that a draw meets the condition is linear in the share between the
forecast cells, and the share is drawn from the forecaster's distribution tilted by that chance:
within each stretch where the density is constant and the chance linear, by inverting the tilted
distribution, and in a stretch at most 1,024 floats wide, by drawing among its floats, each in
proportion to its tilted probability, so that no draw lands where the chance is 0 (a wider stretch
where the chance rounds to 0 over many floats is first cut to where it is positive, and a draw that
still lands where the computed chance is 0, as the sum of options' chances that each round to 0 can
be, moves to a float where it is positive: the nearest within 1,024 floats, or else one found by
bisection). Every draw then
counts fully, with weight 1 (the condition's probability is kept apart), and a forecaster that gives
the condition 1 in 10,000 counts as much as one that gives it 9 in 10; only one that gives it zero
is left out, and the report says so. For a condition this cannot handle (one on a node that also
depends on other nodes, or on more than one node; the current map has none), each draw
is weighted by its probability of the condition, or the draws where it holds are kept, and the Yes
share comes from a defensive mixture: half from the forecaster's own distribution and half spread
evenly over the stretches of share it gives any probability, each draw weighted to undo the mixture.
Each node is reported:
- if the measure fails and if it passes (their gap also carries what the result says about voters, so
  it is not an effect);
- in the close bands (47–50% and 50–53%);
- at a fixed 49.5% and 50.5%, with shared random numbers (their difference is what a bare pass changes);
- per Yes ballot: each forecaster's cutoff effect times its chance that one ballot decides the
  measure, averaged over forecasters.

Runs count equally. With four Claude Opus 5.5 runs and four GPT-6.1 Sol runs, the two model families
also count equally. Runs of one model on one prompt are not independent opinions.

**The chance one ballot decides it.** This comes from the same distributions. The margin in votes is
`N(2V − 1)`, and a ballot changes the outcome at one value of that margin. So the chance is about
`f_V(½) / 2N`, averaged over the forecaster's turnout distribution.

## Run it

```bash
uv venv --python 3.13
uv pip install -e ".[dev]"
.venv/bin/i86 prompt                     # regenerate prompts/forecaster.md from the graph
.venv/bin/pytest -q
```

The audit's tests compare its shell model with macOS's shells and BSD tools, so the suite assumes
macOS (with rg and poppler's pdftotext from Homebrew). GitHub Actions runs it on macOS for every
pull request.

Dispatch forecasters with any of three backends:

```bash
.venv/bin/i86 dispatch subfleet opus-1 --tier standard -m opus      # the author's lanes: Claude Opus 5.5
.venv/bin/i86 dispatch subfleet sol-1 --tier hard                    # the author's lanes: GPT-6.1 Sol
.venv/bin/i86 dispatch claude my-run -m claude-opus-5-5              # Claude Code, bare, web tools only
.venv/bin/i86 dispatch manual my-run                                 # stage any agent's answer yourself
```

Then collect, check, audit and pool:

```bash
.venv/bin/i86 collect      # once every run has finished, copy answers and transcripts into runs/
.venv/bin/i86 abandon LABEL  # mark a run that will never finish (a killed process), so collect can proceed; final
.venv/bin/i86 recover LABEL  # take a finished agent's answer from its own transcript when subfleet reports the run lost
.venv/bin/i86 check        # parse and validate every response
.venv/bin/i86 audit        # check each transcript's tool calls
.venv/bin/python scripts/audit_codex_sessions.py  # check each Codex run's sub-agents and earlier attempts
.venv/bin/i86 simulate     # pool the accepted runs into outputs/ (see Independence for exclusions)
.venv/bin/i86 prereg       # hash everything into prereg/SHA256SUMS and timestamp it
```

`simulate` is deterministic given the committed responses and the seed, and each run's draws depend
only on its own label. On arm64 (Apple silicon) with Python 3.13.9 and numpy 2.5.4,
`.venv/bin/i86 simulate --accept-suspect sol-3` reproduces `outputs/` byte for byte. An x86_64 build
(Python 3.13.13, the same numpy) moves three values in `summary.json` in their last digit.

The `claude` backend runs Claude Code in bare mode, which skips hooks, memory and
CLAUDE.md files but needs `ANTHROPIC_API_KEY`. A response that fails `check` is not repaired: dispatch
a fresh run under a new label. Once any answer is in `runs/`, `dispatch` refuses a new run unless it is
marked `--late`, and the report flags late runs.

## Independence

Every forecaster gets the same prompt, byte for byte; its SHA-256 is in `prompts/forecaster.md.sha256`
and in each run's `meta.json`, and `simulate` pools only runs made with the current prompt. Subfleet
lanes add their own preamble; `collect` saves exactly what the model was given as
`runs/<label>/prompt.sent.md`, with its hash. Forecasters work in empty directories outside the
repository, and the prompt tells them not to read local files. No answer enters the repository until
every run has finished: the `claude` and `manual` backends write to a staging directory, and
`collect` copies answers in only when no run of any backend is still going. `prepare`, `abandon`,
`recover` and `collect` take one lock on the staging area, and `collect` checks the list of runs again under it
before copying anything, so a run dispatched while it works holds it back. The lock also holds
between threads of one process. A forked child does not inherit it: the child waits for it like any
other process, and only the rest of a use it was forked inside runs without it.
Subfleet reports a run lost when processes the agent started outlive it; if the agent itself exited
cleanly with one successful final message, `recover` records that attempt and the SHA-256 of its whole
transcript, and `collect` takes the answer only if the transcript is unchanged. The report flags
recovered runs. `collect` reads each transcript once and copies exactly what it read, with its hash in
`meta.json`. Once a run is collected, later collects leave its `meta.json` alone, and `audit` reads
only the committed copy of its transcript; a collected run without one fails the audit. A run marked abandoned stays abandoned even if its process later
reports back or an answer is staged for it; what arrives is kept as the run's `backend_state`.

Each forecaster reports, before researching, anything in its context other than the brief that
mentions the measure (`forecaster.prior_context`). `simulate` excludes a run whose report mentions
these questions, other than a bare "none"; after reading it, `--accept-prior <label>` admits it.

`i86 audit` reads each run's own transcript and checks every tool call. A shell call (Claude Code's
Bash, Codex's shell) counts as local, or web, only if it lies in a small subset whose reads the audit
knows exactly (`src/i86/exact.py`):

- words are literal, with no expansion, substitution, glob, redirection, assignment, comment, group,
  subshell or background job, so bash, zsh, sh and dash read the same words;
- commands are joined by `;`, `&&`, `||`, `|` and newlines;
- each command is one of a fixed set of read-only tools (`cat`, `head`, `tail`, `wc`, `sort`, `uniq`,
  `cut`, `tr`, `ls`, `grep`, `rg`, `sed` printing or deleting numbered lines, `jq` without modules,
  `echo`, `printf`, `true`, `false`, `:`, `pwd`, `curl` on http(s) URLs naming another machine by a
  dotted name, without following redirects, `find` with listed
  primaries), with options from its list placed before its operands; or `cd DIR` alone in its
  pipeline; or `bash`, `zsh`, `sh` or `dash` with `-c` running one such command;
- every file a tool may open resolves, from every place the shell may be, inside the run's work
  directory, part by part, with no link on the way and no `..` above it.

A Codex shell call may run in a directory its transcript does not record, so there only absolute
paths in the work directory count. A Claude Code Bash call starts where the previous one ended if
that one ran to its end in the foreground with status 0, and otherwise where the previous one started
(Claude Code 2.1.308 runs a call as `eval CMD && pwd -P` and reads the directory back from that; a
call that outlasts its timeout is moved to the background). The subset takes the next call to start
in either place. The shell model does too, unless the previous call ran only builtins that return at
once on arguments of a command line's size, under a timeout of at least a second; where that call made
`pwd` a function, which prints what it likes, the next start is unknown (an alias does not reach that
`pwd -P`, which the shell read before the call ran), and a `run_in_background` that is neither true
nor false counts both ways. The
subset takes the tools found through the shell's PATH (a login shell's included) to be the standard
ones (or, for `grep` and `find`, the ugrep and bfs that Claude Code's shell may run in their place, as
its version 2.1.308 does); the environment, startup files included, to set none of the variables,
options, aliases and files that change them (`CDPATH`, the proxy variables curl reads, a `.curlrc`, a
module in jq's search path: `exact.py` lists them); and a URL's host name to name a machine other
than this one, outside its network.
Any other shell call is suspect.

A shell model then reads every call, in the subset or not, with tree-sitter's bash grammar. It tracks
the places the shell may be, statuses, variables, functions, here-documents and what commands print,
for bash, zsh, sh and dash, and resolves the paths each command may open. It decides which calls
exclude a run and gives the reasons for suspect ones. It is not exact: every review found reads it
misses (round 11 reported 36), so it no longer decides that a shell call is local; the subset does.
Other tools (Read, Grep, Glob and the like) are checked by the paths they name and where those lead
through links at audit time; one that reaches outside the work directory is suspect, and so is any
tool the audit does not know (sub-agents, skills), other than the task list, a background Bash
call's output and loading deferred tools' schemas. A web call (WebFetch, WebSearch, Codex's web
search) counts as web only where the URL it fetches is written `http(s)://host/...` with a dotted
host name that is no IP address (the WHATWG parser Node's fetch uses also reads `http:127.0.0.1` and
backslashes as slashes), and every URL in its input names another machine. The audit finds each
URL's host text where that parser finds it, from each `http:` or `https:`, in any case and after any
character, both to the end of the text and to the first space or quote, and takes only the plain
dotted names above, which the parser's decoding leaves alike or rejects; any other web call is
suspect. So is a call
whose input is not an object, or holds text no file name can hold (a NUL, a lone surrogate; such a
call excludes the run where it would with that text replaced), one the audit cannot follow, a
transcript line it cannot read (cut short, or nested deeper than Python's parser goes) or that is not
an event, and a Codex event of a type it does not know. A Codex item started, updated and completed
is one call (ids alike only when equal, numbers by their exact value as written, in lists and objects
too); one that never completed is audited as it
was last started or updated.

Running a file by path counts as reading it, and so does a `file://` URL. These exclude the run:
- a path resolved from a main place in, or text naming, the repository, the staging area, another
  run's work directory, an agent's home or job store, or the author's notes;
- a search rooted at the home directory or above, or `locate` or `mdfind`;
- a content search, or a name search whose results reach another command (through `xargs`, a shell,
  a read loop, a command substitution, `find -exec` or `fd -x`), rooted above any of those;
- any MCP tool.

Calls that warrant reading without excluding the run are listed as suspect: a name-only search above a
protected place, a listing of the home directory, a relative path after a `cd` the audit cannot follow
(an unexpandable target, more possible places than it tracks), a path
or search from an alternative place, or with a part the audit cannot work out, that would reach a
protected place, a command the parser cannot fully read, a path outside the work directory next to a
term from these questions, a web call that opens this repository (it holds no answers until every run
has finished), and sub-agent calls. The summary counts them per run. A run with no parseable
transcript fails the audit, and `simulate` pools only runs that pass with no suspect call: a suspect
call may have read anything, so after reading a run's calls in its `audit.json`,
`--accept-suspect <label>` admits it. `--allow-unaudited` admits manual runs, which have no
transcript. Whether a directory exists, and whether a path holds a link, is judged
at audit time.

Tests check both parts against the real shells. `tests/test_audit_exact.py` runs generated programs
of the subset's shape, and every one-step program it builds from, under bash, zsh, sh, dash and Claude
Code's shell, and checks that no program in the subset prints another run's MOCK answer or a name
from outside the work directory, or changes a file, also from an unknown start; that each ends in one
of the places the subset gives; that the subset's words are the shells'; and that the audit keeps the
model's verdict inside the subset and is suspect or worse outside it, for every measured program and
every review's inputs.
`tests/test_audit_shell_differential.py`, `tests/test_audit_output_differential.py`,
`tests/test_audit_readonly.py` and `tests/test_audit_shell_semantics.py` check the model's places,
output, readonly writes and expansions against the shells on generated and measured programs.
Within its assumptions, a call in the subset reads nothing outside the work directory but what the
tools load to run (libraries, locale data, user names) and the ignore files rg and ugrep consult,
which only choose among the files they search. A call outside it is suspect, since the audit cannot
say what it read. Whoever pools the runs judges that from the call and the model's reasons, and pools
a run with suspect calls only by naming it in `--accept-suspect`. The audit catches accidental and
casual reads. A forecaster set on hiding one could make the read look like a call the model misreads,
and then only whoever pools the runs could catch it.

A Codex run's transcript holds only the collected attempt's main thread. Under Codex CLI 0.159,
`codex exec --json` leaves out the sub-agents a forecaster spawns, which make tool calls of their own.
When an attempt fails, subfleet runs the brief again in the same work directory and keeps the
transcript of the attempt it collects. The lanes' session logs record every thread, and
`scripts/audit_codex_sessions.py` audits them. It finds every thread whose log records the run's work
directory as the folder where it started, however the log's JSON spells the path. It compares paths as
text, so it misses a thread whose log records another path to that folder, such as a symlink to it. It
audits each thread's calls as `i86 audit` audits a transcript, and checks the collected main thread's
calls against the transcript's, item by item and in order.

The script fails a run when:

- a main thread belongs to none of the job's attempts, or an attempt that started left no log. The
  script counts an attempt as started when subfleet's record gives it a session, a start time, an
  outcome class other than `unknown`, or the state `starting`, `running`, `finalizing` or `succeeded`;
- subfleet has no attempts on record and the run collected anything but its own job's first attempt;
- the run gives as its job, or as the attempt it collected, anything but a string;
- subfleet's record of the attempts names another job, skips an attempt, gives two attempts one
  session, or gives an attempt a sub-agent's thread as its session;
- a thread descends from no main thread;
- the script cannot list a folder on the way to the lanes' logs, since a log in it could record one of
  the run's threads;
- the script cannot open a session log, or finds a log that names the work directory but whose first
  line gives no absolute path for where its thread started (a path with a NUL, or a character UTF-8
  cannot encode, counts as none);
- a session started in a folder inside the work directory, or at another path that names it;
- the transcript records any thread but the collected attempt's main thread, or records calls that
  differ from that thread's or come in another order. The script reads calls and pairs ids as
  `i86 audit` does, so a message's line can hold a call, and two ids that are numbers match only when
  they are equal. Two commands count as one call when they match as written, or when a shell reads
  nothing but words from each and the same words from both. An ASCII control character other than a
  tab or a line feed, quoted or not, keeps a command as written. `i86 audit` reads the transcript's
  own spelling, so one it cannot read stays a suspect call;
- the transcript holds any line but the thread's one start, events of its turns that hold no call, and
  items that each complete with the calls they started with;
- a line of the transcript that starts or updates an item holds a call in its `message`, which
  `i86 audit` counts there and then;
- a thread's `spawn_agent` calls do not match the sub-agents it started;
- a thread ran a command anywhere but the work directory itself (a folder inside it counts as
  another), or in a folder the script cannot place: a relative path, a path with a `..` part, or a
  file URL that names another host or holds a `?`, `#`, `%` or control character, since a folder's
  name can hold any of these and a URL reader gives each another meaning or drops it;
- a thread's log holds a line the script cannot read: one that does not parse, gives a key twice,
  nests more than 64 levels or holds a field of a type its checks cannot read;
- two logs of one thread differ; or
- any thread makes a call that the audit counts as a violation.

Every thread's suspect calls count toward the run's, including an earlier attempt's.

On these lanes the model calls the web tool from JavaScript cells, and a log's items record only part
of what a cell opens. So the script also reads each cell's code as a web call's input and audits every
page the web tool says it served. It decodes the escapes in each string a cell writes out, writes each
number, `true`, `false` and `null` as JavaScript writes it in a string, and joins what a `+` or a
template puts together into one string, as JavaScript joins it, before it checks them. It flags a cell
that calls any tool but the web tool and the shell, reaches `tools` other than by name, or names a
global the cells' runtime lacks. It also flags `eval`, `Function`, `constructor` and other words that
can build code or reach a prototype, whether a cell writes one out or spells it from strings. A cell
opens a page by giving `ref_id` a web address or the id of a result the web tool returned. The script
flags a cell that writes `ref_id` anywhere but as a key in an object literal, or gives that key any
value but a web address or id in quotes. A cell that does not parse as JavaScript passes only when its
log shows the runtime refused to compile it. The script reads cells without running them, so a cell
that builds a name or an address as it runs, from a variable such as `undefined`, an array, a
function's result, or an operator other than a `+` with a string on one side, could still hide a call.

The script writes `runs/<label>/codex-sessions/audit.json`, with each log's SHA-256, and
`attempts.json`, subfleet's record of the job's attempts. The logs themselves hold the lanes'
account identifiers and local paths, and `.gitignore` keeps them out of this repository. The script
keeps a copy of each log in the run's folder and never replaces one. It stops when a kept copy
differs from the lane's, when anything but a regular file sits in a kept copy's place, or when it
cannot read one. It also stops when a link or anything but a folder sits where it keeps the copies,
when that folder holds a link or a name it cannot look up, or when it cannot list, search or write in
that folder. Where it
writes `audit.json`, a link, anything but a regular file, or a file it cannot write stops it. It
writes each file in full to a part file beside it before it gives the file its name. It links each
copy and `attempts.json` into place only where nothing sits yet, and renames `audit.json` into
place, so a hard link to the old file keeps the old bytes. A process that dies part way through a
write leaves at most a part file, never part of a file under its name. The script's next audit of
the run removes such a part file, and stops, by name, at one it cannot remove. The script does not
guard against a power cut.

`simulate` pools a Codex run only when this audit passed. It checks that verdict against the run's work
directory and job, and against what the two files record: the threads, their parents, fields, counts
and own audits, the check of the transcript, and the attempts. Each thread's counts of events and calls
must match its items, and its web, suspect and local calls must add up to its calls. Its audit may list
only searches and commands as suspect calls and only commands as local calls, no more of either than
the thread made. Its web addresses must match its web calls, and it must name a kept log of its own, by
file name and SHA-256. `simulate` excludes a run when it cannot read either file as JSON, cannot look
for one in a folder it may not search, or finds a link, or a name it cannot look up, at either file or
at `codex-sessions`. It counts the run's suspect calls along with the transcript's, and reads the
committed files without running either audit again. Since it never reads the logs, it cannot tell the
script's record from one that someone edited to hide a suspect call without breaking those checks. For
example, someone could count the call as a web or local call. Anyone who re-runs the script on the kept
logs can tell them apart, and a stamp shows any edit after it.

`prereg` hashes each run's transcript, `audit.json` and `attempts.json`, so a file that changes after a
stamp no longer matches the stamped list. It stops, by name, at anything but a regular file in place of
a run's file, a link included, at a link, or a name it cannot look up, in place of `codex-sessions`, at
any file it cannot read, and at a run's file it cannot look for, in a folder it may not search.
`prereg`, `simulate`, `collect`, `check`, `i86 audit` and the script all stop, by name, at a `runs/`
they cannot list, at a run folder they may not search, and at a link, or a name they cannot look up, in
place of `runs/` or of a run folder, since git keeps the link and not what it leads to. A name they
cannot look up is one whose attributes they may not read, such as a link with an ACL that denies
reading them; `os.path.islink` reads such a name as no link. The script also stops, by name, at a
collected run's `meta.json` that it cannot read as a JSON object, at a label that is not, letter for
letter, the name of one folder in `runs/`, and at a record from subfleet that holds no job and list of
attempts, such as the one subfleet prints when its daemon is down.

The four GPT-6.1 Sol runs left 24 threads: 18 sub-agents and six main threads, since sol-1 and sol-3
each made a second attempt after the first stopped with "Selected model is at capacity". Together
they made 251 web calls, 39 of them in the transcripts, and no shell commands. The audit accepts the
address of every page the web tool served them and fails no call. It flags one call as suspect: a
sub-agent in sol-3's first attempt asked the web tool to open
`https://lim s.dccouncil.gov/Legislation/B25-0122`, with a space inside the Council's `lims` host
name. The audit cannot tell where a host named `lim` leads; the web tool answered "Unable to resolve
open call due to invalid ref_id argument" and served no page for it. A Claude Code session read that
call and pooled sol-3 into the committed outputs with `simulate --accept-suspect sol-3`.

## Files

- `graph/graph.yaml`: the map: nodes, cells, states and resolution criteria.
- `context/`: the measure's text and the CFO's fiscal impact statement, given to every forecaster.
- `prompts/forecaster.md`: the generated prompt; `schemas/template.json`: the response template.
- `runs/<label>/`: each run's prompt (and the prompt as sent), metadata, verbatim answer, transcript,
  parsed response and audit; for a Codex run, `codex-sessions/` holds the audit of its session logs
  and subfleet's record of its attempts.
- `scripts/audit_codex_sessions.py`: the audit of Codex runs' session logs.
- `outputs/`: pooled summaries (`summary.md`, `summary.json`, `nodes.csv`, `runs.csv`).
- `src/i86/`: graph loading, response checks, samplers, simulator, pooling, report, runners and audit.
- `tests/`: property-based tests of the samplers and simulator invariants; differential tests of the
  decisive-ballot formula against its closed form and of the weighted conditionals against plain
  filtering; audit cases, including every bypass found in review, the shell model against bash and zsh
  on generated programs, and the exact subset against bash, zsh, sh, dash and Claude Code's shell;
  the session-log audit on MOCK logs, and the strings and numbers it reads from cells against node's;
  and the staging and pooling rules. `test_review_r3_*.py` to `test_review_r6_*.py` are the
  independent reviews' probes, kept as regression tests. Test responses are labelled MOCK.

## What the numbers are

They are model forecasts under stated scenarios. They are not observations, and the cutoff contrast is
not an observed causal estimate. Most questions resolve against public records between 2027 and 2033;
`us_ducks_force_fed_2030` has no source that can settle it and is logged unscored.

Each run's summary row shows two copying diagnostics: the share of its answers that are identical at
every cell, and identical at 49.5% and 50.5%. Quantity tails beyond the 5th and 95th percentiles extend
the neighbouring slope, so means of heavy right tails are understated. Count distributions treat their
top label (`5+`) as 5 in means.

## License

MIT. See [LICENSE](LICENSE).
