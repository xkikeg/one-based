# Change Log

## [Unreleased] - ReleaseDate

### Added

### Changed

### Fixed

## [1.0.1] - 2026-12-01

### Changed

* Minimum supported Rust version is now 1.85.0 (was 1.83.0).
* Edition is now 2024 (was 2018).
* `Cargo.toml` now lists the repository, readme and categories, so crates.io shows them.

## [1.0.0] - 2026-01-13

### Changed

* Major release. Exactly the same as version 0.4.1.

## [0.4.1] - 2026-01-13

### Fixed

* Corrected document bugs coming from macro expansion.

## [0.4.0] - 2026-01-13

### Added

* Added associated constants.
* Added `checked_add`, `saturating_add` methods.

### Changed

* Use `self` instead of `&self` for `as_*_based` methods.

## [0.3.1] - 2026-01-13

### Added

* Added associated constants `BITS`, `MIN` and `MAX`.

### Changed

### Fixed

## [0.3.0] - 2026-01-12

### Changed
* Uses `Option` instead of `Result`, removed `OneBasedError`.
  This is due to the following reasons.
  1. `Result` mixes up two failure modes unnecessarily.
     `OneBasedU*::from_zero_based` never fails on zero,
     `OneBasedU*::from_one_based` never fails on MAX.
     However, using Result would mix up and might give false sense that
     two API might fail with both reasons.
  2. `Option<OneBased*>` is exactly the same as the underlying integer,
     while `Result<OneBased*, OneBasedError>` would be definitely larger.
     Using `Option` is therefore an optimization.
  3. Currently, `Option::unwrap` is `const` while `Result::unwrap` isn't.

## [0.2.2] - 2025-07-30

### Added

* Added `From` and `TryFrom` from/to `OneBasedUsize` type.

## [0.2.1] - 2025-07-29

### Added

* Added unsafe `from_*_based_unchecked` variants.
* Added `From` and `TryFrom` between `OneBasedU*` types.

### Changed

* All functions are now marked as `const`.

## [0.2.0] - 2025-07-28

### Changed

* Now the library is `no_std`.

## [0.1.0] - 2025-07-28

### Added

* First release.
