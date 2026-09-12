# Generic custom ACP providers for goose

**Status:** proposed

**Upstream context:** [aaif-goose/goose#6285](https://github.com/aaif-goose/goose/issues/6285)

## Problem

`goose` has an internal ACP subprocess client (`AcpProvider`), but its provider
registry exposes only compiled integrations for a fixed set of ACP agents. The
existing **Custom provider** flow supports only HTTP APIs compatible with OpenAI,
Anthropic, or Ollama. A user therefore cannot configure an installed ACP agent such
as Kiro without a new compiled provider wrapper.

The desired experience is parallel to the current HTTP custom-provider experience:

1. In `goose configure`, choose **Custom provider**.
2. Choose an ACP-provider option and describe a locally installed ACP agent.
3. Save the provider under a user-defined name.
4. Run `goose configure` again and select that saved provider from the normal provider
   list, then choose any provider-specific options that it exposes.

Kiro is the motivating example. Its documented stdio command is `kiro-cli acp`
(optionally `--agent <name>`). Pi, whose hand-coded `pi-acp` route already exists,
is the regression and illustrative example for the generic path.

## Goals

- Add a declarative, user-defined ACP provider engine alongside the current custom
  HTTP engines.
- Persist only the configuration needed to launch and identify an ACP agent; do not
  add credentials to the configuration format.
- Discover and expose configured custom ACP providers in the same CLI and desktop
  provider-selection surfaces as saved HTTP custom providers.
- Launch an ACP child process safely over stdio using the existing `AcpProvider` /
  `AcpProviderConfig` lifecycle, including work directory, MCP forwarding, session
  handling, cancellation, and capability negotiation.
- Make agent-specific launch command, arguments, environment additions/removals,
  optional working-directory behavior, mode mapping, and model/config-option choice
  declarative.
- Validate configuration early and provide actionable setup errors when a command
  cannot be found or cannot initialize as ACP.
- Document Kiro and Pi setup examples without asserting endorsement or changing the
  existing built-in Pi integration.

## Non-goals

- Replacing or removing existing built-in ACP providers.
- Creating a remote ACP transport; version one is local subprocess stdio only.
- Storing secrets or implementing a generic authentication flow. Agents retain their
  own authentication and can read required variables from the process environment.
- Making all ACP-agent capabilities identical. Unsupported session resume, terminal
  delegation, and host-client limitations retain their existing behavior until they
  are independently addressed.
- Automatically downloading arbitrary executables or accepting shell snippets.
  Command and arguments are structured fields and are never passed through a shell.

## Proposed configuration model

Extend the declarative/custom provider model with a local ACP engine rather than
forcing it into an HTTP-compatible schema. The format needs a versioned explicit
transport/engine discriminator and these fields:

```json
{
  "name": "kiro-acp",
  "display_name": "Kiro (custom ACP)",
  "engine": "acp",
  "command": "kiro-cli",
  "args": ["acp", "--agent", "my-agent"],
  "env": {"EXAMPLE_FEATURE": "1"},
  "env_remove": [],
  "modes": {
    "auto": ["<agent-supported-mode>"],
    "smart_approve": ["<agent-supported-mode>"],
    "approve": ["<agent-supported-mode>"],
    "chat": ["<agent-supported-mode>"]
  },
  "model_config_option_id": null,
  "session_config_options": {}
}
```

Exact field names and absence/presence semantics must follow the source repository's
serialization conventions. Mode IDs are optional: an empty mapping allows agents
that do not offer compatible mode IDs. Unknown or incompatible modes must fail
clearly rather than silently selecting an unintended permission level.

The configuration is stored in the same user custom-provider location and read by
the same registry path as HTTP custom providers. A configured ACP provider receives a
stable provider identifier that does not collide with built-in provider IDs.

## Architecture

1. **Model and persistence.** Extend `goose-providers` declarative configuration with
   ACP-specific structured configuration, validation, and backwards-compatible serde
   support. Preserve existing OpenAI/Ollama/Anthropic formats unchanged.
2. **Registry.** Update custom/declarative registration to construct an ACP-backed
   `Provider` from the saved configuration and register its name and setup metadata.
3. **Runtime adapter.** Translate the saved schema into `AcpProviderConfig`; resolve
   the executable through the established `SearchPaths` approach, spawn without a
   shell, and retain existing MCP-server forwarding and subprocess cleanup.
4. **CLI and desktop.** Add an ACP choice to Custom-provider creation and editing.
   Collect name, executable, repeated arguments, optional environment additions and
   removals, and advanced ACP options. The second configuration pass must list the
   saved provider just as it lists custom HTTP providers.
5. **Setup and errors.** Test command discoverability and ACP initialization at
   setup/selection time where practical. Report whether failure is command discovery,
   process launch, invalid ACP initialization, or downstream authentication. Never
   log redacted values or secrets.
6. **Documentation.** Update the ACP-provider and custom-provider guides with
   structured Kiro and Pi examples, lifecycle/capability caveats, security guidance,
   and how to remove or edit a saved provider.

## UX sketch

CLI custom setup first asks for an engine:

```text
Select a custom provider type
  OpenAI-compatible HTTP
  Anthropic-compatible HTTP
  Ollama-compatible HTTP
  ACP agent (local stdio)
```

For ACP it asks for display/name, executable, positional arguments, optional
configuration fields, and then saves it. The normal provider picker shows, for
example, `Kiro (custom ACP)` and `Pi (custom ACP)` alongside built-in providers.

The desktop dialog presents the same engine switch and structured fields—not a free
form shell command. It validates required fields before save and surfaces launch or
handshake errors during provider setup.

## Examples

### Kiro

```json
{
  "name": "kiro-acp",
  "display_name": "Kiro (custom ACP)",
  "engine": "acp",
  "command": "kiro-cli",
  "args": ["acp"]
}
```

For a named Kiro agent, use `"args": ["acp", "--agent", "my-agent"]`. Actual mode
and model option IDs must be negotiated from the installed Kiro version, not assumed
by `goose`.

### Pi

```json
{
  "name": "pi-custom-acp",
  "display_name": "Pi (custom ACP example)",
  "engine": "acp",
  "command": "pi-acp",
  "args": []
}
```

This does not replace `pi-acp`, the built-in provider. It verifies that a custom ACP
provider with equivalent launch details registers and operates through the generic
mechanism.

## Security and compatibility

- Spawn the exact executable plus argument vector; never invoke a shell.
- Resolve executables using approved search paths and show resolved paths only where
  they contain no secret material.
- Reject empty commands, invalid names, duplicate/colliding provider IDs, unsupported
  field combinations, malformed modes, and non-string environment values.
- Preserve the current environment by default; remove or add only explicitly
  configured fields. UI must label environment values as potentially sensitive.
- Treat downstream ACP implementations as untrusted local programs with their own
  file/network/tool permissions. Mode mapping must be conspicuous because it affects
  authorization behavior.
- Feature-detect capabilities through ACP initialization; custom extensions are
  optional and must not be required.

## Verification plan

### Unit and serialization tests

- Deserialize valid ACP config; reject malformed, shell-like/empty, conflicting, and
  HTTP/ACP mixed configurations.
- Assert stable provider IDs, display names, collision behavior, custom-provider
  directory loading, and old HTTP configuration compatibility.
- Assert faithful conversion of command, args, environment mutations, modes, model
  options, and session options into `AcpProviderConfig`.

### Runtime/integration tests

- Use a controlled fake stdio ACP executable to assert argument-vector delivery,
  environment mutation, PATH resolution, initialize/session lifecycle, prompt,
  cancellation, MCP forwarding, mode selection, and cleanup.
- Register a custom Pi-shaped config and prove it appears in normal provider listing
  and constructs the generic ACP runtime rather than the built-in `PiAcpProvider`.
- Exercise failed executable resolution, non-ACP output, rejected initialization,
  unsupported configured mode, and downstream authentication errors without leaking
  sensitive values.
- Cover both legacy and state-machine agent paths whenever provider behavior crosses
  either path.

### Interface tests

- CLI: create, persist, list/select, edit/delete, and invalid-input flows using
  deterministic prompts or direct command-level harnesses.
- Desktop: form validation, persistence request shape, provider-list appearance, and
  launch-error presentation with mocked backend responses.

### Delivery prerequisites

Before implementation, confirm the upstream issue is eligible under goose's
contribution policy. Issue #6285 is closed with an invitation to reopen if generic ACP
remains unavailable; obtain maintainer direction, attach this design (or an agreed
upstream equivalent), and ensure it is marked **Ready** on the Goose project board.
Do not present this proposal as an approved upstream design until those steps are
complete.
