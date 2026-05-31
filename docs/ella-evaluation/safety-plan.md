# Ella Safety Evaluation Plan

## Purpose

This branch is used to evaluate OpenJarvis safely for Sab Command Centre by Ella.

It is not a production fork.

## Safety Rules

- Do not run OpenJarvis from the user's home directory.
- Do not index real business folders during early testing.
- Do not connect Gmail, Google Drive, Slack, Dropbox, GitHub, Stripe, WordPress, WPEngine, LabelWorx, or production systems.
- Do not use live API keys in tests.
- Do not enable shell_exec, file_write, or code_interpreter in the first test config.
- Do not run background daemons until explicitly approved.
- Do not run gateway, tunnel, channel bridges, or connector OAuth flows.
- Do not run mining, eval, benchmark, or autonomous operator workflows.
- Use dummy files only.
- Keep all runtime data inside a sandbox OPENJARVIS_HOME path.

## Sandbox Runtime Paths

Recommended local sandbox:

~/Projects/sje-command-centre-sandbox/openjarvis-home

Recommended dummy docs folder:

~/Projects/sje-command-centre-sandbox/dummy-docs

## Required Environment Variables

Use these during evaluation:

OPENJARVIS_HOME=~/Projects/sje-command-centre-sandbox/openjarvis-home
OPENJARVIS_CONFIG=~/Projects/sje-command-centre-sandbox/openjarvis-home/config.toml
OPENJARVIS_NO_UPDATE_CHECK=1

## First Test Scope

Allowed:

- CLI help
- Config show
- Tool list
- Chat-simple with no tools
- Dummy document indexing only after approval

Not allowed yet:

- shell_exec
- file_write
- code_interpreter
- connectors
- OAuth
- gateway
- tunnels
- persistent operators
- production repo access
