![Peykan: connecting AI agents to vehicle systems](https://raw.githubusercontent.com/farzadnadiri/peykan/main/docs/images/peykan-banner.jpg)

# Peykan Wiki

**Peykan** is an MCP (Model Context Protocol) server that gives LLMs and AI agents access to vehicle data: CAN bus frames and DBC-decoded signals, OBD-II, UDS over ISO-TP, and SAE J1939. It ships with a simulated vehicle, so you can try everything without hardware, and it can analyse recorded CAN logs or connect to a real CAN adapter behind a read-only-by-default safety policy.

```bash
pip install peykan
peykan demo          # simulated vehicle + MCP server on http://localhost:6278
```

This wiki is the detailed reference; the [README](https://github.com/farzadnadiri/peykan#readme) is the two-minute overview.

## Where to start

| If you want to... | Go to |
|---|---|
| Install it and run a simulated vehicle | [Installation](Installation) → [Quickstart](Quickstart) |
| Connect Claude Desktop, VS Code, Cursor, Ollama or MCP Inspector | [Connecting MCP Clients](Connecting-MCP-Clients) |
| See every tool and prompt an AI client can use | [MCP Tools Reference](MCP-Tools-Reference) |
| See every `peykan` command | [CLI Reference](CLI-Reference) |
| Analyse a recorded `.asc` / `.blf` / `.trc` / candump log | [Recorded CAN Logs](Recorded-CAN-Logs) |
| Read VINs, data identifiers and DTCs over UDS | [UDS over ISO-TP](UDS-over-ISO-TP) |
| Work with trucks and buses (29-bit IDs, PGNs, DM1) | [SAE J1939](SAE-J1939) |
| Connect a real CAN adapter safely | [Real Hardware and Safety](Real-Hardware-and-Safety) |
| Make the simulated vehicle misbehave on purpose | [Fault Injection](Fault-Injection) |
| Understand OBD-II and the DBC diagnostic protocol | [Diagnostics and OBD-II](Diagnostics-and-OBD) |
| Configure it with environment variables | [Configuration](Configuration) |
| Use the live web dashboard | [Dashboard](Dashboard) |
| Run it in Docker | [Docker and Deployment](Docker-and-Deployment) |
| Understand how it's built | [Architecture](Architecture) |
| Contribute or run the tests | [Development and Testing](Development-and-Testing) |
| Fix something that isn't working | [Troubleshooting](Troubleshooting) |
| See what's planned | [Roadmap](Roadmap) |

## What's in the box

- **MCP server** (`peykan server`): 22 tools, 5 prompts and a DBC resource over SSE, streamable HTTP or stdio, plus a live [dashboard](Dashboard).
- **Simulated vehicle** (`peykan simulate`): four 11-bit ECUs from a DBC, OBD-II and UDS responders, a J1939 engine/brake/cluster side, all driven by one consistent driving model, with seven [fault scenarios](Fault-Injection).
- **CLI** (`peykan ...`): the same capabilities from a terminal, plus log recording and replay.
- `peykan demo` runs the simulator and server in one process, which is what you want on a laptop (see [Troubleshooting](Troubleshooting#no-frames--tools-return-nothing)).

## Scope

Built for learning, prototyping and AI-assisted diagnostics experiments. It is not a certified automotive tool; on a real vehicle, keep the default read-only policy unless you know exactly what a request does. MIT licensed, see [LICENSE](https://github.com/farzadnadiri/peykan/blob/main/LICENSE).
