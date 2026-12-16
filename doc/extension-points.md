# Extension points

MicroSymfony is a template: an application starts from a copy and owns every file of it. This page lists what an
application usually changes first, where it lives, and what the rest of the template expects of it.

## Pages and navigation

| What | Where | What the template expects |
|---|---|---|
| A page | an invokable controller in [`src/Controller`](../src/Controller), its template in `templates/App/Controller/` | The route is named after the class, as `HomeAction::class`; `RouteSmokeTest` requests every route without a parameter, and its `#[CoversClass]` list names the new controller |
| A page without a controller | the `template:` key of [`routes.yaml`](../config/routes.yaml) | The route is named after the class it stands for, as `App\Controller\StimulusAction` |
| A form | [`RegisterForm`](../src/Form/Type/RegisterForm.php) and its data object [`RegisterFormDto`](../src/Dto/Form/Type/RegisterFormDto.php) | The form keeps its CSRF token; the constraints live on the data object, which is no service |
| The layout | [`base.html.twig`](../templates/base.html.twig) | Pico CSS and the scripts of the importmap; each text is a message |
| The languages | [`framework.yaml`](../config/packages/framework.yaml), [`translations`](../translations) | `enabled_locales` lists each language; each key in English and in French |

## Services and Twig

| What | Where | What the template expects |
|---|---|---|
| A service | a class of [`src/`](../src) | Registered by the scan of [`services.yaml`](../config/services.yaml); a class that is no service goes to its `exclude` list, as `src/Dto/` and `src/Enum/` |
| A Twig function or filter | a class of [`src/Twig/Extension`](../src/Twig/Extension) | Methods marked `#[AsTwigFunction]` or `#[AsTwigFilter]`; a global variable goes through `GlobalsInterface`, as in `EnvExtension` |
| The parameters of the site | `parameters` of [`services.yaml`](../config/services.yaml) | The texts of the pages are messages of `translations/`, not parameters |

## The outside

| What | Where | What the template expects |
|---|---|---|
| The error reports | [`sentry.yaml`](../config/packages/sentry.yaml) | Sent in production only, when `SENTRY_DSN` is set |
| A database | not shipped | Start from [WebSymfony](https://github.com/parler-haut-interagir-librement/WebSymfony), or add `symfony/orm-pack` |

## Tasks and quality gates

| What | Where | What the template expects |
|---|---|---|
| A task | [`castor.php`](../castor.php) | Each task through Castor; `composer.json` holds no task script |
| An exception to a shared gate | [`phil-dev.php`](../phil-dev.php) | A library used by `src/` is added to `deptrac.allow` after `composer.json` requires it; a package used only by the configuration goes to `unused.ignore` |
| A tooling file of the template | `.github/workflows`, `docker`, `vendor-bin`, the configurations of the gates | Kept as the template ships it; `castor template:drift` lists each change as a drift, so a change made on purpose is noted (README, "Upgrading from the template") |
