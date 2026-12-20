-*- mode: visual-line -*-

# aisand: implementation details

This document describes how `aisand` works and the choices behind it. For a higher-level introduction, see [README.md](README.md).

## Threat model

**Attack scenario.**
An attacker learns what kind of project you're working on, finds a community forum or documentation site you'll likely visit, and injects a malicious prompt that causes Claude Code to generate harmful code or execute dangerous commands.

**What we protect against:**
- Code generation turned malicious by prompt injection.
- Exfiltration of files from outside the sandbox.
- Permanent damage to your host system.

**What we accept:**
- Arbitrary command execution inside the container (you control what Claude suggests; pytest, builds, scripts, etc. are expected).
- Container being fully compromised (code execution, data deletion within the project).
- Resource exhaustion from fork bombs or runaway processes.
- Everything written to the container filesystem by Claude Code is considered potentially tainted.

**Defense strategy:**
1. **Containment.** Docker isolates the container filesystem from the host. Only your project directory (git repo) is visible to Claude Code, plus any directory a project explicitly requests via `mounts` in `aisand.json` — see "Named mounts" below, which also covers why that list holds names rather than paths.
2. **Audit.** You review all code changes with `meld` (or similar) outside the container before running anything with broader access.
3. **Network.** Outbound network is allowed (package downloads, external APIs). No inbound connections. Host services on `localhost` are not actively blocked — see "Soft limits" below.
4. **Credentials.** Only the model API key is exposed to Claude Code — Anthropic's by default, DeepSeek's when launched as `aisand-deepseek`. All other credentials stay outside.

**Soft limits (not actively enforced):**
- Host services on `localhost` may be reachable from the container via the Docker bridge gateway. The mitigation is not running sensitive unauthenticated services on dev ports. We don't enforce blocking because the user's threat model doesn't require it.

## Architecture

```
┌──────────────────────────────────────────────────┐
│ Your Host Machine                                │
├──────────────────────────────────────────────────┤
│  /home/user/projects/my-project/  (git repo)    │
│         ↓ (bind mount)                          │
│  ┌────────────────────────────────────────────┐ │
│  │ Docker Container (ephemeral per run)       │ │
│  │  hostname: aisand-my-project               │ │
│  │  user: host UID/GID                        │ │
│  │  prompt: red "SB" marker                   │ │
│  │  cwd: /home/user/projects/my-project/      │ │
│  │  $HOME: tmpfs, ephemeral                   │ │
│  │  ~/.claude/: ← memory volume               │ │
│  │  /tmp: writable                            │ │
│  │  network: outbound only                    │ │
│  │  Claude Code CLI, Python, C tools          │ │
│  └────────────────────────────────────────────┘ │
│  Docker Volume:                                  │
│    aisand-my-project-{path-hash}-memory         │
│      (Claude's memory, persists)                │
│                                                  │
│  Review changes outside container               │
│  (meld, git diff, etc.)                         │
│  Push code from host (git push)                 │
└──────────────────────────────────────────────────┘
```

- **Container:** Fresh ephemeral container on each `aisand` run. Destroyed on exit.
- **Image:** A single image (`aisand`) is shared across all projects.
- **User:** Container runs as your host UID/GID, with `/etc/passwd` and `/etc/group` provided at runtime so `$USER` and `$HOME` work normally.
- **Prompt:** Container shells marked with red `SB` at the start of `PS1` for quick identification.
- **Hostname:** Container hostname set to `aisand-{repo-name}` so it's visible in shell prompts and process listings.
- **Project mount:** Your git repo mounted at its actual path (e.g., `/home/user/projects/my-project/`), with your working directory set there on entry.
- **Memory volume:** Claude's memory persists in `~/.claude/` via a named Docker volume (`aisand-{repo-name}-{path-hash}-memory`). The path hash prevents collisions between same-named repos in different locations.
- **Home tmpfs:** `$HOME` is a tmpfs (512 MB) so tools that write to `~/.gitconfig`, `~/.cache`, etc. work without polluting the host. These writes are ephemeral; only `~/.claude/` persists.
- **Model API:** Anthropic by default; `aisand-deepseek`, the same script under a second name, points the container at DeepSeek's Anthropic-compatible endpoint instead. The endpoint is chosen by environment variables at launch, so the image is identical either way. See "Model provider" below.
- **Credentials:** Only the model API key is visible inside — `ANTHROPIC_API_KEY`, or `ANTHROPIC_AUTH_TOKEN` when the DeepSeek provider is selected.
- **Nesting protection:** `aisand` refuses to run inside an existing container.

