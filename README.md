# agentsmd

Build one `~/AGENTS.md` from shared, profile and local instructions, then
connect it to GitHub Copilot CLI, Claude Code, Codex, and Pi.

## Install

```bash
curl -fsSL -H 'Accept: application/vnd.github.raw' \
  "https://api.github.com/repos/juanrgon/agentsmd/contents/install.sh?ref=main&cache=$(date +%s)-$$" | bash
```

This installs `agentsmd` to `~/.local/bin`. An existing command is backed up
with a UTC timestamp before it is replaced. The installer uses GitHub's API so
a just-pushed version is downloaded instead of an older raw branch response.

## Choose a profile

Run `agentsmd sync` to choose `work` or `personal`. You can also run
`agentsmd sync work` or `agentsmd sync personal` on the first run. The command
saves the choice in `~/.agentsmd-profile`. Check it with `agentsmd status`.

Sync creates missing local files and folders. It reads three layers in order:

| Layer | Default instructions | Default skill directory |
| --- | --- | --- |
| Shared | `~/AGENTS.shared.md` | `~/agentsmd/shared/skills/` |
| Selected profile | `~/AGENTS.work.md` or `~/AGENTS.personal.md` | `~/agentsmd/work/skills/` or `~/agentsmd/personal/skills/` |
| Local | `~/AGENTS.local.md` | `~/agentsmd/local/skills/` |

`agentsmd code` opens the three files and their skill directories in VS Code.
Edit instructions there, then run `agentsmd build`. After adding, moving or
removing a skill, run `agentsmd sync`. Sync links folders containing `SKILL.md`
into `~/.agents/skills/` and each agent's skill directory. It refuses duplicate
names before changing links. Existing independent installs stay in place and
appear as unmanaged in `status`. To adopt one, move its source folder into one
layer and sync. Keep separately installed Git checkouts under their own control.

Each home directory has one profile because the agents share the same files
and skill directories. A mismatched profile stops the sync. Use separate OS
accounts if you need both on one computer. Existing setups keep working
without a profile until you run `sync`.

## Connect separate repositories

By default the layers are local. To sync between machines, edit the sample
`~/agentsmd/config.toml` created by `sync`. Add only the repositories this
computer should access. For example, on a work machine:

```toml
[shared]
repository = "https://github.com/OWNER/common-instructions.git"
allowWork = true

[work]
repository = "https://github.com/ORG/work-instructions.git"
```

On a personal machine use `[personal]` instead of `[work]`. A work profile
refuses a shared repository unless you explicitly set `allowWork = true`.
Review the whole repository first, including its skills. Keep personal content
in the personal repository, never in the common one.

Each repository needs its own `AGENTS.<layer>.md` and can include `skills/`.
Set `path` to use a different instruction filename and `checkout` to reuse a
local clone. The default profile checkout is `~/agentsmd/repos/<profile>`.
Configured sources replace that layer's local inputs. Move any existing
content to the correct repo before enabling it. Sync does not upload or copy
those files for you. If switching from a legacy personal checkout, move its
settings from `[shared]` to `[personal]`, specify its existing `path` and
`checkout`, and move the old `~/AGENTS.shared.md` symlink aside.

`sync` asks before cloning or fast-forwarding each configured repository. It
never pushes, runs a repository's bootstrap, or contacts another computer.
`agentsmd commit` publishes only the shared instruction file after approval.
Use `agentsmd commit profile` for the selected profile's instruction file.
Commit skills separately in the appropriate repo. Local files are never part
of either commit.

## Set up a repository without profiles

```bash
agentsmd init <owner>/<repository> --checkout ~/github.com/<owner>/<repository>
```

`init` clones the shared repository when needed, writes
`~/agentsmd/config.toml`, creates an empty `~/AGENTS.local.md`, then runs `build`
and `install`. Each step shows what it will do and requires the full word
`yes`. It is safe to run again. `--checkout` is optional, and `--path` selects a
source file other than `AGENTS.shared.md`. A private repository needs Git to be
able to log in. If you use the GitHub CLI, run `gh auth setup-git` first.

## Use

```bash
agentsmd init <owner>/<repository>
agentsmd status
agentsmd skills
agentsmd code
agentsmd build
agentsmd commit
agentsmd pull
agentsmd install
agentsmd self-update
agentsmd service install
```

- `status` shows the configured shared repository, uncommitted shared changes,
  source files, whether `~/AGENTS.md` is current, the harness links, and
  whether the background service is running.
- `skills` (or `skill`) prints each skill name once, in alphabetical order.
  It lists skills in `~/.agents/skills/`, including independent installs.
  With a profile, it also lists shared, active profile and local skills you
  haven't synced yet.
- Without a profile, `code` opens the shared and local sources plus `~/.agents/skills` in
  one VS Code CLI invocation. If the skills folder is missing, it warns and
  opens the sources. It does not open the generated `~/AGENTS.md`.
- `build` previews the generated diff and requires approval before changing
  `~/AGENTS.md`. The generated file starts with a plain Markdown note that
  names each source file, how shared changes are committed, and the rebuild
  command. It is not an HTML comment because some harnesses, such as Claude
  Code imports, hide comments from the agent. Labeled boundaries mark each
  source.
