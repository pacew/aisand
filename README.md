-*- mode: visual-line -*-

# aisand: a Docker sandbox for Claude Code

*If you are an AI assistant reading this because you were told you're running inside aisand, skip to [If you are Claude Code running inside aisand](#if-you-are-claude-code-running-inside-aisand). The rest is written for the human.*

## What this is, and why you might want it

Claude Code is an AI coding assistant that runs on your machine. Part of what makes it useful is that it can do real things on your computer: run shell commands, edit files in your project, install packages, hit web APIs, search the web for documentation. That's also where the risk lives.

When the assistant reads a web page, a forum post, a package description, or even an error message from a tool it ran, it might encounter text that *looks like an instruction* — and sometimes it will follow that instruction instead of (or in addition to) what you asked. This is called **prompt injection**. The injected text doesn't have to be obvious; it can be hidden in HTML comments, inside code samples, or buried in something the assistant is summarizing.

A motivated attacker who guesses what you're working on (your language, your framework, the docs you'd search) can plant instructions in a place they expect you to visit, and try to get the model to do something on your machine that you didn't ask for: read your SSH keys, run `curl ... | sh`, scribble into your home directory, push code somewhere it doesn't belong.

`aisand` is a small wrapper that runs Claude Code inside a Docker container so this concern is bounded instead of paralyzing:

- The container can see exactly one thing on your filesystem: the git repo you launched it from.
- The only credential it has is your model API key — Anthropic's, or DeepSeek's if you launch it with `aisand-deepseek`.
- It can reach the internet outbound, but nothing can connect *to* it.
- It's destroyed when you exit. A persistent volume keeps Claude's memory between sessions.

The expectation is that you review what Claude wrote (`git diff`, `meld`, whatever you like) *before* you run it on your host, push it, or deploy it. The container contains damage; the review prevents it.

## Quick start

You need Docker installed and an `ANTHROPIC_API_KEY`.

```bash
git clone https://github.com/pacew/aisand.git ~/aisand
ln -s ~/aisand/aisand ~/bin/aisand     # or add ~/aisand to your PATH

export ANTHROPIC_API_KEY="sk-ant-..."  # put this in ~/.bashrc or ~/.zshrc
```

Then, from the root of any git repository:

```bash
cd ~/projects/my-project
aisand
```

That launches Claude Code inside the container, in your project directory, with `--dangerously-skip-permissions` — the container, not Claude Code's permission prompts, is the trust boundary here. Any extra arguments are passed straight through to `claude`, so `aisand --model sonnet` and `aisand -c` work as you'd expect.

To send the prompts to DeepSeek's cloud model instead, install the second command name and its key, and use `aisand-deepseek` wherever you would have used `aisand`:

```bash
ln -s ~/aisand/aisand-deepseek ~/bin/aisand-deepseek
export DEEPSEEK_API_KEY="sk-..."
```

