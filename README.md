# workflows

Shared GitHub Actions for my repos. Right now that's one thing: a reusable release workflow that bumps versions from commit message prefixes, so I never have to run the tag-and-release ritual by hand again.

## release.yml

On every push to the default branch it looks at all commits since the last version tag and decides the bump:

| Prefix | Bump |
|---|---|
| `release:` | major |
| `feat:` | minor |
| `fix:`, `perf:` | patch |
| anything else | no release |

The strongest prefix in the range wins. If nothing matches, nothing happens. Majors only happen via an explicit `release:` commit or by tagging manually; the workflow picks up manual tags as the new baseline.

When a bump is due it creates the tag and a GitHub release with generated notes. First release without any existing tag starts from `v0.0.0`, so a `feat:` commit gives you `v0.1.0`.

## Using it in a repo

Drop this into `.github/workflows/release.yml`:

```yaml
name: release

on:
  push:
    branches: [main, master]

jobs:
  release:
    uses: MPZ-00/workflows/.github/workflows/release.yml@master
    permissions:
      contents: write
```

Notes:

- The caller must grant `contents: write`, otherwise tag creation fails.
- This repo has to stay public for other repos to call the workflow.
- Custom tag prefix: pass `with: { tag-prefix: "hearth-v" }` if a repo needs its own scheme.

## License

AGPL-3.0, see [LICENSE](LICENSE).
