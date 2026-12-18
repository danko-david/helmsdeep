# Changelog

Versions before `1.0.0` are prototypes. Versions up to `0.5.0` were reconstructed from the git
history and are not tagged.

0.6.1:
	- `apps/supabase deploy` installs again a release that never ran because its database claim asks for another storage class than `STORAGE_CLASS` (local-path on a kind cluster, where it is called standard): such a claim never gets a volume and its class can not be changed, so an upgrade failed. The keys stay; a release whose database has its volume is not touched.
	- README: a Requirements section lists the tools hammerhand needs on the machine that runs it, and which units need which.
	- Fix: `apps/supabase deploy` with `SUPABASE_CORS_ORIGINS` failed with helm 4, which takes only plugins as post-renderers ("plugin ... postrenderer/v1 not found"), and in a fresh clone, where `kong-cors` was not executable in git. No post-renderer any more: the chart's Kong configuration is rendered with `helm template`, gets the origins, and is applied as the ConfigMap `<release>-kong-cors`, which the chart uses instead of its own (`deployment.kong.configMapRef`); its checksum on the gateway's pod restarts it when the origins change. Works with helm 3 and 4.

0.6.0:
	- `ci_kubeconfig`: writes the kubeconfig of a pipeline job from `K8S_CONFIG`, or from the variable named by `K8S_CONFIG_VAR`, with its context renamed to `K8S_CLUSTER`; `K8S_HOST` points the name `kubernetes` at that host.
	- `service/ipfs ensure_service`: deploys the IPFS node unless it runs in the namespace already, and waits for it. A node whose pods are not all ready (it never started, for example on a storage class the cluster lacks) is deployed again with the current settings.
	- `service/ipfs`: the node no longer asks for the volume claim `ipfs-pvc`, which nothing used and which never bound (ReadWriteMany, which local-path does not provide). Where the storage class is not named `local-path` (kind calls it `standard`), set `STORAGE_CLASS`.
	- `service/ipfs deploy_folder_to_ipfs` with `IPFS_UPLOAD=cluster` adds the folder on an IPFS node of the cluster (as `add_dir`) instead of the local ipfs node, so a pipeline needs no IPFS daemon of its own.
	- `apps/supabase` rewritten: deploys the community helm chart (pinned to 0.8.0) as `$RELEASE`, generates its keys and passwords on the first deploy and keeps them in the cluster instead of using the chart's public demo values, and sets the public URL (from `$HOST` when `SUPABASE_PUBLIC_URL` is not given). It creates no ingress: point one at the `${RELEASE}-supabase-kong` service, port 8000, for example with `ingress/traefik ing_srv_short`. New commands: `print_keys`, `check`, `forward_api_port`, `forward_db_port`. The release is now named `supabase` (was `supabase-demo`) and needs `openssl` on the machine that deploys.
	- `apps/supabase` logins: login with Google, Facebook, GitHub and GitLab (also a self-hosted GitLab, `SUPABASE_GITLAB_URL`) is switched on with the new `set_oauth` command, which keeps the client in the cluster; `print_auth` shows the login settings and the callback URL to register at the providers. `SUPABASE_ANONYMOUS_USERS=true` allows anonymous sign-in, `SUPABASE_MANUAL_LINKING=true` lets a signed in user link further logins to the same account, `SUPABASE_SITE_URL` and `SUPABASE_REDIRECT_URLS` set where a login may return to (they were the API address and `*`).
	- `apps/supabase`: auth limits sign-ins, sign-ups and token requests per client address. It did not before: without `GOTRUE_RATE_LIMIT_HEADER` its per-address limits are not applied. The header is `SUPABASE_RATE_LIMIT_HEADER`, default `X-Forwarded-For`; the proxy in front has to overwrite a value sent by the client, or a client can choose its own address.
	- Fix: `apps/supabase deploy` failed with "Chart.yaml file is missing" when called from a directory that has a `supabase/` subdirectory (as projects using the Supabase CLI do): helm took it for a local chart.
	- `apps/supabase` mail: `SUPABASE_SMTP_HOST`, `_PORT`, `_USER`, `_ADMIN_EMAIL`, `_SENDER_NAME` set the mail server of auth, `set_smtp_password` keeps its password in the cluster. With a mail server, an email sign-up is confirmed by mail (`SUPABASE_MAILER_AUTOCONFIRM`, before: always confirmed at once); without one nothing changes.
	- `apps/supabase`: `SUPABASE_ACCESS_TOKEN_HOOK` names a database function auth calls for every access token it issues (custom access token hook), to add claims such as groups.
	- `service/ipfs add_dir <dir>`: adds a directory to an IPFS node of the cluster and prints its CID, to be served with `serve_page`.
	- `apps/supabase`: `SUPABASE_STUDIO=false` deploys without the dashboard (Studio); `check` then checks the REST API instead of the dashboard.
	- `apps/supabase migrate <dir>` applies the SQL files of a directory to the database in one transaction and reloads the REST API schema.
	- Project specific units: `HELMSDEEP_EXTENSION_DIR_ROOT` is now a colon separated list of extension directories, by default `~/.lxe/extensions/helmsdeep/:./.helmsdeep`. A project can carry its own units in `.helmsdeep/units` and its own customizers in `.helmsdeep/kust.hd`, they are found when `hammerhand` is called from that directory. A later directory wins over an earlier one, all of them win over the built-in units.
	- `HELMSDEEP_UNIT_EXTENSION_DIR` has no default anymore; when set it adds more unit directories (colon separated) to the ones above.
	- New command `run_tests`: offline tests of the tool itself, no cluster needed.
	- New unit `dev/mailpit`: SMTP mail collector.
	- `dev/ops print_services` prints the in-cluster address of every service, `dev/ops clean_pods` deletes failed pods.
	- Helm charts can be deployed with an envsubst rendered values file (`hd_deploy_chart`); extra arguments are passed on to helm and a failed install is reported as a failure.
	- A literal dollar sign can be written in templates as `${SHELL_ESC_VAR}`.
	- Fix: the `deployment_allow_control_plane` customizer produced an invalid patch (misspelled kind, tolerations in the wrong place).
	- Fix: `ingress/traefik` no longer exports the shell's `PATH` as a template default.
	- Fix: help text of `apps/vprofile deploy`, the redirect example in the README.
	- Removed the unused haproxy GatewayClass file from `ingress/serviceport`.
	- README describes how to run the tests in a container; added `CHANGELOG.md`, `AGENTS.md`, `CLAUDE.md`.
	- The GitLab pipeline runs the offline tests on every push.
	- Open work is tracked as Backlog.md tickets in `backlog/`.
	- `apps/supabase`: `SUPABASE_CORS_ORIGINS` (origins separated by spaces) lets only the pages of these sites call the API from a browser: a helm post-renderer (`kong-cors`) puts them on every cors plugin of the gateway, whose chart allows every origin, and on its pod, so a change restarts it. Without it nothing changes.

