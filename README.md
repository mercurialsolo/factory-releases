# factory

The command-line client for your factory: submit work, follow tasks, answer questions, and give Claude Code the
factory's tools.

You need three things from your factory's admin, sent by password manager:

- the factory's address, like `https://factory-<name>.staffai.dev`
- your key (starts with `sf_`)
- your access token: a client id and a client secret

## Install with a package manager

Mac or Linux ([Homebrew](https://brew.sh)):

```
brew tap mercurialsolo/tap && brew trust mercurialsolo/tap && brew install mercurialsolo/tap/factory
```

Windows ([Scoop](https://scoop.sh)):

```
scoop bucket add mercurialsolo https://github.com/mercurialsolo/scoop-bucket
scoop install mercurialsolo/factory
```

Then skip to "Connect" in the section below. Or download a file yourself:

## Download

Get the file for your machine from the [latest release](https://github.com/mercurialsolo/factory-releases/releases/latest):

| Machine | File |
|---|---|
| Mac, Apple silicon (M1 and later) | `factory-<version>-aarch64-apple-darwin.tar.gz` |
| Mac, Intel | `factory-<version>-x86_64-apple-darwin.tar.gz` |
| Linux, x86_64 | `factory-<version>-x86_64-unknown-linux-musl.tar.gz` |
| Linux, arm64 | `factory-<version>-aarch64-unknown-linux-musl.tar.gz` |
| Windows, x86_64 | `factory-<version>-x86_64-pc-windows-msvc.zip` |
| Windows on Arm | `factory-<version>-aarch64-pc-windows-msvc.zip` |

`SHA256SUMS` in each release lists every file's checksum.

## Install and connect

**Mac or Linux** (in Terminal):

```
mkdir -p ~/.local/bin && tar -xzf factory-*.tar.gz && mv factory-*/factory ~/.local/bin/
xattr -d com.apple.quarantine ~/.local/bin/factory 2>/dev/null   # Mac only
export FACTORY_ACCESS_CLIENT_ID=<client id> FACTORY_ACCESS_CLIENT_SECRET=<client secret>
factory connect https://factory-<name>.staffai.dev      # paste your key, press Enter, then Ctrl-D
factory whoami
```

Add the two `export` lines to `~/.zshrc` (Mac) or `~/.bashrc` (Linux) so new terminals have them. If `factory` is
not found, add `export PATH="$HOME/.local/bin:$PATH"` there too.

**Windows** (in PowerShell):

```
Expand-Archive factory-*.zip $env:TEMP\factory -Force
$dir = "$env:LOCALAPPDATA\Programs\factory"; New-Item -ItemType Directory -Force $dir | Out-Null
Copy-Item $env:TEMP\factory\*\factory.exe $dir; Unblock-File $dir\factory.exe
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";$dir", "User")
setx FACTORY_ACCESS_CLIENT_ID "<client id>"; setx FACTORY_ACCESS_CLIENT_SECRET "<client secret>"
```

Open a new PowerShell window, then:

```
factory connect https://factory-<name>.staffai.dev      # paste your key, press Enter, then Ctrl-Z and Enter
factory whoami
```

If Windows SmartScreen warns about the file: More info, then Run anyway.

## Use it

```
factory submit "Fix the login timeout" --repo <repo> --brief notes.md    # queue a task
factory status --mine                                                   # your tasks
factory task asks                                                       # questions waiting on you
factory task answer <task id> "use the second option"
```

`factory --help` and `factory <command> --help` list everything.

**From Claude Code:** `claude mcp add factory -- factory mcp`, then ask Claude to queue or check factory work.

## Files

Your connection is saved in `~/.factory/client.json` (Windows: `%USERPROFILE%\.factory\client.json`), readable only
by you. `factory disconnect` removes it.

See LICENSE for the terms of use.
