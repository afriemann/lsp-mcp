# Proposal

## Why

Tool descriptions are ~1200 chars each with repeated boilerplate, costing tokens every turn when tools are exposed natively and hurting discovery.

## What Changes

- Cut each tool description to at most 250 characters, verb-first
- Move shared rules (absolute file_path, 0-based positions, note semantics, call order) into one server `instructions` string of at most 600 characters
- Update tests to assert the new limits

## Capabilities

### New Capabilities

### Modified Capabilities
- `tool-description-quality`: Description length, wording and server-level instructions

## Impact

lsp_mcp/server.py, tests/test_server.py, spec tool-description-quality. No behavioural change to tool results.

## Product intent

Agents (actors) navigate code via LSP tools instead of grep; must keep: all ten tools, note/failure semantics, decorator rule; trust model: language-server text is data.
