# actions

The CI building blocks of bernardladenthin's repositories, in one place instead of a copy per
repository: composite actions for single steps, reusable workflows for whole jobs, templates for
the files every repository has to carry itself, and the Python library behind them. A repository
pins this repository by commit and configures it in one file, `.github/actions-config.json`;
nothing about a particular repository is written into this code.

Until 2026-10 the same code lived as four identical copies in java-llama.cpp,
BitcoinAddressFinder, srcmorph and streambuffer, held together by a checksum manifest
(`.github/shared-files.sha256`) per repository. That worked, but every change was four pull
requests plus four manifest rewrites, and every new repository or language would have been one
more copy.

## Layout

| Path | What |
|---|---|
| `common/<action>/` | composite actions that know no language or package format |
| `java/<action>/` | composite actions for Maven and the JVM |
| `.github/workflows/*.yml` | reusable workflows (`workflow_call`), flat because GitHub allows no subfolders there: `java-*` for Java, the rest language-neutral; `ci.yml` is this repository's own CI |
| `templates/<set>/` | files a repository must carry, at the path they take there (`common`, `java`) |
| `lib/actionlib/` | the Python library (standard library only, 3.11+): `common/` and `java/` like the actions |
| `families/<name>.json` | groups of repositories that compare tool versions with each other |
| `docs/` | `publication.md` (the signed Maven publication), `dependency-license-review.md` |

A future ecosystem (Rust, Python, ...) gets `rust/<action>/`, `lib/actionlib/rust/`,
`templates/rust/` and `rust-*.yml` workflows next to the Java ones and reuses everything in
`common`.

## Composite actions

Every action carries what it runs (`github.action_path`) and calls no other action of this
repository: a composite action can reach a sibling only through a hard-coded ref.

