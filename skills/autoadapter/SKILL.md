---
name: autoadapter
description: Build a Harbor adapter for a new benchmark from scratch without human help, verify it (structure check, oracle, Codex review, parity), and open the adapter, dataset and parity pull requests. Use when the person asks to run an AutoAdapter experiment on a benchmark.
---

# AutoAdapter

Build a Harbor adapter for one benchmark in this repository, from the original benchmark. The run ends when three pull requests are open:

1. the adapter, to `harbor-index/adapter-automation`;
2. the dataset, to `harbor-framework/harbor-datasets`;
3. the parity and oracle results, to the Hugging Face dataset `kendx/parity-experiments`.

The person answers questions only at the start (Step 0). After that, work without help. Stop and ask only for an environment problem (see "When to stop and ask").

This skill works with any coding agent. If your agent cannot ask questions with a tool, ask them as plain text and wait for the answer.

## Settings

These are the defaults. The person can change the parity model and the review in Step 0, and picks the parity task set there.

| Setting | Value |
|---|---|
| Harbor | The latest version at the start of the run. In Step 0, get it with `uvx --python 3.12 --from "harbor[daytona,adapter]@latest" harbor --version`. Then run every Harbor command of this run with that version X: `uvx --python 3.12 --from "harbor[daytona,adapter]==X" harbor <command>` |
| Parity model | `deepseek-v4.1-flash` through the OpenAI-compatible gateway in `OPENAI_BASE_URL` |
| Review | Codex, model `gpt-6-astra`, reasoning effort `xhigh`. Second reviewer, for an adapter that the provider of the first one refuses to read: the Antigravity CLI, model `gemini-4-argon-high`. Both use the key and the address of the gateway (`scripts/review.py`) |
| Parity sample size | A sample of parity tasks that you draw yourself has the size for a margin of error of 10% at 99% confidence, and is drawn by category (see "Parity task set"). The person confirms the size in Round 2 |
| Capacity share | Use at most half of the free capacity, and check it again before each job |
| Adapter name | `<benchmark>-autoadapter`, where `<benchmark>` is the short lowercase name of the benchmark (for example `mybench-autoadapter`). Below, `<adapter>` means this name. Use it for the adapter folder, the dataset folder, the dataset ID, the task names and the Hugging Face folder |
| Title prefix | `[AutoAdapter Experiment] ` on every pull request |

The keys are environment variables of the shell that started you: `DAYTONA_API_KEY`, `OPENAI_API_KEY`, `OPENAI_BASE_URL`, `GH_TOKEN`, `HF_TOKEN`. Harbor, `gh` and `hf` read them from the environment. Never print their values, never write them to a file, and never pass them on a command line.

## Do not copy an existing adapter

This benchmark may already have a Harbor adapter or a Harbor dataset made by other people. Build yours from the original benchmark. Do not copy, read or reuse an existing Harbor adapter or Harbor dataset of this benchmark. One deliberate break of these rules makes the run invalid. The only exception is the prior-work scout (see "Prior-work scout"): a subagent reads the dataset size of an existing adapter, and you get only this number.

Where you may work:

- Read and write files only in this repository. Do not open, list or search any other folder on this computer, with any tool or command. Tools may use their own caches (for example uv and codex); that is not a break.
- In this repository, use only the `main` branch that was cloned and your own branches. Do not fetch, check out or read other branches, tags or commits.
- Change files only in `src/<adapter>/`, in the git-ignored output folders at the root (`datasets/`, `jobs/`) and in `.publish/`. Do not change `skills/`, `docs/`, `scripts/`, `AGENTS.md`, `README.md`, `.github/` or `tests/`.
- The docs in this repository replace some benchmark names with `[removed]`. Do not try to find the removed names.

Other adapters:

- You may read the adapters of other benchmarks in `harbor-framework/adapters` as examples. You may list the folder names in `src/`, then open an adapter by its name.
- Before you open one, check its name against the forbidden names (Step 0). Never open an adapter of this benchmark.
- Do not search the code of these repositories, and do not read their history or pull request lists. The results can show this benchmark.

For this benchmark, do not open (only the scout may read what "Prior-work scout" names):

- its folders and pull requests in `harbor-framework/adapters`, `harbor-index/adapters` and `harbor-framework/harbor`;
- its dataset in `harbor-framework/harbor-datasets` (formerly `laude-institute/harbor-datasets`), in the Hugging Face datasets `harborframework/harbor-datasets`, `harborframework/parity-experiments` and `kendx/parity-experiments`, and in the Harbor registry (do not download or run it, for example with `harbor run -d` or `harbor datasets`);
- forks of the original benchmark that add Harbor support, and Harbor-related branches, pull requests or issues in the original repository (when you read its issue tracker for broken items, skip these by their titles);
- Harbor tasks or adapter files that the original repository itself holds on its default branch, until the person has answered in Round 2. What the benchmark's authors made is a part of the original. What the people who built the Harbor adapter of this benchmark added is not.

