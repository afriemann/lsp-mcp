# tool-description-quality Specification

## Purpose
Keeps MCP tool descriptions short and verb-first so agents can discover and choose tools, with shared conventions stated once in the server instructions.

## Requirements

### Requirement: Each MCP tool description includes a trigger condition and semantic advantage

Each of the ten MCP tool descriptions registered in `server.py` SHALL be at most 250 characters, SHALL open with a verb and the key noun within its first 100 characters, and SHALL state when to prefer the tool over grep, read or write where such an advantage exists. The `replace_symbol_body` description SHALL retain the decorator rule and the `get_call_hierarchy` description SHALL retain the direction values 'incoming' and 'outgoing'.

#### Scenario: Description length ceiling

- **WHEN** an agent lists the registered tools
- **THEN** every description is at most 250 characters

#### Scenario: Verb-first opening

- **WHEN** an agent reads any tool description
- **THEN** its first 100 characters contain a verb and the key noun

#### Scenario: get_symbols_overview has trigger condition

- **WHEN** an agent reads the `get_symbols_overview` tool description
- **THEN** the description indicates the tool should be used before reading an entire file to navigate its structure

#### Scenario: find_declaration has trigger condition

- **WHEN** an agent reads the `find_declaration` tool description
- **THEN** the description indicates the tool is for navigating to where a symbol is defined

#### Scenario: find_referencing_symbols has trigger condition

- **WHEN** an agent reads the `find_referencing_symbols` tool description
- **THEN** the description indicates the tool should be used before renaming or deleting a symbol

#### Scenario: rename_symbol has semantic advantage stated

- **WHEN** an agent reads the `rename_symbol` tool description
- **THEN** it states that every reference including imports and aliases is updated, in preference to find-and-replace

#### Scenario: get_diagnostics_for_file has trigger condition

- **WHEN** an agent reads the `get_diagnostics_for_file` tool description
- **THEN** the description indicates the tool should be used after editing a file to surface errors without a separate build step

#### Scenario: Position convention and failure signalling stated

- **WHEN** an agent reads the server instructions
- **THEN** the server instructions state that line/character are 0-based and explain what a non-empty `note` means

### Requirement: Tool descriptions preserve correct parameter guidance

The server SHALL set an `instructions` string of at most 600 characters stating once that file_path is absolute, that line/character are 0-based, the name-path format, the `note` and 'Request failed' failure semantics, and the key call order. Per-tool descriptions SHALL NOT repeat those statements. The decorator rule for `replace_symbol_body` SHALL be preserved in its description.

#### Scenario: Instructions set and bounded

- **WHEN** a client initializes the server
- **THEN** the server instructions are non-empty and at most 600 characters

#### Scenario: file_path absolute path requirement preserved

- **WHEN** an agent reads the server instructions
- **THEN** they state that file_path must be an absolute path

#### Scenario: note field check instruction preserved

- **WHEN** an agent reads the server instructions
- **THEN** they instruct the agent to check `note` first and state what a non-empty note means

#### Scenario: replace_symbol_body decorator rule preserved

- **WHEN** an agent reads the `replace_symbol_body` tool description
- **THEN** it explains that new_body not starting with '@' preserves existing decorators and starting with '@' replaces them
