# sudo-askpass

Tiny helper for no-TTY shells to run sudo on-demand.

Pops a GUI password dialog on the desktop instead of a terminal prompt. When
an agentic tool needs sudo, run the command through this and the user just
authenticates in the dialog.

## Usage

```sh
SUDO_ASKPASS="$HOME/.local/bin/sudo-askpass" sudo -A <command>
# or, with the wrapper installed:
sudo-gui <command>
```

A password dialog appears (yad). The password goes straight from the dialog
to sudo — the agentic tool never sees it.

The dialog is not blind. It shows:

- the actual command sudo is about to run, recovered by walking the parent
  process chain (`askpass <- sudo <- shell/agent`) in `/proc` — long commands
  are word-wrapped in the dialog instead of truncated
- the user the password authenticates for (parsed from `SUDO_PROMPT`, which
  sudo sets)

Cancelling or ESC rejects the sudo call (non-zero exit → sudo aborts).

### Timeout and no-retry

The dialog auto-closes after 180 s (`SUDO_ASKPASS_TIMEOUT` overrides). On a
timeout or cancellation, a short-lived decline marker keyed to that sudo
process is written under `$XDG_RUNTIME_DIR`; if sudo retries (it tries askpass
up to 3 times per call), the retries fail fast and silently instead of popping
further dialogs. The agent sees the reason on stderr:

    sudo-askpass: password dialog timed out after 180s — declining this sudo call, NO further prompts

### Audit trail

Every prompt and outcome is appended to
`$XDG_STATE_HOME/sudo-askpass.log` (default `~/.local/state/`), one line:

    <ISO timestamp> | <target user> | granted|prompt timed out|prompt rejected|declined|failed | <command>

The password itself is never logged.

## Install

```sh
mkdir -p ~/.local/bin
cp sudo-askpass sudo-gui ~/.local/bin/
chmod +x ~/.local/bin/sudo-askpass ~/.local/bin/sudo-gui
```

Requires a graphical session and `yad`.

## Files

- `sudo-askpass` — askpass program for `sudo -A`; shows the command being
  authenticated and prints the dialog password to stdout
- `sudo-gui` — wrapper: `sudo-gui <cmd>` runs `SUDO_ASKPASS=... sudo -A <cmd>`

## Development/testing flags

- `sudo-askpass --clean "sudo -A touch /run/x"` — print the unwrapped command
- `sudo-askpass --print-cmd` — print the resolved command by walking the
  process tree, no dialog

## How the password flows (and why the caller never sees it)

`sudo -A` does not read the password from a terminal. It runs the askpass
program named by `SUDO_ASKPASS` and reads the password from that program's
stdout over a private pipe:

    GUI dialog (yad/zenity/kdialog) -> askpass stdout -> pipe -> sudo only

Consequences, verified at runtime:

- The command run as root inherits only the caller's stdin/stdout/stderr.
  The askpass pipe is consumed by sudo itself and is never passed to the
  child process — the child's fd table contains only fds 0/1/2.
- The password is not in the child's environment. sudo sets only
  `SUDO_USER`, `SUDO_UID`, `SUDO_GID`, `SUDO_COMMAND` and `SUDO_HOME`.
- The password is never written to disk or logged. The audit log records
  command lines and outcomes only, never the password.
- The scripts are installed mode `0711` (`rwx--x--x`): executable by all,
  readable only by the owner — and they contain no secret anyway, since the
  password exists only transiently inside the pipe.

The pipe between the dialog and sudo is the only channel; the calling shell
and anything it runs have no access to the password.