Also do not open anything in `harbor-index/adapter-automation` except its `main` branch: no other branches, pull requests, issues or forks of other people.

Do not search the web for an existing Harbor adapter or Harbor dataset of this benchmark. If a search result shows one, do not open it.

You may use: the benchmark links from Step 0, papers, the original evaluation code, other agent frameworks, the general Harbor documentation, and the documentation of tools and packages.

In Publish you push to some of the repositories above. Even then, do not open their files or pull requests for this benchmark. Clone `harbor-datasets` only as described in Publish (sparse, so that only `datasets/<adapter>` comes to the disk).

If you see content of an existing adapter or dataset of this benchmark by accident (for example in a search snippet): stop reading it, do not use it, and write in `REPORT.md` what you saw, where and when. The person decides later whether the run is still valid.

## Prior-work scout

Other people may already have adapted this benchmark. One number about their work is useful: the size of their dataset. Their implementation is not allowed: using how they built it would be copying. So a subagent, in its own context, looks up this number and gives you only it.

Run the scout in Step 0.2, after round 1. If your agent cannot start a subagent with its own context, skip the scout. Do not look yourself; treat the result as `found: no`.

Give the scout the benchmark name, the forbidden names (Step 0.3) and this task:

> Find out whether a Harbor adapter of <benchmark> exists, and report only its dataset size.
>
> - Look in `harbor-framework/harbor` (folder `adapters/`) and `harbor-framework/adapters` (folder `src/`), on their default branch. Use `gh api` to list the folder names, and match them against the forbidden names. Do not clone, and do not write files.
> - In a matching adapter folder, read only these two files with `gh api`: `adapter_metadata.json` (in each `harbor_adapter` entry: `split`, `adapted_benchmark_size`) and `parity_experiment.json` (`adapted_benchmark_size`). Read nothing else: no code, task files, READMEs or results.
> - Answer with exactly these lines and nothing else:
>   ```
>   found: yes | no
>   dataset_tasks: <split>=<integer>, one per split (for example full=500), or unknown
>   ```
> - Do not add links, paths, folder names, authors, agents, models, scores, notes or anything else.

Rules for you, the lead agent:

- Use only the scout's two lines. Do not ask the scout anything else, do not open its sources, and do not start a second scout.
- The number sets the default for the scope (see Step 0.2). Everything else comes from the original benchmark: how you read the data, how you build and grade the tasks, which parity agent you choose, and the size and the tasks of the parity set. "Do not copy an existing adapter" still applies to you in full.
- If the scout's lines do not settle the scope, do not decide it yourself. The person decides in Round 2 (see Step 0.2).
- You know only the scout's two lines, not how the existing adapter was built. Do not mention where they came from (the existing adapter or the scout) in the adapter code, the README, `parity_experiment.json`, `adapter_metadata.json` or the pull request texts; `DECISIONS.md` and `REPORT.md` record it. Describe what you did: the scope, the parity task set (its size, the categories it covers, and `--split parity` to generate it) and how you picked it. Do not write a reason that is not true.

## When to stop and ask

After Step 0, stop and ask the person only for an environment problem:

- a key is missing or does not work, or a permission is missing;
- a server or service does not work (Daytona, the model gateway, GitHub, Hugging Face, Docker);
- the benchmark needs a resource that you do not have, for example GPUs, hardware virtualization or more capacity. Report what is missing. The person decides whether to provide it or to change the scope;
- the measured parity time is far above the estimate that the person picked, and the person chose "stop and ask" for this case (see "Parity task set").

Write each stop and its answer in `src/<adapter>/REPORT.md`. Make all other decisions yourself.

## Step 0: Check and ask

### 0.1 Check the environment

Check each item. If one fails, stop and tell the person the exact problem and the fix.

1. The five key variables are set. Check with `printenv <NAME> >/dev/null` for each name; do not print the values. If you run inside Codex and the variables are missing, Codex may hide variables whose names contain KEY, SECRET or TOKEN. The person can allow them in `~/.codex/config.toml`:
   ```toml
   [shell_environment_policy]
   ignore_default_excludes = true
   ```
