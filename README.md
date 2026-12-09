# nixoffice

`nixoffice` is a Nix flake with two independent surfaces for a NixOS fleet.

- The **host surface** selects office software for a workstation and resolves each selection to a
  pacman name, an AUR name, a Flatpak id or a nixpkgs attribute.
- The **cluster surface** is a catalogue of twelve office applications plus a `nixidy` module that
  translates declarations into [`nixk3s`](https://git.corbet.ch/corbet-nix/nixk3s-corbet-ch) app
  declarations. It renders no Kubernetes object of its own.

The cluster surface carries application knowledge — ports, state directories, engine roles,
background work, probes — but no fleet facts. Namespaces, node paths, origins, slots and Secret
names are supplied by the consumer. It never runs a database: an engine dependency is a typed
connection to a Service or Secret operated elsewhere.

The flake takes `nixk3s` (the app grammar and consumer factory) and `nixidy` (the renderer) as
inputs. No sibling `nix*` repository currently lists `nixoffice` as a flake input.

## Flake outputs

| Output | Value |
|---|---|
| `nixidyModules.nixoffice`, `nixidyModules.default` | The cluster module (`modules/cluster.nix`), built with `nixk3s.lib.mkConsumerModule`. It must be composed with the `nixk3s` app grammar. |
| `nixosModules.nixoffice` | The host options only (`modules/nixoffice.nix`). |
| `nixosModules.default`, `nixosModules.install` | The NixOS backend (`modules/nixos.nix`), which imports the host options and installs selections via `environment.systemPackages`. |
| `systemManagerModules.nixoffice`, `systemManagerModules.default` | The system-manager backend (`modules/arch.nix`), which imports the host options and publishes package lists for the host reconciler. |
| `lib.catalogue` | `lib/tools.nix`: the host catalogue. |
| `lib.applications` | `lib/applications.nix`: the cluster catalogue. |
| `lib.resolve` | `lib/resolve.nix`: pure selection-to-channel functions. |
| `lib.cluster` | The cluster module. |
| `checks.<system>.eval-checks`, `.cluster-eval`, `.cluster-render` | The three checks, for `x86_64-linux` and `aarch64-linux`. |
| `formatter.<system>` | `nixfmt-rfc-style`. |

## Host usage

```nix
{
  imports = [ inputs.nixoffice.nixosModules.default ];

  nixoffice.suite = [ "onlyoffice" ];
  nixoffice.authoring = [ "typst" "pandoc" ];
  nixoffice.viewers = [ "zathura" ];
}
```

`nixosModules.default` installs every selection that has a nixpkgs attribute. The options are also
usable without a backend (`nixosModules.nixoffice`) or through the system-manager backend
(`systemManagerModules.default`), which publishes `nixoffice.archPackages`, `nixoffice.aurPackages`
and `nixoffice.flatpakApps` for the host's own reconciler. Nothing in this repository installs
Flatpak applications.

## Cluster usage

The cluster module must be evaluated together with the `nixk3s` app grammar. The example below also
includes the `nixk3s` addressing module, which supplies the band model used when
`platform.origin` is set:

```nix
let
  env = inputs.nixidy.lib.mkEnv {
    inherit pkgs;
    modules = [
      inputs.nixk3s.nixidyModules.apps
      inputs.nixk3s.nixidyModules.addressing
      inputs.nixoffice.nixidyModules.default
      ./values.nix
    ];
  };
in
env.environmentPackage
```

A minimal `values.nix`:

```nix
{
  nixidy.target.repository = "https://example.org/example-org/example-gitops.git";
  nixidy.target.branch = "main";

  nixk3s.appPlatform.hostPathNodeSelector."kubernetes.io/hostname" = "host-a";

  nixk3s.addressing = {
    enable = true;
    bands.example-documents = {
      base = 0;
      size = 16;
      description = "example band";
    };
    bindings.nixoffice = "example-documents";
  };

  nixoffice.cluster.platform = {
    namespaces.wiki = "example-wiki";
    project = "example-office";
    origin = "nixoffice";
  };

  nixoffice.cluster.wikis.example-wiki = {
    wiki = "bookstack";
    version = "0.0.0";
    slot = 0;
    publicUrl = "https://wiki.example.org";
    state.config.hostPath = "/srv/example/wiki";
    connections.database = {
      engine = "mariadb";
      service = "example-sql";
      namespace = "example-engines";
      database = "example_wiki";
      user = "example_wiki";
      password = {
        secret = "example-wiki-db";
        key = "password";
      };
    };
  };
}
```

The cluster half is nested under `nixoffice.cluster` because the host half already uses
`nixoffice.editors` and `nixoffice.apps` at the top level.

## Catalogue summary

The cluster catalogue has seven groups, twelve entries and nine categories. Three categories hold
two entries each: `dms` (two document managers), `tasks` (two task managers) and `office` (two
collaborative editors).

| Group | Option root | Entries |
|---|---|---|
| `wikis` | `nixoffice.cluster.wikis` | `bookstack` |
| `filings` | `nixoffice.cluster.filings` | `paperless`, `papra` |
| `trackers` | `nixoffice.cluster.trackers` | `leantime`, `vikunja`, `planka` |
| `schedulers` | `nixoffice.cluster.schedulers` | `calcom` |
| `coeditors` | `nixoffice.cluster.coeditors` | `collabora`, `eurooffice` |
| `compilers` | `nixoffice.cluster.compilers` | `overleaf` |
| `records` | `nixoffice.cluster.records` | `directus`, `cv-manager` |

Eleven of the twelve entries declare at least one engine connection. Nine accept an engine that
runs outside the pod (Postgres, MariaDB, MongoDB, Redis); five accept an embedded SQLite
(`paperless`, `papra`, `vikunja`, `directus`, `cv-manager`); `collabora` has no engine dependency.
An entry cannot name an engine's image, version, storage or root credential, and one declaration
renders exactly one container. `eurooffice` ships a PostgreSQL server inside its image; a non-local
host is the only thing that stops it starting that server.

The catalogue contains no fleet-specific address, namespace value, node path, workload hostname,
slot number or credential; its image fields are public registry coordinates. Its only numbers are
container ports, an engine's canonical port, probe timings and measured cold-start seconds. The
files under `examples/` and `checks/` use invented placeholders.

## Options

The tables below cover every option declaration. Workload options are repeated for each of the
seven groups: `nixoffice.cluster.<group>.<name>.<option>`, where `<group>` is `wikis`, `filings`,
`trackers`, `schedulers`, `coeditors`, `compilers` or `records`, and `<name>` is a name of your
choosing.

### Host options

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.suite` | list of enum: `onlyoffice` | `[]` | Office suites to install. |
| `nixoffice.authoring` | list of enum: `typst`, `quarto`, `pandoc` | `[]` | Authoring and typesetting tools. |
| `nixoffice.editors` | list of enum: `ghostwriter`, `retext`, `obsidian` | `[]` | Prose editors. |
| `nixoffice.viewers` | list of enum: `papers`, `zathura`, `xournalpp` | `[]` | Document viewers. |
| `nixoffice.apps` | list of enum: `diebahn` | `[]` | Documents-adjacent applications. |
| `nixoffice.want` | list of attrs, read-only, internal | computed | Resolved entries consumed by the backends. |
| `nixoffice.archPackages` | list of str, read-only | computed | Selected entries as non-AUR pacman names. |
| `nixoffice.aurPackages` | list of str, read-only | computed | Selected entries as AUR names. |
| `nixoffice.flatpakApps` | list of attrs, read-only | computed | Entries with no pacman name, as `{ id; remoteName; remoteUrl; }`. |
| `nixoffice.unavailableOnNixos` | list of str, read-only | computed | Catalogue keys with no nixpkgs attribute. |

### Cluster platform options

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.cluster.platform.namespaces.<category>` | str | required, no default | Namespace for one category. One option per catalogue category: `wiki`, `dms`, `tasks`, `kanban`, `cal`, `office`, `latex`, `crm`, `cv`. Only categories in use are forced. |
| `nixoffice.cluster.platform.project` | str | `"default"` | Delivery project for workloads that do not override it. |
| `nixoffice.cluster.platform.clusterDomain` | str | `"cluster.local"` | Cluster DNS domain used to derive engine addresses. |
| `nixoffice.cluster.platform.origin` | null or str | `null` | Declaring-origin name passed to the `nixk3s` band model. |
| `nixoffice.cluster.platform.warnColdStartAtOrAbove` | unsigned int | `30` | Warn when a `scale-to-zero` workload's measured cold start is at least this many seconds. `0` disables the warning. |

### Shared workload options

These apply to every group. `coeditors` additionally restricts `scaling` and adds
`documentHosts`.

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.cluster.<group>.<name>.enable` | bool | `true` | Render this workload. Declaring the attribute is declaring the workload. |
| `nixoffice.cluster.<group>.<name>.project` | str | `nixoffice.cluster.platform.project` | Delivery project for this workload's Application. |
| `nixoffice.cluster.<group>.<name>.createNamespace` | bool | `false` | Anchor the category namespace. Exactly one workload per namespace may do this. |
| `nixoffice.cluster.<group>.<name>.version` | str | required, no default | Image tag for this workload. |
| `nixoffice.cluster.<group>.<name>.image` | null or str | `null` | Whole image reference, replacing the catalogue repository plus `version`; intended for digest pins. |
| `nixoffice.cluster.<group>.<name>.exposure` | enum: `internal`, `nb`, `public` | `"internal"` | Reachability class, never an address. |
| `nixoffice.cluster.<group>.<name>.scaling` | enum: `always`, `scale-to-zero` | `"always"` | Keep a running replica, or idle at zero. `coeditors` allows only `always`. |
| `nixoffice.cluster.<group>.<name>.slot` | null or unsigned int | `null` | Position in the fleet's ordered identity space, passed to the band model. |
| `nixoffice.cluster.<group>.<name>.state` | attribute set of backing submodules | `{}` | What backs each directory the software writes, keyed by the catalogue's state key. |
| `nixoffice.cluster.<group>.<name>.connections` | attribute set of connection submodules | `{}` | Engines this software connects out to, keyed by the catalogue's role. |
| `nixoffice.cluster.<group>.<name>.credentials` | attribute set of credential submodules | `{}` | Credentials this software reads, keyed by the catalogue's role. |
| `nixoffice.cluster.<group>.<name>.envFromSecrets` | list of str | `[]` | Existing Secrets loaded wholesale into the environment. |
| `nixoffice.cluster.<group>.<name>.env` | attribute set of str | `{}` | Extra plain environment, merged over catalogue values. |
| `nixoffice.cluster.<group>.<name>.args` | list of str | `[]` | Extra entrypoint arguments. |
| `nixoffice.cluster.<group>.<name>.publicUrl` | null or str | `null` | Origin a browser reaches this workload at. Required when the catalogue entry reads one; refused when it reads none. |
| `nixoffice.cluster.<group>.<name>.backgroundWork` | null or bool | `null` | Whether this instance performs optional work outside a request. Required where the work is optional; refused elsewhere. |
| `nixoffice.cluster.<group>.<name>.adopt` | bool (defined by the `nixk3s` factory) | `false` | Take over existing objects with server-side apply and server-side diff. |

### Group selectors

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.cluster.wikis.<name>.wiki` | enum: `bookstack` | required | Catalogue entry to render. |
| `nixoffice.cluster.filings.<name>.filing` | enum: `paperless`, `papra` | required | Catalogue entry to render. |
| `nixoffice.cluster.trackers.<name>.tracker` | enum: `leantime`, `vikunja`, `planka` | required | Catalogue entry to render. |
| `nixoffice.cluster.schedulers.<name>.scheduler` | enum: `calcom` | required | Catalogue entry to render. |
| `nixoffice.cluster.coeditors.<name>.coeditor` | enum: `collabora`, `eurooffice` | required | Catalogue entry to render. |
| `nixoffice.cluster.compilers.<name>.compiler` | enum: `overleaf` | required | Catalogue entry to render. |
| `nixoffice.cluster.records.<name>.record` | enum: `directus`, `cv-manager` | required | Catalogue entry to render. |

### Coeditor option

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.cluster.coeditors.<name>.documentHosts` | list of str | `[]` | Origins of systems allowed to hand this editor a document. Required for editors configured from this end; refused for editors configured from the other end. |

### Connection options

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.cluster.<group>.<name>.connections.<role>.engine` | enum: `postgres`, `mariadb`, `sqlite`, `mongodb`, `redis` | required | Engine kind filling this role. Which kinds the software speaks is the catalogue's. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.service` | null or str | `null` | Name of an existing Service serving the engine. A bare name, never an address. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.namespace` | null or str | `null` | Namespace of that Service. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.port` | null or port | `null` | Port to connect on; `null` uses the engine kind's canonical port. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.database` | null or str | `null` | Database inside the engine. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.user` | null or str | `null` | Role to connect as. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.password` | null or credential submodule | `null` | Secret and key holding this connection's password. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.dsn` | null or credential submodule | `null` | Secret and key holding a whole opaque or credential-bearing connection string. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.serviceDsn` | null or serviceDsn submodule | `null` | Credential-free connection string derived from typed Service and platform facts. Mutually exclusive with `dsn`. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.fileName` | null or str | `null` | Existing basename for an embedded engine's file; refused on external engines and unsafe names. |

### Service-derived connection options

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.cluster.<group>.<name>.connections.<role>.serviceDsn.service` | str | required | Bare name of a Service in this workload's category namespace. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.serviceDsn.scheme` | enum: `redis`, `rediss` | required | Scheme placed before the derived address; restricted per engine. |
| `nixoffice.cluster.<group>.<name>.connections.<role>.serviceDsn.port` | port | required | Port appended to the derived address. |

### State backing options

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.cluster.<group>.<name>.state.<key>.claim` | null or str | `null` | Name of an existing PersistentVolumeClaim backing this directory. |
| `nixoffice.cluster.<group>.<name>.state.<key>.hostPath` | null or str | `null` | Node path backing this directory; pins the workload to that node. |
| `nixoffice.cluster.<group>.<name>.state.<key>.hostPathType` | enum: `Directory`, `DirectoryOrCreate` | `"Directory"` | Whether a missing node path is an error or is created empty. |
| `nixoffice.cluster.<group>.<name>.state.<key>.volumeName` | null or str | `null` | Existing Kubernetes volume name when it differs from the catalogue's state key. |
| `nixoffice.cluster.<group>.<name>.state.<key>.sharedWith` | null or str | `null` | Another catalogue state key whose physical backing this directory shares. |
| `nixoffice.cluster.<group>.<name>.state.<key>.subPath` | null or str | `null` | Relative path within a shared backing. |
| `nixoffice.cluster.<group>.<name>.state.<key>.mountOrder` | null or unsigned int | `null` | Position in a shared volume's rendered mount list. |

### Credential options

The same submodule is used by `credentials.<role>`, `connections.<role>.password` and
`connections.<role>.dsn`.

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.cluster.<group>.<name>.credentials.<role>.secret` | str | required | Name of an existing Secret holding the credential. |
| `nixoffice.cluster.<group>.<name>.credentials.<role>.key` | str | required | Key inside that Secret. |

### Read-only reports

| Option | Type | Default | Purpose |
|---|---|---|---|
| `nixoffice.cluster.categories` | attribute set of list of str | computed, read-only | Category to the workloads declared in it. |
| `nixoffice.cluster.namespaces` | attribute set of str | computed, read-only | Declared category to its resolved namespace. |
| `nixoffice.cluster.engineDependencies` | attribute set of attribute set of str | computed, read-only | Workload to role to engine kind. |
| `nixoffice.cluster.externalEngines` | list of str | computed, read-only | Distinct non-embedded engine kinds some workload connects to. |
| `nixoffice.cluster.engineRequirements` | attribute set of attribute set of str | computed, read-only | Workload to role to additional requirement on the engine. |
| `nixoffice.cluster.mustStayAwake` | attribute set of str | computed, read-only | Workload to the background work nothing can wake it for. |
| `nixoffice.cluster.corpora` | attribute set of list of str | computed, read-only | Workload to the directories holding its work. |
| `nixoffice.cluster.splitCorpora` | attribute set of str | computed, read-only | Workloads whose work is split between disk and an engine, and where. |
| `nixoffice.cluster.unauthenticated` | list of str | computed, read-only | Workloads whose software asks nobody for anything. |
| `nixoffice.cluster.slots` | attribute set of unsigned int | computed, read-only | Workload to the slot it claims. |
| `nixoffice.cluster.clusterSlots` | attribute set of unsigned int (factory) | computed, read-only | Factory-provided view of the claimed slots. |
| `nixoffice.cluster.renderedByGrammar` | list of str (factory) | computed, read-only | Workloads rendered through the `nixk3s` app grammar. |
| `nixoffice.cluster.renderedDirectly` | list of str (factory) | computed, read-only | Workloads rendered outside the grammar. |
| `nixoffice.cluster.notRendered` | list of str (factory) | computed, read-only | Declared workloads that were not rendered. |

## Checks and tests

`nix flake check` builds three checks for each of `x86_64-linux` and `aarch64-linux`. None is
syntax-only.

| Check | What it verifies |
|---|---|
| `checks.<system>.eval-checks` | 18 assertions in `checks/default.nix`: `lib/resolve.nix` driven with fixture entry tables covering every channel branch, and `modules/nixoffice.nix` evaluated against the real catalogue. It covers pacman/AUR separation, Flatpak as a last resort, per-entry remotes, `unavailableOnNixos` reporting catalogue keys, empty selections, and catalogue deliverability. |
| `checks.<system>.cluster-eval` | 61 named assertions plus 45 declarations that must fail and 10 declarations that must fail as unknown options. It renders the module through the real `nixk3s` grammar and the real `nixidy` renderer, using `examples/all/values.nix` as the control. It checks the empty surface, catalogue integrity, category-to-namespace resolution, derived engine addresses, Secret references, embedded-engine paths, rendered switches, probe shapes, hardening, the report outputs, and the failure messages of the engine, watcher, unsupported-engine and namespace-naming guards. |
| `checks.<system>.cluster-render` | A derivation that parses the manifests produced by the example surface with `yq-go` and asserts them field by field: one container per Deployment and no engine image anywhere; derived engine addresses and Secret references; embedded engines as paths with no host variable; mount paths and backings; `Recreate` for stateful and declared single-writer workloads; namespace placement; public-URL fan-out; numbered and escaped document hosts; rendered background switches; probe budgets; hardening; absence of Secrets, pinned Service addresses and engine objects. |

Run them with `nix flake check`.

CI runs through the shared `ccid` runner. `.ci/jobs.json` declares one `verify` job on the Forgejo
`linux` label, running `bash .ci/run-cached.sh` with the check selection `native,list`.
`.ci/run-cached.sh` accepts `native,eval,list` or `native,list`; `eval` evaluates every declared
system without building it, and `list` reports the available native Nix checks. The workflow is
triggered by pushes to `main`, pull requests and manual dispatch. No ARM derivation is built or
run in CI.

## Integration with sibling repositories

| Direction | Repository | How |
|---|---|---|
| Input of this flake | `nixk3s` | Provides `nixk3s.lib.mkConsumerModule`, the `nixk3s.apps` grammar and the `nixk3s.addressing` band model. The cluster module is constructed from the factory and defines into the grammar. |
| Input of this flake | `nixidy` | Provides the renderer and `nixidy.lib.mkEnv` used by the cluster checks. |
| Reverse dependency | none found | No sibling `nix*` repository lists `nixoffice` as a flake input. |

The host module also refers to `nixarch` for the pacman and AUR package lists it publishes, and
`lib/tools.nix` refers to `nixdev` for document-processing libraries that are out of scope here.
Neither is a flake input.

## Repository layout

| Path | Purpose |
|---|---|
| `flake.nix` | Outputs: `nixidyModules`, `nixosModules`, `systemManagerModules`, `lib.*`, `checks`, `formatter`. |
| `lib/applications.nix` | Cluster catalogue: seven groups, twelve applications, nine categories, five engine kinds. |
| `lib/tools.nix` | Host catalogue: one entry per selectable tool, with its name on each channel. |
| `lib/resolve.nix` | Pure selection-to-channel functions. |
| `modules/cluster.nix` | Cluster surface: translates declarations into `nixk3s.apps` and renders nothing itself. |
| `modules/nixoffice.nix` | Host policy: the group options and the selection surface. |
| `modules/nixos.nix` | NixOS backend: installs selections via `environment.systemPackages`. |
| `modules/arch.nix` | system-manager backend: imports the host options and publishes package lists. |
| `examples/all/values.nix` | Placeholder surface used as the control by `cluster-eval` and as the input to `cluster-render`. |
| `checks/` | The three checks described above. |
| `experiments/` | Two scripts that check facts about the world: nixpkgs attribute forcing and registry coordinates. |
| `studies/` | Written findings referenced from the catalogue and module comments. |

## Licence

Outbound licence is `MIT OR Apache-2.0`. See `LICENSE-MIT` and `LICENSE-APACHE`; every source file carries `SPDX-License-Identifier: MIT OR Apache-2.0`.
