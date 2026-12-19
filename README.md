# garlic-worker

PS4 and PS5 save processing worker for [garlicsaves.com](https://garlicsaves.com). Handles decrypt, encrypt, resign, and re-region operations on jailbroken consoles.

## Credits

- [@c0w-ar](https://github.com/c0w-ar) for reverse engineering the PS5 save process
- [@hzhreal](https://github.com/hzhreal) for making HTOS
- [@Team-Alua](https://github.com/Team-Alua) for cecie.nim

## Local development checkpoint

This workspace contains the full source tree and is the working copy for the
PS4 PFS diagnostics. No GitHub account, pull request, or GitHub Actions job is
required to inspect or package the changes.

The diagnostic worker records the exact source/destination and `errno` for
file-copy failures, verifies the mount point before each mount, reports the
unmount return code, and logs the stage that fails after `MountSaveData`.
HTTP 429 responses also record their rate-limit headers and wait for the
server-provided `Retry-After` value.

The supplied log reaches `MountSaveData returned 0x1` and then exits the job
with `result=-1`; it does not identify the next failing stage because that ELF
did not have these diagnostics. The next test ELF should therefore be judged
by the first new local-log line after `Mounted new PFS (handle=1)`.