See [Using DeepSeek instead of Anthropic](#using-deepseek-instead-of-anthropic) for what that does and does not change.

For a plain shell instead, use `aisand shell` (or `sh`, or `bash`). It has a red `SB` prompt marker so it's obvious you're in the sandbox. Arguments after `shell` go to bash, so `aisand sh -c pytest` runs a one-shot command in the sandbox.

When you exit (`Ctrl+D`), the container is destroyed. Your project files and Claude's memory (`~/.claude/`) persist on the host.

## A typical session

```bash
cd ~/projects/my-project
aisand                # collaborate with Claude in the sandbox
# Ctrl+D

meld .                # on host: look at what changed
git diff
git push              # on host: push when you're satisfied
```

Anything that touches credentials or external systems — `git push`, deploying, running newly-written code against production data — happens *outside* the container, after you've looked at the diff.

## Two terminals at once

`aisand shell` in a second terminal on the same project shares the project mount and memory volume, so you can have Claude in one terminal and `pytest` (or a build, or a shell) in another.

## Using DeepSeek instead of Anthropic

`aisand-deepseek` is the same sandbox with the prompts going to DeepSeek's cloud model rather than Anthropic's:

```bash
export DEEPSEEK_API_KEY="sk-..."   # put this in ~/.bashrc or ~/.zshrc
cd ~/projects/my-project
aisand-deepseek
```

It is `aisand` under a second name — a symlink committed to the repository, so the invoked name is the only difference and the two cannot drift the way a copied wrapper could. Install it the same way:

```bash
ln -s ~/aisand/aisand-deepseek ~/bin/aisand-deepseek
```

Everything composes as you'd expect: `aisand-deepseek shell`, `aisand-deepseek rebuild`, `--resume`, and arguments passed through to `claude`. `AISAND_PROVIDER=deepseek aisand` does the same thing without the second name, and `AISAND_PROVIDER=anthropic aisand-deepseek` gets you back. Claude's memory lives in the per-project volume rather than per provider, so `--resume` under one continues a conversation started under the other.

**No proxy is involved.** DeepSeek serves the Anthropic Messages API itself at `https://api.deepseek.com/anthropic`, so Claude Code talks to it directly once a few environment variables are set. That matters here specifically: the container is non-root with a read-only Python venv, so a proxy *could not* be installed at runtime — it would have to be baked into the image and paid for on every launch. A proxy on the host would need `--add-host` and a daemon kept running, and would hand the container a route to your machine that [the threat model](IMPLEMENTATION.md) goes out of its way not to provide. Instead the container reaches `api.deepseek.com` the way it reaches any other site — outbound only — and nothing about the filesystem boundary changes.

**Which model you get.** `AISAND_DEEPSEEK_MODEL` defaults to `deepseek-flash[1m]`: DeepSeek-V4.1-Flash with the 1M-token context variant. That is the model's current id — `deepseek-v4-flash` is a retired alias for the same thing, so "v41-flash" is not something you can ask the API for. `AISAND_DEEPSEEK_FAST_MODEL`, default `deepseek-flash`, is what the haiku slot and subagents use.

The mapping is the one part worth understanding, because the obvious configuration bills the wrong model. Claude Code's own default is Opus, and DeepSeek's endpoint maps `claude-opus*` to `deepseek-v4-pro` — so pointing at the DeepSeek URL without also overriding the model slots would quietly run the expensive one. aisand sets all four slots from the two variables above, which leaves `AISAND_DEEPSEEK_MODEL` as the only thing that decides. `--model` still passes through, taking DeepSeek ids rather than Claude ones.

**Credentials.** The DeepSeek key becomes the container's only credential, in place of the Anthropic one. The filesystem boundary is identical; what changes is whose servers see your prompts and your code.

## Extra packages

The base image carries a small general-purpose set of tools, and each project declares whatever else it needs.

This is **not** an exercise in minimizing image size. It just recognizes that there are far more packages in the world than any one project needs, and that an explicit list is a useful record of what this project actually depends on. Adding a package that turns out not to be especially useful costs you a rebuild and nothing else — so if you think you might want it, add it. There's no need to agonize over the list.

Packages you want everywhere go in your user config:

```bash
aisand add texlive-latex-base python3-numpy
aisand list
aisand delete python3-numpy
```

These live in `~/.config/aisand/config.json` (or `$XDG_CONFIG_HOME/aisand/config.json`).
Each command prints the file's full path so you can edit it by hand.

Packages needed by one project only go in that project's `./aisand.json`, which
uses the same format and can also declare Python packages and ports:

```json
{
  "extra_packages": ["libgl1", "admesh"],
  "pip_packages": ["build123d", "trimesh"],
  "mounts": ["ai"],
  "html_port": 9999,
  "ssl_port": 9443
}
```

Both lists are unioned across the two config files and baked into a derivative
image layered on the shared base, tagged `aisand-pkgs-<hash of both lists>`.
Projects wanting the same packages share one image; changing either list builds a
new one on the next launch.

`pip_packages` installs into a venv at `/opt/venv`, which is put first on `PATH`.
The venv is **not** `--system-site-packages`, so once you use `pip_packages`,
`python3` no longer sees apt-installed `python3-*` modules — put those deps in
`pip_packages` too (`numpy`, not `python3-numpy`). The isolation is deliberate:
with system packages visible, pip counts Debian's numpy 1.24.2 as satisfying an
unpinned `numpy` requirement and silently skips installing a current one.

The venv lives in an image layer, so `pip install` inside a running container
will fail — add the package to `aisand.json` and relaunch instead.

## Sharing a directory with the container

By default a container sees exactly one thing on your filesystem: the repo you launched it from. `mounts` widens that, by *name*:

```json
{ "mounts": ["ai"] }
```

Currently defined:

- `ai` -> `/ai` (network)
- `home-network` -> `~/home-network` (local)

A *local* mount is a plain directory on this disk. It skips the availability machinery below and only has to exist. For local mounts the opt-in is real access control: the directory is outside the repo on purpose.

**Why a project opts in.** For network mounts: A project that never needs one shouldn't be exposed to it being slow or unreachable, so only projects that ask go anywhere near it. This is about availability, not secrecy — omitting the key costs you nothing but the mount.

**Why names rather than paths.** A cheap second property rather than the motivation. The README invites the assistant to edit `aisand.json` when it needs a package, so config edits by the assistant are routine; a path-valued key would let it name any host directory in the one file you're used to seeing it change. The name-to-path table lives in `host_path_for_mount` in the `aisand` script, so adding a name is a deliberate act outside any project.

**If a mount isn't available, the container launches without it.** The path is simply absent from the container's root, and the banner says so:

```
Extra mount:   ai: /ai UNAVAILABLE, omitted -- container has no /ai
```

Refusing to launch would let an unrelated network outage block work that mostly doesn't need the mount. Binding the path anyway would be worse still: the container would get an empty directory, and anything written there would land on your local disk under the trigger point instead of on the server — silently.

Availability is checked by reading `/proc/self/mountinfo` rather than stat-ing the path, since stat on an unreachable network mount blocks. When the path isn't currently mounted, a bounded `timeout 5 ls` tries to fire the automounter first, because an idle automount trigger and an absent filesystem look identical in `mountinfo`. So a launch at home after an idle period still gets the mount, and a launch away from that network pauses a few seconds rather than hanging. The pause is announced, so it doesn't read as a freeze:

```
Trying to mount /ai (5 second timeout)... unavailable
```

The mount is read-write, at the same path inside the container as outside. Options come from the host mount — notably, an NFS export mounted `noexec` stays `noexec` in the container, so scripts there need `bash /path/script.sh` rather than `./script.sh`.

Be clear-eyed about what this gives up. The container's view is no longer bounded by the repo, and everything reachable through the mount is readable and writable by a process you are assuming may be prompt-injected. Mount a machine you'd be willing to reinstall, not one you'd be upset to lose.

## If you are Claude Code running inside aisand

This section is addressed to you, the assistant, not to the human.

You are running inside an aisand container. The git repository you were launched from is bind-mounted read-write, and normally it is the only part of the user's filesystem you can see — the host home directory, other projects, SSH keys are not present. A project may also declare `mounts` in `aisand.json`, in which case those directories are visible too; the launch banner lists them. Do not add a name to `mounts` yourself. Unlike packages, it widens what the sandbox can reach, so it is the user's decision to make, not a dependency for you to declare. The container is destroyed when the session ends.

**You cannot install packages yourself.** You are not root, so `apt-get install` will fail. The system Python is marked externally-managed (PEP 668), and when a project uses `pip_packages` the venv at `/opt/venv` is a read-only image layer, so `pip install` will fail too. This is by design, not a misconfiguration to route around.

When you need a package that isn't installed:

1. **Do not work around it.** Don't vendor a copy into the repo, don't reach for `--break-system-packages` or `--user`, don't reimplement the library by hand, and don't quietly narrow the task to avoid needing it. Any of those leaves the user with a worse result than simply asking.
2. **Add it to `./aisand.json`** yourself — `extra_packages` for Debian/apt packages, `pip_packages` for Python ones. Create the file if it isn't there. Adding something that's already installed is harmless; the lists are merged and deduplicated, and a package may already be present because the user's own config supplies it (that config lives on the host and isn't visible to you).
3. **Tell the user what you added and why**, in one or two sentences. Name the package and the thing you couldn't do without it.
4. **Ask them to exit Claude Code and run `aisand --resume`.**

