# Contributing to shaerpour.nexus

Small fixes and documentation improvements can go straight to a pull request. For a new module or a larger change, search the existing issues and open a feature request to discuss the API and scope. [Issue tracker](https://github.com/shaerpour/shaerpour.nexus/issues)

## Set up a checkout

Fork the repository and clone your fork into a path ending in `ansible_collections/shaerpour/nexus`. Both a clone and a linked worktree need this layout for `ansible-test`. The commands below use Python 3.13 to match CI. Replace `YOUR_ACCOUNT` with your GitHub username.

```bash
git clone git@github.com:YOUR_ACCOUNT/shaerpour.nexus.git ~/src/collections/ansible_collections/shaerpour/nexus
cd ~/src/collections/ansible_collections/shaerpour/nexus
git switch -c my-change
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install 'ansible-core>=2.19.0'
export ANSIBLE_COLLECTIONS_PATH="$(cd ../../.. && pwd)"
```

Set the collection path from the root of the checkout you are editing so `ansible-doc` and `ansible-playbook` load that copy. Confirm the module path before testing.

```bash
ansible-doc -F shaerpour.nexus
```

## Change a module

Start with the module and its matching integration target. For a new repository format, use [repository_raw.py](plugins/modules/repository_raw.py) as a reference. For storage, start with [blob_store_file.py](plugins/modules/blob_store_file.py). Keep format-specific payloads and state comparisons in the module so they can be reviewed alongside the argument spec.

1. Check the create, read, and update payloads against a test Nexus. Compare fields the module manages. Account for extra server fields, defaults, and secrets omitted from responses.
2. Keep the argument spec, `DOCUMENTATION`, and `EXAMPLES` in sync. Use snake_case options, mark secrets with `no_log=True`, and use the shared connection spec and doc fragment. Declare the next release in `version_added` for new modules or options.
3. Preserve idempotency and check mode. A second identical run should report no change. Check mode should read current state and predict changes without issuing writes.
4. Register a new module in the `all` action group in [meta/runtime.yml](meta/runtime.yml). Add its matching target under [tests/integration/targets](tests/integration/targets) and update the README module list.
5. Inspect the rendered documentation, for example with `ansible-doc shaerpour.nexus.repository_raw`.

## Verify a change

Run the sanity checks from the collection root using the same invocation as CI.

```bash
ansible-test sanity --venv --python 3.13 -v
```

Integration targets create, update, and delete resources with predictable names. Use a disposable Nexus instance. Copy the ignored local configuration from the template once, then fill in its URL and credentials.

```bash
cp tests/integration/integration_config.yml.template tests/integration/integration_config.yml
```

Run the target for the module you changed. Omit the target name to run the suite. Targets carry the `unsupported` alias because they depend on external services.

```bash
ansible-test integration repository_raw --allow-unsupported -v
```

Use a `test-` prefix and clean up in an `always` block. Cover check-mode prediction, creation, an identical rerun, an update, invalid option combinations, and deletion. Exercise the types the module supports. The S3 target also needs an existing bucket on an S3-compatible service reachable from Nexus. The [integration workflow](.github/workflows/integration.yml) shows the Nexus image, S3 mock, and connection settings used in CI.

For documentation changes, check relative links, module names, and sample options. Syntax-check changed playbook examples with `ansible-playbook --syntax-check` before submitting them.

## Changelogs and pull requests

- A new module appears in the release notes through its `version_added`. Other user-facing changes need a YAML fragment in `changelogs/fragments/`. Create the directory if needed. Use `minor_changes` for improvements and `bugfixes` for fixes. Test-only and CI-only changes need no fragment.
- Give the fragment a descriptive name such as `fix-docker-anonymous-pull.yml`. An example entry follows below.
- Keep each PR focused. Use a Conventional Commit title such as `fix(repository_docker): preserve anonymous pull on update`. The squash merge uses this title. Link related issues, describe the behavior change, and record the checks and Nexus version you tested.
- Maintainers prepare releases with `antsibull-changelog`. Version bumps and generated changelog updates belong in the release PR. After merge, pushing the matching `v<version>` tag triggers the [release workflow](.github/workflows/release.yml), which checks the tag against `galaxy.yml`, builds the collection, publishes to Galaxy, and creates the GitHub release.

```yaml
bugfixes:
  - repository_docker - keep the anonymous pull setting when updating a repository.
```

Contributions use the collection's GPL-3.0-or-later license. Match the license header of neighboring source files. [License](COPYING)