| Action | Does |
|---|---|
| `common/setup` | puts `lib/` on `PYTHONPATH` and exports `ACTIONS_DIR`, for a repository's own checks built on actionlib and for Maven builds that run one of its tools |
| `common/check-templates` | the carried files equal their templates (sets, exclusions, relocations from the config) |
| `common/check-release-gate` | every job of the publish workflow gates every publish job, or the exemptions file says why |
| `common/check-run-scripts` | `bash -n` over every bash `run:` script of the workflows and actions |
| `common/check-artifact-timeouts` | every `upload-artifact` / `download-artifact` step of the workflows has the timeout the repository variable `ARTIFACT_TIMEOUT_MINUTES` sets, with a default in the workflow ([below](#artifact-timeouts)) |
| `common/check-dependabot` | every entry of `.github/dependabot.yml` runs weekly on Saturday and has a group ([below](#dependabot)) |
| `common/check-proof-escapes` | no escape hatch (`sorry`, `axiom`, `PROOF OMITTED`, `assume`, a switched-off check) in the TLA+, Lean, Coq, Isabelle, Dafny and JML sources, or an exemption with a reason says why ([below](#proof-escapes)) |
| `common/claude-review` | Claude reviews the pull request (`templates/common/.github/workflows/claude-code-review.yml` calls it): the model, the prompt and the version of claude-code-action for every repository, in one place |
| `common/claude-assistant` | Claude answers a comment, review or issue that mentions it (`templates/common/.github/workflows/claude.yml` calls it): the model and the version of claude-code-action for every repository, in one place |
| `common/print-host-info` | prints the runner's CPU (Linux, macOS, Windows) |
| `common/verify-gpg-key` | imports the signing key and signs and verifies a throwaway payload, printing only public metadata |
| `java/finalize-publication` | the gate of the signed Maven publication: collect, verify, freeze, secure ([docs/publication.md](docs/publication.md)) |
| `java/check-release-ref` | a release only from the tag `v<version>`, a snapshot never from a tag |
| `java/publish-central` | transfers the frozen Central files (release: one Portal bundle; snapshot: deploy-file, skipping superseded runs) |
| `java/publish-github` | attaches the frozen GitHub files to the tag release or the rolling snapshot pre-release |
| `java/attest-publication` | attests build provenance for every frozen GitHub file |
| `java/check-publication` | the publication jobs are wired as documented, and the release asset contract collects what it promises (dry run, every pull request) |
| `java/audit-publication` | audits a published release from the outside: the run and its jobs, the files against the contract, Maven Central, the signatures, the provenance of every file, the bytecode floors, the next development version ([docs/publication.md](docs/publication.md)) |
| `java/check-maven-versions` | warns where a dependency or plugin differs from a sibling repository's default branch |
| `java/maven-code-style` | spotless:check, spotbugs:check and the jdeps package graph |
| `java/verify-bytecode` | no class above the allowed class-file version in the given jars |
| `java/verify-signing-key-gradle` | signs a throwaway artifact through Gradle's in-memory PGP keys (BouncyCastle) |
| `java/print-crash-logs` | echoes JVM crash logs and surefire dumps of a failed job |
| `java/smoke-fatjar-cli` | `java -jar` a fat jar, exit 0 and a success marker required |

## Reusable workflows

| Workflow | Caller template |
|---|---|
| `reuse.yml` | `templates/common/.github/workflows/reuse.yml` (also runs on this repository) |
| `osv-scanner.yml` | `templates/common/.github/workflows/osv-scanner.yml` |
| `java-codeql.yml` | `templates/java/.github/workflows/codeql.yml` |
| `java-maven-dependency-submission.yml` | `templates/java/.github/workflows/dependency-submission.yml` |
| `java-sonarqube.yml` | `templates/java/.github/workflows/sonarqube.yml` |

The triggers stay in the caller, so a repository decides when a workflow runs. Three workflows
stay plain templates and are not reusable: `scorecard.yml` (scorecard-action verifies the workflow
file itself and allows no `run:` steps and only listed actions in its job), and `claude.yml` /
`claude-code-review.yml` (the Claude action exchanges an app token for the calling repository's
workflow, which is not verified to work from a reusable workflow). Their jobs
are the composite actions `common/claude-assistant` and `common/claude-review`, which run inside the
calling repository's workflow.

## Using it in a repository

1. **Pin by commit.** `uses: bernardladenthin/actions/java/finalize-publication@<40-hex commit> # v1.0.0`.
   Dependabot's `github-actions` ecosystem (`templates/java/.github/dependabot.yml`) moves the pin
   with every release of this repository, like any other action.
2. **Configure** in `.github/actions-config.json`; every section is optional where it has
   defaults, unknown keys fail:

   ```json
   {
     "templates": {"sets": ["common", "java"], "exclude": [".mvn/settings.xml"],
                   "relocate": {"lombok.config": "llama/lombok.config"}},
     "release-gate": {"workflow": ".github/workflows/publish.yml",
                      "gates": ["publish-snapshot", "publish-release"],
                      "exemptions": ".github/release-gate-exemptions.txt"},
     "run-scripts": {"patterns": [".github/workflows/*.yml", ".github/actions/*/action.yml"]},
     "artifact-timeouts": {"patterns": [".github/workflows/*.yml"],
                           "exempt": {"scorecard.yml": "<reason>"}, "max-minutes": 30},
     "dependabot": {"interval": "weekly", "day": "saturday", "groups": true},
     "maven-versions": {"poms": ["pom.xml"], "family": "java-maven", "ignore-groups": ["net.ladenthin"]},
     "publication-wiring": {"workflow": ".github/workflows/publish.yml", "channels": ["snapshot", "release"]},
     "post-release": {"signing-key": "<primary key fingerprint>",
                      "bytecode": [{"files": "*-ffm-*.jar", "major": 66}, {"files": "*", "major": 52}]},
     "proof-escapes": {"languages": ["tla", "jml"], "exclude": ["vendor/**"],
                       "exempt": [{"file": "src/main/jml/X.jml", "token": "assume", "count": 1,
                                   "reason": "<why this one is acceptable>"}]}
   }
   ```

   Complex input lives there (and in `.github/release-assets.json` for the publication); simple
   input is an action input.
3. **Templates.** `python3 -m actionlib.common.templates --write` (with `lib/` of a checkout of this
   repository on `PYTHONPATH`) writes every template the configuration selects into a new
   repository; `common/check-templates` keeps them equal afterwards. `{{owner}}` and `{{repo}}` in
   a template become the repository's owner and name; the ref after `@` in a `uses:` line may
   differ (each repository's Dependabot moves its own pins).
4. **Maven builds that run a tool of this repository** (the license collector of a fat jar) find
   it through `ACTIONS_DIR` (`common/setup`, the reusable SonarQube workflow) or, locally, in a
   checkout next to the repository (`../actions`).

## Versions

`main` is always releasable; a release is a tag `v<major>.<minor>.<patch>` on it, and the tag is
what Dependabot proposes to the repositories. A change a repository has to adapt to (an input
renamed, a check that fails more) is a new major version, and the release notes say what to do.
Repositories may sit on different releases for a while; `java/check-maven-versions` does not
compare those pins, the Dependabot pull requests are the reminder.

After a release, the next pull request moves the caller templates
(`templates/*/.github/workflows/*.yml`) to it: they pin this repository by commit, with the
version as comment (`@<commit> # v1.2.3`), so a repository written from them starts on a release
that exists and its Dependabot takes over from there. Nothing moves them here: Dependabot has
never opened a pull request for `templates/`, so their third-party pins are bumped by hand as
well. `lib/tests/test_actions.py` holds every template ref to a commit and the templates to one
release of this repository.

## Artifact timeouts

An artifact transfer has no timeout of its own: in a Publish run of java-llama.cpp
(42675444364) an `actions/upload-artifact` step hung for hours after a build of a minute and a
half, and GitHub's 360 minutes were the only limit. The longest transfer measured over two
complete runs of that pipeline took 18 s. `common/check-artifact-timeouts` holds every workflow
to this shape:

```yaml
env:
  ARTIFACT_TIMEOUT_MINUTES: ${{ vars.ARTIFACT_TIMEOUT_MINUTES || '20' }}
jobs:
  build:
    steps:
      - uses: actions/upload-artifact@<commit> # v7.x.y
        timeout-minutes: ${{ fromJSON(env.ARTIFACT_TIMEOUT_MINUTES) }}
```

The value is the repository variable `ARTIFACT_TIMEOUT_MINUTES` (Settings, Secrets and variables,
Actions, Variables) when it is set, else the default in the workflow (at most `max-minutes`, 30).
A personal account has no variables above the repository; an organization's variable of that name
applies to its repositories too. `fromJSON` makes the number `timeout-minutes` needs, so a variable
that is not a whole number fails the run. A composite action cannot set `timeout-minutes` on its
own steps, which is why the four publication actions that transfer artifacts are not covered: the
step that calls one can carry a timeout.

## Dependabot

Dependabot reads `.github/dependabot.yml` from each repository's default branch and cannot take it
from another repository, so every repository carries its own, and they differ: the Java template
(`templates/java/.github/dependabot.yml`) covers one Maven build, BroomCabinet sixteen Maven and
three pip projects, others only GitHub Actions. What they share is the rule, and
`common/check-dependabot` holds every repository to it: each entry of `updates` runs
`interval: weekly` on `day: saturday` and has at least one entry in `groups` (or names a
`multi-ecosystem-group`). A week of updates is then one pull request per ecosystem, one merge and
one run of the pipeline on main, instead of one per dependency. The `dependabot` section of
`.github/actions-config.json` changes the rule (`interval`, `day`, or `null` for any day, `groups`);
a repository without the file fails. The file is read with a small reader for the block style of
these files; an anchor, a tag, a block scalar or a flow mapping fails the check instead of being
guessed at.

## Proof escapes

A machine-checked proof can be green and prove nothing: a `sorry` left in a Lean proof, an `axiom`
added next to the theorem it then "proves", a `PROOF OMITTED` in a TLAPS module, an `assume` in a
JML contract. Each is accepted by its checker, at most with a warning in a log.
`common/check-proof-escapes` fails on them in the tracked `.tla`, `.lean`, `.v` (Coq only when the
file looks like Coq, not Verilog), `.thy`, `.dfy` and `.jml` files and in the JML annotations of
`.java` files, counting a token only outside comments and string literals. The table of tokens and
why each one leaves a proof unchecked is `TOKENS` in `lib/actionlib/common/proofescapes.py`.

The `proof-escapes` section of `.github/actions-config.json` picks the `languages` (default all;
a listed language must have a file), `exclude`s globs, and `exempt`s an escape that is a decision
rather than a defect: `{"file", "token", "count", "reason"}`, matched exactly. More or fewer
occurrences than `count` fail, so a new escape cannot hide behind an old exemption, and an
exemption that matches nothing fails as stale. A scan without a single file of an enabled language
fails too (exit 2), which is why this repository, with no proofs, does not run it on itself.

It covers the syntactic class only. A vacuous definition (a predicate defined as `True`), a
specification that states the wrong thing, or an escape built by metaprogramming passes it; those
need negative controls (mutants the proof must reject) and the checkers' own accounts of what a
theorem rests on: `#print axioms` and lean4checker for Lean, `Print Assumptions` for Coq, tlapm's
omitted obligations for TLAPS.

## Development

```bash
python3 -m unittest discover -s lib/tests -t lib     # the library, the actions' structure, the templates
PYTHONPATH=lib python3 -m actionlib.common.runscripts # bash -n over this repository's run scripts
PYTHONPATH=lib python3 -m actionlib.common.artifacttimeouts # the artifact steps carry the timeout
PYTHONPATH=lib python3 -m actionlib.common.dependabot  # the Dependabot schedule and groups
PYTHONPATH=lib python3 -m actionlib.common.proofescapes --root <repository> # escape hatches in its proofs
```

`lib/tests/test_actions.py` holds every action and reusable workflow to what a consumer relies on:
each script and module an action names exists next to it, each input it reads is declared, every
third-party action is pinned to a commit, and this README lists every action and workflow.

## License

`MIT OR Apache-2.0` (see `LICENSES/`), like the `.github` directories of the repositories it serves.
