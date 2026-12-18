# Terminal

A QOS desktop app: a small terminal with a small language, qsh: pipelines over the URL namespace.

It is an ordinary QOS SDK project (see QOS `docs/2026-12-18-REAL-APPS.md`):
it builds with the installed SDK alone (0.9.2) and imports only the public
`qos/desktop`, `qos/ui` and `qos/qsh` modules.

Permissions (`qos.toml`): `"/" = "read"`, `"/home"` and `"/tmp"` `= "write"`, `"/sys/log"` and `"/sys/process"` `= "read"`. A job outside them is refused with a
message saying what to add.

```sh
qos build                                       # build/terminal.qa
qos disk create data/test.disk                  # once
qos disk add data/test.disk build/terminal.qa       # installs /apps/terminal.qa
qos run data/test.disk
```

Try `ls / | count`, `echo hi | write /home/a.txt ; cat /home/a.txt`, `logs h | head 3`, `help`.

`ps` lists the live actors and the programs this app started (the Processes job, SDK 0.9.2). Not here yet: live preferences (the onboard Terminal's `/apps/terminal/<session>/preferences` endpoint); its limits are fixed in the source.
