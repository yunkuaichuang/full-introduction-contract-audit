---
name: full-introduction-contract-audit
description: Audit a full introduction against a parameter contract table
---

# Audit a full introduction against a parameter contract table

## Build the contract table before you start

- List every parameter, constant, formula, threshold, weight and rule in the primary source before you write code or configuration.

- Give each row a source location, a current value, a status and a decision basis so a later reader can trace it back to the source.

- Use one status per row from have value, blank, named without value, different value or not applicable and record what each status means for that row.

- Treat a blank row as work still to do and never treat a blank row as a row that needs no value.

- Read the standing rules and search for related skills before you build the table and tell the user when a rule or skill would change, discount or conflict with the task.

## Audit each row against the primary source

- Audit the table row by row against the primary source instead of checking only that the delivered work looks correct.

- Count the rows in each status and report the counts so an omission is visible as a number and not hidden by a passing check on the finished part.

- Separate rows that are truly not needed from rows that leaked and record the reason for each truly not needed row.

- Check a value that appears in more than one place for the same meaning and record which place governs when the places disagree.

- Ask the user to decide a row that needs a decision and record the decision and its basis instead of treating silence as approval unless the user stated that rule for this task.

## Put design target values into code as pilot values

- Enter a design target value into code or configuration as a pilot initial value marked unverified instead of leaving it only in a report.

- Mark each pilot value with its source and its unverified state so a later validation step can find it and test it.

- Leave a row unfilled only when the source gives no value and the user has decided to leave it unfilled and record that decision on the row.

- Re-audit the table after a fill or a rebase so a change in the base does not silently drop a row that was already filled.

## State what the audit could and could not check

- State what the audit checked and what it could not check before you say the work passed.

- Say the audit is incomplete when any row is unfilled without a recorded decision instead of saying the work passed.

- Quote the exact source span for each value you present and mark each claim you could not verify as unverified.


## Alternatives for better results

- Split a large source into one contract table per section when a single table grows too large to audit in one pass and audit each table the same way.

- Ask the user for the governing source file first when the source is a long document and work from that file instead of from a summary of it.
