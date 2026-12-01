# Environment and resources

Read the section whose condition is true in the design table.

## The original provides its environment

This is an image, a virtual machine disk, a stack of services, code of the original that builds its images, or a start script whose processes run while the agent works.

Use it at a pinned digest or URL: build from it or copy from it, and run its own start script. Where the original has no image but code that builds one, run that code at the pinned commit and use what it builds. An environment that you write yourself from a description has other versions and settings, and verdicts change with no sign. One case is different: the original's image is several GB and the tasks use a small part of it (the rest serves, for example, the original's own model runs). Then build a small image from the original's pinned requirements file with every pin unchanged, and compare its verdicts with the original's image in the verdict check.

- A cloud sandbox may not run the `ENTRYPOINT` or `CMD` of an image. Start the script in a way that works there (the compose command, a health check, or a call from `solve.sh` and `test.sh` that can run two times), and wait for the original's ready signal before the agent, the oracle and the tests.
- Run the oracle on 5 tasks in the environment of Step 0 before you generate all tasks. Sandboxes run more than one expects, for example a privileged container with its own Docker daemon. If a trial shows that the environment cannot start there (it needs hardware virtualization, a GPU, a service on the host), that is a missing resource (`SKILL.md`, "When to stop and ask").

## The data or the images are large

Measure before Round 2: the size of the generated dataset (a file that many tasks share counts for each task that copies it), the size of one task's image on disk (the compressed size on a registry is much smaller), and the total for an oracle run. Show the sizes with the scope options in Round 2, and offer the forms that fit:

- a seeded generator of the original makes the data inside the task, with the original's sizes and seeds;
- the task build fetches data or images from the original's host at a pinned revision or digest, and fails if a download fails;
- one prebuilt base image for tasks that share a large input, with its recipe in the adapter;
- the Hugging Face mirror for the dataset;
- a sample with a fixed seed in the registry, while the adapter still generates the whole scope;
- the scope without the few tasks that need far more than the others, with a list of them (name, size, reason).

The adapter folder holds code and small files. The README says how many tasks the registry holds and how to generate the others.

## Tasks build or run heavy things

Tasks that train a model, run a full test suite or need a GPU do not fit the template values of `task.toml`, and hardware fields in the data can be IDs from the authors' machine. Run the reference work of one task for each repository or category with generous limits. Record time, peak memory and the size of the image on disk, and set `cpus`, `memory_mb`, `storage_mb` and the timeouts from that. A task needs a GPU if its reference fails or is too slow on CPU. If there is no reference work to measure, use the hardware that the paper or the run config of the original states.

Check: no oracle trial ends by timeout or by lack of memory.

## Trials can affect each other

This is the case when the score is measured run time or grows with the computing that fits in a time limit (for example a model that the task trains), or when trials share state (one service stack for all tasks, code that keeps state for the whole process).

Such trials need their own CPUs and their own state. On one computer that means one trial at a time (`-n 1`) for the oracle and on both parity sides. Separate cloud sandboxes with fixed CPUs can run together if they share no state. Use the same type of hardware on both sides, with the CPU count that the original or its paper states, and say this in the README before the first command.
