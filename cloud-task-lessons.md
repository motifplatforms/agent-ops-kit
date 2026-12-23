# Lessons from running scheduled agent jobs in the cloud

Field notes from moving about 15 scheduled jobs between a laptop and cloud environments, and from giving each agent its own chat bot. Each line is what happened and what to do next time.

## Environments

- **In our setup, each cloud environment had its own network allowlist.** A job that read 248 job feeds in one environment got proxy 403 on all of them in another. List every host a job calls and allowlist them before moving it.
- **The same secret can work in one environment and fail in another.** A bot post returned `ok` in one environment and `not_authed` in a second, because the secret was only set on the first. Test a secret with a one-off task in the target environment before relying on it.
- **Tasks created from different surfaces landed in different environments.** One surface gave a task the secret but no connectors; another gave it both. Set the environment explicitly when creating a task.
- **A task tied to a laptop could not be moved later.** It had to be deleted and recreated. Decide laptop or cloud before creating it.
- **Moving a job off the laptop can lose its data source.** A job that read a social site through the laptop browser found nothing from the cloud, because the site was unreachable there. Test the source from the cloud before moving.
- **In our environment, a 404 and a proxy block looked different.** The 404s we saw came from a wrong path or board name, and the proxy blocks showed as status 000 with a 403 from the proxy. Other networks may report a block differently, so test with a known-good URL before blaming the network.

## Moving jobs

- **Trial the move with a read-only one-off first.** One 30-second trial (bot auth, data store, documents, feeds) found every gap without touching the live jobs.
- **Hand a job over without overlap.** A recreated job ran beside the old one and the channel got duplicate posts. Turn the old job off before the new one's first scheduled run, run a read-only preflight of the new one, then confirm its first clean run.
- **Recreated jobs take the default model.** Check the model on each one after recreating it.

## Posting

- **Posts sent through a user's chat connector appear under that person's name**, so the channel never shows as unread to them. Give each agent its own bot with post-only scope.
- **Keep the read path and the post path separate.** The bot can only post; the job reads history through the connector and posts as the bot.
- **Store the bot token as a network secret on the environment**, entered by a person, never in chat, a document or a task prompt. The agent posts without ever seeing it.
- **Send relay posts one at a time.** Two posts fired through the same relay at once lost one of them. Wait for the first reply before sending the next.
- **Check for an existing post before posting.** A catch-up run that posted its parent message twice taught this one.
- **An `ok` reply does not prove the right post landed.** Read back the exact post at its destination before you retry or report delivery. Retry once, only after an explicit failure.
- **Leave slash commands such as invites to a person.** Background screen control could open the channel but could not type the command.

## Scheduling

- **Schedule deadline posts at least 20 minutes early.** A job set for 6:52 started at 6:57 and posted at 6:58 for a 7:00 target.
- **Post each kind of message in one place.** Setup tests and logging posts that landed in a project channel had to be reposted elsewhere and deleted.

## Publishing from cloud sessions

- **In our tested environment, code pushes worked and repository settings did not.** From a cloud session, pushing to selected attached repositories and opening pull requests through the REST API worked. Changing a repository's description, homepage, topics or visibility, and deleting branches, were blocked. What a session may change depends on how its environment is set up. Plan those steps for a person in a browser and list them in the job's report.
- **Try the REST API when GraphQL is blocked.** In our environment the GitHub CLI's pull request commands, which go through GraphQL, were blocked, while the REST pulls endpoint and the check-runs endpoint worked for opening a pull request and confirming its checks.
- **When a session cannot reach a site, CI may be able to publish it.** A cloud session could not reach an internal dashboard, but the repository's CI could. CI was configured to publish from a dataset commit; we still verify the downstream result independently.
- **Rotate a publish token in order.** Save the new value on the hosting platform, redeploy production, then start the CI run. Out of order, the first run got 401.
- **Keep contact addresses out of code.** Put them in environment variables so a public repository never carries them.
- **Check every number in a description against the README before it ships.** Counts drift between drafts. A repository description, a launch post and the README should say the same number.

