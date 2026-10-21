**agentux-apps** holds AgentUX's web interfaces for the remote side: the **Command console** for operators and **AgentUX Office**, a 2D view of an organization's work for the people who lead it. They are plain JavaScript modules with no build step, and they follow `main` rather than being released.

They are views only. The source of truth is AgentUX Command (the organization's state) and each node's agentuxd (the runs). The local cockpit is in [agentux-desktop](https://github.com/agentux-os/agentux-desktop/wiki).

| | |
|---|---|
| [[Command Console\|Command-Console]] | The fleet console: nodes, agents, limits, commands, enrollment |
| [[Office]] | The Office MVP and its projection adapter |
| [[Development]] | Serving, demo data, tests, configuration |

See also [AgentUX Command](https://github.com/agentux-os/agentux-os/wiki/AgentUX-Command) in the AgentUX wiki.