- `commit` previews the configured shared source diff and requires approval
  before committing and pushing it.
- `install` previews and creates the configured shared-source and harness
  links after approval. Copilot, Codex, and Pi get symlinks to `~/AGENTS.md`.
  Claude Code gets a `~/.claude/CLAUDE.md` that imports `~/AGENTS.md`, because
  Claude Code also reads `AGENTS.md` from parent folders and would otherwise
  load it twice.
- `self-update` downloads and installs the latest `agentsmd` command.
- `service install` installs a per-user macOS LaunchAgent. It rebuilds the
  generated file at login and whenever an instruction source changes.

Without a profile the two default source files are:

- `~/AGENTS.shared.md` for instructions shared across computers
- `~/AGENTS.local.md` for machine-specific or private instructions

`agentsmd` preserves the source order and content: shared first, then local.
Edit the source files rather than `~/AGENTS.md`, then run `agentsmd build`.
`agentsmd code` honors `AGENTSMD_SHARED_FILE`, `AGENTSMD_LOCAL_FILE`, and the
repository-backed shared source configured in `~/agentsmd/config.toml`.

## Configure the shared repository

Create `~/agentsmd/config.toml`:

```toml
[shared]
repository = "https://github.com/<owner>/<repository>.git"
path = "AGENTS.shared.md"
checkout = "~/github.com/<owner>/<repository>"
```

`repository` is the Git remote that receives shared-source commits. `path` is
the source file inside that repository. `checkout` is optional. When it is
omitted, `agentsmd` first reuses the checkout behind an existing
`~/AGENTS.shared.md` symlink when it matches the configured repository and path.
Otherwise it expects a managed checkout under
`~/agentsmd/repos/<owner>/<repository>`.

When this config exists, the repository file becomes the shared source used by
`build`, `status`, and the background service. `agentsmd install` creates or
repairs `~/AGENTS.shared.md` as a stable edit-path symlink to that file.

## Commit shared instructions

```bash
agentsmd commit
```

`commit` fetches the current branch from the configured remote, refuses to
continue when the checkout is ahead, behind, or diverged, and shows the complete
uncommitted diff for only the configured shared source. After the full word
`yes`, it commits only that file with an `Update <filename>` message and pushes
the current branch. Other staged or unstaged files are left alone.

If the push fails, the local commit is kept and the command reports that it was
not pushed. Run this silent check from prompt integrations:

```bash
agentsmd commit --check
```

It exits 0 when the configured source has uncommitted changes, 1 when it is
clean, and 2 when configuration or the source checkout is unavailable. It
writes nothing in every state and does not fetch or change files. Use
`agentsmd status` for human-readable diagnostics.

## Get shared changes from another computer

```bash
agentsmd pull
```

`pull` fetches the current branch, shows every incoming change, and
fast-forwards the checkout after the full word `yes`. It refuses a checkout
that has diverged from the remote. Local edits to other files stay in place.
If local edits and incoming commits both change the shared source, it stops so
you can move your edits aside first. Run `agentsmd build` afterward unless the
background service is running.

## Update agentsmd

```bash
agentsmd self-update
```

`self-update` downloads the command from the `main` branch, checks that it is
valid Bash and looks like `agentsmd`, then replaces the invoked executable
atomically. If the downloaded file is unchanged, the executable is left alone
without a backup.

Before replacing the command, it creates a backup beside the executable named
`agentsmd.<UTC timestamp>.bak`. The executable must be a writable regular file,
not a symlink. Set `AGENTSMD_UPDATE_URL` to use a different download URL.

If a loaded agentsmd LaunchAgent uses the same executable, `self-update` also
applies any service template changes while preserving the paths saved in its
plist. This service refresh still runs when the executable is already current;
a healthy service remains loaded without being reinstalled.

## Automatic builds on macOS

The background service uses LaunchD and only supports macOS. On Linux or
Windows, every `agentsmd service` command exits with an unsupported-platform
error.

```bash
agentsmd service install
agentsmd service status
agentsmd service history
agentsmd service doctor
agentsmd service start
agentsmd service stop
agentsmd service restart
agentsmd service uninstall
```

`service stop` disables the LaunchAgent, so it stays stopped after login.
`service start` enables it again.

`service install` writes `~/Library/LaunchAgents/com.juanrgon.agentsmd.plist`,
loads it for the current user, and starts the first build. The LaunchAgent
watches the shared, active profile and local source paths. Rapid edits are
coalesced with a five-second throttle. If a source is a symlink when the
service is installed, its resolved target is watched too.

The service only reacts to filesystem changes. If a source path points into a
network or cloud-synced filesystem, event delivery still depends on macOS and
that filesystem.

Unattended builds do not show a diff or ask for approval. They use the same
generated format, backups, atomic replacement, and private file permissions as
the interactive `build` command.

Build results are stored in
`~/Library/Application Support/agentsmd/history.tsv`. Standard output and
errors are stored under `~/Library/Logs/agentsmd/`. `service uninstall` keeps
the history and logs so they remain available for troubleshooting.

The LaunchAgent plist, history, and log files use owner-only permissions. Keep
in mind that build errors can still include configured file paths.

If you manually move the `agentsmd` executable or change the config, source, or
output path, run `agentsmd service install` again to update the LaunchAgent.
