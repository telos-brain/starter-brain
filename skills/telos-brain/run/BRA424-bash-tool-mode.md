---
name: Bash Tool Mode
code: BRA424
version: 12
description: Workflows with tool-mode bash. The model gets one bash tool, and
  the workflow's tools are commands in /bin. Covers the supported and
  not-supported table, exit codes, the error format, the approval rule, the
  loop and tool-call caps, the run status footer, how inner tool calls are
  audited, and tips for authoring bash-mode workflows. Load this when you
  author or debug a workflow that sets tool-mode bash.
---

# Bash Tool Mode

A workflow that sets `tool-mode: bash` (**BRA217**, **BRA213**) gives the model one tool, `bash`. It is a restricted POSIX-style shell, with no operating system shell behind it. Each of the workflow's tools is a command in `/bin`. Omit `tool-mode`, or set `tool-mode: tools`, and the workflow behaves exactly as before.

Be bash, do not teach bash. The model already knows bash. The prompt adds six lines and nothing else; one of them names `jq` for JSON and the core built-ins (`grep sed awk cut sort uniq wc head tail find xargs`), because `ls /bin` lists only the workflow's tools. The `bash` tool description also ends with one "Not available" line (BRA680, approved by Andrew Butel) naming what the shell does not have and the alternatives: functions, `if`/`case`, subshells, backticks and the unsupported `${...}` forms; awk arrays and string functions; `awk --csv` for CSV files. That line is in the tool description only, never in the prompt.

## 1. What the model sees

- One tool, `bash`, with `command` (required), `timeout_seconds` (default 600, maximum 3600) and `max_output_chars` (default 20000, maximum 100000). A workflow can change the defaults and the output maximum (section 7e); the tool description always shows the workflow's values.
- Provider-native tools (`web_search`, `web_fetch`) are still declared beside `bash`. They are the one exception and are not in `/bin`.
- A six-line contract before the workflow's system prompt. The last line states, as a fact, that a one-line status footer is appended to each turn's tool result.
- The run status footer at the end of each turn's last tool result (section 7f).
- One bash call is one turn. `max-turns`, injected skills, input tools, entity and unit-of-work scope and retention are unchanged.

## 2. Which tools are in /bin

The same tools a tools-mode run would declare: the workflow's `tools`, its `available-tools` and any tools promoted on this run. The promoted list is read again before each command.

| Case | Result |
|---|---|
| Workflow tool, available tool or promoted tool | Runs. `available-tools` can be called directly; `<tool> --help` shows the schema. |
| Tool not linked to the workflow | `bash: foo: command not found`, exit 127, even if the brain has it. |
| Tool gated by a role the caller does not hold | `bash: foo: Permission denied`, exit 126. Hidden from `ls /bin` and `apropos`. |
| `manage_tool_call` | In `/bin` only once promoted. |

A bash command name wins over a tool with the same name. Deploy rejects that clash for a bash-mode workflow, so rename the tool. `/bin/<tool>` always reaches the tool.

## 3. Calling a tool

- Flags: `list_customers --status active`. Each model-visible parameter is a flag.
- JSON: `create_invoice --json '{"customer_id":"C-7"}'`, or JSON on stdin from a pipe or a here-document: `echo '{"customer_id":"C-7"}' | create_invoice`. The keys are the tool's parameters.
- A missing required option names every missing one in a single error, so one turn fixes the call: `get_accounts: missing required options '--entity', '--account_type'; pass "" for any you do not need` (exit 2). Pass `--name ""` for a required option you have no value for.
- `<tool> --help` lists only the parameters the model may set. Secrets, entity, unit-of-work, input, user and fixed values are bound by the brain and never shown. A flag for a bound parameter is rejected.
- Success is exit 0 with the result on stdout. A tool error is exit 1 with `tool_name: message` on stderr.
- `response-markdown` applies only when the tool's output reaches the terminal. Piped output stays raw. `error-markdown` always applies.
- `query-mode` tools keep their `jmes_query` parameter.

## 4. Exit codes and errors

| Exit | Meaning |
|---|---|
| 0 | Success |
| 1 | The tool or command failed |
| 2 | Usage error, not-supported syntax, or an approval tool in a command list. Nothing runs. |
| 124 | Timed out |
| 126 | Permission denied (role gate) |
| 127 | Command not found |

The tool result is stdout, then stderr, then `[exit code N]` when the exit code is not 0. A non-zero exit is an error result.

