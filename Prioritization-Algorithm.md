The page describes the prioritization algorithm for Disclosure Check.

| Item | Score | Rationale |
|-|-|-|
| npm registry (_npmUser field) | 45 | If you can upload a package to npm, you're likely responsible for it. |
| npm registry (latest.maintainer field) | 45 | Being listed as a maintainer in the latest version of a package implies that you maintain it. |
| npm registry (author) | 50 | This is sometimes out of date, but at one point, this individual was reponsible for it. |
| recently merged pull requests | 65 | If you can merge a pull request, you have some control over the repository. |
| fallback (GitHub Security Lab) | 100 | GitHub Security Lab can help. |