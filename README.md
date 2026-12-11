# Gitignore Checker

Paste a `.gitignore` and a list of paths. For each path it shows whether git ignores it, which line decided that, why, and which other lines matched and lost.

**Live:** https://thiraphat-ps-dev.github.io/gitignore-checker/

One HTML file. No build step, no dependencies, no network requests.

## What it does

Whether a path is ignored depends on line order, on where a pattern is anchored, and on whether a parent directory was ignored first. Gitignore Checker works that out for a list of paths and says which rule applied.

- **Verdict per path.** Each path is marked `IGNORED` or `NOT IGNORED`, with the line number and pattern that decided it and one or two sentences on why: the last match wins, a `!` line re-included it, a parent directory is ignored, or nothing matched.
- **The classic negation mistake.** With `build/` followed by `!build/keep.txt`, the file stays ignored. Git does not look inside a directory it has ignored, so the `!` line is never read. The tool says so, names the line that excluded the parent, and shows lines that would work (`build/*` then `!build/keep.txt`). When one changed line is not enough, it lists the lines to add for each directory on the way down. Each suggestion is checked with the tool's own matcher before it is shown.
- **Directory-only patterns.** `logs/` matches directories only. A file such as `logs/app/out.txt` is ignored through its parent directory, and the result says which directory. A path pasted without a trailing `/` is read as a file; when a `logs/` style line would have matched it as a directory, the result says so and says what the answer would be.
- **The lines that lost.** Every other line that matched the path or one of its parent directories is listed under it, with what happened to it.
- **Problems in the file, with line numbers.**
  - A negation that can never take effect because a parent directory is excluded. This is found from the file alone when the pattern spells out its directories (`!build/keep.txt`), and from the pasted paths otherwise (`!*.map` under an ignored `dist/`).
  - The same line twice. The note says whether one copy can be removed, or whether `!` lines between them make the later copy change the result.
  - "Shadowed here": a line that matches some pasted paths and decides none, because a later line matches the same paths.
  - Trailing spaces (git drops them), a trailing tab (git keeps it), a pattern ending in `\ ` (the space is kept), and a line that starts with a space, including an indented `# comment`, which git reads as a pattern.
  - `pattern # comment` on one line. Git has no end-of-line comments.
  - Backslashes used as path separators, as in `src\generated`. The backslash escapes the next character.
  - Patterns that cannot match anything: an empty pattern (`!`, `/`), an empty part (`a//b`), a `[` with no `]`, a lone backslash at the end.
- **Lines that matched nothing.** Folded, as information. They may match other files in the repository.

## Input it understands

The left box takes the text of one `.gitignore`. The right box takes paths, one per line, in any of these forms, detected per line:

- plain paths, as printed by `git ls-files` and `git diff --name-only`
- `git status --short` (`XY path`, `R  old -> new`, `?? dir/`, quoted paths)
- `git diff --name-status` (`M<tab>path`, `R087<tab>old<tab>new`)
- `find .` (`./path`; the `.` line and anything under `.git` are left out)

A leading `./` or `/` is removed and repeated paths are checked once. A path is a directory when it ends with `/`, or when another pasted path is inside it (this is how `find` output gets its directories). CRLF line ends and a byte order mark are fine.

Two options:

- **This .gitignore is in the directory.** Empty means the repository root. With `apps/web`, patterns are applied relative to `apps/web/`, and paths outside it are marked as not covered by the file.
- **Ignore upper and lower case.** Git does this when `core.ignorecase` is true, which `git init` sets on the usual macOS and Windows file systems. Off by default.

## Pattern rules

- The last matching line wins. `!` re-includes. A file cannot be re-included when a parent directory is excluded.
- A leading `/` or a `/` in the middle anchors the pattern to the directory of the `.gitignore`. A pattern with no `/` matches a name at any depth. A trailing `/` matches directories only.
- `*` and `?` do not cross a `/`. `[a-z]`, `[!a]`, `[^a]` and POSIX classes such as `[[:digit:]]` match one character.
- `**/x` matches at any depth, `x/**` matches everything inside, `a/**/b` allows any number of directories in between. `**` glued to other characters works like `*`.
- `\` makes the next character literal: `\#`, `\!`, `\ `, `\*`.
- Blank lines and lines starting with `#` are skipped. Trailing spaces are dropped unless escaped.

The matcher is a port of `wildmatch.c` and of the pattern handling in `dir.c` from git, working on UTF-8 bytes as git does, so it also reproduces git's less obvious behaviour: `?` matches one byte, so `?.md` does not match `ü.md`; `foo**/bar` is read as `foo` followed by `**/bar`; with case ignored, `[A]` does not match `A`.

It was compared with `git check-ignore -v --no-index` (git 2.50.0, macOS) in scratch repositories with real files and directories on disk: 175,536 generated (`.gitignore`, path) pairs from 5,706 generated files (three runs: the default, `400 7` and `400 99`), at the repository root and in a nested directory, with and without `core.ignorecase`. The verdict, the deciding line number and the pattern text were the same for every pair. 3,727 suggested fixes were written to disk and git agreed that each one re-includes the path. `node crosscheck.js` repeats this.

## Limits

- **Tracked files.** A file git already tracks stays tracked whatever `.gitignore` says. The tool cannot see the index. If a path is shown as ignored and git still lists it, run `git rm --cached <path>` and commit.
- **One file only.** Git combines every `.gitignore` from the repository root down to the path, `.git/info/exclude` and the global excludes file. The tool reads the one file you paste. A line in another file can ignore or re-include the same path, and a parent directory ignored by another file hides everything this file says about it.
- **Directories are guessed.** The tool cannot look at the disk. A path with no trailing `/` and no pasted path inside it is read as a file, and the result says when that matters.
- **Notes about pasted paths are about pasted paths.** "Shadowed here", "matched nothing" and a blocked wildcard negation depend on the list you paste. Other files in the repository can give a different picture.
- **A blocked negation behind a wildcard directory** (`!*/keep.txt`, `!**/keep/x`) is not found from the file alone, only when a pasted path runs into it.
- **Suggested fixes are for the one path.** Replacing `build/` with `build/*` covers the `build` directory of that path only, while `build/` also matches directories of that name elsewhere. The result says when that is the case. Check the rest of your paths after changing the file.
- **"Cannot match" is a list of known cases**, not a proof. A pattern outside that list can still match nothing.
- **Path list.** `git diff --stat` and `git status --porcelain=v2` are not read. A plain path that starts with two status letters and a space, such as `AM notes.txt`, is read as `git status` output. A path that ends in a space has to be pasted in git's quoted form (`"name "`). Paths with a newline in the name are not handled.
- **Unicode.** Names are compared as UTF-8 bytes. Git on macOS can also normalise composed and decomposed forms (`core.precomposeunicode`); the tool does not, so `é` typed two different ways counts as two names. With case ignored, only A to Z are folded, as in git.
- **Sparse checkout** uses the same file syntax with different rules. Not handled.
- The comparison with git was run on one git version (2.50) on macOS.

## Privacy

The page has a Content-Security-Policy of `default-src 'none'`, which blocks every network request it could make. Nothing is stored.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4184
```

Checks, with Node and git installed:

```bash
node test.js             # each rule and its explanation, each problem type, each input format, the nested directory, CRLF, empty input
node crosscheck.js       # the matcher against git check-ignore in scratch repositories (28,326 pairs with the default seed)
node crosscheck.js 400 7 # more trees, another seed
```

`crosscheck.js` creates its scratch repositories in the system temp folder, or under `GI_SCRATCH` when that is set.

## License

MIT