## Security constraints

The Docker container runs with:

- **Non-root user.** Runs as your host UID/GID, not as root.
- **Dropped capabilities.** `--cap-drop=all` — removes elevated privileges needed to modify host or escalate inside container.
- **No privilege escalation.** `--security-opt=no-new-privileges` — prevents setuid binaries from gaining extra privs.
- **Resource limits.** Memory capped at 4 GB, CPU at 4 cores — protects against fork bombs and runaway processes.
- **Network.** Outbound allowed, no inbound. Host services on `localhost` are not actively blocked.
- **Filesystem.** Your project directory and `~/.claude/` are persistent, as is any directory requested via `mounts`. `$HOME` (above `.claude/`), `/tmp`, and the container root are writable but ephemeral.

## First-run smoothing

The launch script pre-seeds Claude Code's `~/.claude.json` each run so the onboarding dialog, theme, trust prompt, and API-key approval are all skipped. The API-key approval list is copied from the host's `~/.claude.json` (if present), so the same API key used on the host won't be re-prompted in the container.

The host's `~/.gitconfig` is mounted read-only into the container (if present) so `git commit` works with your real name and email without configuring anything inside.

Tool permissions are not pre-allowed but bypassed outright: aisand always passes `--dangerously-skip-permissions`. The container is the trust boundary, so per-tool prompts inside it buy nothing and cost a great deal of interaction.

## Multi-window workflow

A common pattern: run Claude in one terminal, and use other terminals in the same container for running tests or commands:

```bash
# Terminal 1: launch aisand with Claude
cd ~/projects/my-project
aisand
# Inside: interact with Claude Code

# Terminal 2 (on host): launch a second container session
cd ~/projects/my-project
aisand
# Inside: run pytest, build commands, etc.
```

Both containers share the same memory volume and git repo, so you can iterate with Claude in one while testing in another.

## Assumptions and limitations

1. **You will code review.** The Docker boundary contains damage; code review prevents it. Don't skip this step.
2. **No credentials in the project tree.** Never store AWS keys, GitHub tokens, database passwords in your git repo (not even in `.env`). The container can read them.
3. **One thread per project.** Separate container for separate projects. Clean isolation, but more startup overhead.
4. **No IDE inside container.** Uses Claude Code CLI (terminal-based) with your editor of choice on the host. Emacs, Vim, etc. work great; you edit locally and Claude Code modifies files in your project directory.

## Rebuilds and cleanup

Docker images and memory volumes are cached by project name for speed.

**Force a rebuild of the Docker image:**

```bash
aisand rebuild
```

This rebuilds the base image with `--no-cache --pull`, then launches Claude Code. The flags matter: without them the `npm install` layer is a build-cache hit and you get the old Claude Code back. Because derived tags include the base image ID, every project picks up the new base on its next launch. Extra
arguments after `rebuild` are passed through to `claude`.

**Clean up all aisand images:**

```bash
aisand prune
```

This removes all `aisand-*` images. Memory volumes are kept, so it is safe to run
whenever disk space is wanted — images are wholly derivable from the Dockerfile
and the config files, and rebuild themselves on the next launch.

**Inspect memory volumes:**

```bash
aisand memory
```

Shows each volume with the project it belongs to, its size, and when it was
created; the current directory's volume is marked `*`. Volumes carry an
`aisand.repo_root` label so the project path can be recovered — the path hash in
the volume name is one-way. Volumes created before that label existed show only
the basename, followed by `(?)`; Docker cannot add a label to an existing volume.

**Delete memory for a specific project:**

```bash
aisand forget                       # the current directory
aisand forget ~/projects/foo ~/bar  # named projects
```

Next run will create a fresh memory volume. There is deliberately no `--all`:
this is the one irreversible bulk operation in the tool, and not providing the
verb is stronger protection than a confirmation prompt. To wipe everything, read
`aisand memory` and pass the names to `docker volume rm`.

Don't run `claude update` inside the container — Claude Code is installed system-wide and the non-root container user can't update it. Use `aisand rebuild` instead.

## Troubleshooting

**"Not in a git repository root"**
- Make sure you're running `aisand` from the root directory of a git repo (where `.git/` exists).

