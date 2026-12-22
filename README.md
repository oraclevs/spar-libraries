# Spar libraries

This repository holds the Spar standard library, six experimental packages, and the native Rust SDK used by `spar-tcp`. The four package check scripts and the HTTP/HTTPS integration tests pass with Spar 0.6.4-beta.1 on Linux x86_64 GNU. The six individual package branches still contain older package snapshots and are not compatible with this beta.

- `stdlib/` is the source tree installed at `$SPA_HOME/stdlib` or `$XDG_DATA_HOME/spar/stdlib`. Spar embeds its standard library for execution; these files give installed tools matching source paths for navigation and diagnostics.
- `packages/` contains `spar-args`, `spar-log`, `spar-web`, `spar-tcp`, `spar-http-server`, and `tester`. Each directory has its own `SparManifest.spar` manifest. Local dependencies point to sibling directories.
- `sdk/` contains `spar-native-sys`, `spar-native-macros`, and `spar-native`. They are needed to rebuild the TCP native module and to build Spar from source.

The beta source installer in `oraclevs/sparsh` clones this repository. It installs the standard library sources and the packages under the Spar data directory. Project dependencies remain in Spar's package manager: declare them with `spar add` and resolve them with `spar install`.

For the current beta, use the package sources installed by the Sparsh source installer or clone this repository's `beta-2026-12` branch and add a local package path. For example:

```sh
spar add args "path:$HOME/.local/share/spar/libraries/spar-args"
spar add tcp "path:$HOME/.local/share/spar/libraries/spar-tcp"
```

The existing `spar-args`, `tester`, `spar-log`, `spar-web`, `spar-tcp`, and `spar-http-server` branches use the older `spar.package.spar` layout. Do not install those branches with Spar 0.6.4-beta.1. The current package manifests and tests live in this repository's `beta-2026-12` branch. Publishing updated individual branches is a separate operation after the beta repository PR is reviewed. `scripts/sync-package-branches.sh` prepares snapshots in dependency order; each resulting public branch still needs its own install and test check before it is advertised.

The source installer builds the TCP native module for the host before installing the packages. A direct GitHub checkout of the `spar-tcp` branch needs `build-package.sh` before native imports can run. Its TLS integration test generates a localhost certificate at test time with OpenSSL.
