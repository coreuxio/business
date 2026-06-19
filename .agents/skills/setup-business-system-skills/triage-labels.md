# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual strings used in this repository or optional external sync target.

| Canonical role | Local/default label | Meaning |
| --- | --- | --- |
| `needs-triage` | `needs-triage` | Owner or maintainer needs to evaluate this work |
| `needs-info` | `needs-info` | Waiting for more information |
| `ready-for-agent` | `ready-for-agent` | Fully specified and safe for an agent |
| `ready-for-human` | `ready-for-human` | Requires human judgment, approval, or access |
| `wontfix` | `wontfix` | Will not be actioned |

When a skill mentions a role, use the corresponding local/default label unless `system/config.yml` or an external sync policy says otherwise.
