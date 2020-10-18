Check if the issue is already filed at Issues · Loathing-Associates-Scripting-Society/autoscend · GitHub. If not, file a bug! Be sure to include useful relevant information like
* What sort of ascension you’re doing (softcore or hardcore, challenge path)
* (if iotms or skills are relevant to the bug) A link to your cc_snapshot
* (if in a challenge path like DG) a list of your currently known skills (the output of `skills`)
* (if a quest issue) the output of prefref GCLI command
* A full copy of your session log for that day

If the issue keeps showing up across ascensions, you can help make debugging easy by inputting into CLI the following commands (and hitting enter):
`set logPreferenceChange=true`
`set auto_logLevel = debug`
This will fill future logs with very fine-grained information about when KoLmafia recognizes quests as completed and so on. This is especially relevant for weird quest tracking issues.

The session log would be a dated text file found in
`mafia/sessions/username_YYYYMMDD.txt`
so for example on may (the 5th month) 9th 2020 it would be
`mafia/sessions/username_20200509.txt`
