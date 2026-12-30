# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Remove source-tree and manifest inventories from the architecture guide.

- Define provider-neutral typed access to NoSQL collection repositories through the shared
  `orbit-data` CRUD contract, with database-scoped resource lifecycle.
- Keep query languages, transactions, indexes, consistency, collection behavior, and native client
  management explicit on provider adapters rather than implying cross-provider equivalence.
