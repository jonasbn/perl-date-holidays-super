# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`Date::Holidays::Super` is a small CPAN distribution: a base class that
`Date::Holidays::*` calendar modules inherit from.

## Commands

Run these from the repository root (the tests rely on `use lib qw(t)`).

```sh
prove -l t/                  # tests
prove -lv t/is_holiday.t     # a single test file, verbose

dzil test --all              # what CI runs: tests plus author and release tests
dzil build                   # build the distribution (also rewrites README.md)
dzil listdeps --author --missing | cpanm   # install missing dependencies

perlcritic --profile t/perlcriticrc lib    # severity 1; the test files do not pass it
perltidy --profile=.perltidyrc lib/Date/Holidays/Super.pm   # prints to stdout

zizmor .github/workflows     # also run in CI
```

## Architecture

The whole library is `lib/Date/Holidays/Super.pm`, with no runtime
dependencies. It defines the interface contract that `Date::Holidays` and the
national calendar modules depend on, so changes to signatures or return values
break downstream code:

- `is_holiday(year => ..., month => ..., day => ...)` returns true/false; the
  base class returns `0`.
- `holidays(year => ...)` returns a hash reference of `MMDD` => local holiday
  name; the base class returns an empty one.

Subclasses override these and may accept extra arguments.
`Date::Holidays::Abstract` is the alternative that requires implementations
instead of providing defaults.

The base class has no constructor: subclasses supply their own `new`, as
`t/TestModule.pm` does. The tests exercise the base class only through that
subclass.

`holidays` is written as `return \%;;`, which returns a reference to the global
hash `%;` rather than a new hash. Every call returns the same reference, so
anything a caller adds to it shows up in later calls.

## Build and release

- `README.md` is generated from the POD in `Super.pm` by
  `ReadmeAnyFromPod`. Edit the POD, not the README, including the badges in the
  `=begin markdown` block.
- The version is set in `dist.ini`; `OurPkgVersion` injects it at the
  `# VERSION` comment. The POD's `VERSION` section is maintained by hand.
- Dependencies are declared in `cpanfile`.
- Release notes go in `Changes`, which the release tests validate against the
  `CPAN::Changes` format.
- `Gemfile` and `_config.yml` serve only the GitHub Pages site.

## CI and contributions

- The `dzil test --all` workflow runs on `push` and a schedule, not on
  `pull_request`, so pull requests from forks get no test run.
- GitHub Actions are pinned to commit SHAs with a version comment, checkouts use
  `persist-credentials: false`, and permissions are kept minimal.
- Pull requests target `master` and follow `.github/PULL_REQUEST_TEMPLATE.md`.
