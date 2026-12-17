# Helm's deep — notes for agents

This file is the shared briefing for every coding agent working in this repository.
`CLAUDE.md` only imports it, so edit this file and nothing else.

## What this is

Helm's deep turns Kubernetes deployments into small parameterised **units** and ships one CLI,
`hammerhand`, that assembles them. A unit is a directory with YAML templates and a Bash file of
functions; configuration comes from environment variables; rendering is `envsubst`; applying is
`kubectl apply`. There is no build step and no state of its own: the cluster is the state.

Requirements at runtime: Bash, GNU grep (`-P`), `envsubst` (gettext), `kubectl`. `helm` and
`openssl` only for `apps/supabase`. `ipfs` only for the local-upload commands of `service/ipfs`.

## Layout

| Path | Role |
| --- | --- |
| `hammerhand` | The helper script and entry point (RH helper pattern). Also callable as the function `hd` from inside units. |
| `lib.hd` | Functions units use to render and apply: `hd_env_apply_config`, `hd_apply_config`, `hd_deploy_chart`, `hd_manage_vars`, `kns`. |
| `kust.hd` | Global customizers (`kust_*`) and their help mechanism. |
| `units/<group>/<name>/u.hd` | A unit: its public functions are its commands. YAML templates sit next to it. |
| `tests/offline` | Offline tests of the tool itself, run by `./hammerhand run_tests`. One `test_*` function per behaviour, each in its own temporary directory and `HOME`. |
| `cicd` | CI helper: creates a kind cluster, deploys the sample units, curls them. Sources `hammerhand` at its end. |
| `.gitlab-ci.yml` | Runs `./hammerhand run_tests` on every push and `bash ./cicd cicd_test` on `master`. No logic of its own. |
| `CHANGELOG.md` | One line per user-visible change, under the topmost version. |
| `backlog/` | Open work as [Backlog.md](https://github.com/MrLesk/Backlog.md) tickets, handled with the `backlog` command (`backlog task list --plain`). Known but undone work becomes a ticket, not a `TODO` comment; the change that resolves it closes the ticket. |
| `*.tmp`, `data`, `userdata`, `.env` | Ignored, private. Do not read, quote or commit them. |

Groups in use: `apps`, `dev`, `ingress`, `service`, `storage`, `tools`.

## How a command runs

`hammerhand u <group>/<name> <function> [args]`

1. `u` resolves the unit directory. Extension directories are listed in
   `$HELMSDEEP_EXTENSION_DIR_ROOT`, colon separated (default
   `~/.lxe/extensions/helmsdeep/:./.helmsdeep`, the second one relative to the caller's current
   directory). A unit of the same path in `<extension dir>/units` **wins over** the built-in
   one, and a later extension directory wins over an earlier one. `HD_UNIT_DIR` is set to the
   absolute path of the directory that was chosen. Each extension directory may also have a
   `kust.hd` with customizers; all of them are sourced, in list order.
2. `u.hd` is sourced into the running shell, then the dispatcher runs the named function.
   With no function name it prints the unit's help.
3. A deploy function normally calls `hd_env_apply_config <template.yml>`, which:
   - runs the unit's `hd_var_defaults` (if defined) and `hd_glob_var_init` under `set -a`,
     so every default becomes an exported variable;
   - creates `$NAMESPACE` if missing;
   - pipes the template through `envsubst` into `k apply -f -`.
4. `k` is `kubectl`, with `--context=$K8S_CLUSTER` when that variable is set. Always go through
   `k`, never call `kubectl` directly, or the cluster selection is lost.

A unit that installs a helm chart calls `hd_deploy_chart <release> <chart> <values.yml> [helm args]`
instead: the values file is rendered with `envsubst` the same way. `apps/supabase` is the example,
including how to keep generated secrets in the cluster rather than in the repository.

Units compose by calling each other: `SERVICE=... PORT=80 hammerhand u ingress/traefik ing_srv_short`.
That call runs in a subshell.

## Writing a unit

Adding `units/<group>/<name>/u.hd` adds the unit; `list_units` finds it by listing the
directory. There is nothing to register.

```bash
hd_var_defaults()
{
	STORAGE_SIZE=${STORAGE_SIZE:-20Gi}
}

deploy()
{
	_rh_try_ret_help 'Deploy <thing>, with $HOST ingress if specified'
	hd_env_apply_config thing.yml
	SERVICE=thing-service PORT=80 hammerhand u ingress/traefik ing_srv_short
}
```

- A function whose first statement is `_rh_try_ret_help '...'` is a public command and shows
  up in help. Anything else is internal.
- Defaults go in `hd_var_defaults`, as `VAR=${VAR:-value}`. `NAMESPACE` (`default`) and
  `STORAGE_CLASS` (`local-path`) are global defaults from `lib.hd`.
- Templates reference variables as `${VAR}` and record their inputs as annotations on the
  object where that is useful (see `units/ingress/traefik/ingress_service_on_host.yml`); the
  `service/ipfs` `pin` and `ipfs_gc` commands read such annotations back from the cluster.
- A unit-specific customizer is a `kust_<name>` function inside the unit's `u.hd`, starting
  with `_kust_try_ret_help '...'` and appending a patch document to `$HD_KUSTOMISATION_FILE`.

## Variables

| Variable | Effect |
| --- | --- |
| `K8S_CLUSTER` | kubectl / helm context to use. Unset means the current context. |
| `NAMESPACE` | Target namespace, created on demand. Default `default`. |
| `STORAGE_CLASS` | Default `local-path`; kind names its local-path class `standard`. |
| `KUST` | Space-separated customizer names without the `kust_` prefix. Switches apply to the kustomize path. `hammerhand kust` lists them. |
| `HD_STRICT` | Non-empty: `set -e`, and an unknown customizer is an error instead of a warning. |
| `VERBOSE` | Non-empty: print each `hammerhand` / `hd` invocation. |
| `HELMSDEEP_EXTENSION_DIR_ROOT` | Colon separated extension directories, each with `units/` and an optional `kust.hd`. Default `~/.lxe/extensions/helmsdeep/:./.helmsdeep`. Resolved by `hd_extension_dirs` in `lib.hd`; anything new that extensions may provide goes through it. |
| `HELMSDEEP_UNIT_EXTENSION_DIR` | Optional extra unit directories, colon separated. No default. |
| `HELMSDEEP_PREVENT_RH_CALL` | Non-empty: sourcing `hammerhand` only defines functions and does not dispatch. |
| `DOMAIN_ROOT` | Convention used by the README and `cicd` for building hostnames; no unit reads it. |

Per-unit inputs (`INGRESS_NAME`, `INGRESS_HOST`, `SERVICE`, `PORT`, `HOST`, `IPFS_CID`, ...) are
documented in each command's help line: `hammerhand u <unit>`.

## Things that will bite you

- **`envsubst` replaces every `$NAME` and `${NAME}` in a template**, and an unset variable
  becomes an empty string without any error. A literal dollar sign in a template is written
  `${SHELL_ESC_VAR}`. Check the rendered output when a template contains shell or nginx config.
- **Function names are global.** Sourcing a unit defines its functions in the shell that also
  holds `hammerhand`'s own; a nested `hammerhand u ...` inherits the caller's functions and
  overrides only those the callee redefines. A callee without its own `hd_var_defaults` runs the
  caller's. Do not name a unit function after a helper (`k`, `u`, `help`, `kust`, `hd`, `kns`).
- **Every defined function is a command**, with or without a help line; the help line only
  controls visibility.
- **Built-in customizers need `DEPLOYMENT_NAME`** in the environment; it names the object to patch.
- **Without `HD_STRICT` failures do not stop a command.** A failed `k apply` in the middle of
  a function is followed by the next line.
- The extension directory in the developer's home holds private units. Listing it through
  `list_units` is fine; do not read or copy its contents into the repository.

## Checking work

Nothing here needs a cluster:

```bash
./hammerhand run_tests             # offline tests, run them before reporting a change as done
./hammerhand help                  # top-level commands
./hammerhand list_units            # every unit that would be found
./hammerhand u <group>/<name>      # the unit's commands (exit code is 1 by design)
./hammerhand kust                  # customizers
bash -n hammerhand lib.hd kust.hd cicd units/*/*/u.hd
```

To see what a template renders to without applying it, set the unit's variables and run
`envsubst < units/<group>/<name>/<file>.yml`.

Everything else talks to a live cluster. `./cicd cicd_test` is the full run, and it is built for
the CI container (`lxeu/devops-build-image`): it starts Docker, installs kind with `go install`,
appends to `/etc/hosts`, and deletes the kind cluster on exit. **Do not run it on a developer
machine**; `./cicd cicd_launch_tmp_container` opens that container with the code mounted at
`/code`. It is a smoke test: it deploys the samples and checks that their URLs answer. It does
not pass in the GitLab pipeline yet, because the Docker runner can not start kind (ticket task-1). Do not run any deploy, `dev/ops restore`, `dev/ops clean_pods` or `service/ipfs ipfs_gc`
command against a cluster unless asked to, and say which context it will hit first.

The offline tests cover the tool (unit lookup, extension directories, customizer loading), not
the units. A change in `hammerhand`, `lib.hd` or `kust.hd` gets a test in `tests/offline`.

## Conventions

- The global policy in `~/.claude/CLAUDE.md` applies (helper-script pattern, changelog, tests in
  the repository). This file only adds what is specific to this project.
- Tabs, opening brace on its own line, `snake_case`. Some units (`dev/ops`, `service/ipfs`) are
  indented with spaces; match the file you are editing and do not reformat.
- The `RH helper functions`, `RH built-in functions` and `CLI LAUNCH AREA` blocks in
  `hammerhand` are shared template code. Add functions, do not restyle those blocks.
- Never put a password, key or token into a template or values file. Generate it at deploy
  time and keep it in a Kubernetes Secret, as `apps/supabase` does.
- Sample deployments are listed twice, in `README.md` and in `cicd_deploy_samples`. When a unit
  or a command is added, renamed or removed, update both, plus the hostnames checked in
  `cicd_test_deploy_samples`.
- Commit only when asked.
