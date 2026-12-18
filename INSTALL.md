# Install the factory client

For a person, or the coding agent or assistant they point here. Follow the steps in order and check each one before
going to the next. Stop after 3 failed attempts on a step and report what failed.

You need one thing: your factory console's address, like `https://factory-<name>.staffai.dev`. Your factory's admin
gives it to you. You never need a key or a token, and you never copy one.

A person can hand this whole page to their coding agent: "Install the factory client from
https://raw.githubusercontent.com/mercurialsolo/factory-releases/main/INSTALL.md and sign me in to
https://factory-<name>.staffai.dev". The agent runs every step. Steps marked **[person]** need the person: a sign-in
in the browser, or a code to paste. An agent stops there, says what to do, and waits.

## 1. Install

Mac or Linux, with [Homebrew](https://brew.sh):

```sh
brew tap mercurialsolo/tap && brew trust mercurialsolo/tap && brew install mercurialsolo/tap/factory
```

Windows (PowerShell), with [Scoop](https://scoop.sh):

```powershell
scoop bucket add mercurialsolo https://github.com/mercurialsolo/scoop-bucket
scoop install mercurialsolo/factory
```

Without Homebrew or Scoop, this installs the latest release after checking its checksum. Mac or Linux:

```sh
curl -fsSL https://github.com/mercurialsolo/factory-releases/releases/latest/download/install.sh | sh
```

Windows (PowerShell):

```powershell
irm https://github.com/mercurialsolo/factory-releases/releases/latest/download/install.ps1 | iex
```

Check: `factory --version` prints a version.

## 2. Sign in

```sh
factory login https://factory-<name>.staffai.dev
```

The browser opens the console. **[person]** Sign in with Google and press **Sign in the CLI**. The sign-in comes back
to the CLI by itself, and the terminal says `signed in as <email>`.

On a machine with no browser (an ssh session, a remote agent), the person runs this in their own terminal, because it
asks them to paste back the line the page shows:

```sh
factory login --no-browser https://factory-<name>.staffai.dev
```

Check: `factory whoami` names the person.

## 3. Give the coding agent the factory

```sh
factory skill --install
```

This installs the factory skill for Claude Code and Codex on this machine, so the agent knows every command. Then add
the factory's tools:

```sh
claude mcp add factory -- factory mcp     # Claude Code
codex mcp add factory -- factory mcp      # Codex
```

An assistant or agent on another machine installs and signs in there the same way, as the person (step 2 with
`--no-browser`).

Check: `factory task asks` and `factory status --mine` both run. Asked "what is waiting on me in the factory?", the
agent answers from `factory task asks`.

## 4. Add your own model account [person]

Your tasks run on your own account. Its sign-in token stays on the factory server, never on this machine. The person
runs these in their own terminal: they ask for a sign-in code, and a code never goes through an agent.

Claude:

```sh
factory account add <you>-claude --login
```

Open the link it prints, sign in with your Claude account, and paste the code the page shows.

Codex:

```sh
factory account add <you>-codex --runtime codex
```

It signs in through the Codex CLI on this machine, or without it shows a one-time code to enter in the browser.

Check: `factory account list` shows the account with you as its owner.

## Done

```sh
factory submit "Fix the login timeout" --repo <repo> --brief notes.md    # queue a task
factory status --mine                                                   # your tasks
factory task asks                                                       # questions waiting on you
factory task answer <task id> "use the second option"
```

`factory --help` and `factory <command> --help` list everything. The connection is saved in `~/.factory/client.json`
(Windows: `%USERPROFILE%\.factory\client.json`), readable only by you; `factory disconnect` removes it.

## Rules for an agent

- Never print, log, paste or write a key, token or sign-in code. The person types sign-in codes, never the agent.
- Never edit `~/.factory/client.json` by hand.
- Run `factory <command> --help` before guessing a flag.
