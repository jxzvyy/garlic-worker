# Local PS4 worker test notes

The complete worker source is in this directory. The current diagnostic
changes are source-only until they are built with the PS4 payload SDK.

Build from a machine with the SDK installed:

```sh
PS4_PAYLOAD_SDK=/path/to/ps4-payload-dev-sdk make ps4
```

The resulting `garlic-worker-ps4.elf` can be sent through the same elfldr
launcher used for the previous test. Keep `/data/garlic/log.txt` open over FTP
and submit one PS4 encrypt job at a time.

For the next log, the important sequence is:

1. `Mounted new PFS (handle=1)`
2. `Encrypt: copy_dir_pfs ...`
3. `Encrypt: copy_dir_pfs completed` or the first `PFS ... failed` line
4. entry verification, account-ID patch, unmount, and final-copy lines

Do not submit the same job repeatedly while diagnosing it. Stop the worker
with the kill switch first, clear only the worker's temporary work directory,
then start one test worker.
