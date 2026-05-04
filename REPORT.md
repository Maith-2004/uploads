# SE2052 – Programming Paradigms
## Take-Home Assignment: TaskLang++
### A Domain-Specific Language for Task Scheduling and Automation

---

## Task 1: Domain Understanding & DSL Scope

### Motivation
General-purpose languages like Python or Bash can express task scheduling, but they are verbose, error-prone, and require programming knowledge. A DSL reduces cognitive load and enforces a consistent, readable structure for defining automated workflows.

### Supported Task Types
| Task Type | Example |
|---|---|
| Script execution | `RUN "backup.sh"` |
| Python programs | `RUN "report.py"` |
| Shell commands | `RUN "cleanup.sh"` |
| Any executable string | `RUN "mytool --flag"` |

### Scheduling Mechanisms
| Keyword | Meaning | Example |
|---|---|---|
| `EVERY DAY AT HH:MM` | Daily recurring | `EVERY DAY AT 06:00` |
| `EVERY WEEK ON day AT HH:MM` | Weekly recurring | `EVERY WEEK ON SUNDAY AT 03:00` |
| `AT HH:MM` | One-time or implicit timing | `AT 08:00` |

### Dependency Mechanisms
| Keyword | Meaning |
|---|---|
| `AFTER taskName` | Current task runs after named task completes |
| `BEFORE taskName` | Current task must complete before named task |
| `DEPENDS ON taskName` | Equivalent to AFTER |

### Conditional Execution
| Keyword | Meaning |
|---|---|
| `IF success` | Run only if the dependency task succeeded |
| `IF identifier` | Extensible for custom conditions |

### Constraints & Assumptions
- Every task must have exactly one `RUN` statement
- Task names are unique identifiers (alphanumeric + underscore)
- Time values must be valid 24-hour `HH:MM` format
- Circular dependencies are detected and abort execution
- Keywords are case-sensitive (uppercase); `success` is lowercase

---

## Task 2: Language Design and Formal Grammar

### Terminals and Non-Terminals

**Terminals** (recognised by Lex/Flex):

| Token | Lexeme / Pattern | Description |
|---|---|---|
| `TASK` | `TASK` | Begins a task definition |
| `RUN` | `RUN` | Specifies script to execute |
| `EVERY` | `EVERY` | Recurring schedule keyword |
| `DAY` | `DAY` | Daily recurrence |
| `WEEK` | `WEEK` | Weekly recurrence |
| `ON` | `ON` | Day specifier for WEEK |
| `AT` | `AT` | Time-based execution |
| `AFTER` | `AFTER` | Dependency: runs after named task |
| `BEFORE_KW` | `BEFORE` | Dependency: must finish before named task |
| `DEPENDS` | `DEPENDS` | Part of DEPENDS ON |
| `IF` | `IF` | Conditional execution |
| `SUCCESS` | `success` | Condition keyword (lowercase) |
| `DAY_NAME` | `MONDAY`–`SUNDAY` | Named weekday |
| `TIME` | `[0-9]{2}:[0-9]{2}` | 24-hour time value |
| `STRING` | `"[^"]*"` | Quoted script name |
| `IDENTIFIER` | `[a-zA-Z][a-zA-Z0-9_]*` | Task name or identifier |

**Non-Terminals** (recognised by Yacc/Bison):

`program`, `task_list`, `task_def`, `task_body`, `run_stmt`,
`opt_schedule`, `schedule_stmt`, `opt_dependency`, `dependency_stmt`,
`opt_condition`, `condition_stmt`

---

### BNF Grammar

```bnf
<program>         ::= <task_list>

<task_list>       ::= <task_def>
                    | <task_list> <task_def>

<task_def>        ::= TASK IDENTIFIER "{" <task_body> "}"

<task_body>       ::= <run_stmt> <opt_schedule> <opt_dependency> <opt_condition>

<run_stmt>        ::= RUN STRING

<opt_schedule>    ::= <schedule_stmt>
                    |

<schedule_stmt>   ::= EVERY DAY AT TIME
                    | EVERY WEEK ON <day_name> AT TIME
                    | AT TIME

<opt_dependency>  ::= <dependency_stmt>
                    |

<dependency_stmt> ::= AFTER IDENTIFIER
                    | BEFORE IDENTIFIER
                    | DEPENDS ON IDENTIFIER

<opt_condition>   ::= <condition_stmt>
                    |

<condition_stmt>  ::= IF SUCCESS
                    | IF IDENTIFIER

<day_name>        ::= MONDAY | TUESDAY | WEDNESDAY | THURSDAY
                    | FRIDAY | SATURDAY | SUNDAY
```

---

### EBNF Grammar

```ebnf
program         ::= task_def+

task_def        ::= TASK IDENTIFIER "{" task_body "}"

task_body       ::= run_stmt [schedule_stmt] [dependency_stmt] [condition_stmt]

run_stmt        ::= RUN STRING

schedule_stmt   ::= EVERY DAY AT TIME
                  | EVERY WEEK ON day_name AT TIME
                  | AT TIME

dependency_stmt ::= AFTER IDENTIFIER
                  | BEFORE IDENTIFIER
                  | DEPENDS ON IDENTIFIER

condition_stmt  ::= IF (SUCCESS | IDENTIFIER)

day_name        ::= MONDAY | TUESDAY | WEDNESDAY
                  | THURSDAY | FRIDAY | SATURDAY | SUNDAY
```

