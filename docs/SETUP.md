# Skully's orbit

This is the public
[`Skullfiredevil/Skullfiredevil`](https://github.com/Skullfiredevil/Skullfiredevil)
profile repository. The README and committed assets display without a hosted
stats service, API key, or personal access token. Collecting fresh contribution
and language data does need a token that can read private repositories.

## Private repository access

The workflow's built-in `GITHUB_TOKEN` can write this profile repository. It
cannot read your other private repositories, so the daily refresh must use a
separate token.

Before the next refresh:

1. Create a **classic** personal access token at
   [github.com/settings/tokens](https://github.com/settings/tokens).
2. Enable the `repo` and `read:user` scopes. `repo` lists private repositories
   and their primary languages. `read:user` includes private contributions in
   the contribution calendar.
3. In this repository, open **Settings → Secrets and variables → Actions** and
   add a repository secret named `PROFILE_READ_TOKEN` with that token.

A fine-grained token is not enough for this refresh: GitHub's contribution
calendar includes private activity for a classic token with those scopes, and
the collector refuses to publish a snapshot when private contributions stay
hidden. Store only the secret; do not commit the token.

The snapshot keeps daily contribution totals, dates, and aggregate language
counts. Repository names, private descriptions, and other private details are
not written to the repository.

## Daily refresh

1. Keep `README.md`, `assets/`, `scripts/`, `tests/`, `requirements.txt`, `docs/`,
   and `.github/workflows/orbit.yml` on `main`.
2. In **Settings → Actions → General**, allow Actions and set **Workflow
   permissions** to **Read and write**.
3. Add the `PROFILE_READ_TOKEN` secret described above.
4. Open **Actions → Refresh UFO → Run workflow**. Subsequent runs happen daily
   at **01:23 UTC**, subject to GitHub's scheduling delays. Pushes to `main`
   also refresh the artwork.

The workflow requests `contents: write` to commit generated assets. If repository
or organization policy prevents that permission or protects `main`, the render
can succeed while the commit fails. Adjust that repository policy or run the
renderer locally and commit the generated assets yourself. Missing
`PROFILE_READ_TOKEN` fails the refresh instead of falling back to public-only
data.

GitHub can pause scheduled workflows after 60 days of inactivity in a public
repository. Re-enable the workflow from Actions if that happens. The existing
animation stays visible even when updates stop.

## Render locally

Python 3.12+, [GitHub CLI](https://cli.github.com/), and a GitHub CLI login as
`Skullfiredevil` with `repo` and `read:user`:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
gh auth login
gh auth refresh -h github.com -s repo,read:user
python scripts/render_orbit.py --login Skullfiredevil
python -m unittest discover -s tests -v
```

To redraw the checked-in data without network access:

```sh
python scripts/render_orbit.py --snapshot assets/activity.json
```

Outputs are `assets/orbit.gif`, its still `assets/orbit.png`, and
`assets/activity.json`. Collection completes and validates before any file is
replaced, so a collection failure leaves the last good illustration in place.
Rendering is deterministic for the same snapshot and pinned Pillow version.

## What changes with activity?

| Visible detail | Data behind it |
| --- | --- |
| Lateral drift and hover height | Yesterday's contribution count |
| Beam brightness and floating pixels | Contributions in the last seven days |
| Saucer lights | Current streak ending yesterday; one running light is always on |
| Pixel field | Last 84 days, in 12 columns of 7 days; oldest at top left |
| Flight log | End date, rolling 365-day total, last 7 days, and current streak |
| Languages by repo count | Primary language per owned repo, including private repos; excludes forks and undetected languages, includes archived repos |
| Star positions | Stable seed from the GitHub username |

The renderer uses GitHub's contribution calendar, not a raw commit count. Counts
depend on GitHub's attribution rules and the authenticated viewer's visibility.
Collection runs as the profile owner with `PROFILE_READ_TOKEN` or a matching
local `gh` login, so private contributions and private repositories are included.
Only daily aggregate counts, dates, and aggregate language counts are saved.
Today's partial UTC day is excluded. No fake contributions fill quiet days. The
pilot still blinks when the log is quiet.

Language percentages use all eligible owned repositories as the denominator,
including private repositories. The six most common languages are shown; when
there are more than six, the panel shows the top five and groups the rest as
**Other**. Each owned repository counts once, using GitHub's primary-language
field rather than bytes of code. Repository names are not stored. Pagination
includes accounts with more than 100 repos. The language panel and contribution
calendar must both collect successfully before the generated files are replaced.

## Design notes

- Mint `#a4f7cb`, space `#0b1117`, and a small lavender accent `#c2b7f5`.
- The ship is drawn at pixel resolution and enlarged with nearest-neighbor
  sampling. GIF animation works in GitHub README images without scripts or CSS.
- The illustration has its own dark background, including on GitHub's light theme.
- Text, links, and the toolkit remain normal Markdown/HTML for accessibility and
  narrow screens. The GIF alt text describes the scene; the activity snapshot
  provides a machine-readable version of the flight log.
- `orbit.png` is available if you prefer a still image: change the README image
  path from `.gif` to `.png`.

## Inspiration and credit

[git-koi](https://github.com/yalongwastaken/git-koi) by
[yalongwastaken](https://github.com/yalongwastaken) inspired the idea of a profile
creature shaped by GitHub activity. This UFO, animation, layout, and Python
renderer are original; no upstream code or artwork was copied.
