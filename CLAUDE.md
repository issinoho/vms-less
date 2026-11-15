# CLAUDE.md

Guidance for working in this repository: a port of less, the pager, to OpenVMS (IA64, x86-64 and Alpha)
that stores only our deltas over the upstream release tarball. Read README.md first; it
describes the workflow and design. This file covers the rules and the pitfalls.

## Ground rules

- **Never edit `staging/`, `cache/` or `out/`.** They are regenerated. Every VMS change is
  either a patch (`patches/NNNN-*.patch`, listed in `patches/series`) or a new file in
  `overlay/`. `tools/prepare.sh` refuses overlay files that would replace upstream files.
- **Change an upstream file with a patch.** Make a pristine copy under `a/` and an edited
  copy under `b/`, run `diff -u a/<path> b/<path>`, and put a `Subject:` line and a short
  explanation above the diff. Guard VMS-only code with `#ifdef __VMS` so the patch could go
  upstream. Patches to the same file stack, so diff against the tree as it stands after the
  earlier patches.
- **Configuration answers** go in `overlay/vms/config/vms-manual.site`, each with a comment
  explaining why. Plain `var=value` lines there override the generated
  `configure-<node>.cache`. Overriding a gnulib result often needs its `gl_cv_*` variable
  too, not just `ac_cv_*` (`mempcpy` needed `gl_cv_onwards_func_mempcpy`).
- **Committed files must not contain real node details.** Use `<ia64-host>`, `<x86-host>`
  and `DISK$USER:[USERNAME.VMS_LESS]`. The real values live only in the git-ignored
  `tools/nodes.conf`.
- Keep `docs/TESTING.md` and the README status table in step with test results.

## Alpha

- `build.sh`/`test.sh`/`kit.sh`/`installcheck.sh` use `vms.sh batch` there (interactive ssh
  output is unreliable; a batch job starts in the login directory, so each job sets default
  to the work directory). `vms.sh` is vms-grep's (it retries a command that never started).
- DCL: compare architecture names with `.EQS.`, never `.EQ.` (integer compare: every name
  equals every other). `build.com` upper-cases `F$GETSYI("ARCH_NAME")` and accepts ALPHA.
- The AXPVMS kit has its own README (`README_AXPVMS.VMS`, copied over README.VMS by
  `make_kit.com`). Patch level 2 (710-vms2, PCSI V7.10-0E2) is the Alpha kit; the x86-64 and
  IA64 kits stay on 1.
- Floating point: `ccflags.txt` already has `/FLOAT=IEEE_FLOAT/IEEE_MODE=DENORM_RESULTS`
  for every architecture (less does no floating-point work).
- Configuration: the Alpha uses the shared IA64-derived `defines.h`, justified by replaying
  configure's 81 test programs on the node (0 differences) and a run-time probe; see the
  Alpha note in `overlay/vms/config/vms-manual.site`. The replay recipe: run the real
  configure on the host against `cache/vmscc-memo/ia64` with a copy of `tools/vmscc` that
  answers only from the memo and saves each program (it must reproduce
  `configure-ia64.cache` exactly and report no misses; use `vms-manual.site` without its
  `<termcap.h>` entry, which the memo predates), upload the programs with `vms.sh putdir`, and
  compile or link each in one batch job with the contents of `ccflags.txt`.
- Terminal: `vms_tty.c` (SYS$QIOW on the terminal channel, IOSB of 8 bytes) and
  `vms_termcap.c` (SYS$GETDVI) have nothing IA64- or x86-specific; the LIB$INITIALIZE
  psect in `vms_crtl_init.c` works on Alpha (the DECC$ features take effect: Unix names and
  argument case). The interactive pager cannot be driven from a batch job, so on Alpha only
  non-interactive behaviour is tested (output is not a terminal, so less copies its input,
  and `-N`, `-p` and `+/pat` have no visible effect then; `-F`, `-V`, LESSOPEN,
  `--lesskey-src` (also its error message) and a 2540-line file compared with DIFFERENCES
  work).
- Alpha-only compiler messages: five `%CC-I-QUESTCOMPARE` (informational, none on IA64/x86-64):
  `line.c` 765/766 and `output.c` (lstrtoul) and `xbuf.c` from less's substitute `ckd_add`/
  `ckd_mul` macros (`signed_expr` of an unsigned type compares with 0), and `line.c` 1840
  (`n <= 0` on a `size_t`). Checked at run time (2026-11-15): `help_ckd_add`/`help_ckd_mul` taken
  from xbuf.c with the same qualifiers gave the right result and overflow flag on the Alpha for
  int, long, unsigned, unsigned long, size_t (all 32 bits, overflow at 2^32 detected) and long long
  (overflow at 2^63), and `signed_expr` is true for int, long and long long and false for the
  unsigned types.
