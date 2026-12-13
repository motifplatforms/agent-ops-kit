# Status record template

One document per day. Three sections, always in this order.

```markdown
## Watermarks

- <source>_last_complete: <UTC timestamp of the last fully read window>

## Open incidents

- <job>/<short-key> | <what is broken, in one line> | <link to the first alert> | first seen <UTC> | last alerted <UTC>

## Runs

- <Job name> | expected <h:mm> | started <h:mm> | <source complete | partial (<what failed>)> | <counts> | posts <N> (<link>)
```

## The three sections

**Watermarks.** The last point in time each source was read completely. A job that reads mail or chat starts from its watermark, not from "the last 24 hours", so a missed run does not lose messages. Only move a watermark forward when the whole window was read.

**Open incidents.** Problems that last longer than one run. The key (`job/short-key`) lets a job see it has already alerted about something and stay quiet until the problem changes. Remove the line when the problem is fixed.

**Runs.** One line per run, written by the job itself at the end of the run. Every run writes a line: success, nothing found, partial or failed.

## Rules for every job

- Search for today's document by its exact title before creating one. Two jobs starting at the same minute will otherwise create two documents.
- If today's document does not exist, create it and copy forward Watermarks and Open incidents from the newest earlier one. Never copy Runs.
- Re-read the document right before writing, change only your own lines, and read it back after.
- Use the same field order on every line so the audit can parse it.
- Counts over adjectives: `rows 4, readback 4/4`, not `logged several rows`.
- Name what failed: `partial (4 feeds 404)`, not `partial`.

## Example

```markdown
## Runs

- Morning context | expected 5:31 | started 5:31 | source complete | sources 20, new 3, carry-overs 26 | posts 1
- Hourly check | expected 9:35 | started 9:35 | partial (system of record blocked, HTTP 403) | meetings moved 0, new 0 | posts 0
- Job board refresh | expected 5:52 | started 5:53 | partial (4 of 248 feeds 404) | roles 19,954, +7 vs last run | posts 1
- Day close | expected 6:27 | started 6:27 | source complete | rows 4, readback 4/4, coverage gaps 9 | posts 1
```

The second line is the point of the whole record. A job that could not do its work still wrote a line saying so. Without it, the only signal would have been silence.
