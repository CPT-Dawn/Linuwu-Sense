# Linuwu-Sense

An out-of-tree Linux kernel module for Acer Predator and Nitro laptops, in one file: `src/linuwu_sense.c`. README.md has the install and the sysfs files it adds. This is a fork of 0x7375646F/Linuwu-Sense.

- Upstream's work is merged in, so a change here stays local to what it fixes: no reformatting and no moved code, or the next merge conflicts.
- The gate only builds. `install.sh`, `setup.sh`, `uninstall.sh`, `make install` and `modprobe` change the running kernel and need sudo: give the owner the command, and say what it does.
- A wrong WMI call or EC offset writes to real hardware. Take each one from the model's own ACPI tables or from a doc that names its source, as `docs/PHN14-51.md` does, and put it behind that model's quirk.
- No test runs the driver. A change that only the laptop can show is reported as unshown, with the command that shows it.

<!-- gantry:begin: gantry init writes this section; edit outside it -->
## Gantry

- Agent-first: agents write, review, land and maintain the code here. The owner decides what the product does and does not read the code, so what no check proves, nobody has checked. A rule that matters is a check whose failure says the fix, and prose holds only what a check can't.
- The next agent starts cold and copies the code it finds. Keep one way to do each thing: a change moves every caller, deletes the path it replaces, and corrects the docs and comments that describe it. Keep an old path only for released builds, saved data or outside users that need it, and say which.
- Tests: take the expected value from the spec, never from what the code returns, and see each new test fail without its change. Loosening, skipping or deleting a check to get to green needs a reason from the spec, in the commit.
- Gate: `make KVER="$(uname -r)" && python3 -m py_compile Linuwu-Sense.py profile-notifier.py`
- Verify: `make KVER="$(uname -r)" && python3 -m py_compile Linuwu-Sense.py profile-notifier.py`
- Work is done when the gate passes. The verify is the full run: once, after review, before the push.
- Hooks: Gantry's hooks watch every tool call. A command they refuse says why: do what it says, never work around it.
- Lab: this repo declares no stacks or devices, so it takes no devlab lease.
<!-- gantry:end -->