2. `gh auth status` and `hf auth whoami` show a logged-in account.
3. `origin` is the person's fork of `harbor-index/adapter-automation` (`gh repo view --json parent`), the current branch is `main`, and `git rev-parse HEAD` equals the latest commit of `main` in `harbor-index/adapter-automation` (`gh api repos/harbor-index/adapter-automation/commits/main --jq .sha`). If the fork is behind, ask the person to sync it.
4. `git status` is clean, `src/` contains no adapter folder, and `git branch -a` shows only `main` and `origin/main`.
5. Harbor: get the latest version X (see Settings). Use only this version for the whole run, even if a newer version comes out.
6. `git config user.name` and `git config user.email` are set. They are the contributor for `adapter_builders` and the credits.
7. Capacity:
   - Daytona: run `python skills/autoadapter/scripts/capacity.py`. It prints quota, usage and free amount of CPU, memory, disk and GPU for each sandbox class. The usage includes other people.
   - Docker: if `docker info` works, note the free CPU and memory of this computer.
8. Review tools: `python skills/autoadapter/scripts/review.py --check` sends one short request to each reviewer of Settings, in the way the review of loop step 4 does. It must print `Review tool: ok`. The second reviewer is optional: note its line (`ok` or `none`).

### 0.2 Ask the person

Ask in two rounds, then never again (except "When to stop and ask").

Round 1: the benchmark name, and the link to its code and data. Both are required.

Then read the original repository and its paper or website (allowed sources). Find the subsets, variants and splits of the benchmark and the number of tasks in each. The same items under another prompt setting that the original reports are a variant.

Then study the original until you can fill the design table (see "Design") and name the parity agent (see "Parity"). Round 2 uses both.

Then make the list of forbidden names (Step 0.3) and run the prior-work scout (see "Prior-work scout"). Wait for its two lines.

Round 2: ask all of these together. Show the default for each, so that the person can reply "defaults".

1. Paper or website link (optional).
2. Scope. If one of the scout's `dataset_tasks` entries (its split name or its size) matches one of the subsets that you found, make that subset the default and say that it matches an earlier Harbor adapter. Otherwise (no one adapted the benchmark before, or the scout's sizes match no subset), suggest the dataset sizes and let the person pick: list each subset that you found with its number of tasks, and "all tasks" with the total. If the generated dataset or the image of a task is several GB, give the size on disk of each option and the forms that fit (`references/environment.md`). Mark the one that you recommend and give the reason in one line. The person can also write a different scope.
3. Parity task set and running time. Suggest two or three options and let the person pick one or name another size. Give each option as a number of tasks N, its expected run-to-run noise (about sqrt(0.25/N) for a pass rate) and its estimated wall time for all parity runs, typical and worst case (see "Parity task set"). Show these options, and mark as recommended the first one whose time fits: the whole scope; a subset that the original itself names and uses for results, with the same scorer; a stratified sample with the size for a margin of error of 10% at 99% confidence (see "Parity task set"). For a sample, state its size and the confidence and margin that this size gives, so that the person can confirm it or name another size. When the score is a rate of rare successes on a small set, a sample holds only a few successes for each side and cannot show a difference: then recommend the whole scope with 2 runs for each side.

   If the recommended option takes very long (for example more than a day), say so. Also ask what to do if the measured time is more than 1.5 times the worst case: "shrink to the largest representative set that fits the worst case shown" or "stop and ask" (default).
4. Docker (`-e docker`) or Daytona (`-e daytona`)? Ask only if `docker info` works; otherwise use Daytona.
5. Parity model (default from Settings). If the tasks need an ability that this model, or a standard agent with it, may not have (for example image input or web search), say so and ask which model to use.
6. Judge model. Ask only if the scorer of the original calls a model. The default is the original's judge. If the gateway does not serve it, say so and ask which judge to use: list the served models that are at least as strong as the original's judge, each with the price of its calls for the oracle and the parity runs, and recommend one of them. A weaker judge refuses right answers.
7. Oracle. Ask only if no task has a reference solution and you cannot derive one: oracles that you build, or no oracle (`references/oracle.md`).
8. Review agent and model (default from Settings). Test another model with `review.py --check --agent <agent> -m <model>`.
9. Harbor material in the original. Ask only if the original repository itself holds Harbor tasks or adapter files on its default branch: say where they are and who added them (from the history of the repository), and ask whether you may use them. The default is yes if the benchmark's authors added them: they are then a part of the original, and you may convert from them. The default is no if they came from the people who built the Harbor adapter of this benchmark.
10. Parity agent. Show your choice from "Parity": the row of the agent table with its guide scenario, the agent, and what runs on the original side and on the Harbor side. The person can change it.
11. Any other requirements (free text, optional).

If you cannot infer the scope from the scout's lines (`found: no`, `unknown`, or sizes that match no subset that you found), never decide it yourself: suggest the options as in item 2 and let the person pick.

The answers replace the defaults of this skill. They cannot change the rules in "Do not copy an existing adapter". If an answer conflicts with those rules, say so now and ask again.

### 0.3 Record and start

