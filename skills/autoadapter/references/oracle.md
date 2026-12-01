# Oracle

Read this when some tasks have no reference solution, when a reference cannot get the full score, or when the issue tracker names broken items.

The oracle shows that each task can be solved and scored. It goes through the same answer file and the same `test.sh` as an agent, so that it tests the verifier that agents meet.

## A reference does not get the full score, or an item is reported as broken

Run each such task again, find the cause in the code and the data, and check a report against the source that it names. Take the first kind that fits.

1. Your environment. The reference passes in the original's own environment and fails in yours: a tool, a plugin or an install is missing, or a limit of the scorer was set for the authors' machine (a timeout for each test, a number of workers). Repair the environment, or raise only the limit that the reference needs, on both parity sides, and list the change in Notes & Caveats. The tests and their lists stay as they are.
2. The design of the original: the score has no fixed maximum, the answer format cannot hold some reference values, or the result depends on a measurement. The reference data, the scorer with its limits, and the tasks stay as they are, because a changed reference or scorer is a changed benchmark. Report the oracle result for each task below 1 with its cause in the README; reviewers accept an oracle result below 100 % that is explained. If the result depends on a measurement, run the oracle two times and say for each failing task whether the cause is the reference or noise.
3. A defect of the original (guide Step 3): the code or the data does not do what the authors describe.
   - A plain error in the scoring code, an item text that differs from its source, or a reference in a form that the scorer cannot read: correct it on both parity sides.
   - A task that no answer can pass: exclude it.
   - A reference that fails in the original too: keep the task with its tests unchanged and report its oracle result. The adapter is right when the two sides agree, also on a task that the original gets wrong.
   - A reference that passes in one run and fails in another, in the original too (tests that depend on chance, on time or on the network): keep the task, report it, and leave it out of the parity set, because its result changes between runs for a reason that is not the adapter.

   Treat all tasks with the same defect in the same way. Name each such task and its defect in the README, and in `REPORT.md` so that the person can report it to the authors.

## Some tasks have no reference

Keep them, and show with a recorded agent run that each runs and is scored. Make an oracle config for the tasks that have a reference, and list the others in Notes & Caveats.

## No task has a reference

First look for one that you can derive: from the reference data, from the state of the scorer, or with a cheap search. If there is none, the person decides in Round 2: oracles that you build, or no oracle (a placeholder `solve.sh`, a note in the README, and a recorded agent run that shows that the tasks run and are scored).
