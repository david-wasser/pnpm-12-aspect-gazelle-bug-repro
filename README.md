# `aspect-gazelle` cannot read a pnpm 12 lockfile

`bazel run //:gazelle` fails outright — not degrades — on any pnpm 12 repo that
enables the `js` language:

```console
$ bazel run //:gazelle
aspect-gazelle: Error running gazelle: failed to read lockfile "pnpm-lock.yaml": failed to find lockfile version in: "---"
```

## Reproduce

```bash
git clone https://github.com/david-wasser/pnpm-12-aspect-gazelle-bug-repro
cd pnpm-12-aspect-gazelle-bug-repro
bazel run //:gazelle     # fails
```

## Control

The only difference is the lockfile. Swap in the single-document version and the
same workspace succeeds:

```bash
cp single-document/pnpm-lock.yaml pnpm-lock.yaml
bazel run //:gazelle     # succeeds
```

That isolates the lockfile format as the sole cause. On the control run Gazelle
writes `pkg/BUILD.bazel`, which is the proof it got past the lockfile — that file
loads `@npm`, which this minimal repro deliberately does not wire up, so don't
expect a subsequent `bazel build` to work. The bug is in the `gazelle` run itself.

## Cause

pnpm 12 writes a **multi-document** lockfile. Its own self-management pins
(`packageManagerDependencies`) go in a leading document, and the real lockfile
follows as a second document — so line 1 of the file is `---`.

`language/js/pnpm/parser.go` reads only the first line:

```go
var lockVersionRegex = regexp.MustCompile(`^\s*lockfileVersion: '?(?P<Version>\d+\.\d+)'?`)

func parsePnpmLockVersion(yamlFileReader *bufio.Reader) (string, error) {
	versionBytes, isShort, err := yamlFileReader.ReadLine()
	...
	return "", fmt.Errorf("failed to find lockfile version in: %q", string(versionBytes))
```

`---` does not match, so it fails immediately.

### The subtler half

Fixing version detection alone is not sufficient. **Both documents contain an
`importers:` key**, and the leading one lists only `.`. Anything that unmarshals
the file as a single document, or scans for the first `importers:`, will silently
see one importer instead of every workspace in the repo — a wrong answer rather
than an error. Whatever selects the document has to pick the real lockfile, not
the first one.

The lockfile in this repo is shaped to exercise exactly that: the leading
document declares `.`, and only the second declares `pkg`.

## Environment

| | |
|---|---|
| Host / target | Linux x86_64, Ubuntu 24.04.4 LTS, kernel 7.0.0-1010-aws, glibc 2.39 |
| Bazel | 9.1.1 (also reproduced on 9.2.0) |
| `aspect_gazelle_prebuilt` | 0.0.24 — **also fails on 0.0.25**, the latest release |
| pnpm | 12.0.0, `lockfileVersion: '9.0'` |
| Language | `js` — no Orion/Starlark extension involved |

Reproduced with `aspect_gazelle_prebuilt` as the only `bazel_dep`; neither
`aspect_rules_js` nor any first-party code is required.
