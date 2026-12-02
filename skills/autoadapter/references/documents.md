# README, records and pull request

Read this before the Freeze. The section contract of the README is in guide Step 9. The schemas of the two JSON files are in guide Steps 6 and 9. This file holds what reviewers ask for in addition to them.

## README

Write for a person who wants to run the dataset and to trust its numbers. Each sentence is true after the pull requests are merged. So the README has no text about how the adapter was built.

- Overview: the exact number of tasks, and how it comes from the counts of the original. Count from the data. If the paper has another number, say so. What is excluded, with the reason. Whether the instruction and the answer handling are the same as in the original, with a list of the changes.
- Adapter Features: a short list of bullets about what a user sees. One line for each file that the standard layout does not have.
- Commands: the commands that a user runs, with each option of the generator that changes the set of tasks, its default and the number of tasks. If the registry holds fewer tasks than the adapter makes, say so before the first command. Do the same if `-a` and `-m` do not set the model of the agent.
- The reward: one sentence that says how the reward comes from the original's score (the same, or by the fixed rule of `references/scoring.md`). Define each metric that is not a plain pass rate. Give the formula of the reported number.
- Each key or service that is not the model key of the agent (judge, search, gated data), with its purpose.
- Each limit and resource value with its source: the original, or your measurement.
- The Acknowledgement section of the README template, if the parity runs used the gateway of Settings (the parity API of 2077AI).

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
- `parity_costs`: from the token counts of the runs at the gateway's prices. If the gateway has no prices, use the model's public prices, and name them as such.
- `harness` and `supported_agents` describe the original as published. An agent that only your fork adds is not one of them.
- `adaptable` says whether a split can be converted. A split that you did not convert but could convert is `true`.
- `metrics` holds entries with runs on both sides. A result with one side only goes in the README.

## Pull request

A reviewer judges the mapping first. If a task is not one container with one agent, the Summary has a Setup bullet: the containers and their roles, how the agents start, where the keys go, and what a standard agent gets.
