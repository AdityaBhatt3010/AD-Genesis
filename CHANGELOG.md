## [1.1.1] - 2026-11-30

### Fixed
- Corrected DNS Domain and BaseDomain variable handling in `genAD.ps1`.
- Refined domain-related values used during SPN registration and removal.

### Improved
- Updated Kerberoastable service-account username handling to retain the complete configured account name.

### Documentation
- Added Kerberoasting Proof of Concept (PoC).
- Expanded README with Kerberoasting implementation, configuration, SPN management, and verification details.

## [1.1.0] - 2026-11-30

### Added
- Kerberoastable service account support.
- SPN registration during user provisioning.
- SPN removal during user deprovisioning.

### Improved
- Domain name handling with separate DNS and short-domain variables.

## [1.0.0] - Initial Stable Release

- Initial AD Genesis implementation.
- JSON-driven Active Directory provisioning.
- Domain user and security group management.
- Multi-workstation local administrator assignments.