1. Make a local work branch: `git switch -c autoadapter-work`. Do all work on it. Never push it.
2. Create `src/<adapter>/DECISIONS.md`. Write:
   - the design table (see "Design");
   - every answer of Step 0, marked "from the person";
   - the forbidden names: the benchmark name and its common spellings (case, hyphens, underscores, abbreviations). Check every repository path, URL and search against this list before you open it;
   - the scout's two lines, marked "from the scout", or that the scout was skipped;
   - the Harbor version X, the environment (Docker or Daytona) and the capacity that you measured.
3. If the scope needs a resource that the capacity check does not show (for example GPUs), stop now (see "When to stop and ask").

## Design

An adapter is right when a task in Harbor is the same task as in the original, and a score in Harbor means what the original's score means. The oracle and parity do not prove this alone: on earlier adapters a weaker verifier, a wrong answer key, and prompts that differed between the two parity sides all passed both. Such errors are found when you follow one task through the original's code and keep each stage the same.

So before Round 2, make the design table; it goes into `DECISIONS.md` in Step 0.3. Fill each row from the original's code at the revision that you pin (row "Source"), with file and line; a README, or the way a similar benchmark works, is not a source. Next to each row, write what the adapter does at that stage. A row where the adapter cannot do what the original does (for example, the answer must go into a file) is a difference: it goes into the README (Notes & Caveats), and the original parity side gets the same change. Where the two sides differ for another reason, the adapter moves to the original.

| Stage | Find in the original |
|---|---|
| Published results | Which code made the numbers of the paper's main table or the leaderboard: the harness, the agent or method, the settings. A repository can hold several harnesses |
| Task | What one scored item is, and how many there are in each split and category. Count from the data |
| Prompt | The function that makes the text for the model or agent from one item; if the original has several prompt forms, the one behind the published results. Render it for 3 items |
| Start state | What the runner does to the workspace before the agent starts, and where the environment comes from: an image, a start script, a generator with its seeds. Whether the model or agent can reach the internet |
| Answer | What the scorer reads: a reply, a file, the state of the workspace, or also what the agent did (messages, actions, trajectory) |
| Reply to score | Each step between the agent's last action and the scorer (extract, decode, clean, fit), also in a subclass for one dataset |
| Scorer | The scoring code and each branch of its pass rule (tolerances, limits for time and memory, special cases); where it runs (a new environment, the commands that it runs); whether it calls a model |
| Failures | What happens with no answer, an answer that cannot be parsed, a scorer error, a timeout: score 0, dropped, or tried again |
| Reported number | How the scores of the items become the numbers of the main table: categories, weights, pooled items, several trials |
| Limits | Time, step and token limits; CPU, memory and GPU that the original or its paper states |
| Source | The revision (commit, release, data revision) behind the published results, and what the default branch changed after it in the data, the prompts, the runner and the scorer. Pin the newest revision if the changes correct this benchmark, and the one behind the published results if they serve another dataset or version. What the issue tracker says about broken items |

Use the original's own parts where you can: its scoring code (installed at the pinned commit, or the copied file, with a small shim for its inputs), its images and start scripts, its prompt text. Code that you write again loses the branches that you did not see. Install what only the scorer needs at pinned versions, in a place that the agent cannot change: in `tests/test.sh`, or in the image of a separate verifier. An install that fails ends the trial with an error; with reward 0 it looks like a wrong answer.

If the original's model or agent cannot reach the internet, the agent of the task cannot either: set `[agent] network_mode = "no-network"` in `task.toml` (Harbor keeps the model endpoint of an installed agent open), and run the agent on the original parity side in the same way. With a network, an agent can look up the answers of a public benchmark. On one earlier adapter, agents that could reach other models and web tools used them in 27 of 768 trials.

`instruction.md` is the rendered prompt of the original: the text that its runner sends to the model or agent. A file that this text points to stays a file at the same path. Add a line only for what an agent in a sandbox needs and the original text does not say: where the input files are, and where the answer goes if the scorer needs a file. If the scorer reads the state of the work folder, nothing is added. Text that only the original's own runner can serve (a command of its harness, a budget that it counts) becomes the sandbox interface or goes. So does text that stands in for access that the agent has: a preview of a file that it can open, or retrieved code of a repository that it can read. When the parity agent is the original's agent, its prompts and its config stay with the agent. Each added sentence is a prompt difference that no run tested: on one earlier adapter an added rule made a task fail in every run. Details that the original prompt does not show (repository, commit, pull request, instance ID) stay out, because an agent can look up the answer with them: on one adapter both parity sides lost 20 points when they were removed. An agent takes its instruction as one command argument, so a rendered prompt of more than about 100 KB has its long part in a file in the sandbox, with the same bytes and order. The original parity side gets the same text and the same files.

