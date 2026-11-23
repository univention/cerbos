# Univention notes

This branch holds the Univention patches on upstream Cerbos.
Guardian builds Cerbos from it as its `cerbos/` submodule.
For patch work, upgrades and releases, see
[README.dev.md](https://git.knut.univention.de/univention/dev/projects/authorization-engine/guardian/-/blob/main/README.dev.md) in Guardian.
The upstream `README.md` remains the reference for Cerbos itself.

## Changes to Cerbos

- The `ldapDN()` and `ldapDNList()` functions for conditions
  compare LDAP DNs.
  For the functions, the LDAP schema that they read from the engine globals,
  and the upstream files that they change,
  see [LDAP DN functions](univention/ldap-dn.md).
- The `requestItemsMax` constant in the `internal/server/conf.go` file
  is 4,000, where upstream has 500.
  It's the upper bound for the `maxActionsPerResource`
  and `maxResourcesPerRequest` settings.
