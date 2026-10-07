# Roadmap

What has shipped and what's likely next. Not a commitment or a timeline; see [CHANGELOG.md](https://github.com/farzadnadiri/peykan/blob/main/CHANGELOG.md) for what landed when.

## Shipped

**0.2.0, as Peykan** (published as `mcp-can` until then)
- `mcp` 2.x SDK; SSE, streamable HTTP and stdio transports all verified
- Listens on `127.0.0.1` by default, with DNS-rebinding protection
- Five MCP prompts and server instructions aimed at small local models
- UDS over ISO-TP (VIN, DIDs, DTCs with status, clearing) with a simulated engine ECU that keeps DTC history
- J1939 multi-packet transport (BAM) and per-ECU DM1 reporting
- Recorded log analysis, signal extraction, replay and recording; a bundled sample drive
- Real-hardware support with a read-only-by-default transmit policy, ID allowlist and audit log
- Seven fault scenarios with state effects consistent across DBC, J1939, OBD and UDS
- Battery voltage throughout; live OBD Mode 01 values; OBD replies matched to their request

**0.1.x, as mcp-can**
- J1939 support; fault injection; correlated driving model; realistic cabin and airbag signals
- Typed tool output, frame-history buffer, vehicle snapshot, live dashboard
- IDs accepted as hex strings and J1939 acronyms

## Likely next: AI ergonomics

- **A smaller tool set for small models**, e.g. `--tools basic` exposing only snapshot, OBD, DTCs and faults. 22 tools is a lot for an 8B model.
- **Queryable DBC resources** (`dbc://message/{name}`, `dbc://signal/{name}`) instead of one full dump.
- **Confirmation (elicitation) before write services**, on clients that support it.
- **Dashboard upgrades**: signal trend graphs, a fault selector, and a feed of MCP tool calls as they happen.

## Likely next: protocols and realism

- **More fault scenarios** that combine symptoms (e.g. a coolant leak that slowly overheats).
- **UDS**: 29-bit and extended addressing, more DIDs, ReadDTCInformation sub-functions beyond status-mask reads.
- **J1939**: RTS/CTS transport, DM2 (previously active DTCs), address claim.
- **CAN FD** support once a use case needs >8-byte classic frames.

## Likely next: hardware and deployment

- **Field verification on real vehicles** across makes, and adapter-specific notes from that.
- **Optional bearer-token authentication** for servers exposed beyond localhost.
- **PyPI trusted publishing** instead of a stored token.
- **MCP registry listings** under the new name.

## Deliberately not planned

Full OAuth2/OIDC, OpenTelemetry, and certified-tool features (flashing, coding): out of proportion to an educational / prototyping project. Revisit if there's real demand.
