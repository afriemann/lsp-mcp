# Tasks

## 1. Implementation

- [x] 1.1 Update tests/test_server.py: replace test_tool_descriptions_follow_conventions with checks for <=250 chars, instructions set and <=600 chars, instructions contain 'absolute', '0-based', 'note', 'Request failed'; replace_symbol_body mentions '@'; get_call_hierarchy mentions incoming and outgoing
- [x] 1.2 Rewrite descriptions in lsp_mcp/server.py, remove _POS/_FAIL, add instructions= to MCPServer
- [x] 1.3 Run pytest, ruff; tick tasks, archive change