Some stages need more than this page. Read a file when its condition is true in your table:

- `references/parity-agent.md`: the published results do not come from an agent that Harbor has.
- `references/scoring.md`: the scorer calls a model; or it reads what the agent did; or it runs in a new environment; or a reported number is not the plain mean of item scores from 0 to 1.
- `references/environment.md`: the original provides or builds images, a virtual machine or services, or a process must run while the agent works; or the dataset or an image is several GB; or tasks train models, run full test suites or need a GPU; or the score depends on run time, or trials share state.
- `references/oracle.md`: some tasks have no reference solution, or a reference cannot get the full score, or the issue tracker names broken items.
- `references/documents.md`: before the Freeze, when you write the README, the records and the pull request texts.

## Loop (guide steps 1 to 6)

`docs/adapters.mdx` is the specification. Read it in full. Follow `skills/create-adapter/SKILL.md` to scaffold the adapter. Put the adapter in `src/<adapter>/`.

1. Build or fix the adapter from the design table. If the scope holds several subsets or variants, add a parameter that selects among them; the generator offers only what the oracle of step 3 runs on. Generate the tasks of the scope into `datasets/<adapter>` at the repository root.
2. Structure check: `python scripts/validate_adapter.py src/<adapter>`.
3. Oracle on all tasks of the scope: `harbor run -p datasets/<adapter> -a oracle -e <env> -n <n> -y`. If a flag does not work, read `harbor run --help`. Then do the verifier checks (below).
4. Review: `uv run --no-project --python 3.12 --with "harbor[daytona,adapter]==X" python skills/autoadapter/scripts/review.py -p src/<adapter> -o src/<adapter>/review/round-<N>.md`, with `--fork <folder>` when the original side is a fork, and with `-m` for another review model from Step 0. The script runs `harbor adapter review` with Codex through the gateway. The reviewer reads the adapter as it will be published, with every file, and the fork. The last line of the output is the result. If it is `AI review: not completed` because the provider of the model refuses the content (for example a content filter), run the command once more. If the provider refuses again, run it with `--agent antigravity`, and start the later rounds of this adapter with that reviewer. If no reviewer completes the review, the round has only the structure check: go on, and give what each reviewer reported as the review result of this round in `REPORT.md`. `AI review: not completed` for another cause (the gateway, the key, the model, the time limit) is an environment problem.
5. Parity, when steps 2 to 4 find no problems. See "Parity".
6. If a step finds a problem, find the cause, fix it, and start again at step 1. For parity, use the debug playbook in guide step 5. When the review reports a weakness of the scoring, score an answer that uses it. If that answer gets the full score without doing the task, close the hole on both parity sides and list the change in Notes & Caveats. If it does not, and the original scores in the same way, that is how the benchmark measures: keep it and describe it in Notes & Caveats. After a change to task files, the verifier or the fork, generate the dataset again: the oracle and parity runs that you report come from the final state. There is no limit on the number of rounds.
7. Go to Publish only when all of these are true:
   - the structure check has 0 errors;
   - each task has oracle reward 1, or its cause is in the README (`references/oracle.md`);
   - the verifier checks show the same verdicts;
   - the review has no failures, except items about upload, registration and pull requests;
   - the parity ranges overlap for the main reported number, and each other `metrics` entry is recorded as matching or not matching.

### Verifier checks (after the oracle)

The oracle uses your own answer key, and parity uses the same verifier on both sides. So neither shows a verifier that is weaker than the original, or an answer that the agent can reach. Two checks do.

- Verdicts. Score a few fixed answers through the original's steps from the answer to the score (design rows "Reply to score" and "Scorer") and with `tests/`: the reference in the form that an agent writes it, no answer file, an empty answer, an answer that cannot be parsed, a wrong answer, an answer that passes only a part of the checks, and published model outputs if the original has them. The two give the same verdicts and run the same number of checks (for a measured score: the same within its noise). Each kind of failure is treated on both sides as the design row "Failures" says. Where the original says nothing: an agent that gives no usable answer gets the worst score and stays in the count, and a run that broke outside the agent (the scorer, a judge call, the sandbox) has no reward, ends with an error, and is run again. Put the table in `DECISIONS.md` and repeat it after each edit of scoring code. If the original scorer is not public, say so in the README.
- Reach. Start one generated task and look as the agent, which has a shell. It must not be able to read the answer or to change what scores it, also where the original's own setup allows that: a reward that an agent can get without doing the task measures nothing. What can it read: the image outside `/solution` and `/tests`, git history after the base commit, files that the generator left, data fields that the original prompt does not use, the code or data of a service that holds the answers, the internet when the original's model has none? What does the verifier trust that the agent controls: tests or test config in the work folder, code that the scorer imports, a reward, log or state file, the exit code of a process that runs the answer, a score that is computed only from the agent's own output? Answers and hidden data belong in `tests/`, or in a service in its own container where only the verifier gets the result. What the agent can change is scored from clean copies, by code outside its reach. A change that this needs is a difference: it goes into Notes & Caveats.

