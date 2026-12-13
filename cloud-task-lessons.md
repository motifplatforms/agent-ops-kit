# Lessons from running scheduled agent jobs in the cloud

Field notes from moving about 15 scheduled jobs between a laptop and cloud environments, and from giving each agent its own chat bot. Each line is what happened and what to do next time.

## Environments

- **Each cloud environment has its own network allowlist.** A job that read 248 job feeds in one environment got proxy 403 on all of them in another. List every host a job calls and allowlist them before moving it.
- **The same secret can work in one environment and fail in another.** A bot post returned `ok` in one environment and `not_authed` in a second, because the secret was only set on the first. Test a secret with a one-off task in the target environment before relying on it.
- **Tasks created from different surfaces can land in different environments.** One surface gave a task the secret but no connectors; another gave it both. Set the environment explicitly when creating a task.
- **A task tied to a laptop could not be moved later.** It had to be deleted and recreated. Decide laptop or cloud before creating it.
- **Moving a job off the laptop can lose its data source.** A job that read a social site through the laptop browser found nothing from the cloud, because the site was unreachable there. Test the source from the cloud before moving.
- **A 404 and a block look different.** A 404 means a wrong path or board name. A proxy block shows as status 000 with a 403 from the proxy. Test with a known-good URL before blaming the network.

## Moving jobs

- **Trial the move with a read-only one-off first.** One 30-second trial (bot auth, data store, documents, feeds) found every gap without touching the live jobs.
- **Recreated jobs run beside the old ones until you turn the old ones off.** Channels get duplicate posts. Turn off each old job right after its replacement's first clean post.
- **Recreated jobs take the default model.** Check the model on each one after recreating it.

## Posting

- **Posts sent through a user's chat connector appear under that person's name**, so the channel never shows as unread to them. Give each agent its own bot with post-only scope.
- **Keep the read path and the post path separate.** The bot can only post; the job reads history through the connector and posts as the bot.
- **Store the bot token as a network secret on the environment**, entered by a person, never in chat, a document or a task prompt. The agent posts without ever seeing it.
- **Check for an existing post before posting.** A catch-up run that posted its parent message twice taught this one.
- **A success reply from the API means stop.** Retry once, only after an explicit failure.
- **Leave slash commands such as invites to a person.** Background screen control could open the channel but could not type the command.

## Scheduling

- **Schedule deadline posts at least 20 minutes early.** A job set for 6:52 started at 6:57 and posted at 6:58 for a 7:00 target.
- **Post each kind of message in one place.** Setup tests and logging posts that landed in a project channel had to be reposted elsewhere and deleted.