EBNF notation: `+` = one or more, `[ ]` = optional, `( )` = grouping, `|` = alternation

---

## Task 3: Lexer and Parser Implementation

### Lexer (lexer.l — Flex)
- Keywords matched before identifiers to avoid false identifier matches
- `TIME` tokens are range-validated (HH: 00-23, MM: 00-59)
- Single-line comments (`//`) fully supported
- Lexical errors (unknown characters) reported with line number
- `lex_errors` counter tracks total lexical errors found

### Parser (parser.y — Bison, LALR(1))
- Grammar maps directly to EBNF above
- `cur` (Task struct) accumulates all fields during rule-match actions
- On parse completion, `execute_tasks()` runs the simulation
- Semantic validation and cycle detection happen post-parse

### Key Algorithms

**Cycle Detection (DFS):**
- Builds dependency graph from `depends_on` and `before_task` fields
- Tracks `visited[]` and `in_stack[]` per node
- A back-edge (node already in `in_stack`) signals a cycle
- Reports which tasks are involved in the cycle

**Topological Sort (Kahn's BFS Algorithm):**
- Computes in-degrees for all task nodes
- Seeds queue with zero-in-degree tasks
- BFS processes nodes, reducing in-degrees of dependents
- Produces correct execution order: dependencies run before dependents

---

## Task 4: Sample Programs & Validation

This section provides sample programs written in TaskLang++ to demonstrate its syntax, alongside the validation results from the parser.

### Test 1 — Simple Daily Task
**Sample Program:**
```text
TASK dailyReport { 
    RUN "report.py"  
    EVERY DAY AT 06:00 
}
```
**Result:** Parses successfully, prints execution block with schedule.
**Status:** PASS

### Test 2 — Multi-Step Workflow with Conditions
**Sample Program:** 
```text
TASK backupDB {
    RUN "backup.sh"
    EVERY DAY AT 02:00
}

TASK sendReport {
    RUN "report.py"
    AFTER backupDB
    IF success
}

TASK cleanup {
    RUN "cleanup.sh"
    EVERY WEEK ON SUNDAY AT 03:00
}
```
**Result:** Topological sort correctly places backupDB before sendReport.
**Status:** PASS

### Test 3 — Complex Dependencies (BEFORE/AFTER/DEPENDS ON)
**Sample Program:**
```text
TASK fetchData {
    RUN "fetch.sh"
    EVERY DAY AT 01:00
    BEFORE processData
}

TASK processData {
    RUN "process.py"
    DEPENDS ON fetchData
}

TASK generateReport {
    RUN "gen_report.py"
    AFTER processData
    IF success
}
```
**Result:** All 3 tasks execute in correct dependency order.
**Status:** PASS

### Test 4 — Circular Dependency
**Sample Program:**
```text
TASK taskA {
    RUN "scriptA.sh"
    AFTER taskB
}

TASK taskB {
    RUN "scriptB.sh"
    AFTER taskA
}
```
**Result:** DFS detects cycle, prints informative error, aborts.
**Status:** PASS (correctly rejected)

### Test 5 — Invalid Syntax
**Sample Program:**
```text
TASK brokenTask {
    EVERY DAY AT 09:00
}

TASK badChar {
    RUN "script.sh"
    @ AT 10:00
}
```
**Result:** Lexical error for `@`; syntax error for missing RUN.
**Status:** PASS (correctly rejected)

### Test 6 — Edge Cases
**Sample Program:**
```text
TASK morningCheck {
    RUN "check.sh"
    EVERY DAY AT 07:30
}

TASK missingDep {
    RUN "script.py"
    AFTER nonExistentTask
}

TASK weeklyCleanup {
    RUN "weekly.sh"
    EVERY WEEK ON FRIDAY AT 22:00
}
```
**Result:** Semantic error: "depends on unknown task 'nonExistentTask'"
**Status:** PASS (correctly rejected)

---

## Reflection

### Challenges
1. **Optional rules and Shift/Reduce conflicts** — Using `opt_schedule`, `opt_dependency`, `opt_condition` non-terminals for each optional component eliminated ambiguity cleanly without needing precedence directives.
2. **`BEFORE` keyword naming conflict** — `BEFORE` clashes with reserved identifiers in some C contexts; renaming to `BEFORE_KW` in the token declaration resolved this without affecting the source syntax.
3. **Two-direction dependencies** — Supporting both `AFTER` (forward) and `BEFORE` (reverse) required careful in-degree computation in the topological sort to avoid counting the same edge twice.

### Trade-offs
- **Grammar simplicity vs expressiveness**: Optional elements are each limited to one occurrence per task. Supporting multiple `AFTER` clauses would require list rules, which increases grammar complexity.
- **Post-parse semantics**: Dependency validation and cycle detection run after the full parse. This keeps the grammar clean and conflict-free, but means a file with a cycle still partially parses before the error is caught.

### Possible Improvements
- Multiple dependencies: `AFTER taskA, taskB`
- `ON FAILURE` conditional for error-recovery tasks
- Environment variable support: `SET KEY = value`
- Export to cron syntax for actual scheduling
- Repeat scheduling: `REPEAT 5 TIMES EVERY DAY AT 10:00`

---

## Compile & Run Instructions

```bash
# Requires: flex, bison, gcc
# On Ubuntu/Debian/WSL:
sudo apt install flex bison gcc

# Build:
make

# Run individual test:
./tasklang < tests/test1_simple.tl

# Run all tests:
make test

# Clean:
make clean
```
