# Manufacturing Lot Trace Workbench

Phase 1 of [the program](https://github.com/jortega0033/manufacturing-lot-trace-workbench/issues/9). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Find the affected range | Compute both exact amounts using the logged weights | Worked X gives one to four grams |
| Inspect the reasoning | Show a feasible allocation reaching each bound | Both witnesses conserve the marked lot |
| Keep a reproducible record | Save the input revision and export the tracked run | Reopen and compare identical ordered rows |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 uses integer grams, a single marked source, 80 event nodes and 250 movements. It tracks possible source content from logged weights. Product decisions are made separately from the workbench.

### Core method

1. Represent blending, splitting, consumption and remaining stock as a time-ordered directed graph. A movement carries a known total in grams. A processing node balances incoming and outgoing totals, including terminal stock. Only the marked input contributes tagged grams.
2. Put a variable on each movement for tagged grams, bounded by zero and its total. Enforce conservation at each event. Transform lower bounds into node balances with a super-source and super-sink, then check saturation with integer augmenting paths. Check target lower or upper thresholds and use monotone binary search for both extrema.
3. Keep one feasible allocation for each extreme. Independently validate every amount and the clean complement against node totals and source supply. A target export includes its endpoints and witnesses. Other targets can have different witnesses.

### Data contracts

- Movement has ID, event endpoints and integer total grams. External sources and terminal stock use typed nodes and a stable ordering.
- Trace request identifies an input and target. A result has minimum and maximum tagged grams, two per-edge witnesses and the source revision.

### Local workflow and failure boundaries

Load the blend example, trace the marked source to X, inspect both possible allocations and reopen the saved report. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Blend four tagged grams and six clean grams. Split seven grams to X and three to Y. The X bounds are one and four tagged grams, and the witness with one in X has three in Y.
2. At a total of 10 grams, outgoing movements of six and five reject the event before it becomes a new revision.
3. If late stock is the only destination of four tagged grams, both target bounds are four.

Match both exact bounds on 300 exhaustive reference histories. For the worked blend, X has between one and four tagged grams.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/manufacturing-lot-trace-workbench/issues/1) lists the finish line. Estimated effort is 78 engineer hours.

1. Match both exact bounds on 300 exhaustive reference histories. For the worked blend, X has between one and four tagged grams.
2. Verify every endpoint witness against edge bounds and node conservation. A flipped witness gram fails validation.
3. In offline Chrome, choose the source and X, inspect both witnesses, reopen the saved run and export the same amounts.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 LT-01 Define lot movements and conservation | The current scaffold | 13 |
| 2 | #3 LT-02 Build bounded integer circulation | #2 LT-01 | 13 |
| 3 | #4 LT-03 Calculate bounds and witnesses | #3 LT-02 | 13 |
| 4 | #6 LT-04 Compare with exhaustive ledgers | #2 LT-01 | 13 |
| 5 | #7 LT-05 Build trace and witness views | #4 LT-03 | 13 |
| 6 | #8 LT-06 Connect replay and offline export | #6 LT-04, #7 LT-05 | 13 |

Freeze the input format in LT-01. The engine follows LT-02 and LT-03. The reference work in LT-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
