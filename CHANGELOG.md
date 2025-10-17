# Changelog

All notable changes to this project will be documented in this file.

---

## [v0.2.0] - 2025-10-15
### Added
- **Independent Viralrecon version** of `mixedAssembly`.
- Removed **IRMA** consensus sequences; the module now performs the same mixed assembly but the IRMA CONSENSUS is replaced MAPPING CONSENSUS (neither of those processes were performed by this package, they are only part of the expected imput).
- Integrated improved handling of priors for robust consensus generation.

### Changed
- Workflow logic refactored to work as a standalone tool or as a subworkflow inside Viralrecon.
- Code modularization for improved reproducibility and maintainability.

---

## [v0.1.4] - 2025-09-??
### Description
- **IRMA-based version**, developed for internal use.
- Combines mapping-based and de novo assemblies using IRMA and ABACAS outputs as input.
- Original proof-of-concept for mixed consensus generation.

### Notes
- This version remains stable and functional for users who still rely on IRMA outputs.
- It will no longer receive feature updates, but bug fixes may be applied if needed.

---

## Versioning policy
The project follows **semantic versioning**:
- `MAJOR` → Incompatible API changes.
- `MINOR` → New features, backward-compatible.
- `PATCH` → Bug fixes, minor updates.
