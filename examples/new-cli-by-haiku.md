# CLI v0.1: four setup decisions
Tap a choice on each card, then send. I assumed a general-purpose CLI that people install and run from a terminal.

## Wave 1 · safe, reversible
### Set up CI now?
Without CI, tests run only when you remember to run them. Downside: one more file to maintain, and a red check to fix whenever a push breaks the tests.
> CI (continuous integration) is a GitHub Actions workflow that runs your tests and linter automatically on every push and pull request. A basic setup is one short YAML file. Adding it later is just as easy, so the real question is whether you want the safety net from the first release.
- Yes, a minimal workflow that runs the tests on each push *
- Later, after v0.1 ships
- No CI, I will run the tests by hand

### Which license: MIT or Apache-2.0?
Both let anyone use, change and sell the code. Changing the license is hard once outside contributors have sent code, so decide before that happens. Downside of MIT: it says nothing about patents.
> MIT is one short paragraph and the most common license for small tools. Apache-2.0 is longer. It adds an explicit patent license from every contributor and ends that license for anyone who sues over the code. It cannot be combined with GPLv2 code, which rarely matters for a new CLI.
- MIT: short, and the most common for small tools *
- Apache-2.0: explicit patent grant, better if companies will contribute

## Wave 2 · costly to change later
### Python or Go?
This decides the code you write for v0.1 and how people install the tool. Changing language later means a rewrite. Downside of Go: fewer ready-made libraries for data work.
> Go builds one binary per platform with no runtime for users to install, starts quickly, and cross-compiles for Linux, macOS and Windows with a single command. Python is faster to write if you already know it, and its library ecosystem is larger. The cost is that users need Python and its packaging tools installed, and startup is slower. Pick Python if your users are mostly Python developers. Pick Go if you want the tool to run anywhere without setup.
- Go: one binary that runs anywhere without setup *
- Python: faster if you already know it, and your users are Python developers

## Wave 3 · hard to undo
### Publish v0.1 to a package registry?
A published version cannot be replaced. PyPI does not let you reuse a version number even after deleting it, so a bug in v0.1 stays out there until you release 0.1.1. Downside of waiting: early users install from the repository or a release file.
> For Python this means PyPI, installable with pip or pipx. For Go, a git tag already makes the module installable with `go install`, so this question matters mainly if you choose Python. Tagged GitHub releases give early users a working version without a permanent entry on a registry.
- Not yet: v0.1 is a tagged GitHub release only *
- Yes, publish v0.1 to the language's registry
