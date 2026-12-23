# Agent ops kit

How Motif runs about 20 scheduled AI agent jobs across two agents, Claude and ChatGPT, that share one Slack workspace and one document folder. Some jobs run every hour, some once a month. This kit is the operating layer that keeps them coordinated without talking to each other directly, and lets a person see what ran without reading every channel.

It starts with the daily status record: a shared ledger every job writes one line to, and an evening job that counts the lines that are missing.

## Who it helps

- Teams running more than a handful of scheduled agent jobs, on any vendor
- Anyone who has found out a job stopped running only because a person noticed the silence
- Buyers who want to see what "agents in production" looks like day to day, not in a demo

## What is in this repo

| File | Use it for |
|---|---|
| [status-record-template.md](status-record-template.md) | The daily document every job writes one line to, and the rules for writing it |
| [coverage-audit.md](coverage-audit.md) | The evening check that compares expected runs with Runs lines and lists the gaps |
| [decision-request.md](decision-request.md) | The four-part format a job uses when only a person can unblock it |
| [cloud-task-lessons.md](cloud-task-lessons.md) | Lessons from moving scheduled jobs between cloud environments, secrets and bot accounts, and from publishing from cloud sessions |

## How to use it

1. Create one status document per day in a shared folder, named `ops-status-YYYY-MM-DD`.
2. Add one step to the end of every scheduled job's instructions: write a Runs line in the format in the template, even when the run found nothing or failed.
3. Schedule one evening job that runs the coverage audit and posts its result.
4. When a job needs a person, it posts a decision request instead of a question.

Start with your two or three most important jobs. The value shows up the first evening the audit names a run that silently did not happen.

## How it fits with the run receipt

The [run receipt](https://github.com/motifplatforms/agents-that-do-real-work/blob/main/run-receipt.md) in agents-that-do-real-work is a message a job posts to people after every run. We ran that way for three weeks. After that, with about 20 jobs, we moved to a quieter rule:

- Every run writes a Runs line to the status record. That line is the receipt.
- Chat posts only for a new decision, a deadline at risk within 48 hours, a loss of coverage, or a verified recovery.
- One evening job reads the record, runs the coverage audit, and posts a single digest.

Pick the receipt when you run a few jobs and want every run in front of a person. Pick the status record when the jobs outnumber the people reading them.

## Related

- [agents-that-do-real-work](https://github.com/motifplatforms/agents-that-do-real-work): instruction contract, handoff request, run receipt, check layers and autonomy ladder, from the series on agents in production
- [frontier-labs-map](https://github.com/motifplatforms/frontier-labs-map): one of the scheduled jobs this kit keeps running, a daily tracker of hiring at AI labs, with its method and lessons
- [motif-skills](https://github.com/motifplatforms/motif-skills): the skills these agents use for writing, QA and analysis, for Claude and ChatGPT

## License

MIT. See [LICENSE](LICENSE).

## Feedback

Open an issue if a job of yours failed in a way the coverage audit would not catch. Those reports are the most useful contribution.
