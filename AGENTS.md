# api-server

## Cursor Cloud specific instructions

This repository is currently a placeholder: the only tracked file is `README.md` and there is no
application code, dependency manifest, service definition, or test/lint/build tooling yet.

- There is nothing to build, run, or test until real source code is added.
- The startup update script is intentionally guarded: it auto-detects common manifests
  (`package.json` + lockfile, `requirements.txt`, `pyproject.toml` w/ `uv`, `go.mod`, `Cargo.toml`)
  and installs dependencies only if the corresponding file exists. It is a safe no-op while the repo
  is empty, so it does not need to be updated the moment code is introduced.
- When the project gains real code, document its concrete run/test/lint/build commands here
  (and add any non-obvious startup caveats), and extend or replace the guarded update script as needed.

Available toolchains in the VM: Node 22 + npm 10, Python 3.12, Go 1.22, Rust/Cargo 1.83, Java 21.
