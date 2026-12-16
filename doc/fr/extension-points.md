<!-- phil-dev source-sha256=eddf7e7d62aeb9f4a603c268268df50ebe45bc7fe62c1708cdfb753f3bc6c735 -->
# Points d'extension

MicroSymfony est un gabarit : une application part d'une copie et en possède chaque fichier. Cette page dit ce qu'une
application change d'abord, où cela se trouve, et ce que le reste du gabarit en attend.

## Pages et navigation

| Quoi | Où | Ce qu'attend le gabarit |
|---|---|---|
| Une page | un contrôleur invocable dans [`src/Controller`](../../src/Controller), son gabarit Twig dans `templates/App/Controller/` | La route porte le nom de la classe, comme `HomeAction::class` ; `RouteSmokeTest` demande chaque route sans paramètre, et sa liste de `#[CoversClass]` nomme le nouveau contrôleur |
| Une page sans contrôleur | la clé `template:` de [`routes.yaml`](../../config/routes.yaml) | La route porte le nom de la classe qu'elle remplace, comme `App\Controller\StimulusAction` |
| Un formulaire | [`RegisterForm`](../../src/Form/Type/RegisterForm.php) et son objet de données [`RegisterFormDto`](../../src/Dto/Form/Type/RegisterFormDto.php) | Le formulaire garde son jeton CSRF ; les contraintes sont sur l'objet de données, qui n'est pas un service |
| La mise en page | [`base.html.twig`](../../templates/base.html.twig) | Pico CSS et les scripts de l'importmap ; chaque texte est un message |
| Les langues | [`framework.yaml`](../../config/packages/framework.yaml), [`translations`](../../translations) | `enabled_locales` liste chaque langue ; chaque clé en anglais et en français |

## Services et Twig

| Quoi | Où | Ce qu'attend le gabarit |
|---|---|---|
| Un service | une classe de [`src/`](../../src) | Enregistré par le balayage de [`services.yaml`](../../config/services.yaml) ; une classe qui n'est pas un service va dans sa liste `exclude`, comme `src/Dto/` et `src/Enum/` |
| Une fonction ou un filtre Twig | une classe de [`src/Twig/Extension`](../../src/Twig/Extension) | Des méthodes marquées `#[AsTwigFunction]` ou `#[AsTwigFilter]` ; une variable globale passe par `GlobalsInterface`, comme dans `EnvExtension` |
| Les paramètres du site | `parameters` de [`services.yaml`](../../config/services.yaml) | Les textes des pages sont des messages de `translations/`, pas des paramètres |

## L'extérieur

| Quoi | Où | Ce qu'attend le gabarit |
|---|---|---|
| Les rapports d'erreurs | [`sentry.yaml`](../../config/packages/sentry.yaml) | Envoyés en production seulement, quand `SENTRY_DSN` est défini |
| Une base de données | non livrée | Partez de [WebSymfony](https://github.com/parler-haut-interagir-librement/WebSymfony), ou ajoutez `symfony/orm-pack` |

## Tâches et portes de qualité

| Quoi | Où | Ce qu'attend le gabarit |
|---|---|---|
| Une tâche | [`castor.php`](../../castor.php) | Chaque tâche passe par Castor ; `composer.json` ne contient aucun script de tâche |
| Une exception à une porte commune | [`phil-dev.php`](../../phil-dev.php) | Une bibliothèque utilisée par `src/` s'ajoute à `deptrac.allow` après que `composer.json` l'exige ; un paquet utilisé seulement par la configuration va dans `unused.ignore` |
| Un fichier d'outillage du gabarit | `.github/workflows`, `docker`, `vendor-bin`, les configurations des portes | Gardé tel que le gabarit le livre ; `castor template:drift` signale chaque changement comme un écart, donc un changement voulu est noté (README, « Mise à niveau depuis le gabarit ») |
