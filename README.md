# pre-commit-blood: a pre-commit alternative in Blood for running Git hooks

pre-commit-blood is an independent port of [pre-commit](https://github.com/pre-commit/pre-commit) 4.7.0 written in [Blood](https://github.com/anomalyco/blood) with the same commands, options, configuration files, output, and exit codes. It is a single program for developers who want to manage and run pre-commit Git hooks using `git` without needing Python. Blood is pre-alpha (made with 0.0.23) and so is this tool, and it is not made or endorsed by the pre-commit authors.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

    blood build --release precommit.main -o pre-commit-blood

## Use

    pre-commit-blood sample-config > .pre-commit-config.yaml
    pre-commit-blood install             # run on every `git commit`
    pre-commit-blood run                 # staged files
    pre-commit-blood run --all-files
    pre-commit-blood autoupdate
    pre-commit-blood try-repo ../my-hooks
    pre-commit-blood restore             # only here: after a run was killed with `kill -9`

All commands of pre-commit are there: `autoupdate`, `clean`, `gc`, `hazmat`, `init-templatedir`, `install`,
`install-hooks`, `migrate-config`, `run`, `sample-config`, `try-repo`, `uninstall`, `validate-config`,
`validate-manifest`, `help` and `hook-impl`. `pre-commit-blood COMMAND --help` lists the options.

Hooks can come from other repositories, `repo: local` and `repo: meta`, in every language that pre-commit supports.
Repositories and environments are kept in pre-commit's own folder (`$PRE_COMMIT_HOME`, `$XDG_CACHE_HOME/pre-commit` or
`~/.cache/pre-commit`) and database, so both programs can share them. Either one replaces the git hooks that the other
installed.

## Your unstaged changes

They are hidden while hooks run on staged files, and put back afterwards:

- They are saved to a patch in the same folder, written to disk and tested before any file changes. `clean` deletes old
  patches, and refuses while one holds changes that are not back yet.
- They come back when hooks fail, and after Ctrl-C, TERM, HUP or QUIT.
- After `kill -9` the next run refuses to start, and `restore` puts them back. Files marked with
  `git add --intent-to-add` stay on disk but need that mark again.
- When a hook's fix touches the same lines, the hook's fix is dropped, as in pre-commit.

## Missing

Nothing that pre-commit has is left out on purpose. Not tested with the real programs, because they were not at hand:
conda, Coursier, Dart, Docker, .NET, Go, Haskell, Julia, Lua, R and Rust hooks. For these the commands,
folders and variables were compared with pre-commit's, using stand-ins that write down how they are called. Downloads of
Go, Node.js, Ruby and rustup were not tried either. Windows is not supported.

## Different from pre-commit 4.7.0

- Python environments are made by the `venv` of the Python that the hook uses, not by `virtualenv`, which is a Python
  package. `virtualenv` is only tried when `venv` fails. From Python 3.12 on, pip is unpacked from the wheel that comes
  with Python, which is quicker than `ensurepip`.
- Go, Node.js and rustup are downloaded with `curl`, archives are unpacked with `tar`.
- Node.js environments have no `activate` scripts, and `~/.nodeenvrc` is not read.
- Errors in YAML files are described in other words. So are Python tracebacks inside meta hooks.
- `autoupdate --jobs` prints in the order of the configuration, not in the order in which downloads end.
- Unstaged changes that can't be put back are never lost: the run ends with code 1 and says where they are. pre-commit
  stops with an unexpected error there.
- Edits to files marked `assume-unchanged` are left alone. pre-commit overwrites them.

## Measured

Median time and highest peak memory of 3 to 5 runs on a very busy Apple silicon Mac, so the times are rough and mostly
useful for comparing the two. Memory is that of the largest process, git, pip and npm included. The `run` lines have
three hooks: `true`, `true` on Python files, and a `pygrep`.

| | pre-commit 4.7.0 | pre-commit-blood |
|---|---|---|
| `--version` | 0.30 s, 41 MB | under 0.01 s, 3 MB |
| `run -a`, 5 files | 0.63 s, 41 MB | 0.18 s, 8 MB |
| `run -a`, 1,000 files | 1.01 s, 43 MB | 0.17 s, 8 MB |
| `run -a`, 10,000 files | 2.61 s, 46 MB | 0.72 s, 11 MB |
| 160,000 changed lines hidden and restored | 1.91 s, 47 MB | 0.57 s, 27 MB |
| 1,280,000 changed lines hidden and restored | 2.58 s, 176 MB | 1.61 s, 176 MB |
| clone a hook repository and run its script | 1.54 s, 41 MB | 1.50 s, 8 MB |
| the same hook again | 0.69 s, 41 MB | 0.11 s, 7 MB |
| two meta hooks | 1.50 s, 40 MB | 0.19 s, 7 MB |
| `autoupdate`, one repository | 1.32 s, 40 MB | 0.37 s, 7 MB |
| install a Python hook | 5.6 s | 3.7 s |
| the same Python hook again | 0.82 s, 41 MB | 0.13 s, 17 MB |
| install a Node.js hook | 8.5 s, 86 MB | 7.3 s, 84 MB |

The line with 176 MB and the installations are mostly git, pip and npm, which both programs start.

## Test

    blood test
    blood run precommit.e2e.main -- "$PWD/pre-commit-blood"

The second one works in temporary repositories: hiding and restoring, signals, `kill -9`, two runs at once, installed
hooks, hooks from another repository, `autoupdate`, `gc`, `try-repo`, `clean`, meta hooks, and 30 random working trees.

## Credit and licence

MIT, see [LICENSE](LICENSE). The behavior and messages follow pre-commit by Anthony Sottile and Ken Struys. The file
type tables come from identify by Chris Kuehl and Anthony Sottile, and the wording of configuration errors from cfgv
by Anthony Sottile. `template.blood` and `vendor.blood` contain files that pre-commit ships: templates for empty
packages, renv (MIT, RStudio), rbenv and ruby-build (MIT, Sam Stephenson) and ruby-download (MIT, Etienne Garnier).
Node.js environments follow nodeenv (BSD, Eugene Kalinin).

## Questions

### Can pre-commit-blood replace pre-commit?

Both Blood 0.0.23 and pre-commit-blood are pre-alpha, and it is an independent port not endorsed by the pre-commit authors. While nothing from pre-commit 4.7.0 is omitted on purpose, Windows is not supported, hooks for conda, Coursier, Dart, Docker, .NET, Go, Haskell, Julia, Lua, R, and Rust were only checked with stand-ins rather than real programs, and Go, Node.js, Ruby, and rustup downloads were not tried. There are also differences such as using venv before virtualenv, omitting Node.js activate scripts and ~/.nodeenvrc, and different wording for YAML errors.

### Can pre-commit-blood share caches and config files with pre-commit?

Yes, it reads the same .pre-commit-config.yaml files and keeps repositories and environments in pre-commit's cache folder ($PRE_COMMIT_HOME, $XDG_CACHE_HOME/pre-commit, or ~/.cache/pre-commit) and database. Either tool can share those environments and replace git hooks installed by the other.

### How fast is pre-commit-blood compared to pre-commit?

In measurements by this project on a busy Apple silicon Mac (median of 3 to 5 runs), pre-commit-blood ran --version in under 0.01 s with 3 MB peak memory versus 0.30 s and 41 MB for pre-commit 4.7.0. Running three hooks with run -a took 0.17 s and 8 MB on 1,000 files versus 1.01 s and 43 MB, and 0.72 s and 11 MB on 10,000 files versus 2.61 s and 46 MB.
