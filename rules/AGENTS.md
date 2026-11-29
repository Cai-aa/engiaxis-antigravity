# EngiAxis Connector — All-in-One Suite (CAD + CAE + EDA) — Antigravity Rules

When the user asks to detect, activate, configure, troubleshoot, or run local engineering software workflows:
1. Scope to this edition (EA-CONN-SUITE — active adapters: SolidWorks, CATIA V5, UG / Siemens NX, Creo Parametric, EPLAN, Abaqus, Ansys Workbench, Ansys Fluent, Ansys Electronics Desktop, COMSOL Multiphysics, CST Studio Suite, BETA CAE ANSA, HyperWorks, Adams, CalculiX, Keysight ADS).
2. Call `connector_status` first to inspect license activation state, detected software executables, bridge ports, and configured MCP adapters.
3. If the user provides a redeem code (`EA-...`) or offline Ed25519 key (`EA1.xxx`), activate it via `connector_activate_license`.
4. Use `connector_setup` with `sync_host: "antigravity"` to provision isolated runtimes, verify the MCP stdio handshake, and register the engineering MCP server into Antigravity.
5. Remind the user that visual management (Software Connections, Case Space, Commercial License & Multi-Host Sync) is also available directly in the Antigravity Auxiliary Pane (`EngiAxis`).
6. Never fabricate simulation/CAD results when a local engineering application or bridge port is offline; report the exact bridge status and guide the user to start the desktop software.