A bash call may make at most 200 tool calls and run at most 1,000 loop iterations (section 7c). The 200,000-character tool-result cap is unchanged.

## 5. Approval

A tool that needs approval (**BRA218**) must be the only command in the bash call. In a list, a pipeline or a command substitution `$(...)` it is rejected before anything runs:

```text
bash: xero_void_invoice: requires approval, so it must be called by itself; run it as a single command
```

Run by itself, it pauses the run exactly as in tools mode. On resume the approved result, or the decline text, is written as the bash call's result.

## 6. Audit and telemetry

Each tool call inside bash uses the run's scope, so secrets, simulation, audit, role gating, outbound request checks and recursion limits apply as they do in tools mode. The run shows one assistant row for `bash` and one tool result row. Each inner tool call is audited on its own (**BRA218**). Brain secret values are removed from the output before it is stored. A per-call trace file is written only in debug mode (section 8a).

## 7. Supported and not supported

Every form below is supported or never supported.

| Feature | Status |
|---|---|
| Quoting, backslash escapes, comments, line continuation | Supported |
| Command lists `;` and newline, `&&`, `\|\|`, `$?` | Supported |
| `ls /bin`, `apropos`, `which`, `type`, `man`, `help`, `true`, `false`, `<tool> --help` | Supported |
| Pipes, redirection `> >> >\| < 2> 2>&1`, here-documents, tilde; `cat echo printf tee wc stat head tail rm mv cp touch mkdir cd pwd set` | Supported |
| Globs `*` `?` `[a-z]`; `grep sed nl sort uniq cut tr find test [` | Supported |
| `jq` (supported subset) | Supported |
| Variables `NAME=value`, `$NAME`, `${NAME}`, `${NAME:-x}` `${NAME:=x}` `${NAME:+x}` `${NAME#p}` `${NAME##p}` `${NAME%p}` `${NAME%%p}` `${NAME/a/b}` `${NAME//a/b}` `${#NAME}`, arithmetic `$((...))`, `for`, `while`, `read -r`, `seq -s -w`, `xargs -0 -n -I -r -t -P 1` | Supported |
| Command substitution `$(...)`, unquoted or inside `"..."`, nested up to 4 levels (section 7c) | Supported |
| `awk` (curated subset: `-F`, `--csv`/`-k`, `-v`, patterns, `NR` `NF` `$n` `$NF`, variables, `awk` arrays with `in`, `delete` and `for (k in a)`, `BEGIN`/`END`, `print`, `printf`, `if`/`while`/`for` inside the program, `length` `substr` `index` `split` `sub` `gsub` `match` `sprintf` `int` `toupper` `tolower`) | Supported |
| `awk` `sqrt` `gensub` `asort` and other functions, `match()` with an array, range patterns, `getline`, `system()`, `print > file`, `print \| cmd`, `-f`, user-defined functions, `ENVIRON`, `ARGV`, `RS` other than newline, `printf %*d` | Never (`awk: <feature> is not supported; <hint>`, exit 2) |
| backticks (use `$(...)` instead), `<(...)`, `if`, `case`, functions, `&`, subshells `(...)`, `{ ...; }`, `{a,b}`, `[[ ... ]]`, `((...))` and `for ((...))`, `until`, `select`, `!`, `<<<`, `&>`, `\|&`, `$'...'`, `${NAME:1:2}`, `${!NAME}`, `${NAME^^}` and other `${...}` forms, `$1` `$@` `$#` `$$` | Never (`bash: syntax not supported: <form>; <hint>`, exit 2) |
| `xargs -P` above 1, `xargs -d -L -a -p -s -x -E`, `seq -f` | Never (`xargs: option '-P 2' is not supported; ...`, exit 1, with a hint) |
| `read -a -d -n -p -s -t -u` | Never (`read: option '-a' is not supported; <hint>`) |
| `env`, `export`, `printenv`, `unset`, `declare`, `eval`, `exec`, `source`, `.`, `sh`, `bash`, `sudo`, `curl`, `wget` | Never (`bash: <cmd>: not supported; <hint>`, exit 127) |
| `grep -P`, `grep -z`, `sed -i`, `sed -f`, `sed -z` | Never (exit 2, with a hint such as "use -E") |
| `jq -R`, `--tab`, `--slurpfile`, `--rawfile`, `-f`, `--stream`, `--seq`; `reduce`, `def`, `..`, `paths`, `@base64` | Never (`jq: error: <feature> is not supported`, exit 3, with a hint where there is one) |

