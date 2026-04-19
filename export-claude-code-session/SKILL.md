---
name: export-claude-code-session
description: A skill for exporting a Claude Code session as a markdown file.
user-invocable: true
---

Export the current Claude Code session as a markdown file.

The session id is `${CLAUDE_SESSION_ID}`.

```sh
cat path/to/session/file.jsonl | \
  jq -r '
    select(.type == "user" or .type == "assistant") |
    (
      if (.message.content | type) == "string" then .message.content
      elif (.message.content | type) == "array" then
        [.message.content[] | select(.type == "text") | .text] | join("\n")
      else "" end
    ) as $text |
    select(
      ($text | length > 0) and
      ($text | test("^<local-command-caveat>") | not) and
      ($text | test("^<command-name>") | not) and
      ($text | test("^<bash-input>") | not) and
      ($text | test("^<bash-stdout>") | not)
    ) |
    "### \(.type) (\(.timestamp))\n\n\($text)\n"
  '
```
