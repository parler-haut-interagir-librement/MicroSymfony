# Changelog

All notable changes to this template are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). The template follows the releases of
[strangebuzz/MicroSymfony](https://github.com/strangebuzz/MicroSymfony); its own changes are listed here.

## [Unreleased]

The next version is 8.2.5.

### Changed

- The version follows the other templates of PHIL, released together: nothing else changes in this one.

## [8.2.4] - 2026-12-29

### Security

- The floor of `league/commonmark` rises to 2.12, the version that fixes the denial of service of its Embed extension
  (GHSA-5gh6-chcf-gvwv, medium), and `nette/utils` before 4.1.7 is refused (GHSA-hccp-p4jh-xqp3, low).
- The development tools of `vendor-bin/twig` refuse `nette/php-generator` before 4.2.7 (GHSA-gf66-crvh-w4mc, high) and
  `nette/utils` before 4.1.7.

## [8.2.3] - 2026-12-26

### Security

- The floors of `twig/twig` (3.32.1) and `league/commonmark` (2.11.1) rise to the versions that fix their latest
  advisories, CVE-2026-156287 of Twig among them, and `composer audit` of the lock file is back to zero.
- `vendor-bin/twig` refuses `nette/php-generator` before 4.2.5 (GHSA-mp5c-9gfw-hcpj), a development tool only.
- The development tools of `vendor-bin/` refuse the versions that carry an advisory: `twig/twig` before 3.32.1
  (CVE-2026-156285 to CVE-2026-156288) in `twig`, `symfony/http-client` before 8.2.2 in `biome`, `symfony/serializer`
  before 8.2.2 in `composer-unused` and `colinodell/json5` before 3.1 in `infection`.

## [8.2.2] - 2026-12-18

### Added

- Symfony AI Mate in development: `symfony/ai-mate`, `symfony/ai-symfony-mate-extension` and
  `symfony/ai-monolog-mate-extension` (`^1.0@beta`) in `require-dev`, `mate/` initialised, the skills of the extensions
  in `.agents/skills/` (linked from `.claude/skills/`) and the managed block of `AGENTS.md`, imported by `CLAUDE.md`.
  The README and its French mirror describe it under "Tasks".
- `castor template:drift`: clones the template, or reads a checkout given to it, at the branch or tag of `--ref`, and
  lists the tooling files that the project changed or lacks (`.github/workflows`, `docker`, `vendor-bin` and the
  configurations of the gates), then the Composer constraints that differ from those of the template. It fails when it
  finds a drift, so that a scheduled job of the continuous integration of a project signals it.
- The README and its French mirror gain an "Upgrading from the template" section, the checklist for taking a new version
  of the template, and their "Requirements" name Composer 2.11 or later: the 2.2 LTS branch gets no fix after
  2026-12-31.
- `doc/extension-points.md` and its French mirror name the tooling files that `castor template:drift` watches: a
  change made to them on purpose is noted.

### Security

- The floors of the components and bundles touched by the advisories of 2026-12-16 rise to their fixed versions
  (Symfony 8.2.2, UX Turbo 3.9.1), and `composer audit` of the lock file is back to zero.

## [8.2.1] - 2026-12-11

### Added

- Precompressed assets: in prod, `asset-map:compile` writes the Brotli, Zstandard and gzip copies of each compiled
  file at the strongest level, `config/packages/asset_mapper.yaml` listing the three formats so that a missing
  `brotli` or `zstd` command stops the build instead of leaving a warning. `symfony/process`, which runs the two
  commands, moves from `require-dev` to `require`. `docker/Dockerfile` installs both commands, and `docker/Caddyfile`,
  copied over the Caddyfile of the FrankenPHP image, serves the copies of a compiled file with
  `file_server { precompressed br zstd gzip }`, the rest going to `php_server` as before. `castor assets:precompressed`
  compiles the assets for prod and fails when a `.js` or `.css` file lacks one of its three copies; the new `assets`
  job of the continuous integration runs it. `doc/precompressed-assets.md` and its French mirror, listed in the README,
  describe the build, the web server, a check with `curl` by `Accept-Encoding`, and the proxies to trust
  (`SYMFONY_TRUSTED_PROXIES`, unset: none).
- `doc/extension-points.md` and its French mirror: what an application built from the template changes first, where
  it lives, and what the rest of the template expects of it. The README gains a "Documentation" section that lists it,
  its "Requirements", "Contributing" and "License" headings lose their emoji so that `phil-dev check-docs` finds them,
  and its licence section names the holder, a Parler Haut Interagir Librement project.

### Changed

- Symfony 8.2.1 in the lock, its first maintenance release, the requirements kept at `^8.2`: among its fixes, a `$`
  in the path of an `access_control` entry or a firewall no longer matches before a trailing newline, and the
  comparison constraints of the Validator refuse a value they cannot compare instead of letting it pass.
- `ContainerTest` loads only the classes of the `App\` namespace before it looks for the services of `src/`: Symfony
  8.2.1 registers `UploadedFileDenormalizer`, whose interface comes from the Serializer, which the template leaves
  out, and loading it failed the test.
- The `/stimulus` page is declared with the `template:` key of Symfony 8.2 in `config/routes.yaml`, instead of
  `TemplateController` and its `template` default.

### Security

- `twig/markdown-extra` is required at `^3.31.1`, the release that fixes GHSA-cxp7-29fv-2j25.
- The image of `docker/Dockerfile` is to be built again, with `docker compose build --pull`, so that its floating tag
  `dunglas/frankenphp:1-php8.5` takes FrankenPHP 1.14.1, a security release that embeds the Mercure hub 1.1.7.
  `FRANKENPHP_CONFIG` in `compose.yaml` declares the worker by its `file`, without a `match` rule, builds no `root` from
  the request, and OPcache's JIT stays off: none of the three advisories of FrankenPHP (GHSA-2v8j-j26h-cpx5,
  GHSA-h69m-723r-5w86, GHSA-hg2f-3j3f-v3r3) reaches the template as it is shipped.

### Fixed

- Rector: PHPStan is held at 2.3.x in `vendor-bin/rector`, because PHPStan 2.4.0 crashes Rector 2.9.2
  (`array_values(null)` in `PhpDocNodeResolver`, on type aliases).

## [8.2.0] - 2026-11-29

### Added

- `symfony/panther` 2.4 as a development requirement, its `ServerExtension` in `phpunit.dist.xml` and its variables in
  `.env.test`: the E2E suite opens the Stimulus page in Chrome on `localhost`, types a title and waits for the slug
  that the `api` controller fetches from the slug endpoint, which proves that the JavaScript of the page runs.
  `castor test:e2e` runs it alone, with Chrome and chromedriver on the `PATH`; `/drivers/` is ignored by git.

### Changed

- Symfony 8.2.0, its stable release, instead of its release candidate: the Symfony components required at `^8.2`, kept
  on 8.2 by `extra.symfony.require`.
- The E2E suite is left out of the `suites` of `PHIL_CASTOR`, so `castor test`, `castor coverage`, `castor ci` and the
  continuous integration need no browser.

### Removed

- `AppControllerTest`, the kernel test that stood in the E2E suite until Panther was installed; the home page stays
  tested by `HomeActionTest`.

## [8.2.0-RC2] - 2026-11-26

### Added

- `RouteSmokeTest` in the functional suite, from `Phil\DevTools\Testing\RouteSmokeTesting`: every GET route answers
  under 500, a new route included as soon as it exists.
- `castor test:suite <name>`, one suite of `phpunit.dist.xml` by its name.

### Changed

- `castor.php` imports the common tasks of `phil/dev-tools` (`vendor/phil/dev-tools/resources/castor/tasks.php`) and
  sets the suites and the coverage threshold in its `PHIL_CASTOR` constant; it keeps only the template's own tasks:
  the servers of the Symfony binary and Docker Compose, `go-prod`, `go-dev`, `purge` and `check-requirements`. The
  task names, and the ones the README and the GitHub Actions workflow call, stay the same. `test:coverage` reads the
  percentage of covered lines itself: `bin/coverage-checker.php` is gone, and PHPUnit writes its output without colors.
- `phil/dev-tools` ^0.2.1@alpha.
- Every requirement of `composer.json` and of `vendor-bin/*/composer.json` at its latest minor release: the Symfony
  components at `8.2.*`, `symfony/ux-turbo` and `symfony/stimulus-bundle` ^3.8, `twig/twig`, `twig/extra-bundle` and
  `twig/markdown-extra` ^3.31, `league/commonmark` ^2.10, `symfony/flex` ^2.12, `symfony/monolog-bundle` ^4.1,
  `symfony/cache-contracts` ^3.8, PHPUnit ^13.4, ParaTest ^7.30, `symfony/maker-bundle` ^1.68, Infection ^0.35,
  Rector ^2.9, Psalm ^7.21, composer-normalize ^2.59, Twig-CS-Fixer ^4.2, TwigStan ^0.2.8 and composer-unused ^0.9.9.
- The configuration back in YAML: `config/packages/*.yaml` with `when@dev`, `when@test` and `when@prod` blocks,
  `config/routes.yaml`, `config/routes/*.yaml` and `config/services.yaml`; only `config/bundles.php` and
  `config/preload.php` stay PHP. `castor lint:yaml` checks `config/` too.

## [8.2.0-RC1] - 2026-11-25

### Added

- The application of strangebuzz/MicroSymfony 8.1.1, up to its commit of 2026-09-02, without a database: the form,
  the slug API, the Stimulus examples, the custom error template and the five test suites. Doctrine comes with
  WebSymfony.
- Symfony 8.2 from its first release candidate, on PHP 8.5 or later, every other dependency at its latest version.
- `composer create-project phil/microsymfony`: the package is of type `project`.
- Tasks run by Castor only: tests by suite, coverage and its threshold, mutation testing, every lint, every fixer, the
  local continuous integration, the git hooks, the Symfony binary's server and Docker Compose. The aggregate tasks
  reduce the exit codes of their steps to 0 or 1.
- The quality gates of `phil/dev-tools`, each tool in its own `vendor-bin/` directory: PHP-CS-Fixer, PHPStan at the
  maximum level with its extensions, Rector, Arkitect, Deptrac, Twig-CS-Fixer, Biome, the dependency analysis,
  `composer audit`, composer-unused, composer-normalize, CaptainHook and Infection.
- Tests that name what they cover with `#[CoversClass]` or `#[CoversNothing]`; PHPUnit fails on a deprecation, a
  notice or a warning.
- `compose.yaml`: FrankenPHP in worker mode, with its workers restarted when a file changes.
- A GitHub Actions workflow: security, tests on PHP 8.5 and 8.6 with the coverage threshold, lints.
- The differences from strangebuzz/MicroSymfony, and their reasons, in the README.
- The package name `phil/microsymfony`, the one published on Packagist.
- Pages in English and in French: the layout, the menu, the footer and the home page read their texts from
  `translations/messages.en.yaml` and `messages.fr.yaml`, the locale comes from the browser's `Accept-Language`
  header on the same addresses, and the home page shows `README.md` or `README.fr.md`.
- The PHIL identity: the name in the header, the title and the footer version line, the PHIL logo as the favicon, the
  copyright linked to ph-il.ca, beside the credit to Strangebuzz.
- Sentry in the production environment, with `sentry/sentry-symfony`: the DSN comes from `SENTRY_DSN`, empty in `.env`
  so that nothing is sent until it is set.
- `tests/Integration/ContainerTest.php`: every service of `src/` is built from the container.
- `castor taint`: the taint analysis of Psalm from `phil/dev-tools`, in its own `vendor-bin/psalm/`.
- The security files of `phil/dev-tools` in `.github/`: Dependabot with a cooldown of seven days, the OpenSSF
  Scorecard and zizmor; the actions of every workflow pinned to a commit, the checkout without credentials.
- In the README and its French mirror: the live demo on ph-il.ca, the other good practices, what the template does not
  ship, the PHIL bundles a small application can add, the other PHIL templates (WebSymfony, WebSkeleton, ApiSymfony)
  and what is built with MicroSymfony.