**"ANTHROPIC_API_KEY not set"**
- Set your API key in your shell: `export ANTHROPIC_API_KEY="sk-ant-..."`.
- Or add it to your `~/.bashrc` or `~/.zshrc`.

**"DEEPSEEK_API_KEY not set"**
- You launched `aisand-deepseek`, or set `AISAND_PROVIDER=deepseek`, which uses the DeepSeek key rather than the Anthropic one: `export DEEPSEEK_API_KEY="sk-..."`.

**"Docker permission denied"**
- Add your user to the docker group: `sudo usermod -aG docker $USER`.
- Log out and back in, or run `newgrp docker`.

**Container exits immediately**
- Check the error message. Run with `set -x` in the script for debug output.

**Slow on first run**
- Docker is building the image. Subsequent runs use the cached image (fast).

## Implementation notes

- **Dockerfile.** Debian bookworm-slim base, Python 3 + venv, GCC/G++/make for C, Node.js + npm, Claude Code CLI. No user is created in the image; the launch script provides one at runtime.
- **Launch script.** Bash; checks for `.git`, validates environment, builds the shared `aisand` image on first use, manages a per-project memory volume, generates `/etc/passwd` and `/etc/group` for the host user, runs the container.
- **Image tag.** Single shared image `aisand` (was previously per-project; identical content made that wasteful).
- **Project mount.** Git repo bind-mounted at its actual host path inside the container.
- **Memory volume.** Named volume `aisand-{repo-name-safe}-{path-hash}-memory` mounted at `$HOME/.claude`. The path hash prevents collisions between same-named repos in different locations.
- **Home tmpfs.** `$HOME` is a tmpfs so tools that write to `~/.gitconfig`, `~/.cache`, etc. work without polluting the host.
- **Argument dispatch.** No arguments, or a first argument starting with `-`, runs `claude --dangerously-skip-permissions "$@"` as the container command; `shell`/`sh`/`bash` runs `/bin/bash "$@"`; `rebuild` and `prune` are handled as below; anything else prints usage and exits 1. The command replaces the image's `CMD`, so the entrypoint still seeds `~/.claude.json` first. `/bin/bash` rather than `$SHELL` because `$SHELL` is the *host's* shell and need not exist in the image — `/bin/bash` is what the generated `/etc/passwd` names.
- **Permissions bypass.** `--dangerously-skip-permissions` is unconditional. The container is the trust boundary; per-tool prompts inside it buy nothing and cost a lot of interaction. This is why aisand does not need a pre-allow list in `~/.claude/settings.json`.
- **Model provider.** Selected by environment at launch, never baked into the image. `aisand-deepseek` is a symlink to the `aisand` script and the *invoked basename* picks the default — a name cannot drift from the script it points at, where a copied wrapper could — and `AISAND_PROVIDER` overrides either name. The anthropic branch passes `ANTHROPIC_API_KEY` and nothing else, so no DeepSeek variable can leak into an Anthropic session. The deepseek branch passes `ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic` and `ANTHROPIC_AUTH_TOKEN`, because DeepSeek serves the Anthropic Messages API directly and therefore needs no translation layer — which this container could not host anyway (non-root, read-only venv layer, no runtime installs). All four `ANTHROPIC_DEFAULT_*_MODEL` slot variables are set from `AISAND_DEEPSEEK_MODEL` (default `deepseek-flash[1m]`) and `AISAND_DEEPSEEK_FAST_MODEL` (default `deepseek-flash`); leaving them unset would let DeepSeek's own `claude-opus*` -> `deepseek-v4-pro` mapping bill the Pro model for Claude Code's Opus default, which is exactly the outcome a "run the Flash model" provider is meant to avoid. Keeping the fast slot on a separate variable means switching the main model to `deepseek-v4-pro` cannot drag subagents onto Pro pricing. `CLAUDE_CODE_EFFORT_LEVEL=max` and `CLAUDE_CODE_AUTO_COMPACT_WINDOW=786432` follow DeepSeek's Claude Code guide. The launch banner always prints the selected endpoint, so which API is receiving the prompts is read at launch rather than inferred.
- **Config layers.** Two files, same JSON schema, so keys added later work at either level. `$XDG_CONFIG_HOME/aisand/config.json` (default `~/.config/aisand/config.json`) holds every-project settings and is managed by `aisand add|delete|list`; `./aisand.json` holds per-project settings and is hand-edited. `extra_packages` and `pip_packages` are each unioned across both files (`jq -rs 'map(.KEY // []) | add | unique'`); `html_port`/`ssl_port` are read only from the project file, since a port describes a specific application rather than a user preference. `jq` on the host is required only when at least one config file exists.
- **Derivative image tag.** `aisand-pkgs-<sha256(base image ID + apt list + pip list)[:12]>`, computed from the merged, sorted, deduped lists — so the tag *is* the cache key: existence means current, and every project asking for the same packages shares one image regardless of the order the packages were added in. There is no invalidation step; a changed list simply names a different tag. One hash over both lists rather than one per list, because the image is a function of the pair; the newline separator keeps `apt=[x],pip=[]` distinct from `apt=[],pip=[x]`. The `aisand.extra_packages` and `aisand.pip_packages` labels record the human-readable lists so `docker image inspect` can say what a hashed tag contains. Cost of this scheme: editing a package list orphans the old `aisand-pkgs-*` image instead of overwriting it. Layers are shared, so the disk cost is small, but the tags accumulate until `aisand prune`.
- **pip venv.** `pip_packages` generates a second `RUN` in the derived image that builds a venv at `/opt/venv` and prepends it to `PATH` via `ENV`. apt runs first, since a wheel may need headers or libraries from it. The venv is deliberately **not** `--system-site-packages`: with system packages visible, pip's resolver counts Debian's `python3-numpy` (1.24.2 on bookworm) as satisfying an unpinned `numpy` requirement and silently declines to install a current one, which then surfaces as a confusing error deep inside whatever needed the newer version. Isolation gives one coherent Python instead of an apt/pip mixture whose behaviour depends on resolution order; the consequence is that apt `python3-*` packages become invisible to `python3` once `pip_packages` is set, and those deps belong in `pip_packages` instead. `/usr/bin/python3` still reaches the system interpreter. `--no-cache-dir` throughout, because changing `pip_packages` invalidates the layer wholesale and a baked cache would only inflate the image. The venv is read-only at runtime (image layer, non-root user), so adding a package means editing `aisand.json` and relaunching.
- **Named mounts.** `mounts` in either config file lists *names*, never paths; `host_path_for_mount()` holds the only name-to-path table (currently `ai` -> `/ai`, network; `home-network` -> `~/home-network`, local). Local entries are plain host directories: they skip the mountinfo check and automount probe below and only need to exist, and for them the name gate *is* the access control. The reason a project opts in is availability rather than access control: these are network filesystems, and a project that never needs one should not be exposed to it being slow or unreachable. Names-rather-than-paths is a cheap second property — since the README instructs the assistant to edit `aisand.json` for packages, a path-valued key would let a prompt-injected assistant name any host directory in a file the user is used to seeing it change. Mounts do not feed the image tag, being a runtime concern. Availability is checked via `/proc/self/mountinfo` rather than `stat`, which would block on an unreachable network mount; `autofs` entries are skipped because an idle trigger is not the filesystem wanted, and a bounded `timeout 5 ls` fires the automounter first since an idle trigger and an absent filesystem are indistinguishable in `mountinfo`. An unavailable mount is a warning, not an error — the container launches with the path absent from its root. Refusing would let an unrelated outage block work that mostly does not need the mount; binding it anyway would be worse, handing the container an empty directory and diverting its writes to the local disk under the trigger point.
- **Memory volume identity.** `memory_volume_for()` derives `aisand-<basename>-<sha256(abs path)[:8]>-memory` and is used both by the launch path and by `aisand forget`, so the two cannot drift. The hash is one-way, so volumes also get an `aisand.repo_root` label at creation for `aisand memory` to display. `aisand memory` gets sizes from `docker system df -v` (neither `volume ls` nor `volume inspect` reports size) and dates from `docker volume inspect`. The unlabeled-volume fallback is computed inside the jq filter rather than in the shell: tab is an IFS *whitespace* character, so `read` collapses runs of it and an empty field would shift every later column.
- **Subcommands.** `aisand rebuild` (delete image, rebuild, launch Claude Code), `aisand prune` (remove all aisand images, keep volumes), `aisand memory` (list memory volumes), `aisand forget` (delete memory volumes).
- **Entrypoint.** `aisand-entrypoint` is a tiny script baked into the image. It writes `~/.claude.json` from the `AISAND_CLAUDE_CONFIG` env var (set by the launch script) before exec'ing the requested command. This is how first-run dialogs get pre-answered every session.
