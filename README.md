# Shopify Apps

Monorepo-by-branches: every Shopify app lives on its **own isolated branch**.
App branches never share files with each other or with `main`/`develop`.

## Branches

| Branch | Contents |
|---|---|
| `base` | One empty root commit. **Never commit to it.** Every new app starts here. |
| `main` | This index/documentation only. |
| `develop` | Integration/docs branch, same scope as `main`. |
| `app/<app-name>` | One full Shopify app at the repository root. |

Current apps:

- `app/discounts-manager-app`

All branches share only the empty `base` commit, so they contain zero common
files. Never merge an `app/*` branch into another branch (or into `main`/`develop`).

## Working on an existing app

```bash
git clone -b app/discounts-manager-app https://github.com/adrianbengoechea/Shopify.git discounts-manager-app
```

## Starting a new app

From any existing checkout:

```bash
git fetch origin
git worktree add -b app/<new-app> ../<new-app> origin/base   # empty folder on an empty branch
cd ../<new-app>
shopify app init --path .   # or copy/scaffold the app here
git add -A && git commit -m "Add <new-app>"
git push -u origin app/<new-app>
```

Or with a fresh clone:

```bash
git clone -b base https://github.com/adrianbengoechea/Shopify.git <new-app>
cd <new-app> && git switch -c app/<new-app>
```

Then add the app to the list above on `develop` and `main`.

## Per-app feature branches

Branch off the app branch and merge back into it only:

```bash
git switch -c app/<app-name>/feature-x app/<app-name>
```
