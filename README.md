# T-IA Connect Skills

Skills (instruction packs in Markdown) that teach an AI assistant how to drive **T-IA Connect** through its REST API, its MCP server and its Copilot. They are published here, outside the software: T-IA Connect does not embed, download or install them.

You decide what to install. They are plain text: **read them before installing them**, and edit them freely.

## Content

| Folder | Use |
|---|---|
| `skills/tia-connect-api` | REST API: routes, authentication, prerequisites |
| `skills/tia-connect-mcp` | MCP router, then one `tia-connect-mcp-*` skill per domain (14) |
| `skills/tia-connect-copilot` | Copilot router, then one `tia-connect-copilot-*` skill per domain (11) |

Each skill is a folder with a `SKILL.md` and an optional `references/` folder.

## Operation skills (`tia-op-*`)

One short skill per TIA Portal operation, loaded at the moment of the operation: prerequisites, order of the calls, the Siemens rules that matter and how to verify the result. Written from the TIA Portal information system (help, V20), reworded, with the topics named at the end of each skill. They complement the domain skills above. Most procedures have not been replayed end to end on a real project: treat them as guidance and verify each result.

| Skill | Operation |
|---|---|
| `tia-op-compile` | Compile |
| `tia-op-cpu-protection` | CPU properties and protection |
| `tia-op-data-blocks-udt` | Data blocks and data types |
| `tia-op-diagnostics` | Diagnostics |
| `tia-op-download-online` | Download and online |
| `tia-op-hardware-add-device` | Add devices and modules |
| `tia-op-libraries` | Libraries |
| `tia-op-network-profinet` | PROFINET network |
| `tia-op-opcua-webserver` | OPC UA and web server |
| `tia-op-plc-tags` | PLC tags |
| `tia-op-plcsim-create-load` | Create and load a simulated PLC |
| `tia-op-plcsim-drive-values` | Drive and observe simulated values |
| `tia-op-program-blocks` | Program blocks |
| `tia-op-project-languages` | Project languages and texts |
| `tia-op-project-lifecycle` | Project lifecycle |
| `tia-op-safety` | Safety program |
| `tia-op-software-units` | Software units |
| `tia-op-supervision-prodiag` | ProDiag supervision and PLC alarms |
| `tia-op-technology-objects` | Technology objects |
| `tia-op-unified-buttons-events` | Buttons and events |
| `tia-op-unified-connect-plc` | Connect the HMI to the PLC |
| `tia-op-unified-create-hmi` | Create a WinCC Unified HMI |
| `tia-op-unified-indicators-animations` | Indicators, animations and alarms |
| `tia-op-unified-parameter-sets` | Recipes (parameter sets) |
| `tia-op-unified-screens` | Create a screen |
| `tia-op-unified-simulate` | Simulate the HMI |
| `tia-op-unified-tags` | Create HMI tags |
| `tia-op-unified-users` | Unified users and access rights |
| `tia-op-version-control` | Version control |
| `tia-op-watch-force` | Watch and force tables |

## Install with an AI assistant

Give this prompt to your AI assistant (Claude Code, Codex or another client that reads skill folders):

```text
Install the T-IA Connect skills from https://github.com/feelautom/T-IA-Connect-Skills
1. Clone or download the repository and READ every SKILL.md you are about to install, then show me the list of skills and their purpose.
2. Ask me which families I want: API, MCP, Copilot, operations (tia-op-*).
3. Copy only the chosen folders from skills/ into my skills folder (Claude Code: ~/.claude/skills/ ; Codex: ~/.codex/skills/ ; another client: its documented skills folder). Do not overwrite a folder I changed without asking.
4. Do not run any script from the repository and do not change any other file.
5. Tell me what you installed and where.
```

To install by hand, copy the folders you want from `skills/` into your client's skills folder.

## Versions

The skills follow the tool catalogue of the software. Use the skills of the version you run.

### 2.8.x (current: 2.8.589)

- API skill: routes of the REST API at this version.
- MCP skills: 14 domains, generated from the MCP tool declarations of this version.
- Copilot skills: 11 domains, 472 advertised tools.

When a new version of T-IA Connect changes its tools, a new section is added here and the skills are updated. Older versions: use the repository tag of that version when one exists.

## Notes

- No secret, key or customer data is stored here.
- The skills are advisory: the software always re-checks authorization, licence and approvals on every call.
