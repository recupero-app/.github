# Contributing to Recupero

Thank you for your interest in Recupero. Contributions of all kinds are
welcome: bug reports, ideas, documentation, translations and code.

These guidelines apply to every repository in the
[recupero-app](https://github.com/recupero-app) organisation. A repository may
add its own `CONTRIBUTING.md` with project-specific details, such as how to
build and test it.

By taking part, you agree to follow our
[code of conduct](https://github.com/recupero-app/.github/blob/main/CODE_OF_CONDUCT.md).

## Before you start

- **Security issues** must be reported privately, see the
  [security policy](https://github.com/recupero-app/.github/blob/main/SECURITY.md).
- **Bugs and feature requests**: search existing issues first, then open a new
  issue using the matching form.
- **Larger changes**: please open an issue or discussion before you start, so
  that we can agree on the approach. This avoids wasted work on both sides.

## Workflow

1. Fork the repository and create a branch from `main`.
2. Make your change. Keep each pull request focused on a single concern.
3. Add or update tests and documentation where it makes sense.
4. Open a pull request against `main` and fill in the template.
5. Make sure all required checks pass.

`main` is protected: changes land only through pull requests, history is kept
linear and pull requests are **squash-merged**. The pull request title becomes
the commit message on `main`, so it must follow the convention below.

## Commit messages and pull request titles

We use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
Release notes are generated from these messages. **A scope is required.**

```text
<type>(<scope>): <description>

[optional body]

[optional footer]
```

| Type       | When to use                                         |
| ---------- | --------------------------------------------------- |
| `feat`     | A new feature or capability                         |
| `fix`      | A bug fix                                           |
| `docs`     | Documentation changes only                          |
| `style`    | Formatting, whitespace, no logic change             |
| `refactor` | Code restructuring, no feature change, no bug fix   |
| `test`     | Adding or updating tests                            |
| `chore`    | Build process, tooling, dependency updates          |
| `perf`     | Performance improvement                             |
| `ci`       | CI/CD pipeline changes                              |
| `revert`   | Reverts a previous commit                           |

Rules:

- The **scope** names the affected module, component or area, for example
  `worker`, `ui`, `schema`, `caldav`, `deps` or `readme`.
- The description is lower case, in the imperative mood, without a trailing
  full stop, and the whole first line stays under 72 characters.
- Breaking changes add `!` after the scope and a `BREAKING CHANGE:` footer.

Examples:

```text
feat(caldav): read tasks from VTODO collections
fix(worker): keep last valid configuration on parse error
docs(readme): describe Docker volumes
chore(deps): bump serde to 1.0.215
feat(schema)!: rename calendar targets

BREAKING CHANGE: `targets` is now `calendars` in instance.json
```

## Signed commits

`main` accepts **signed commits only**. Please sign every commit in your pull
request with an SSH or GPG key that is registered as a signing key in your
GitHub account, so that GitHub shows it as *Verified*. For example, with SSH:

```shell
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

See GitHub's guide on
[signing commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits).
Squash merges made on GitHub are signed by GitHub automatically.

## GitHub Actions

If you change workflows:

- Pin every action to a full-length commit SHA and add the version as a
  comment, for example `actions/checkout@<sha> # v7.0.1`.
- Declare `permissions:` explicitly and grant only what the job needs.
- Actions from unverified third parties need to be approved by the
  maintainers before they can run.

## Style

- Write documentation, code comments and commit messages in British English.
- Follow the formatting and linting rules of the repository; the checks will
  tell you if something is off.

## Licence

Recupero has no contributor licence agreement and does not require sign-off.
By contributing, you agree that your contribution is licensed under the
licence of the repository you contribute to.
