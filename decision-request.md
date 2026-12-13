# Decision request

When a scheduled job hits something only a person can fix (a blocked host, a missing permission, a choice between two options), it posts a decision request instead of a question. The format makes the cost of waiting visible.

```
Decide: <the decision, in a few words> (<new | open>)
· Rec: <what the agent recommends>
· By: <day, date, time and time zone>
· If no action: <what happens next, with a number>
```

## Examples

```
Decide: hourly check environment (open)
· Rec: recreate it in the environment where the system of record and the bot both work
· By: Sun 8:35 AM ET
· If no action: 10 more hourly runs write nothing (52 failed so far)
```

```
Decide: allow the source site for the comment radar, or pause it (open)
· Rec: add the host to the environment allowlist
· By: Sun 5:45 PM ET
· If no action: the radar finds 0 posts for a 24th run
```

## Rules

- **Rec is a recommendation, not a menu.** The agent has the context; it should say what it would do.
- **By is the point after which waiting costs something.** Use the next run that will fail, not an arbitrary deadline.
- **If no action carries a number.** "Runs will keep failing" is easy to ignore. "52 failed so far" is not.
- **Mark it new or open.** Carry open requests forward on every day-close post until they are settled, with the running count updated.
- **One request per decision.** Do not bundle three decisions into one line; the person may settle one and not the others.
