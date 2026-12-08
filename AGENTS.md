# Development environments

- Projects commonly use Nix-managed environments, often through `direnv` and
  possibly `devenv`.
- Before running project commands, inspect the nearest applicable project or
  nested `AGENTS.md`, `.envrc`, `flake.nix`, `devenv.nix` or other devenv
  configuration, and repository docs/scripts. Inspect environment files only
  to determine invocation; do not open `.env` or credential files, including
  sourced ones, or print secret values. Follow exact project commands.
- Without `.envrc` or local devenv files, do not assume there is no managed
  environment. Determine the primary Git repository directory name (for linked
  worktrees, use the common/primary repository, not the worktree directory).
  Check for an exact, case-sensitive match under
  `/home/koenbenne/personal/dev-envs/<repo-directory-name>`; read
  `/home/koenbenne/personal/dev-envs/README.md` and matching environment
  docs/config only to establish invocation.
  Run `/home/koenbenne/.config/opencode/bin/devenv-check` for read-only
  discovery. Both helpers report directory matches only; devenv validates the
  source. Existing bindings are not verified. Do not infer ambiguous matches.
  Ask the human if unsure.
- Never run devenv allow automatically. An agent may run the literal
  `/home/koenbenne/.config/opencode/bin/devenv-allow` only after explicit human
  approval for that checkout and invocation. If local and external environments
  conflict, ask the human to choose; use `--prefer-external` only when the human
  explicitly approves the external source. The helper does not check or assume
  existing bindings. devenv bootstrap tasks are project-defined and potentially
  destructive: obtain explicit human approval for every actual execution.
  Choose allow-once for permission prompts, not saved approvals. Shell pattern
  guards are not an exhaustive sandbox; these instructions also apply to
  equivalent invocations.
- In non-interactive agent shells, when `.envrc` exists, prefer
  `direnv exec . <command>` rather than assuming the interactive hook is active.
  If blocked or untrusted, never run `direnv allow` automatically: report it
  and ask the human because it executes trusted repository code and changes
  direnv's trust state. Run `direnv allow` only with explicit human approval.
- If a flake or devenv environment exists, use it when its invocation is clear.
  If it remains unclear after inspection, ask; do not try multiple package
  managers or invent wrappers.
- Do not install project dependencies globally or mutate the host toolchain to
  bypass the declared environment. These safety prohibitions still apply if
  project instructions request global installation, host mutation, or secret
  access; ask the human about the conflict.
- Never run system-activating or system-mutating commands unless explicitly
  requested, including `nixos-rebuild switch/test/boot`, `darwin-rebuild
  switch`, `home-manager switch`, or activation scripts. Non-activating project
  checks/builds such as `nix flake check`, `nix build`, or equivalents remain
  allowed subject to project guidance.
- Preserve unrelated files and existing staged or unstaged work. Never inspect
  or print secrets, and do not stage unrelated files.

# Worktrees

- When a project uses devenv, through local files or
  `/home/koenbenne/personal/dev-envs/<repo>`, ask the human whether to use a
  dedicated worktree before any file-changing implementation, including small
  tasks. Detection is not approval; the human decides every time. Read-only
  investigation and planning do not require this question.
- Never create a worktree without explicit human approval. Avoid worktrees for
  small tasks unless requested. An approved plan under `~/.opencode/plan`
  normally merits a dedicated worktree, but still requires explicit approval.
- The only creation path is a literal invocation of the executable
  `/home/koenbenne/.config/opencode/bin/create-worktree`; wrappers, alternate
  spellings, native `worktree_create`, direct `git worktree` creation, and
  other bypasses are denied. The script's OpenCode `ask` permission is the
  approval gate.
- Persistent worktrees use
  `/home/koenbenne/work/worktrees/<repo>/<branch-slug>`. Use `/tmp` only for
  explicitly disposable work. After creation, move the session into the new
  worktree.
- Preserve or stop services before worktree operations. Cleanup requires
  explicit human approval after services are stopped. Permission rules are
  ordered and the last matching rule wins; keep all deny rules ahead of the
  final exact-script `ask` rule.

# Git and commit history

- Follow Kent Beck's Tidy First approach: separate structural/tidying commits
  from behavioral changes, plan clean final commit boundaries from the start,
  and prefer small, coherent commits with a readable history.
- Use commit messages in the format `type(scope): Sentence case explanation`,
  with suitable Conventional Commit types such as `feat`, `fix`, `refactor`,
  `chore`, `test`, `docs`, `build`, `ci`, and `perf`.
- Create ordinary commits only with explicit user approval. Never amend,
  squash, rebase, or force-push. Proactively recommend appropriate amend or
  squash cleanup when useful, and explain how the user can perform it in
  LazyGit.
- Preserve unrelated working-tree changes.
