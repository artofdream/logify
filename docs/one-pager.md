# Logify, on one page

**Mission:** Turn a mixed bundle of Tomcat, Java and Apache web server logs into one interactive, offline report that shows what happened and lets people track follow-up work.

## 1. What we are building

Why it matters: when a server fails, the clues are usually spread across many log files. Logify is a single command-line program that reads those files and writes one HTML report.

| What it is | Details |
| --- | --- |
| An incident timeline | Events from several servers, put in time order, with repeats grouped |
| A lightweight follow-up workspace | Create issues from events, add notes, owners and due dates |

| What it is not | Details |
| --- | --- |
| Not a hosted monitoring service | No telemetry and no automatic upload; the report opens without a server |
| Not a secret detector | Optional redaction only replaces patterns the operator chooses |

## 2. Why

Why it matters: support logs often contain sensitive information, so the analysis stays on the operator's own machine. The tool is one native executable with no external dependencies, and it never changes the original logs.

## 3. The problem we're solving

Why it matters: repeated errors hide the few events that explain an incident. A support bundle can mix application logs, web server access logs and error logs, including older rotated and compressed files.

Each format records time and severity differently. After finding a problem, the operator also needs a way to record who will follow it up and to carry that work into a later report.

## 4. How

Why it matters: each part of the program has one job, and all the report's data, styles and scripts end up in a single file.

### Architecture

Four internal Go packages sit behind one command-line entry point.

```mermaid
flowchart TD
  logs["Log bundle<br/>A directory with one subfolder per instance"]
  cli["cmd/logify<br/>Command line and flags"]
  an["internal/analyzer<br/>Discover, parse, normalise, group and order events"]
  red["internal/redact<br/>Optional redaction rules"]
  rep["internal/report<br/>Embedded HTML, styles and JavaScript"]
  out["HTML report<br/>Timeline and issue queue, offline"]
  logs --> cli
  cli --> an
  an --> red
  an -->|"no redaction"| rep
  red --> rep
  rep --> out
```

### From log lines to follow-up

Events are linked only when a documented rule finds shared evidence, such as the same request identifier.

```mermaid
flowchart LR
  a["Scan<br/>Include rotated and gzip files"]
  b["Normalise<br/>One common event format"]
  c["Group<br/>Repeats and related events"]
  d["Explore<br/>Filter the timeline"]
  e["Follow up<br/>Export and import issues"]
  a --> b
  b --> c
  c --> d
  d --> e
```

## 5. Functionalities and gaps

Why it matters: the tool already covers the full path from a log bundle to tracked issues, within a defined set of log formats. Status is as of main 8f2defb, 28 December 2026, based on the repository's documentation.

| What works today | Status |
| --- | --- |
| Read Java and Tomcat logs, Apache access logs and Apache error logs, including gzip files | Works |
| Keep Java error traces together and group repeated events per instance | Works |
| Filter by time range, text, severity, instance and source | Works |
| Continue after an unreadable file and report a warning | Works |
| Track issues with tags, flags, notes, owners, due dates and five workflow states | Works |
| Export and import follow-up data as JSON | Works |

| Gaps | Status |
| --- | --- |
| Redaction is off by default and does not detect unknown secrets | Partial |
| Linking events by client address is limited to IPv4 and a five-second window | Partial |
| Issue filtering was measured only on a test host; usability requirement NFR-021 remains Partial | Partial |
| Accessibility checks are automated contrast and label checks, not a test with assistive technology | Partial |
| Logs with millions of distinct events can use more than 512 MiB of memory | Partial |
| tar, zip and bz2 archives are not unpacked; custom date formats may need more parsers | Missing |

## 6. Specifications

Why it matters: nearly all documented requirements are recorded as implemented, which leaves a short list of known gaps.

### Documented requirements

24 functional and 28 non-functional requirements.

| Item | Count |
|---|---:|
| Implemented | 51 |
| Partial | 1 |

| Specification | Current state |
| --- | --- |
| Stack | Go 1.22 or newer, standard library only; self-contained HTML report |
| Platforms | Continuous integration on Linux, Windows and macOS |
| Interfaces | Command line: -output, -from, -to, -redact, -redact-file, -help, -version; browser report |
| Follow-up format | logify-follow-up.json, schema logify-follow-up-v1 |
| Recorded benchmark | 12 September 2026: a generated 1 GiB bundle of repeating logs used 13.6 MiB peak memory (Linux VmHWM) and finished in 59 seconds |
| Licence | MIT |

## Sources

Why it matters: every statement above can be traced back to this repository. Based on this repository at commit `8f2defb`, read on 28 December 2026.

- [README.md](../README.md)
- [AGENTS.md](../AGENTS.md)
- [docs/requirements/README.md](requirements/README.md)
- [docs/requirements/functional-requirements.md](requirements/functional-requirements.md)
- [docs/requirements/non-functional-requirements.md](requirements/non-functional-requirements.md)
