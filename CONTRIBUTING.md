# Contributing to Unspecced

A helpful contribution starts with a case where the answer hid a real choice, misunderstood a constraint or simply talked too much.

1. Write a small **fictional** prompt that reproduces the problem. Omit names, real conversations, private code, identifiers, credentials and links to private systems.
2. Say what happened, what you expected and why the difference affects the user. For client issues include the host and version when known.
3. Try the smallest instruction change that would fix the case. Keep the skill usable as plain Markdown. Add optional examples under `references/`.
4. Run the affected [evaluation cases](evals/README.md) and a nearby case that should stay quiet. Report what you actually tested and any failures.

For changes to the skill's behavior, check the short chat prompt and examples for drift. Keep host-specific instructions in the README. Avoid adding dependencies, telemetry or mandatory data collection.

Review the staged diff and commit identity before sharing. Only contribute material you have permission to publish under the [MIT license](LICENSE).
