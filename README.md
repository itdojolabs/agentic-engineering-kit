# kit

The orchestration kit for the Agentic Engineering Workshop. `install-kit.sh <target-repo>` copies everything under `files/` into a git repo: two agents (`implementer`, `reviewer`), the five move skills, the `orchestrate` skill with its prompt `.orchestra/orchestrate.md`, `.orchestra/` and `run.sh`. It never stages or commits.

## Install

```bash
git clone https://github.com/itdojolabs/agentic-engineering-kit ~/agentic-engineering-kit
~/agentic-engineering-kit/install-kit.sh ~/watchworthy
```

Point the second command at any git repo of your own the same way. Rerunning it is safe; `--force` overwrites files you changed.

## The five moves

Each move is a skill whose body is the plain prompt printed on the workshop card, so running the prompt by hand and running the skill give the same result.

`tell-the-last-time`, `get-interviewed`, `define-done`, `slice`, `build-and-check`, in that order. Each skill names the file it writes.

## Further reading

Matt Pocock publishes a larger set of agent skills at <https://github.com/mattpocock/skills>.

## Verified against

Claude Code 2.1.341.
