# Changelog

## Unreleased

### Changed

- Uses [flare](https://github.com/ehsanmok/flare) and [json](https://github.com/ehsanmok/json) themselves, in place of the `flare_mlake` and `json_mlake` builds of them: an environment that lists those two must list `flare` and `json` instead. flare is pinned to [ehsanmok/flare#52](https://github.com/ehsanmok/flare/pull/52) until it's in a release, and json is v0.5.0 with a fix that lets programs build for `x86-64-v3`.

## 0.2.9 - 2026-12-26

### Changed

- Calls C through the [`libc`](https://github.com/magmalake/libc.mojo) package, which flare, json and threads use too.
- Pins flare_mlake 0.16.5, json_mlake 0.6.6, threads-mojo 0.8.0.

## 0.2.8 - 2026-12-25

### Changed

- Pins json_mlake 0.6.5, flare_mlake 0.16.4.

## 0.2.7 - 2026-12-24

### Changed

- Pins flare_mlake 0.16.3.

## 0.2.6 - 2026-12-24

### Changed

- Pins threads-mojo 0.7.6, flare_mlake 0.16.2.

## 0.2.5 - 2026-12-21

### Changed

- Builds with pixi-build-mojo 0.3, pinned to `0.3.*`. The package stays a
  precompiled `.mojoc` (`pkg.format = "precompiled"`); 0.3 would otherwise
  ship the sources as a noarch package and reject `pkg.extra-args`.
- Pins threads-mojo 0.7.5 and flare_mlake 0.16.1.

## 0.2.4 - 2026-12-19

### Changed

- Pins flare_mlake 0.16.0, json_mlake 0.6.4, threads-mojo 0.7.4.

## 0.2.3 - 2026-12-02

### Changed

- Pins flare_mlake 0.15.3, json_mlake 0.6.3, threads-mojo 0.7.3.

## 0.2.2 - 2026-11-26

### Changed

- Pins flare_mlake 0.15.2, json_mlake 0.6.2, threads-mojo 0.7.2.

## 0.2.1 - 2026-11-25

### Changed

- Pins flare_mlake 0.15.1, json_mlake 0.6.1, threads-mojo 0.7.1.

## 0.2.0 - 2026-11-20

### Changed

- Pins flare_mlake 0.15.0, json_mlake 0.6.0, threads-mojo 0.7.0.

## 0.1.5 - 2026-11-17

### Changed

- Pins flare_mlake 0.14.2.

## 0.1.4 - 2026-11-14

- Built against json_mlake 0.5.1 and flare_mlake 0.14.1, the patch releases
  whose packages record their real versions and whose flare.mojoc is built
  against json_mlake 0.5.1. The stable environment and the CI checkouts pin
  the same revisions.

## 0.1.2 (2026-11-03)

- Built against flare_mlake 0.13.2, which declares `fcntl` variadic as dista
  and orca do, so a Linux program can link k8s (and flare's client) beside
  dista. The stable environment and the CI checkouts pin the same revision.

## 0.1.1 (2026-11-03)

- Built against flare_mlake 0.13.1 and json_mlake 0.4.3, the releases whose
  shims are found without `CONDA_PREFIX` and raise an Error instead of
  aborting when missing. The stable environment and the CI checkouts pin
  the same revisions.

## 0.1.0 (2026-11-03)

The first release, what [orca](https://github.com/magmalake/orca.mojo) uses to
run each pipeline run on its own dista cluster.

- **Config:** in a pod from its service account's token and CA; otherwise
  from a kubeconfig (`KUBECONFIG` or `~/.kube/config`): a server and its CA,
  and a client certificate and key, a token or a token file. The YAML reader
  takes the block style `kubectl` and `kind` write.
- **Client:** `create`, `get`, `delete`, `list` and `delete_all` by label
  selector, and `watch` read as JSON lines, for Pods, Jobs and Services in a
  namespace; `logs` for a pod's log. Manifests go in as JSON text and objects
  come back as json's `Value`. An answer that isn't 2xx raises with the
  API's message; `get` and `delete` answer None and False for a 404.
