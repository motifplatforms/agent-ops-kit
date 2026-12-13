# Coverage audit

An evening job that compares the runs that should have happened today with the Runs lines that exist, and posts the gaps. It is the cheapest check that reads something other than an agent's account of itself.

## Inputs

1. **The schedule.** A list of every scheduled job with its expected start times for the day. Keep it in one shared document and update it whenever a job is created, moved or turned off.
2. **Today's status record.** The Runs section.

## Steps

1. Expand the schedule into expected runs for today: an hourly job from 8:35 to 5:35 is 10 expected runs.
2. Match each expected run to a Runs line by job name and a start time within a tolerance (15 minutes works for most jobs).
3. Classify each expected run:
   - **Missing:** no Runs line.
   - **Partial:** a Runs line that says `partial (...)`.
   - **Failed:** a Runs line that says the main work did not happen.
4. Add every line from Open incidents that is still open.
5. Post one receipt with the count and the list.

## Output

```
Day close · <weekday, date>
• Coverage: <N> gaps, <job> (<time>) no Runs line, <job> (<time>) partial <reason>, <job> (<time range>) <x> of <y> failed <reason>, <incident key> open
```

## What to do with the result

- A job with no Runs line on two days in a row is a broken instruction, not a bad day. Fix the instructions so the job writes the line.
- A run that fails the same way every hour is one problem, not ten. Report it once with a running count ("52 failed so far"), and raise a decision request.
- A partial that repeats for a week (the same 4 feeds returning 404) needs an owner and a date, or it becomes background noise that hides new failures.

## What the audit cannot see

It knows a run wrote a line. It does not know the line is true. Pair it with readback: a job that writes records should count them back from the system of record, and the Runs line should carry that count (`readback 4/4`).
