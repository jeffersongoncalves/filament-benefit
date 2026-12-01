# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased](https://github.com/jeffersongoncalves/filament-benefit/commits/3.x/compare/3.1.1...3.x)

### Added

- `FilamentBenefitPlugin` with `BenefitResource` for Filament v5.
- Translatable `name`/`description` fields via `jeffersongoncalves/filament-translatable`.
- Config-based resource override (`filament-benefit.resources.benefit`) and navigation group.

## [3.1.1](https://github.com/jeffersongoncalves/filament-benefit/commits/3.x/compare/3.1.0...3.1.1) - 2026-12-01

### Fixed

- Filament's `TextInput` now validates `string`: the slug generated from the name is a plain string (`Str::slug()` instead of a `Stringable`), and the verify action prefills `subject_id` as a string. Editing records / verifying requests no longer fails validation.

## [3.1.0](https://github.com/jeffersongoncalves/filament-benefit/commits/3.x/compare/3.0.0...3.1.0) - 2026-09-23

### What's new

- **Translations:** 17 new locales (ar, az, de, es, fa, fr, hi, it, ja, nl, pl, pt, ru, tr, uk, uz, zh_CN). (#21)

Thanks to @Elvin-Qulizade (Elvin Qulizada) for the i18n initiative behind these translations — first contributed in jeffersongoncalves/filament-scanner-guard#2 and now rolled out across the Filament plugins. He is credited as co-author.

### What's Changed

* docs: add Buy Me a Coffee sponsor link by @jeffersongoncalves in https://github.com/jeffersongoncalves/filament-benefit/pull/1
* chore: add GitHub Sponsors to FUNDING.yml by @jeffersongoncalves in https://github.com/jeffersongoncalves/filament-benefit/pull/4
* ci: standardize update-changelog workflow (3.x) by @jeffersongoncalves in https://github.com/jeffersongoncalves/filament-benefit/pull/10
* ci: standardize dependabot config by @jeffersongoncalves in https://github.com/jeffersongoncalves/filament-benefit/pull/11
* chore(deps): bump the actions-deps group with 3 updates by @dependabot[bot] in https://github.com/jeffersongoncalves/filament-benefit/pull/13
* ci: standardize dependabot config by @jeffersongoncalves in https://github.com/jeffersongoncalves/filament-benefit/pull/15
* ci: standardize tests workflow (3.x) by @jeffersongoncalves in https://github.com/jeffersongoncalves/filament-benefit/pull/18
* feat(i18n): add translations (3.x) by @jeffersongoncalves in https://github.com/jeffersongoncalves/filament-benefit/pull/21

**Full Changelog**: https://github.com/jeffersongoncalves/filament-benefit/compare/3.0.0...3.1.0

## [3.0.0](https://github.com/jeffersongoncalves/filament-benefit/commits/3.x/compare/3.x...3.0.0) - 2026-08-30

Filament v5 support. Filament admin UI (CRUD) for jeffersongoncalves/laravel-benefit.