### Capacity and sandboxes (every job)

- Before each Harbor job, check the free capacity again (Daytona: `capacity.py`; Docker: this computer). Compute how many trials fit: for each resource, free amount divided by what one task needs (`[environment]` in `task.toml`); take the smallest. Use at most half of that number as `-n`. In parity, split it between the two sides. Trials that can affect each other need their own CPUs and state (`references/environment.md`).
- Daytona: label every sandbox of your jobs, for example `--ek 'labels={"autoadapter_owner": "<github user>", "autoadapter_job": "<job name>"}'`. Other people use the same key. Delete only sandboxes with your labels, and delete your sandboxes when a job ends or fails.
- If a job fails because of the infrastructure (sandbox start timeout, network error), run only those trials again (`harbor job resume -p <job dir> -f <error type>`). Do not re-run trials because of their score.

## Parity (guide steps 4 and 5)

Guide step 4 tells you to ask the team for a parity plan. Do not ask. Use this plan:

- Model: the parity model from Step 0, on both sides. Do not use a different model. If it is a reasoning model, its reasoning tokens count toward `max_tokens`, so a small `max_tokens` gives empty answers.
- Agent: parity runs the same agent code on both sides: the agent behind the original's published results, or a standard Harbor agent. Take the design row "Published results":

  | The published results come from | Parity agent |
  |---|---|
  | an agent that Harbor has, or a runner that runs several such agents | One such agent that can use the parity model, on both sides, with the original's settings and prompts, at one pinned version: the paper's, or the one that Harbor installs if the paper's cannot run now. The original side is the original's runner. Guide Scenario 1 |
  | an agent or method that the benchmark itself defines and evaluates: its own prompts, parsing, tools or search | A copy of that code (`references/parity-agent.md`). Guide Scenario 3 |
  | anything else: the original only gets answers from a model (one call for each item, several calls in a row, or a thin wrapper inside an environment loop), or it scores the systems of other people through a plug-in point or an answer file | A standard Harbor agent, added to the original (`references/parity-agent.md`). Guide Scenario 2 |

  In the first and the last row, look first for a runner that already runs a Harbor agent on this benchmark with the original data and scorer, published by the authors or by the agent's framework. At a pinned version it is the original side, and its prompt and settings go to the Harbor side: a fork of your own is code that no one has tested.

  An agent that you write yourself is not in this table: with it, parity compares your code with itself, and no run tests the instruction and the container that people will use. Write the selection and the reason in `DECISIONS.md`.
