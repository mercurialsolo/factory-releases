# factory

The command-line client for your factory: submit work, follow tasks, answer questions, and give Claude Code the
factory's tools.

You need one thing from your factory's admin: the address of its console, like `https://factory-<name>.staffai.dev`.

Pointing a coding agent or assistant at the install? Give it https://factory-docs.kubric-blog.workers.dev: the same steps, each with a check (as text: `/install.md`).

## Install

Mac or Linux ([Homebrew](https://brew.sh)):

```
brew tap mercurialsolo/tap && brew trust mercurialsolo/tap && brew install mercurialsolo/tap/factory
```

Windows ([Scoop](https://scoop.sh)):

```
scoop bucket add mercurialsolo https://github.com/mercurialsolo/scoop-bucket
scoop install mercurialsolo/factory
```

Without Homebrew or Scoop, one line installs the latest release after checking its checksum. Mac or Linux:

```
curl -fsSL https://github.com/mercurialsolo/factory-releases/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```
irm https://github.com/mercurialsolo/factory-releases/releases/latest/download/install.ps1 | iex
```

## Sign in

```
factory login https://factory-<name>.staffai.dev
```

Your browser opens the factory's console. Sign in with your Google account; the terminal then says
`signed in as <you>`. Nothing to copy or paste. On a machine with no browser (an ssh session, a remote agent), run
`factory login --no-browser <address>`, open the link it prints on any device, and paste back the line the page shows.

Then add your own Claude account, so your tasks run on it (the sign-in token stays on the factory server):

```
factory account add <you>-claude --login
```

Give Claude Code and Codex the factory:

```
factory skill --install
claude mcp add factory -- factory mcp
```

## Download a file yourself

Get the file for your machine from the [latest release](https://github.com/mercurialsolo/factory-releases/releases/latest):

| Machine | File |
|---|---|
| Mac, Apple silicon (M1 and later) | `factory-<version>-aarch64-apple-darwin.tar.gz` |
| Mac, Intel | `factory-<version>-x86_64-apple-darwin.tar.gz` |
| Linux, x86_64 | `factory-<version>-x86_64-unknown-linux-musl.tar.gz` |
| Linux, arm64 | `factory-<version>-aarch64-unknown-linux-musl.tar.gz` |
| Windows, x86_64 | `factory-<version>-x86_64-pc-windows-msvc.zip` |
| Windows on Arm | `factory-<version>-aarch64-pc-windows-msvc.zip` |

`SHA256SUMS` in each release lists every file's checksum. Put `factory` (Windows: `factory.exe`) on your PATH; on a
Mac run `xattr -d com.apple.quarantine <path to factory>` once. If Windows SmartScreen warns about the file: More
info, then Run anyway.

## Use it

```
factory submit "Fix the login timeout" --repo <repo> --brief notes.md    # queue a task
factory status --mine                                                   # your tasks
factory task asks                                                       # questions waiting on you
factory task answer <task id> "use the second option"
```

`factory --help` and `factory <command> --help` list everything.

From Claude Code, ask Claude to queue or check factory work.

## Files

Your connection is saved in `~/.factory/client.json` (Windows: `%USERPROFILE%\.factory\client.json`), readable only
by you. `factory disconnect` removes it. You can also see and answer your tasks in the console.

See LICENSE for the terms of use.
