# Reporting Problems

> **Reviewed develop:** October 24, 2026. Use the matching client and server announced for your testing round.

A useful report explains how to reproduce the problem and what changed. Use Discord's public **#bug-reports** channel or the appropriate public client issue tracker. Restricted testing reports belong in **#playtest-bugs**, the forum inside PLAYTEST; include your round and build. Use **#gameplay-help** for help understanding a mechanic. Discuss suspected vulnerabilities privately with the maintainers rather than posting a reproduction publicly.

## Include the essentials

| Detail | Example of useful information |
| --- | --- |
| Build | The supplied build identity and whether an update just occurred |
| System | Operating system, graphics hardware when relevant, and launch mode |
| Location | Map, nearby landmark, and quest or encounter name |
| Steps | The smallest repeatable sequence of actions |
| Result | What happened, the exact message, and what you expected |
| Evidence | A focused screenshot or short clip; reviewed logs if needed |

For movement, show the approach to a crossing or obstacle. For equipment, include body option, item, and action or animation. For a quest, include the exact objective text and whether it was a fresh run, resumed save, or replay. For an Exchange issue, show filters and the transaction stage without exposing another person's private information.

## Share logs carefully

The client diagnostics avoid account credentials, chat, and raw packets, but engine output can contain local paths. Review the entire attachment before sharing it. Remove passwords, tokens, private addresses, personal names in file paths, and unrelated chat or account information. Use a private report when the detail cannot be safely removed.

Do not substitute a whole account database or a credential file for a short report. If a maintainer needs additional information, provide the specific requested excerpt through the appropriate channel.

Before reporting, consult [Troubleshooting](Troubleshooting), [Controls](Controls), and [Updates and recovery](Updates-and-Recovery).

## Source references

- [docs/client-compatibility.md](https://github.com/rabbitlandsgame/rabbitlands-client/blob/b7810dc0937c073a9e3a223dce14f4e3dda91f3f/docs/client-compatibility.md)

---

[Wiki home](Home) · [Project identity](Project-Identity)