A not-supported form names itself and says what to do instead, and nothing in the call runs: `bash: syntax not supported: if; use && and ||`, `bash: env: not supported; environment variables and secrets are not available`. Switch to the supported form in the hint rather than retrying.

## 7a. Globs, search and slicing

**Globs.** An unquoted `*`, `?` or `[...]` expands, as bash does, against the run files (and `/bin`, and `/uow` when mounted) on every command. Matches are sorted in byte order, a leading dot must be matched explicitly, a pattern with no match is passed on literally, and a quoted glob (`'*.json'`) never expands. A glob only ever sees the caller's own run file scope.

**Commands (GNU behaviour).**

| Command | Flags |
|---|---|
| `grep` | `-i -v -c -n -l -L -o -q -s -h -H -w -x -E -F -r -R -m N -A N -B N -C N -e PAT --include=GLOB --exclude=GLOB` |
| `sed` | `-n -E -e`; addresses `N`, `$`, `/re/`, `A,B`, `!`; commands `p d q =` and `s/re/new/[gpNI]` (`&` and `\1` in the replacement) |
| `nl` | `-b a\|t\|n -n ln\|rn\|rz -w -s -v -i` |
| `sort` | `-r -n -u -f -b -s -t SEP -k POS1[,POS2] -o FILE` (C locale byte order) |
| `uniq` | `-c -d -u -i` |
| `cut` | `-d -f -c -s --complement --output-delimiter` |
| `tr` | `-d -s -c`, ranges, `[:class:]`, escapes |
| `find` | `-name -iname -path -type f\|d -size [+-]N[cwbkMG] -empty -maxdepth -mindepth -print` |
| `test`, `[ ]` | `-e -f -d -s -n -z`, `= != < >`, `-eq -ne -lt -le -gt -ge`, `! -a -o ( )` |

Every command takes `--help`; an unknown flag prints `cmd: invalid option -- 'x'` and the usage line, exit 2.

**Regex.** grep and sed use POSIX basic regular expressions, or extended with `-E`. Back-references, lookarounds, `(?...)` and `\d` are rejected with an explicit message (use `[0-9]`). Every match runs with a time limit: a runaway pattern stops with exit 124 and `grep: regular expression match timed out after 1s (the match time limit); simplify the pattern`.

**Exit codes.** grep: 0 a line matched, 1 no match, 2 error. test: 0 true, 1 false, 2 error. sed and cut script or list errors: 1, as GNU.

**Examples.**

```bash
grep -l '"status":"fail"' results/*.json | wc -l      # how many runs failed
grep -rn ERROR logs | head -n 20                     # where the errors are
sed -n '120,160p' /_output/3.txt                     # read part of a spilled output
nl -ba report.md | sed -n '40,60p'                   # the same, with line numbers
cut -d, -f3 customers.csv | sort | uniq -c | sort -rn # rank a column
find . -name '*.json' -size +100k                    # big files
[ -s notes.md ] && cat notes.md                      # read only if not empty
```

