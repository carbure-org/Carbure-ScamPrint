# AGENTS.md

Rules for coding agents and contributors on Carbure ScamPrint (same conventions as
[Carbure](https://github.com/carbure-org/Carbure/blob/main/AGENTS.md)).

## Project

Open referential of suspicious bank transaction labels in France (`bsl-fr.yaml`): SEPA
debits, hidden card subscriptions, fake debit notices, with public sources, regex patterns
and scoring signals. Downloaded by the ScamPrint lab option of Carbure
(`Carbure\Lib\ScamPrint`, from `raw.githubusercontent.com/…/main/bsl-fr.yaml`, checked
weekly with an ETag): what is merged on `main` reaches every instance that enabled it.
Open to any other budget application. Public repository, MIT.

## Specifications and documentation

The specifications of Carbure (features, API of the server, data model, security, mobile
apps) and the user documentation live in the documentation repository
[carbure-org/Carbure-docs](https://github.com/carbure-org/Carbure-docs), published on
[carbure.org](https://carbure.org/) (ScamPrint: pages **Fonctionnalités** and **Portail**).
Read them before changing a behavior shared with the server; a change of behavior (format,
sections, scoring) updates them in a pull request there (French `page.md` and English
`page.en.md`). The format of the file itself is documented in its header and in the README.

## Layout

| Path | Content |
|---|---|
| `bsl-fr.yaml` | The referential (France, version 1): `normalization`, `categories`, `entries`, `heuristics`, `contextual_signals`, `score_thresholds`, `allowlist`, `phishing_campaigns`, `resources`; fields of an entry described in its header |
| `README.md`, `README.fr.md` | Presentation and contribution rules, English and French |
| `.github/workflows/validate.yml` | CI: `bsl-fr.yaml` is valid YAML and readable by Carbure |

## Commands

```bash
# Readable by Carbure (its YAML reader accepts a subset of YAML only), next to a Carbure checkout:
php -r 'require "../Carbure/src/lib/Yaml.php"; $d = Carbure\Lib\Yaml::parse(file_get_contents("bsl-fr.yaml")); echo count($d["entries"]), " entries\n";'
python3 -c 'import yaml; yaml.safe_load(open("bsl-fr.yaml"))'   # valid YAML for the other readers
```

## Local environment

- LF line endings.
- Machine-specific notes go in an untracked `CLAUDE.local.md`, not here.

## Rules

- **Tests**: the CI of every carbure-org repository runs only the lint and the unit tests
  (and builds). End-to-end tests run only in
  [Carbure-release](https://github.com/carbure-org/Carbure-release), on the complete
  environment (`./run.sh`: every component together, before a release); a component keeps
  its end-to-end tests in its repository, but no CI job of its own runs them.
- **A match is not a proof of fraud**: an entry is a signal shown to the user, never a
  verdict. Status `reported` by default; no entry states that a company is fraudulent.
- Every entry cites at least one **public source** (press, official site, public report);
  private testimonies are not enough. `false_positives` filled as soon as a legitimate
  merchant could match.
- `id` stable, in kebab-case: never renamed (an instance may keep it); an entry that no
  longer applies becomes `obsolete`, with a source, rather than being removed.
- **Portable regex**, applied to the normalized label: no lookbehind, no inline flags
  (JavaScript, Python, Java, Go RE2, PHP PCRE); tested on the `examples` after
  normalization.
- **YAML subset of Carbure** (`Carbure\Lib\Yaml`): block mappings and sequences indented
  with spaces, one-line flow `[a, b]` / `{k: v}`, quoted or plain scalars, `>` and `|`
  blocks, comments. No anchors, aliases, tags, several documents, tabs, nor a plain or
  quoted scalar on several lines: Carbure refuses the whole file.
- Format: only add sections or optional fields; a breaking change raises `version` and is
  coordinated with Carbure first (the instances are not updated with the referential).
- `updated_at` changed with every change of the data.
- Comments of the file in French, READMEs in English and French (see [README](#readme)); commits in
  English.

## README

Shared by every carbure-org repository:

- `README.md` in English, `README.fr.md` its French version, changed together; a language
  switch at the top of both.
- Header, in this order: icon, title, language switch, tagline, highlights line, call to
  action (demo or store buttons), badges, then the YouTube video of the project if it has
  one (server: the teaser; mobile apps: the mobile video).
- Badges, flat style, in this order: CI (one or more workflows) · version · platform ·
  stack · docs · license.
- Chapters, in this order: Features, the presentation chapters of the project, Getting
  started, its technical chapters, Development, Support, Contributing, License (in French:
  Fonctionnalités, Démarrer, Développement, Assistance, Contribuer, Licence).
- The Carbure README presents the server; each mobile app is presented in its own
  repository; the organization profile (`carbure-org/.github`) presents the whole project.

## Issues, branches, PRs and commits

- Every change starts from an issue; the PR says `Closes #<n>`. A company contesting an
  entry opens an issue with the entry's `id`.
- Never push to `main` (it is published to the instances): branch from `origin/main` as
  `<type>/<issue>-<short-topic>`.
- PRs are squash-merged and the **PR title becomes the commit of `main`**: it follows
  [Conventional Commits](https://www.conventionalcommits.org/), checked by CI:
  `type(scope): description`
  — English, imperative, lowercase start, no final period (types `feat`, `fix`,
  `security`, `perf`, `refactor`, `docs`, `test`, `ci`, `chore`, `build`, `revert`;
  breaking change `type(scope)!: …`). E.g. `feat(entries): add the fake parcel fees debit`.
- Commit messages inside a branch: same format; body = bullet list of changes.
- A PR that takes up someone else's work credits them: the squash commit ends with
  `Co-authored-by: Name <id+login@users.noreply.github.com>`, and the PR body says where
  the work comes from.
- Label the PR with its kind (`enhancement`, `bug`, `documentation`…).

## Definition of done

- The file parses with Carbure's reader and as standard YAML (commands above).
- Each new or changed entry: public source, regex tested on its examples, `false_positives`
  considered, `updated_at` changed.
- `README.md` and `README.fr.md` updated if the format or the sections change, and the
  pages of Carbure-docs (French **and** English) if the behavior in Carbure changes.
