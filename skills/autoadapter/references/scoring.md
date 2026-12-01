# Scoring

Read the section whose condition is true in the design table.

## The scorer calls a model

This is also the case when the judge is an agent that acts on the result.

The judge is a part of the scorer. Copy its call as you copy code: model ID, system message, prompt, temperature, token limit, retries, and the parsing of its reply. Read these from the code and keep them, also where a prompt looks wrong. If the original publishes only a part (a prompt template, a rubric in the data, a rule in the paper), copy that part and state in the README what you chose for the others.

- The default judge of the tasks is the original's judge. If the gateway does not serve it, the person names a judge in Round 2. Pass it through `[verifier.env]`, and use it for the oracle and on both parity sides. A reasoning model spends tokens before its verdict: if the original's token limit cuts the replies of this judge, raise the limit on both sides and record it.
- The judge's key and model are set where the agent cannot read or change them (`[verifier.env]`).
- The oracle runs through the real judge. A judge is not deterministic, so read its replies for each oracle failure before you change anything. If a substitute judge refuses the reference itself, the judge is too weak: ask the person for a stronger one. The reference stays as it is.
- The README names the original's judge, the default judge of the tasks and the judge of the parity runs, and gives each model name its role (agent or judge). Reviewers have read the name of a judge as the model of the agent.

Check: put the judge call of the original and of `tests/` side by side in `DECISIONS.md`. Only the model variable differs.

## The scorer reads what the agent did

Some scorers read the agent's messages, actions or trajectory, not only its last answer. Give the verifier the same record in the form that the scorer reads: the trajectory file of the Harbor agent through `[verifier.env]`, or an answer file that also holds the list of actions. The original scorer then runs on it unchanged. Without the record, these checks score 0 on the Harbor side only.

Check: on a task with such a check, the verifier log shows that it read the agent's actions.

## The scorer runs in a new environment

Some originals score the answer in a new container or a new environment, and carry over only the answer. Harbor can run the verifier in an environment of its own (`environment_mode = "separate"` under `[verifier]` in `task.toml`; `artifacts` and `[[verifier.collect]]` hand files over; see the task format in the Harbor documentation): build it from the clean image and hand over only what the original carries over. If you verify in the agent's container, restore first what the scorer reads, from clean copies.

Check: an answer that depends on a file outside the handed-over folder scores as in the original.

## A reported number is not the plain mean of item scores from 0 to 1

This is the case when the plain mean of task rewards from 0 to 1 is not the headline number of the original: the score of an item has another form (points, an error value where lower is better), or the headline is a mean of category scores over categories of different sizes, has weights, pools items over tasks that hold different numbers of items, takes several trials of a task, is not an arithmetic mean, or joins tasks with different metrics. It is also the case when the main table gives a second metric of another kind for each system (for example a calibration error next to the accuracy). Harbor reports the mean of the rewards, which is then another number (0.452 against 0.449 on one adapter).

1. `reward` is a number from 0 to 1 where higher is better (guide, task format). If the original's score of an item has that form, it is the reward: a fraction is not turned into pass or fail. If it has another form (points, an error value, a ratio without a maximum), write the original's value as its own key in `reward.json` and derive `reward` from it by a fixed rule in which a better answer is never lower (for example points divided by the maximum); the README gives the rule. If the original only pools counts over all items, the item's value is the same formula on the counts of the one item.
2. Write what the reported number needs as more numeric keys in `reward.json`: for example sum and count, weight, trial index.
3. Put a script in the adapter that computes the original's numbers from a job folder with the original's function, from the original's values and not from a derived `reward`. Give it the original's own results for the items first: it returns the published number.
4. Parity compares the headline number, and each second metric that the main table gives next to it for a system: each is a `metrics` entry with the runs of both sides, computed by the script of step 3. If the original's function for a metric needs more items than the parity set holds (bins, a smallest count), draw a larger set, or change that setting on both sides and state it. The number of one category gets its own entry when the parity set holds enough of its tasks that one task does not move it by many points; the other categories are named in the README. A number that needs another model pass over the agent's files is named in the README as not adapted.
