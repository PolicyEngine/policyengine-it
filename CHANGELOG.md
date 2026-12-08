# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.17.0] - 2026-12-08 03:28:12

### Changed

- Require Python 3.11 or later.

## [0.16.3] - 2026-10-12 20:10:50

### Changed

- Publish to PyPI with trusted publishing (OIDC) from the pypi environment instead of a stored API token.

## [0.16.2] - 2026-04-28 00:36:01

### Changed

- Updated GitHub Actions workflows for Node 24-compatible action runtimes.

## [0.16.1] - 2026-04-18 00:09:54

### Changed

- Migrated push workflow from the expired POLICYENGINE_GITHUB PAT to a short-lived GitHub App token.

## [0.16.0] - 2024-07-09 14:36:49

### Added

- Low-income bonus value for universal allowance

## [0.15.0] - 2024-07-09 03:55:11

### Added

- Single and Universal Allowance for Dependent Children

## [0.14.1] - 2024-07-08 21:40:59

### Fixed

- Calculation of dependent spouse credit now uses parameterized values correctly
- Various formatting fixes
- Calculations involving enums now correctly reference said enum value

## [0.14.0] - 2024-07-08 02:38:15

### Added

- Inclusion check program

## [0.13.0] - 2024-07-08 01:34:14

### Added

- Dependent child credit program

## [0.12.0] - 2024-07-05 06:44:16

### Changed

- Fixed how Shepherd Fund is included in model

## [0.11.0] - 2024-07-05 05:53:48

### Added

- Industrial Company Managers' Pension Fund (mandatory contributions)

## [0.10.0] - 2024-07-05 05:31:26

### Added

- Fondo Assistenza Sanitaria Industria (FASI)

## [0.9.0] - 2024-07-05 05:07:01

### Added

- Shepherd Fund (base contribution only)

### Changed

- Replaced unnecessary np.where calls in eligibility checks

## [0.8.0] - 2024-07-05 04:49:43

### Added

- Mario Besusso Fund

## [0.7.1] - 2024-07-05 03:54:38

### Changed

- Replace if/then with np.where for Mario Negri Fund calculation

## [0.7.0] - 2024-07-05 03:49:47

### Added

- Dependent spouse tax deduction

## [0.6.1] - 2024-07-04 04:28:27

### Added

- Mario Negri Fund

## [0.6.0] - 2024-07-04 03:38:18

### Added

- National insurance contributions

## [0.5.2] - 2024-07-04 02:43:03

### Added

- Low-income non-refundable tax credit

## [0.5.1] - 2024-07-04 00:08:04

### Added

- Employment categories

## [0.5.0] - 2024-07-03 23:59:31

### Added

- Income tax calculation

## [0.4.0] - 2024-07-03 20:47:26

### Added

- Employment income

## [0.3.0] - 2024-07-03 01:44:38

### Added

- Handling of dependents and household units.

## [0.2.0] - 2024-07-02 22:01:27

### Added

- GitHub Actions

## [0.1.0] - 2024-07-02 00:00:00

### Added

- README, config files



[0.17.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.16.3...0.17.0
[0.16.3]: https://github.com/PolicyEngine/policyengine-it/compare/0.16.2...0.16.3
[0.16.2]: https://github.com/PolicyEngine/policyengine-it/compare/0.16.1...0.16.2
[0.16.1]: https://github.com/PolicyEngine/policyengine-it/compare/0.16.0...0.16.1
[0.16.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.15.0...0.16.0
[0.15.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.14.1...0.15.0
[0.14.1]: https://github.com/PolicyEngine/policyengine-it/compare/0.14.0...0.14.1
[0.14.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.13.0...0.14.0
[0.13.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.12.0...0.13.0
[0.12.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.11.0...0.12.0
[0.11.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.10.0...0.11.0
[0.10.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.9.0...0.10.0
[0.9.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.8.0...0.9.0
[0.8.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.7.1...0.8.0
[0.7.1]: https://github.com/PolicyEngine/policyengine-it/compare/0.7.0...0.7.1
[0.7.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.6.1...0.7.0
[0.6.1]: https://github.com/PolicyEngine/policyengine-it/compare/0.6.0...0.6.1
[0.6.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.5.2...0.6.0
[0.5.2]: https://github.com/PolicyEngine/policyengine-it/compare/0.5.1...0.5.2
[0.5.1]: https://github.com/PolicyEngine/policyengine-it/compare/0.5.0...0.5.1
[0.5.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.4.0...0.5.0
[0.4.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.3.0...0.4.0
[0.3.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.2.0...0.3.0
[0.2.0]: https://github.com/PolicyEngine/policyengine-it/compare/0.1.0...0.2.0

