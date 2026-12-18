# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Hosts carry the lab prefix: `rd-vault.apps-crc.testing`,
  `rd-vault-seal.apps-crc.testing` and `rd-keycloak.apps-crc.testing`
  (`doors.apps-crc.testing` stays). Shift Gear's Routes use the unprefixed
  names on the same cluster, and OpenShift admits only the oldest Route per
  host. Certificates, the Keycloak hostname and issuer, the OIDC redirect URIs
  and every script follow; rebuild once with `make reset` and `make up`.

### Fixed

- Shared cluster with Shift Gear: `make up` uses an existing `vault-secrets-operator`
  Subscription instead of applying its own over it, and `make reset` removes the
  operator only when it is red_doors' and no VaultConnection or VaultAuth exists
  outside `rd-*` (Shift Gear owns it when both run; its D19).
- `make up` on a recreated cluster (new CRC VM, same `.secrets/`): a fresh main
  Vault now moves the previous Terraform state aside, so the door-5 PKI chain
  is issued again instead of staying "created" in stale state.
- Step 10 re-seeds the `vault_admin` password when Postgres or Vault lost it,
  instead of trusting the rotation marker on the Mac.
- `make ui-test`, `ui-test-failover` and `ui-screens` install the UI packages
  and Playwright's Chromium first (`npm ci` again only when the lockfile changes).
- Step 1 after a stopped CRC: carries on when `crc start` times out on a
  post-start step but the cluster is running, and waits for every cluster
  operator before step 4's first `helm upgrade --wait`.
- A failed `helm upgrade` prints helm's last lines instead of hiding them.
- Troubleshooting: stale registry pull token after a sleep (`ImagePullBackOff`).

### Changed

- Runs on CRC 2.65 / OpenShift 5.0.0.

## [1.0.0] - 2026-10-07

### Added

- OpenShift Local (CRC 2.64 / OCP 4.22) estate: six `rd-*` namespaces,
  NetworkPolicies, `restricted-v2` workloads, in-cluster builds.
- Vault Enterprise 2.1: in-cluster seal Vault (Transit auto-unseal) and a
  3-node Raft cluster; TLS with a project CA; `make vault-*`.
- Terraform for namespace `red-doors`: auth methods, engines, per-door
  policies, control group + Sentinel EGP, audit devices, API identity.
- Identity stack: OpenLDAP (built in-cluster) + Keycloak + Vault OIDC.
- PostgreSQL with Vault dynamic credentials; merger ciphertext (Transit);
  Vault Secrets Operator for door 7.
- Seven door openers and the eight doors.
- API (Express 5) with its own Vault identity, socket audit collector,
  OpenAPI contract, unit tests and a 39-check live smoke test.
- UI (Nuxt 4 SPA + BFF) in the Vault daylight glass design: corridor,
  door pages, decision panel, approvals, audit, cluster.
- `make up` / `down` / `verify` / `reset`, resilience scenarios 01–06.
- Playwright journeys + axe WCAG 2.1 AA gate (`make ui-test`).
- Documentation: getting started, architecture, doors, demo guide,
  operations, troubleshooting, security model.

### Fixed

- API database credentials renew against the wall clock and re-mint on a
  refused login (host sleep no longer breaks the API).