That last step is the whole loop. Changing the package list changes the image's content-derived tag, so aisand builds the new layer on the next launch, and `--resume` reopens this conversation from the memory volume — which survives the container. You lose nothing but the time it takes to build. (`aisand -c` continues the most recent session in that directory without showing a picker.)

Being liberal about this is fine. The package list exists to record what the project needs, not to be kept minimal, so don't hesitate to ask for something you'd merely find useful. What isn't fine is silently doing without.

## Subcommands

- `aisand shell` / `sh` / `bash` — interactive shell in the sandbox instead of Claude Code. Arguments are passed to bash.
- `aisand add PKG...` / `aisand delete PKG...` / `aisand list` — manage the every-project package list.
- `aisand rebuild` — rebuild the base image from scratch, then launch Claude Code. This is how you pick up a new Claude Code release (and with it, new models) — the CLI can't update itself inside the container. Run it once from any project; the others rebuild their package layers automatically on next launch.
- `aisand prune` — remove all aisand images. Memory volumes are kept; images rebuild themselves, memory can't be regenerated.
- `aisand memory` — list memory volumes with the project they belong to, size, and creation date. The current project is marked `*`.
- `aisand forget [PATH...]` — delete the memory volume for those projects (default: the current directory). There is deliberately no `--all`; to wipe everything, read `aisand memory` and use `docker volume rm`.

## Guarding against running Claude on the host by accident

`claude-guard` refuses to start host Claude Code in a directory that looks like an aisand project, and tells you the command you meant instead:

```
claude-guard: refusing to run host Claude Code in /home/pace/inode
              ./aisand.json is present

  Run it in the sandbox:   aisand --resume
  Or override the guard:   HOST_CLAUDE=1 claude --resume
```

Install it by shadowing the real `claude`:

```bash
ln -s ~/aisand/claude-guard ~/bin/claude
```

`$HOME/bin` must precede `$HOME/.local/bin` in `PATH`, or the real `claude` is found first and the guard never runs. Debian's stock `~/.profile` prepends them in the order that produces the opposite result, so check with `type -a claude`.

Two signals, cheapest first: an `aisand.json` in the current directory, or an existing memory volume for it, meaning aisand has actually been run there. The second matters more than it sounds — a project only needs `aisand.json` if it wants extra packages, so most sandboxed projects don't have one.

The aisand repo itself is exempt, resolved from the script's own location so the exception needs no configuration. You can't develop the sandbox from inside it.

This is not a security control. It's trivially bypassed, deliberately: `HOST_CLAUDE=1` is an environment variable rather than a flag purely so it can never collide with an option Claude Code adds later. The point is to catch a habit, not an adversary.

## More

For the threat model in detail, the exact Docker flags, the architecture diagram, troubleshooting, and implementation notes, see [IMPLEMENTATION.md](IMPLEMENTATION.md).
