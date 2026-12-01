# README, records and pull request

Read this before the Freeze. The section contract of the README is in guide Step 9, and the schemas of the two JSON files are in guide Steps 6 and 9. This file holds what reviewers ask for on top of them.

## README

Write for a person who wants to run the dataset and to trust its numbers. Each sentence is true after the pull requests are merged, so the README has no text about how the adapter was built.

- Overview: the exact number of tasks and how it comes from the counts of the original (count from the data, and say so if the paper has another number). What is excluded, with the reason. Whether the instruction and the answer handling are the same as in the original, with a list of the changes.
- Adapter Features: a few bullets about what a user sees. One line for each file that the standard layout does not have.
- Commands: the ones that a user runs, with each option of the generator that changes the set of tasks, its default and the number of tasks. If the registry holds fewer tasks than the adapter makes, or `-a` and `-m` do not set the model of the agent, say it before the first command.
- The reward: one sentence that says it is the original's score. Define each metric that is not a plain pass rate, and give the formula of the reported number.
- Each key or service that is not the model key of the agent (judge, search, gated data), with its purpose.
- Each limit and resource value with its source: the original, or your measurement.

The parity section has this order:

```
<One paragraph: which agent and model, on which sides, how the original side ran (fork and commit), and why this agent.>

<The parity table of guide Step 6, one row for each metrics entry.>

<One sentence with the conclusion. One sentence with the oracle result on the whole scope.>

<Additional results, marked "additional": results with one side only.>

<The exact commands for the original side and for the Harbor side.>

<Links: original benchmark, fork, adapter pull request, dataset pull request, parity results.>
```

## Records

- `model` is the dated ID that the gateway served.
- `adaptable` says whether a split can be converted. A split that you did not convert but could is `true`.
- `metrics` holds entries with runs on both sides. A result with one side only is in the README.

## Pull request

A reviewer judges the mapping first. When a task is not one container with one agent, the Summary has a Setup bullet: the containers and their roles, how the agents start, where the keys go, and what a standard agent gets.
