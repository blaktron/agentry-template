# Security policy

This template is part of the Agentry open core; one policy covers all of
it. **Do not open a public issue for a security vulnerability.**

Report it as described in the core's
[SECURITY.md](https://github.com/blaktron/agentry/blob/main/SECURITY.md):
email **security@secureagentry.net** (or use GitHub's private vulnerability
reporting on this repository).

What would count here: a default in `agent.yaml` or `AGENT.md` that makes a
QuickAgent built from this template declare less than it uses, reach
something it did not declare, or carry a secret; or an example that a
scanner should catch and does not.

Malicious content on a registry is reported to that registry, not here. For
Agentry's hosted registry, email **abuse@secureagentry.net** with the
QuickAgent's name and version, or post the report signed in, to
`POST /api/v1/agents/{ns}/{name}/abuse-reports`. For a self-hosted one, write
to the address its operator publishes.
