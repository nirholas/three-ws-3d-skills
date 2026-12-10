# Security policy

Do not open a public issue for a vulnerability. Report it privately, either way:

- GitHub: **Security, Report a vulnerability** on this repository.
- Email: [security@three.ws](mailto:security@three.ws). The disclosure policy is at
  [three.ws/trust](https://three.ws/trust#disclosure).

Include the `three-ws-3d` version you have installed, the agent and its version, and the steps to reproduce.

## Scope

This repository has no executable code: it is Markdown skills and JSON manifests. The skills
tell an agent to call the hosted three.ws API (`https://three.ws/api/...`) with `curl` or
MCP, sending the user's API key from an environment variable. A skill that would lead an agent
to leak that key, send it to another host, or run something the user did not ask for is in
scope.

The three.ws API, its sign-in and the files it generates are run by three.ws, and reports about
them use the same channels. Only the latest version receives fixes.
