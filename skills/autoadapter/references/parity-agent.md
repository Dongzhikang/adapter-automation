# Parity agent

Read this when the design row "Published results" names something other than an agent that Harbor has.

## The original's own agent or method

When the published numbers come from the original's own loop (it builds prompts over several turns, parses replies, calls tools, or searches), that loop is part of what the benchmark measures. So the parity agent is that code.

1. Copy the code as a custom agent in `src/<adapter>/`. Change two things: the model call (the parity model through the gateway) and the way its commands reach the sandbox. Its quirks stay.
2. Give it the raw item, so that it builds its prompts as in the original.
3. The original side is the original as published, at the pinned commit. A fork is needed only if its options cannot set the model.
4. For 3 tasks, compare the first request of the copy with the first request of the original. They are equal.
5. Run one standard Harbor agent on the Harbor side too, so that people can use the dataset without the custom agent. Give it the original's tools as commands in the sandbox or as a tool server, and an `instruction.md` in which only the tool interface differs from the original prompt. If one dataset cannot serve both agents, make a variant for each. This run is an additional result (`SKILL.md`, "Parity").

## A standard agent, added to the original

When the original only calls a model, or scores what the systems of other people produce (through a plug-in point or an answer file), it has no agent to copy. A standard agent then runs on both sides.

1. Find where an answer enters the original: the function that calls the model, a plug-in class for systems or solvers, or the input file of the scorer. Search for provider, backend, handler, solver and model classes, also in folders that the paper links. If one of them already runs a command-line agent, start from it.
2. Choose a Harbor built-in agent that is a program of its own and that can use the parity model through the gateway. Send one request through it on each side before you build more: some agents need an API form that the gateway does not have.
3. Fork the original and add the agent at that place. It gets the text of `instruction.md`, runs in the image of the task, and writes the answer file. Turn that file into the form that the next step of the original reads. The loader, the steps after the answer and the scorer stay as they are.
4. If the original has no runner (only a scorer, or code on a data card), write a small runner from what is published. It writes the input file of the scorer.
5. For 5 tasks, compare the text that the agent gets on the original side with `instruction.md`. They are equal.

The fork then differs from the original in one layer, and `added_agents` is `["None"]`, because the agent is a Harbor built-in.
