# Working in shaerpour.nexus

This guide applies throughout the collection. Use [CONTRIBUTING.md](CONTRIBUTING.md) for environment setup, test commands, changelog fragments, and release conventions.

## Find the files for a change

| If the change affects | Start here | Check alongside it |
| --- | --- | --- |
| A resource's options or behavior | `plugins/modules/<module>.py` | `tests/integration/targets/<module>/tasks/main.yml` and the module's embedded examples |
| Authentication, TLS, or REST handling | [Shared client](plugins/module_utils/client.py) | [Connection doc fragment](plugins/doc_fragments/connection.py) and callers across modules |
| A new resource | Closest module and its integration target | [Action group](meta/runtime.yml), README, target aliases, and `version_added` |
| Test or release automation | [.github/workflows](.github/workflows) | Contributor commands, [collection metadata](galaxy.yml), and [changelog configuration](changelogs/config.yaml) |

## Review the patch

- Trace the requested change through the Ansible argument spec, Nexus payload, read-back comparison, and reported `changed` value. Preserve existing option names and defaults unless the change calls for a compatibility adjustment.
- For check mode, verify that each path that would create, update, or delete a resource returns the expected prediction before writing to Nexus.
- Keep credentials in the ignored integration configuration. Use the template for shareable configuration changes.
- Run the matching integration target for behavior changes and sanity checks for module changes. Record the commands run and any missing prerequisites in the handoff so the next contributor can reproduce the result.