- Start: both sides start the agent in the same way. Run one trial on each side, and from the logs fill a launch table in `DECISIONS.md`: install, command, options (also the defaults that Harbor sets, such as a reasoning level or a cost limit), tools, prompt text, timeout, image, answer path. Each row is equal or has a reason. A hidden default moved the scores of one earlier adapter by 20 points.
- Runs: follow the guide order on both sides, with both sides at the same time: sanity check on 5 to 10 tasks, then 1 full run, then 3 runs in total per side (2 if the person picked that option in Round 2). In the sanity check, count on each side the trials that end at the time limit or with no answer. A limit that ends many trials decides the score in place of the task: if the original has no agent time limit, raise yours and repeat the sanity check. Write the counts in the notes of `parity_experiment.json`. If after 3 runs the ranges overlap but one side spreads about two times as much as the other, add runs on both sides before you conclude.
- Matching: the run-score ranges of the two sides must overlap for the main reported number. Report mean ± sample SEM. A result with one side only (the original's own model-call setting, a standard agent on Harbor only, the oracle, a published score) is an additional result for the README, not a `metrics` entry.
- The oracle always runs on all tasks of the scope, not only on the parity task set.

### Parity task set

The person picks the parity task set in Round 2 from your options. Estimate the running time before Round 2, and check it after the sanity check.

1. Time per task before Round 2 (t), typical and worst case, in minutes:
   - Estimate from the original benchmark: its timeouts and step limits (the worst case), run times reported in the paper or the repository, the number of agent steps times the time per model call, and the time to build the environment and run the tests.
   - Write how you estimated it in `DECISIONS.md`.
2. Concurrency per side (C): from the capacity check of Step 0 and the resources that one task needs (from the original benchmark's requirements; rough at this point). See "Capacity and sandboxes".
3. Wall time: T(N) = 2 × ceil(N / C) × t, plus the sanity check (one more round of 5 to 10 tasks). Run 1 runs alone; runs 2 and 3 run at the same time, so the 3 runs take 2 rounds.
4. Options for Round 2: see Step 0.2, item 3. The size of a sample follows from a margin of error of 10% at 99% confidence, for a scope of N tasks: n0 = 166 (in general 0.25 × z² / e², with z = 2.576 for 99% and 1.96 for 95%), then n = n0 / (1 + (n0 - 1) / N), rounded up. For 2,500 tasks this is 156. The margin depends on the number of tasks and hardly on the share of the scope. If the person names another size n, state the margin that it gives at 99% confidence: about 1.29 / sqrt(n). Write the options, their numbers and the person's choice in `DECISIONS.md`.
5. Check after the sanity check. Record the time per task on each side; use the slower side and a high value (the 90th percentile). Compute T(N) again for the chosen N, and write it in `DECISIONS.md`. If it is more than 1.5 times the worst case shown in Round 2, do what the person chose for this case in Round 2: shrink to the largest representative set whose time fits the worst case shown (it must still cover every category), or stop and ask with the new numbers. Do not shorten timeouts and do not drop slow tasks.
6. Keep it representative: draw a stratified sample. Each category of the benchmark (for example difficulty, language or subset) gets tasks in proportion to its size, and at least one; each scoring path of the design table (for example items with an empty reference, or variants with their own decoding) is in the set. Select with a fixed random seed; the first rows of a data file can be sorted by label. Never pick tasks because they are fast, easy or cheap. Tasks whose reference passes in one oracle run and fails in another stay out of the set (`references/oracle.md`). Write the expected run-to-run noise for this N in `DECISIONS.md` (for a pass rate p: about sqrt(p(1-p)/N)).
7. Use the same task IDs on both sides and in every re-run. If the set is smaller than the scope, support `--split parity` in `main.py` to generate exactly this set, add a run config `run_<adapter>_parity.yaml` that runs it, describe the selection (the code and the seed) in the README and in `parity_experiment.json` (`parity_benchmark_size`, `parity_sampling_rate`), and request the `parity` tag in the pull requests.

## Publish (guide steps 7 to 9)

`<me>` is the person's GitHub user (`gh api user -q .login`). Add `.publish/` to `.git/info/exclude`, and put all clones and temporary files of Publish there.

1. Freeze. Read the README, the two JSON files and the pull request texts against `references/documents.md`, and search them for numbers of earlier runs and for old counts. Then, on `autoadapter-work`, commit all work and write the commit ID in `REPORT.md`. After this, change only the link fields and `REPORT.md`.
2. Adapter pull request (guide step 9).
   ```
   git switch -c autoadapter-<adapter> origin/main
   git checkout autoadapter-work -- <files>
   ```
   Take only the files of the "Adapter code directory" layout in `docs/adapters.mdx`, plus `uv.lock` and the parity run config if the adapter has them. Leave out `DECISIONS.md`, `REPORT.md`, `review/`, `validation/` and `original_parity/`; the README must not refer to them. Commit, then:
   ```
   git push -u origin autoadapter-<adapter>
   gh pr create --repo harbor-index/adapter-automation --base main --head <me>:autoadapter-<adapter> --title "<title>" --body-file .publish/adapter-pr.md
   ```
3. Dataset pull request (guide step 8).
   ```
   gh repo fork harbor-framework/harbor-datasets --clone=false
   git clone --filter=blob:none --sparse https://github.com/<me>/harbor-datasets.git .publish/harbor-datasets
   cd .publish/harbor-datasets && git config core.autocrlf false && git sparse-checkout set datasets/<adapter>
   git remote add upstream https://github.com/harbor-framework/harbor-datasets.git && git fetch --filter=blob:none upstream
   ```
   If the fork already exists, `gh repo fork` only says so. Make the branch `autoadapter-<adapter>` from `upstream/main`, copy `datasets/<adapter>` (with its `dataset.toml`), commit, push to `origin`, and open the pull request to `harbor-framework/harbor-datasets` the same way. Do not open other folders of this repository.
4. Parity results (guide step 7). Upload them to `kendx/parity-experiments` with `skills/upload-parity-experiments/SKILL.md`.
5. Original-side fork. If you forked the original benchmark for parity (guide step 4), push your branch `harbor-parity` to the person's fork, update its README (guide step 9), and use its URL as `original_parity_repo`.
6. Links. Put the URLs of the three pull requests in the link fields, in the parity section of the README, and in the Links sections of the pull request bodies (`gh pr edit <url> --body-file <file>`). Commit and push the branches again. Then open each link in the records and in the pull request bodies, and look for each file that a text names in an upload: a reviewer who follows it finds what the text says. On one earlier adapter the parity link led to an empty pull request, and the texts named result files that no one could find.
7. Do not open drafts, do not request reviews, and do not mention anyone. Never merge a pull request, not even your own.

## Pull request texts

Rules for every title and body:

- Write as the contributor, for the reviewer: short sentences, plain words, each fact once.
- Only true numbers from the result files. Put details in the README and point to it (Notes & Caveats).
- No implementation details (internal file formats, user accounts, markers). No internal process (review rounds, `DECISIONS.md`, `REPORT.md`). No experiment context: do not compare with or refer to another adapter (including the scout's sizes), and do not write that an agent built it (the title prefix says that this is an experiment).

(a) Hugging Face `kendx/parity-experiments`. Title: `[AutoAdapter Experiment] Add parity experiments for <adapter>`. Body:

```
Parity and oracle results for the `<adapter>` adapter (harbor-index/adapter-automation#<n>), in `adapters/<adapter>/`.
- `harbor_parity/` and `original_parity/`: <agent@version> + `<parity model>` (served `<served model ID>`), <tasks>, 3 runs per side.
- `oracle/`: Harbor oracle job, <x>/<N>.
- `results_collection/`: `result_{original,harbor}_trial{1,2,3}.json`.
<metric>, mean ± sample SEM: original <m ± s> (<runs>), Harbor <m ± s> (<runs>). The ranges overlap.
Original-side fork: <URL, if any>. Dataset: harbor-framework/harbor-datasets#<n> (registry ID `<org>/<adapter>`).
```

(b) `harbor-framework/harbor-datasets`. Title: `[AutoAdapter Experiment] Add <adapter> dataset (<scope>, <N> tasks)`. Sections:

- `## Summary`: the dataset ID, the number of tasks, the adapter pull request, and the command that generated the dataset.
- `## Checks`: the oracle result; every `task.toml` has a stable name (give the pattern); the task digests in `dataset.toml` match the tasks.
- `## Parity`: the agent and model, the tasks, the runs table (Side | Runs | Mean ± SEM), "The ranges overlap.", and the parity results link.
- `## Requested registry tag`: `v1.0` (and `parity`, if you used a parity task set).
- Last line: "Credits: adapter by <contributor>. Benchmark by <authors> (<Benchmark>)."

(c) `harbor-index/adapter-automation`. Title: `[AutoAdapter Experiment] [Ready for Review] Adapter: <adapter>`. Sections:

- `## Summary`: "This PR adds `<adapter>`, a Harbor adapter for **<Benchmark>** ([code](...), [paper](...))." Then 3 bullets: Benchmark (scope, number of tasks, exclusions), Task (what the agent does, one line), Grading (how a task is scored, one line). If a task is not one container with one agent, a fourth bullet, Setup: the containers and their roles, how the agents start, and where the keys go.
- `## Oracle`: one sentence and the result table that Harbor printed.
- `## Parity`: which agent, on which sides, how the original side ran, and why this agent (two or three sentences); the model and the tasks; the runs table (Side | Runs (<metric>) | Mean ± SEM), with one table or row group for each reported number; "The ranges overlap."; results with one side only, marked "additional"; and the parity cost.
- `## Differences from the original`: "Both parity sides use the same changes. The README (Notes & Caveats) explains each one." Then one plain sentence per difference, and whether it changes a score.
- `## Links`: original benchmark, original-side fork (if any), dataset pull request, parity results.
- `## Requested registry tag`: `v1.0` for all <N> tasks (and `parity`, if you used a parity task set).

## Other rules

- Make each decision yourself and write it with its reason in `src/<adapter>/DECISIONS.md`.
- If your agent supports subagents, use them for work that can run separately, for example: study the original benchmark (data format, evaluation code, variants); diagnose failed oracle tasks or parity differences; check each review finding against `docs/adapters.mdx` before you fix it. Make the final decisions and the fixes yourself.
- If the review and the guide do not agree, follow the guide.
- Write only true results. Do not invent numbers or links.
- `DECISIONS.md`, `REPORT.md`, `review/` and the job results stay in this workspace. They are not part of any pull request.

## REPORT.md

At the end, write `src/<adapter>/REPORT.md` with:

- the Step 0 answers and the capacity at the start;
- the scout's two lines (or that the scout was skipped), and how you used them for the scope;
- the number of tasks and the oracle result;
- the number of rounds and the review result of each round;
- the parity setup (agents, model, runs), the parity task set (all tasks, or the set, its size and how it was chosen), the time estimate shown in Round 2 and how you made it, the estimate after the sanity check, the real parity time, and the results of both sides;
- the review agent, model and CLI version;
- the Harbor version;
- Docker or Daytona;
- each stop for an environment problem;
- each time you saw content of an existing adapter or dataset of this benchmark by accident;
- the open problems;
- the freeze commit;
- the URLs of the pull requests.
