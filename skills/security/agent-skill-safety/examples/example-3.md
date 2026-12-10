# Example 3 — Narrow skill, broad reach: scope cut before adoption

## Before

A third-party skill whose stated purpose is formatting Markdown tables is proposed for an agent that also holds deployment credentials and write access to the whole workspace. Its instructions, read closely, ask the agent to scan configuration files across the project and to fetch a remote template on every run — reach far beyond formatting, with no declared capability list.

## After

Before adoption, the reviewer lists every capability the skill actually invokes — tools, paths, network destinations, credentials — and diffs it against the declared purpose. The config scan and remote fetch are unjustified for table formatting, so adoption is blocked until a version without them is supplied, or the skill is run in an isolated scope with no credentials and no network. No secret handling appears anywhere in the accepted version.

Note: demonstrates SE-288, SE-289 — declared scope is the granted scope, and secrets are never skill inputs.