- `time_t` is unsigned 32-bit on VMS. less uses it only through `get_time()` (`time()`),
  stored in `time_type` and compared with a start time plus a positive interval
  (`forwback.c`, `jump.c`, `command.c`, `linenum.c`, `os.c`); nothing subtracts times or
  tests for a negative value, so no change was needed.
- No lesskey or lessecho image is built, so there is no lesskey to test; less parses lesskey
  source files itself.

## Commands

```sh
tools/prepare.sh                        # always first after changing patches/overlay
tools/build.sh <ia64|x86|alpha> [ALL|CLEAN] [KEEP_GOING]
tools/test.sh <node>                    # smoke test (non-interactive)
tools/ttytest.sh <node>                 # interactive test over an ssh pty (needs pexpect, pyte)
tools/vms.sh <node> dcl '<cmd>' ...     # run DCL; also run/batch/put/get
tools/kit.sh <node>                     # PCSI kit -> out/kits/ (producer ISSINOHO)
tools/installcheck.sh <node>            # install kit, verify, smoke-test, remove (changes system; ask first)
tools/vms_configure.sh <node>           # once per upstream release (slow)
```

Run configure (about an hour per node) and full builds with `run_in_background`.
MMS does not track compiler flags: after changing `ccflags.txt` or `CFLAGS` in
`descrip.mms`, run `tools/build.sh <node> CLEAN` first.

## VMS and tooling pitfalls (learned the hard way)

- **Use `tools/vms.sh`, never raw `ssh host cmd`.** Raw ssh output is often lost, and
  sessions sometimes never close. vms.sh logs to a file and waits for a completion marker.
- **Never use `WAIT` in DCL run over ssh**; it hangs (batch jobs are fine).
- **Never edit a bash script that is running.** bash reads scripts incrementally. Replace
  long-running tools atomically (write a copy, then `mv`).
- **Don't use `pkill -f` / `pgrep -f`** with a pattern that also matches your own shell's
  command line. Kill by explicit PID. On VMS, stop only processes this session started
  (they are network/batch processes of the work account); leave interactive sessions alone.
- **DCL details:**
  - `F$SEARCH` with a wildcard needs a stream id when other `F$SEARCH` calls happen in the
    same loop.
  - Batch jobs default to `/LIST` and `/MAP`.
  - DCL command lines are limited to about 4096 bytes (hence the wildcard librarian step).
  - `CALL` arguments are upper-cased unless quoted.
  - `SYS$LOGIN:[.X]` is not valid on these nodes.
- **`sftp put -r` into an existing directory nests a copy**; push.sh uploads file by file.
- **Run `tools/prepare.sh` after every change to `patches/` or `overlay/`.** build.sh and
  kit.sh push whatever is in `staging/`; forgetting this once shipped a stale kit.
- **stdout on VMS is often record-oriented** (terminal, `/OUTPUT` log, mailbox). The CRTL
  turns each `fwrite` item into a record (patch 0004), and a host-side `grep` treats
  output containing a NUL as binary (use `grep -a`).
- **Layout:** less has no gnulib and no library: its sources are at the top of the tree,
  `defines.h` (configure's header) too, and LESS.EXE is linked from them and the VMS files
  (`gen_mms.py` with an empty library list). lessecho is not built. Versions are one number
  (710): the PCSI version is V7.10-0E<level> (hundreds and the rest; PCSI rejects V710.0).
- **Patches:** the family's generic patches target gnulib files, so none apply here; VMS
  changes to less go in `patches/` as for the other ports.
- **Terminal:** no termcap or terminfo library on VMS. `vms/vms_termcap.c` supplies
  tgetent/tgetstr/tgetnum/tgetflag/tgoto/tputs with VT100, VT220+ and xterm entries, from
  TERM (the C RTL sets it from the device type) and the size from SYS$GETDVI
  (docs/DECISIONS.md D1). configure runs `--without-termlib`.
- **Known porting work:** reading keys from `/dev/tty` (VMS: `TT:`), raw mode through
  termios, output to a record-oriented terminal, `!command`, `v` (editor) and LESSOPEN
  through `system()`/`popen()`, and the exit status under DCL (`vms/vms_exit.c`).
- **A runaway less starves the IA64 node** (one CPU): ssh stops answering. Find it with
  `SHOW SYSTEM/PROCESS=FTA*` (state COM), check `F$GETJPI(pid,"IMAGNAME")` is LESS.EXE,
  and `STOP/ID=` it. Run new interactive or record-file cases with a timeout first.
- `>` on the command line is not redirected; use `PIPE`.

## Commits

Commit in logical steps with messages that explain the VMS reason for each change. Don't
push without the user asking. The GitHub remote is `origin`
(github.com/issinoho/vms-less), branch `main`.
