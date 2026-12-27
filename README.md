# Siwaju (test version)

Siwaju helps young Nigerians find scholarships, internships and degrees that fit them, then gets them ready to apply.

It's a plain website with no build step and no server.

## Put it online

1. Make a **public** repository on GitHub. Free accounts can only use Pages with public ones.
2. Choose **Add file**, then **Upload files**. Drag in `index.html`, `opportunities.js` and `README.md`, then press **Commit changes**.
3. Open **Settings**, then **Pages**.
4. Under **Source**, choose **Deploy from a branch**. Under **Branch**, choose **main** and **/ (root)**, then press **Save**.
5. Wait up to 10 minutes. The site opens at `https://USERNAME.github.io/REPOSITORY/`.

Keep the three files together, and don't rename them.

## What's in it

- `index.html`: the whole page.
- `opportunities.js`: the list, with one opportunity per line. It was last updated on 25 December 2026 and doesn't update itself.

## Fields in the list

| Field | Meaning |
|---|---|
| `id` | Short unique name, 60 characters at most |
| `n`, `a`, `u` | Name, what it gives, and link (https only) |
| `d`, `o` | Closing and opening dates, as `2027-01-31` |
| `back` | Shown when it's closed but expected again |
| `g` | `money`, `exp`, `taught` or `research` |
| `f`, `any` | Courses it accepts, or `1` for any course |
| `lv` | Lowest and highest level: 1 to 5 for 100 level to final year, 6 for NYSC, 7 for graduates |
| `w` | Place: `ng`, `af`, `uk`, `eu`, `de`, `us`, `ca`, `asia`, `gulf`, `oz` or `any` |
| `chk`, `tips`, `docs` | Rules to confirm, advice, and papers with the days each takes |
| `c`, `ck`, `ls` | Date confirmed on the official page, day last checked, and listing link only |

## Not in this version

- AI web search and AI feedback. They need a server that keeps the API key secret. Never put an API key in these files.
- Sign-up. Answers are saved only in the visitor's own browser.
- Search engines are asked not to list the site. Remove the `robots` line in `index.html` when you launch.
