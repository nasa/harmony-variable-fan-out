# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [v0.0.2] - 2026-11-23

### Changed

- Variables found on the input Harmony Message are now fanned out with the `harmony:variable` property.

> [!IMPORTANT]
> This change has the ability to now cause a failure in a request based on Harmony's 75% failure cancellation policy. By fanning out every requested variable in a request, if 75% of those varaibles produce errors, Harmony will cancel any remaining request and report the entire request as a failure.
> In the past a request could have many different outcomes based on the list of input variables passed to net2cog. Some variables could be silently skipped showing a successful run returning only variables were processed. Other requests could fail the entire job completely returning no results.
> All of the fanned out requests that include variables that would have been silently skipped before, will now include a failed job, but in general the request will return `complete_with_errors` as long as more than 75% of the variables requested are convertable.

## [v0.0.1] - 2026-10-20

### Added

- Initial codebase that implements Harmony's Fan Out Service container, tests, docker builds, and CI/CD.

[v0.0.2]: https://github.com/nasa/harmony-variable-fan-out/releases/tag/0.0.2
[v0.0.1]: https://github.com/nasa/harmony-variable-fan-out/releases/tag/0.0.1