Output over the cap is spilled: up to 20,000 characters (or `max_output_chars`, up to 100,000, or the workflow's own values from section 7e) is returned, and larger output is saved to `/_output/N.txt` with a preview.

## 7b. jq

`jq` follows jq 1.7 output, messages and exit codes for a curated subset. It reads standard input, or the run files named as operands (globs work, `-` is stdin).

| Part | Supported |
|---|---|
| Paths | `.` `.a.b` `."a b"` `.[0]` `.[-1]` `.[2:4]` `.[]` `.a?` `.[]?` |
| Operators | `\|` `,` `( )` `+ - * / %` `== != < <= > >=` `and or not` `//` `if ... then ... elif ... else ... end` `EXPR as $x \| BODY` |
| Construction | `[ ... ]`, `{a, b: .x, (.k): .v, $name}`, string interpolation `"\(.a)"` |
| Functions | `select map length keys has to_entries from_entries with_entries sort sort_by group_by unique unique_by min max min_by max_by add join split test tostring tonumber` and the others listed by `jq --help` |
| Formats | `@csv @tsv @json @text` |
| Flags | `-r -j -c -s -n -e -S -M --arg NAME VALUE --argjson NAME JSON -h/--help` |

**Exit codes.** 0 ok; 1 with `-e` when the last output is `false` or `null`; 2 unknown option (`jq: Unknown option -x`), a file that cannot be opened, or bad `--argjson`; 3 a filter compile error or a feature outside the subset (`jq: error: reduce is not supported; use add, map or group_by`); 4 with `-e` when there is no output; 5 a runtime error, invalid JSON input or a limit.

**Limits.** Each jq run stops after 2 s, at 100,000 characters of output, at JSON nesting deeper than 64 levels, at a 2,000-character filter, or when a `test()` regular expression runs over its 1 s match time. Each limit stops jq with exit 5 and a message saying what to narrow. Output under jq's cap but over `max_output_chars` is saved to `/_output/N.txt` with a preview, as for any command. Brain secret values are removed from jq output like any other output.

**Examples.**

```bash
list_invoices > inv.json                                         # save once
jq -r '.invoices[] | select(.status == "overdue") | .id' inv.json  # then query many times
jq -c '.invoices | group_by(.customer) | map({customer: .[0].customer, n: length})' inv.json
jq -r '.invoices[] | [.id, .total] | @csv' inv.json > inv.csv
jq -s 'map(.score) | add / length' results/*.json                # one array from many files
jq -e '.next' page.json > /dev/null || echo 'last page'          # -e for tests
jq --arg c acme '.invoices[] | select(.customer == $c)' inv.json
```

## 7c. Variables, loops, seq and xargs

Variables are plain strings set with `NAME=value` (or `NAME+=more`) and read with `$NAME` or `${NAME}`. An unset variable is empty. There is no environment: a name the script did not set (`HOME`, `PATH`, a secret) is unset.

**String forms (BRA680).** These work on script variables as in bash: `${NAME:-x}` (x when unset or empty), `${NAME-x}`, `${NAME:=x}` (also assigns), `${NAME:+x}`, `${NAME#p}` and `${NAME##p}` (remove the shortest or longest matching prefix), `${NAME%p}` and `${NAME%%p}` (suffix), `${NAME/a/b}` (first match), `${NAME//a/b}` (every match), `${NAME/#a/b}` and `${NAME/%a/b}` (anchored), and `${#NAME}` (length). Patterns are globs (`*` `?` `[...]` with POSIX classes); quoted parts are literal. The word may hold `$NAME`, quotes and another `${...}`, but not `$(...)`. `for d in 1:2026-12-01 2:2027-01-01; do echo "${d%%:*} ${d#*:}"; done` splits on the colon. Other forms (`${NAME:1:2}`, `${!NAME}`, `${NAME^^}`, `${NAME:?msg}`) return `bash: syntax not supported: this parameter expansion form ${...}; use ...` (exit 2); use `cut` or `sed` for them. Results follow the 1 MB expanded command cap and the 1 s pattern match time. Functions are not available: repeat the command in a `for` loop, or write the data to a file and process it with `awk`. Unquoted expansions split on `IFS` and then glob, as in bash; quote them (`"$NAME"`) to keep spaces. `NAME=value command` sets it for that one command only, so `IFS=, read -r a b` works. All commands in one bash call share one set of variables (a pipeline stage is not a subshell), and variables do not carry over to the next call; save anything you need to a file.

`$((...))` is bash integer arithmetic (64-bit, `+ - * / % **`, comparisons, `&& || !`, bit operators, `?:`, `= += ++`, `0x` hex, `010` octal, `BASE#N`). An arithmetic error such as `division by 0` stops the whole call with exit 1.

`for NAME in WORDS; do ...; done` and `while LIST; do ...; done` take redirects after `done` (`< file`, `> file`, `| sort`). Inside `while read ...` only `read` takes the loop's input; other commands in the body get empty standard input, so a tool in the body never receives the rest of the stream. `read [-r] [NAME...]` splits on `IFS`, gives the rest of the line to the last name, puts the whole line in `REPLY` when no name is given, and returns 1 at end of input. Feed loops with a pipe, `< file` or a here-document.

**Command substitution.** `$(...)` runs its commands and puts their standard output in place, with trailing newlines removed: `echo $r $(wc -c < $r.txt)`, `n=$(wc -l < f)`, `echo "== $r $(head -1 run_$r.txt)"`, `id=$(jq -r .id f)`. Unquoted, the result splits on `IFS` and globs like `$NAME`; quoted (`"$(...)"`), it stays one word with its spaces and inner newlines. Single-quoted `'$(...)'` and `\$(...)` stay literal, `$((...))` is still arithmetic, and backticks are not supported. The inner commands run like a bash subshell: a `cd` or `NAME=value` inside does not change the outer shell, but they see the same run files. Their standard error goes to the call's standard error. `$?` is the inner status, so `x=$(false)` sets `$?` to 1; a command with words keeps its own status. Inner commands count against the same call limits (50 parsed commands, 1,000 loop iterations, 200 tool calls, memory and the timeout); nesting stops at 4 levels (`bash: command substitution nested too deeply (limit is 4 levels); ...`, exit 2); captured output over 1 MB stops the call with exit 1 (`bash: command substitution output too long (1 MB); ...`). `$(...)` inside `$((...))` is not supported: assign it to a variable first.

`seq [-s SEP] [-w] [FIRST [STEP]] LAST` follows GNU seq, up to 100,000 numbers. `xargs` supports `-0 -n N -I STR -i -r -t -P 1` and runs each command with the same approval rule and limits as a command you wrote; exit 123 when a run fails and 127 when the command is not found.

**Limits.** One bash call runs at most 1,000 loop iterations in total, shared by `for`, `while`, `xargs` runs and `awk` loops. Iteration 1,001 stops the call with exit 1 and `bash: loop iteration limit 1,000 reached at iteration 1,001 (for, while, xargs and awk loops share it); continue from there in another call`. The 200 tool calls per call still apply, and the call timeout (exit 124) is checked on every iteration. Output before a limit is kept. A tool that needs approval is never run from a loop, from `xargs`, from `$(...)` or through a variable (`$T`): exit 2, and nothing is audited. Brain secret values read into variables are removed from output, files and the trace like any other output.

```bash
list_customers > c.json
jq -r '.customers[].id' c.json | while read -r id; do get_balance --customer "$id"; done
jq -r '.customers[].id' c.json | xargs -I{} get_balance --customer {}
while IFS=, read -r id city; do get_weather --city "$city"; done < sites.csv
seq 1 5 | while read -r page; do list_invoices --page "$page" > "inv-$page.json"; done
n=$(( 600 / 25 )); echo "$n pages"
for r in a b; do get_run --run "$r" > "$r.json"; echo "$r $(wc -c < "$r.json") $(jq -r .status "$r.json")"; done
```

## 7d. awk

`awk` follows GNU awk output and messages for a strict subset. It reads standard input, or the run files named as operands (globs work, `-` is stdin, a directory is skipped with a warning).

| Part | Supported |
|---|---|
| Flags | `-F fs` (`-F,` `-F:` `-F'\t'`; longer values are regular expressions), `--csv` or `-k` (CSV records, below; not with `-F`), `-v var=value` (repeatable), `--`, `-h/--help` |
| Rules | `pattern { action }`, `BEGIN { }`, `END { }`; a pattern alone prints the line |
| Patterns | expressions (`$3 > 10`, `NR == 1`, `&&` `\|\|` `!`), `/re/` (POSIX ERE), `$1 ~ /re/`, `!~` |
| Fields and variables | `$0` `$1` ... `$NF` `$(i+1)`, `NR` `NF` `FNR` `FS` `OFS` `ORS` `SUBSEP` `RSTART` `RLENGTH` `FILENAME`, assignment to fields, `NF` and user variables; numbers and strings convert as in awk |
| Operators | `+ - * / % ^`, `++ --`, `= += -= *= /= %= ^=`, comparisons, concatenation, `?:` |
| Statements | `print`, `printf` (`%s %d %i %f %c %x %X %%` with flags, width and precision), `if/else`, `while`, `do/while`, `for (;;)`, `break`, `continue`, `next`, `exit [n]` |
| Arrays | `a[k]`, `a[i, j]` (joined with `SUBSEP`), `(k in a)`, `((i, j) in a)`, `for (k in a)`, `delete a[k]`, `delete a`, `length(a)` |
| Functions | `length` `substr(s, m[, n])` `index(s, t)` `split(s, a[, fs])` `sub(re, repl[, target])` `gsub(re, repl[, target])` `match(s, re)` `sprintf(fmt, ...)` `int` `toupper` `tolower` |

**Arrays.** `for (k in a)` visits keys in a fixed order, unlike gawk: keys that look like numbers first, by value, then the rest in ordinal (byte) order, so the output is the same every run. Each pass counts as a loop iteration. All arrays in one awk run hold at most the call's pipe buffer of keys and values (10,000,000 characters by default, section 8); over that the run stops with exit 1 and `awk: arrays are over the N-character memory limit; narrow the input, or count by key with sort | uniq -c`. A name is a scalar or an array, not both (`attempt to use scalar `x' as an array`).

**Functions.** `sub` and `gsub` change `$0` or the named variable, field or element, return the number of replacements, and treat `&` as the matched text (`\&` for a literal `&`). `split` clears the array and returns the count; `fs` is a regular expression, a one-character string, `" "` for whitespace or `""` for one character each. `match` sets `RSTART` and `RLENGTH`. Regular expressions in functions follow the same 1 s match time (exit 124).

**CSV.** `awk --csv` (or `-k`) reads records the RFC 4180 way: fields are split on commas, a field in double quotes may hold commas, newlines and `""` for a quote, and a trailing `` is dropped. `awk --csv 'NR > 1 {print $2}' cash.csv` prints `Light, Power, Heating` where `-F,` would print `"Light`. `-F` with `--csv` is an error (exit 2); an unclosed quote at the end of the input is exit 1. `split(s, a)` with no separator splits `s` as CSV too.

Anything else (`sqrt` `gensub` `asort` and other functions, `match()` with an array, range patterns, `getline`, `system()`, `print > file`, `print | cmd`, `-f progfile`, user-defined functions, `ENVIRON`, `ARGV`, `RS` other than newline, `printf %*d`, gawk flags and extensions) returns `awk: <feature> is not supported` with a hint, exit 2, and nothing runs.

**Exit codes.** 0 ok; 1 `exit 1`, a runtime error (`division by zero attempted`, `attempt to access field -1`) or a limit; 2 usage, a syntax error (GNU wording with the line and a caret), a feature outside the subset, or a file that cannot be opened; 124 a regular expression over its 1 s match time.

**Limits.** awk loops count against the call's 1,000 loop iterations shared with `for`, `while` and `xargs`. Strings stop at 1,000,000 characters and one awk run at 10,000,000 characters of output. Output over `max_output_chars` is saved to `/_output/N.txt` with a preview, as for any command, and brain secret values are removed from it.

```bash
awk -F, 'NR > 1 {print $2}' customers.csv                       # a field, skipping the header
awk -v n=3 '$1 > n' scores.txt                                   # a value from the shell
awk '{s += $3} END {print s}' sales.txt                          # a running sum
awk '$1 != NR {print "gap at " NR; exit 1}' pages.txt            # check pages run 1..N
awk '{n[$3]++} END {for (k in n) print k, n[k]}' pages.txt     # count by key
awk --csv 'NR > 1 {t[$1] += $4} END {for (k in t) print k, t[k]}' cash.csv   # total per account, quoted names kept
awk 'BEGIN {n = split("2026-12-01 2027-01-01", m, " "); for (i = 1; i <= n; i++) print i, m[i]}'
awk '{gsub(/,/, "", $3); s += $3} END {print s}' amounts.txt     # strip thousands separators
awk 'BEGIN {printf "%5.2f|%-5s|%x\n", 3.14159, "ab", 255}'
```

## 7e. Caps, turns and timeouts

One bash call is one turn of the workflow's `max-turns`, however many tool calls, loop iterations or commands it runs. Inside the call, whichever limit comes first stops it:

| Limit | Per bash call | On reaching it |
|---|---|---|
| Loop iterations (`for`, `while`, `xargs` runs and `awk` loops, shared) | 1,000 | exit 1, `bash: loop iteration limit 1,000 reached at iteration 1,001 ...; continue from there in another call` |
| Tool calls | 200 | exit 1, `bash: tool call limit 200 reached at call 201; continue from there` |
| Parsed commands (including those inside `$(...)`) | 50 | exit 2, nothing runs |
| `$(...)` nesting | 4 levels | exit 2, nothing runs |
| One `$(...)` output | 1 MB | exit 1, `bash: command substitution output too long (1 MB); ...` |
| Time (`timeout_seconds`) | see section 1 | exit 124, `bash: timed out after Ns` |

**Workflow overrides.** Three optional frontmatter keys (**BRA217**) change the per-call defaults for one workflow:

| Key | System default | Range |
|---|---|---|
| `bash-timeout-seconds` | 600 (default `timeout_seconds`) | 1 to 3,600 |
| `bash-max-output-chars` | 20,000 (default `max_output_chars`, the auto-spill threshold) | 1 to the output ceiling |
| `bash-max-output-ceiling` | 100,000 (most `max_output_chars` a call may ask for) | 1 to 100,000 (lower only) |

The maximum `timeout_seconds` is 3,600 seconds, set by the system; no workflow can raise it. A call that asks for more than 3,600 seconds runs with 3,600, and a call that asks for more `max_output_chars` than the workflow's ceiling gets the ceiling. A value below 1, or not a whole number, is refused with exit 2. Deploy refuses an out-of-range frontmatter value. Lowering `bash-max-output-chars` means more outputs are saved to `/_output/N.txt`. Give a workflow that calls slow sub-workflows or connectors a longer `bash-timeout-seconds` rather than letting it time out and retry.

Output and files written before the stop are kept, so the next call carries on from there instead of starting again. `awk` reading records is not a loop iteration: checking 10,000 lines belongs in `awk`, not `while read`.

```bash
seq 1500 | while read -r n; do echo "$n"; done > n.txt        # exit 1 at 1,001; n.txt keeps 1,000 lines
seq 1001 1500 | while read -r n; do echo "$n"; done >> n.txt  # the next call does the rest
while read -r id; do [ -s "out/$id.json" ] || get_run --run "$id" > "out/$id.json"; done < ids.txt  # resumable after a timeout
awk '$1 != NR {print "missing page " NR; exit 1}' pages.tsv   # 10,000 records, no iterations used
```

## 7f. Run status footer

In bash mode one line is appended to the end of each turn's last tool result, after any truncation or `/_output` spill:

```
[run: turn 4/10 | ctx 38.2k/200k (19%) | tokens in 112.4k (cached 80.1k) out 9.3k | 1.4m elapsed]
```

- `turn N/M`: the turn now reading the result, against `max-turns`.
- `ctx`: the last model call's provider-reported prompt tokens (cached included), against the model's context window. When the window is not known for the model, only the count is shown (`ctx 38.2k`). After a compaction it shows the last measurement until the next call reports the smaller size.
- `tokens in (cached) out`: the run's cumulative prompt tokens (cache reads included, and also shown on their own) and output tokens, including retried attempts and compaction summaries.
- Elapsed run time: seconds under a minute (`42s`), otherwise minutes (`1.4m`).
- `compactions N` only when a compaction has run, `auto-compact at Nk` only when `auto-compaction` is set, and `final turn — reply without tools` on the last turn (tools are off on that call).

The footer is facts only. It never shows billing, pricing, cost or turn credits, and it gives no advice. It is written once onto that tool result, in the same text the next model call receives, and stored with the message. The run view and telemetry show that text, so the response on screen is the response that was sent. Earlier turns are never rewritten, so the prompt cache prefix is kept. Tools-mode workflows have no footer.

## 8. Run file limits

Run files (the run chain's files and `/uow`) are limited per organisation. A Super Admin sets the limits on the organisation's commercial settings; they are not tied to the plan and are not copied onto brains or runs.

| Limit | Default |
|---|---|
| One file | 10 MB |
| Run chain (all runs sharing the file scope) | 500 MB and 5,000 files |
| Unit of work (`/uow`) | 1 GB and 10,000 files |

- Every write, append and `cp` result is checked. A file over the per-file limit fails with `bash: <path>: File too large`, exit 1. Going over a chain or unit of work total fails with `bash: <path>: Disk quota exceeded`, exit 1. Errors name the path only and never the limit values.
- Nothing is written when a limit is hit, and the run carries on. Recover with `rm` or a smaller write.
- A changed limit applies within about a minute. Lowering a limit never deletes or truncates files: only growth is blocked, and `rm` or a shrinking overwrite still works.
- **Pipes follow the one-file limit (BRA677).** The output of one command waiting for the next in a pipeline (a tool result piped to `grep`, `jq`, `sed`, `awk`) may be as large as the organisation's one-file limit, so a 15 MB tool result pipes through once the limit is 15 MB or more. The default is 10 MB. A pipe is never smaller than 1 MB and never larger than 32 MB, half of the 64 MB memory one bash call may use; above that the call stops with `bash: pipe buffer limit exceeded (32 MB, the most one bash call allows; the organisation file limit is N MB)`. The limit is read once per call. `sed` replacements stop at it and `awk` may print up to it (10,000,000 characters by default). `jq` output is still limited to 100,000 characters.

## 8a. Debug mode and /_trace (BRA681)

Bash mode can write one trace file per call, `/_trace/N.json`: the scrubbed command line, exit code, duration, output sizes, the `/_output` path if the output spilled, and one entry per simple command, including inner tool calls. It is a debugging aid and is **off by default**.

- **Only in debug mode.** An organisation's debug mode is off unless a Super Admin turns it on, in the same organisation settings window as retention and the run file limits. Org admins, users and AI or MCP tools cannot see or change it. While it is on, every brain in the organisation writes `/_trace/N.json`, exactly as before. While it is off, no `/_trace` file is written.
- **No other difference.** Run results, tool results, exit codes, the status footer, audit rows, telemetry, secret scrubbing, run messages, the run view, evals and replay are the same with debug mode on or off. Nothing reads the trace files back. `/_output/N.txt` spill files are not part of debug mode: they are always written, because the model reads them back from the output preview.
- **With debug mode off**, `ls /_trace` and `cat /_trace/1.json` give the usual `No such file or directory`, and the run files panel and API show no `/_trace` entries. `/_trace` stays reserved and read-only either way: writes and uploads there are refused, and `rm` refuses a trace file that exists.
- **A changed setting applies within about a minute**, like the run file limits. Files already written stay until the run files are cleaned up. Trace files count toward the run file limits only while they are written, so with debug mode off a run reaches those limits a little later.
- A workflow never needs `/_trace`. Do not read it from a bash-mode workflow.

## 9. Authoring bash-mode workflows

Be bash, do not teach bash. Workflow instructions should not explain bash; the model knows it. Say only what is specific to the brain: which files to read or write in the run directory and `/uow`, which tools in `/bin` to use, the caps above, and anything in the not-supported table the task is likely to reach for.

**Verify before side effects.** Write the plan to a file, check it in bash (counts, gaps, overlaps, duplicates, coverage), and only then call the tool that changes something. Chain the check to the call with `&&` so a failed check runs nothing, or check in one turn and call in the next. A tool that needs approval is still never run from a loop or `xargs`; run it by itself.

```bash
awk 'NR > 1 && $1 != last + 1 {print "gap or overlap at " $1; bad = 1} {last = $2} END {exit bad}' plan.txt &&
  cut -d' ' -f3 plan.txt | sort | uniq -d > dups.txt && [ ! -s dups.txt ] && echo 'PLAN VALID'
```

**Prefer bulk and paginated tools.** One call per item spends the 200 tool calls quickly: 10,000 pages at 100 a call is 100 calls, at 25 a call it is 400 and stops at call 201. Give the workflow a bulk or paginated tool, page with `seq FIRST STEP LAST | while read -r from; do ...; done`, and batch writes (`xargs -n N`, or `awk` picking 100 lines at a time into `jq -s`) so the work fits the caps and `max-turns`.

**Keep output small.** Save a tool's output to a file once and query the file. Summarise with `wc -l`, `grep -c`, `head`/`tail`, `jq` and `awk` rather than printing everything. Output over `max_output_chars` is saved to `/_output/N.txt` with a preview; read only the part you need from it with `grep -n` or `sed -n '120,160p'`.

**Patterns.**

```bash
# Unit-of-work eval over 50 runs in about four turns
list_unit_of_work_runs | jq -r '.runs[].code' > runs.txt
mkdir -p slim; while read -r c; do get_run_telemetry --run "$c" | jq -c '{code, status, errors: [.messages[] | select(.type == "error") | .text]}' > "slim/$c.json"; done < runs.txt
jq -r 'select(.status == "Failed") | .code' slim/*.json > failed.txt; head -n 3 failed.txt | while read -r c; do get_run_telemetry --run "$c"; done

# Segment a 10,000-page document: index, boundaries, check, then register in batches of 100
seq 1 100 10000 | while read -r from; do get_pages --from "$from" --count 100 | jq -r '.pages[] | "\(.page)\t\(.text | split("\n")[0])"'; done > index.tsv
awk '$4 == 1 {if (start) print start, prev, doc; start = $1; doc = $2} {prev = $1} END {print start, prev, doc}' index.tsv > plan.txt
seq 0 24 | while read -r b; do awk -v b="$b" 'NR > b * 100 && NR <= (b + 1) * 100 {printf "{\"start\":%d,\"end\":%d,\"ref\":\"%s\"}\n", $1, $2, $3}' plan.txt | jq -s -c '{documents: .}' | register_documents; done
```
