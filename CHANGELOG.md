# Changelog

## Unreleased

- Set the version to 1.1.0. The `v1.0.0` release holds only a README and
  repository settings, so 1.1.0 will be the first release with the collection.
- Preserve the public policy entry point and `firewall_*` variables through the
  canonical firewall role.
- Lock CI tooling, isolate public PR runners, and add selective Sonar analysis.

## 0.1.0

- Initial policy abstraction and nftables implementation with staged validation,
  backup, rollback, and an Ubuntu/Debian Molecule scenario.
