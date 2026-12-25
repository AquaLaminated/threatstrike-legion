# ThreatStrike Legion

**Pentest tools that don't live in a terminal.**

![Overview screen for one engagement in ThreatStrike Legion](./gallery/01-overview.png)

Legion is a desktop app for macOS and Linux that puts 86 security tools behind
a normal interface. You fill in a form, check the command it built, and hit
run. Underneath, it's the real `nmap`, `ffuf`, `sqlmap` or Metasploit doing the
work.

You can also give the built-in AI agent a goal in plain English and let it run
the tools. By default, the main agent asks before each shell command it runs.

[Download](https://github.com/AquaLaminated/threatstrike-legion/releases/latest) ·
[Try the demo in your browser](https://www.threatstrike.ai/demo/) ·
[Screenshots](./gallery/README.md) ·
[Docs](https://www.threatstrike.ai/docs.html) ·
[Pricing](https://www.threatstrike.ai/pricing.html)

## What you get

- **86 tools in one window.** 69 offensive and 17 defensive, in 15 categories.
  The [full list is here](./TOOLS.md).
- **Forms instead of flags.** Common options are fields, with dropdowns for
  wordlists and network interfaces. Anything else goes in an "Extra flags" box.
- **An AI agent, if you want one.** Every tool works without it.
- **Everything in one place.** Hosts, services, credentials, findings and
  screenshots are saved per engagement, so you can close the app and pick up
  where you left off.
- **Red and blue modes.** One switch swaps the app from attack tools to
  forensics, threat hunting and malware analysis, with its own AI analyst.
- **Reports.** The AI drafts the summary and the fixes. You preview the report,
  then save it as HTML or PDF.
- **A reference library.** GTFOBins, LOLBAS, WADComs, payloads, Google dorks,
  a reverse shell generator and CVE search.

## Install

Grab the right file from the
[latest release](https://github.com/AquaLaminated/threatstrike-legion/releases/latest):

| System | File |
| --- | --- |
| Mac, Apple Silicon | `aarch64.dmg` |
| Mac, Intel | `x64.dmg` |
| Debian, Ubuntu, Kali | `amd64.deb` |
| Fedora and other RPM systems | `x86_64.rpm` |
| Other Linux | `amd64.AppImage` |

You need macOS 12 or later, Debian 13, Ubuntu 22.04 or later, or Kali. Linux
builds are 64-bit Intel/AMD only. There's no Windows version yet.

**On a Mac:** the app isn't signed with an Apple certificate, so macOS blocks it
the first time. Open **System Settings > Privacy & Security** and click
**Open Anyway**.

**Installing the tools:** Legion doesn't bundle the 86 tools. The Tool Status
page checks what you already have and can install the rest, one at a time or
all at once. Some tools are Linux only; they're marked in
[TOOLS.md](./TOOLS.md).

**Updating:** the AppImage can update itself from inside the app. On a Mac, or
if you installed the `.deb` or `.rpm`, download the new version from the
releases page.

## Pricing

The trial is free for 3 days. No card and no account. Trial reports have a
watermark.

| Plan | Price | Devices | For |
| --- | --- | --- | --- |
| Personal | $99.99/year | 3 | Labs, CTFs and learning. No paid work. |
| Consultant | $499.99/year | 3 | Paid client work and bug bounties |
| Team | $1,999.99/year | 10 | Teams, MSPs and internal security work |

Pay by card, Apple Pay, Google Pay or crypto on the
[pricing page](https://www.threatstrike.ai/pricing.html). Your key is emailed
when the payment goes through. The [EULA](./EULA.md) has the exact terms for
each plan.

---

## How it works

This part is for people who want to know what they're running. It describes
v0.6.1.

### The app

Legion is built with Tauri 2: a Rust backend and a React and TypeScript
interface. The forms run the tools already installed on your machine. The
command appears on the form before you run it, and the output streams back as
the tool works.

Metasploit gets its own workspace, with a module browser, hosts, sessions and
a console.

### The AI agent

The agent runs through the Claude Code CLI, so it needs `claude` and `python3`
installed. Legion starts it with its own local MCP server, which gives it a
shell and tools for logging what it finds. A second MCP server, Playwright,
gives it a headless browser (this one needs `npx`). You can add your own MCP
servers in Settings.

Chat, output explanations and report drafts work with any of these:

| Engine | Runs the agent | Chat and reports |
| --- | --- | --- |
| Claude, through the Claude Code CLI | Yes | Yes |
| Claude API key | Yes, with the CLI installed | Yes |
| OpenAI API key | No | Yes |
| Gemini API key | No | Yes |
| Local model (Ollama, LM Studio, vLLM, llama.cpp) | No | Yes |

With one of the last three selected, the agent still runs through Claude. If
your data can't leave your machine, pick a local model and don't use the agent.

### What stops the agent doing something stupid

Shell commands from the main agent go through these checks, in this order:

1. **Dangerous patterns.** Piping a download into a shell, opening a reverse
   shell, or writing to SSH keys, cron or shell startup files is always
   blocked. Commands like `mkfs` or `rm -rf /` are blocked unless you turn on
   the override.
2. **Scope.** If the engagement has a scope, Legion looks up the hosts in the
   command and blocks public addresses outside it. If it can't look up a host
   in a network command, it blocks that too.
3. **Your approval.** The command waits for you to allow or deny it. If the
   app is closed, the answer is no. Shells and interpreters such as `bash` and
   `python3` can't be set to "always allow".

Know the limits:

- **Auto-run turns off step 3.** It also lets the agent use Claude's own tools
  without asking.
- **Private addresses aren't checked against scope.** This keeps labs and VPN
  targets working. On an internal test, keep approvals on.
- **Helper agents don't ask for approval.** The agent can start up to 6 helpers
  for side jobs. Their commands skip step 3, but steps 1 and 2 still apply.
- **Only shell commands ask for approval.** Browser actions, validators and MCP
  servers you add don't.
- **This isn't a sandbox.** The agent has a real shell, and the first two
  checks match patterns. They catch mistakes; they won't stop someone who is
  trying to get around them.

### Checking findings

The agent can send a suspected bug to one of 28 validators, which are ordinary
code, not AI. They cover SQL injection, XSS, SSRF, XXE, IDOR, JWT flaws and
more. Many of them compare the attack with a harmless request, so a page that
responds the same way to everything doesn't count as a hit.

Each check ends in one of four results:

| Result | Meaning |
| --- | --- |
| `CONFIRMED` | Proven by the test |
| `NEEDS_REVIEW` | Real evidence, but it couldn't be reproduced automatically |
| `INCONCLUSIVE` | Couldn't be tested, for example because a firewall was in the way |
| `REFUTED` | Tested and not vulnerable |

Refuted bugs don't show up as findings. For the rest, Legion saves a
confidence score and the CWE and MITRE ATT&CK IDs. Confirmed and needs-review
results also keep the request and response when the validator captured them.

Findings that skip validation stay marked unconfirmed. Read them before you put
them in a report.

### Where your data lives

| What | Where |
| --- | --- |
| Engagements, results and job history | SQLite, `~/.strikedeck/history.db` |
| Screenshots and proof files | `~/.strikedeck/screenshots`, `~/.strikedeck/proofs` |
| Vault passwords and AI API keys, macOS | Keychain |
| Vault passwords and AI API keys, Linux | Files only your user can read in `~/.strikedeck/keystore`, plus Secret Service when available |
| License | `~/.strikedeck/license.json`, readable only by your user |
| Downloaded wordlists | `~/.threatstrike/wordlists` |

The Linux keystore files aren't encrypted by Legion, so use full-disk
encryption. Passwords the agent finds on Linux go only to Secret Service. If
that isn't available, the password is dropped and only the username is kept.

Reports list usernames and leave out vault passwords. Raw output and
screenshots can still show secrets, so check a report before you send it.

### What goes over the network

There's no telemetry. Besides the tools you run and install, Legion connects to:

- **The license server.** It gets your license key and a hashed machine ID, and
  never your engagement data. Offline, a paid license keeps working for 14 days
  after its last check, and a trial for 2.
- **GitHub**, to check for updates.
- **CISA and NVD**, for CVE search and exploit suggestions.
- **Your AI provider**, if you use a cloud one. It gets your prompts plus
  engagement data such as hostnames, IPs and command output. Vault passwords
  aren't sent on purpose, but one that shows up in command output will be.

### Under the hood, briefly

| Part | Detail |
| --- | --- |
| License | Ed25519-signed and tied to one machine |
| Updates | Bundles are checked against a minisign signature, and you confirm before installing |
| PDF reports | Rendered by WeasyPrint, which you install from Setup in the app |
| Proxy | Agent commands can use an HTTP or SOCKS proxy |

---

## Help and bug reports

- **Bugs and ideas:** [open an issue](https://github.com/AquaLaminated/threatstrike-legion/issues/new/choose).
- **Security problems:** please report them privately. See [SECURITY.md](./SECURITY.md).
- **Anything else:** [security@threatstrike.ai](mailto:security@threatstrike.ai)

## Source code

Legion is closed source. This repository holds the downloads, docs and issue
tracker. See [LICENSE](./LICENSE) and [EULA.md](./EULA.md).

## Only test what you're allowed to test

You're responsible for using Legion legally. Only use it on systems you own or
have written permission to test. Breaking into anything else is a crime in most
places.

---

© 2026 ThreatStrike LLC. All rights reserved.