0.5.0:
	- Customizers: `KUST="name ..."` patches a unit's output through kustomize before applying, `hammerhand kust` lists them, `HD_STRICT` makes an unknown one an error. Own customizers can be added in the extension directory's `kust.hd`.
	- `service/ipfs`: the hard coded control plane toleration is replaced by a customizer; new `drop_ipfs_headers` customizer hides the IPFS response headers of served pages.
	- New unit `storage/local-path`: rancher local-path storage provisioner.
	- `cicd` script and GitLab pipeline: deploys the sample units into a kind cluster and checks their URLs.

0.4.0:
	- The tool is renamed from `hd` to `hammerhand`; `hd` stays as the name units use to call each other.
	- Added `README.md` with production and development examples.
	- The directory of custom units can be set with `HELMSDEEP_EXTENSION_DIR_ROOT` / `HELMSDEEP_UNIT_EXTENSION_DIR`, default `~/.lxe/extensions/helmsdeep/`.

0.3.0:
	- New unit `tools/redirect`: HTTP redirect of a host to another URL.
	- `ingress/traefik`: the entrypoint can be set with `INGRESS_ENTRYPOINT`.
	- Fix `service/ipfs` daemonset: one volume per node, internal networking, pinning follows `NAMESPACE`.

0.2.0:
	- New units: `apps/vprofile`, `apps/testwebapp` (replaces `testapp`), `ingress/serviceport`, `service/registry`, `tools/servedir`.
	- `service/ipfs`: garbage collection of unreferenced content and deploying a local folder as a site.
	- The tool can be called from any directory or through a symlink, and also finds custom units under `~/.lxe/hd/units`.

0.1.0:
	- Initial version: the `hd` helper script and the units `apps/supabase`, `apps/testapp`, `dev/debug`, `dev/ops`, `ingress/traefik`, `service/ipfs`.
