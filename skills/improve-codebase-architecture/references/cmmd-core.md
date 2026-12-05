# CMMD core map

The four core areas of the CMMD repo, where they live, and what binds them. Checked against CMMD `origin/main` on 2026-12-05. Run the path check before you trust it.

## Path check

It covers every path the churn command below counts, because `git log` on a missing path prints nothing and looks like zero churn. From the review worktree (`$REVIEW`), after the sync step:

```sh
for p in \
  server/services/sidekick server/services/sidekick/chat-runtime server/services/sidekick/tool-handlers \
  server/services/sidekick/providers server/services/sidekick/provider-adapters server/repositories/sidekick \
  agentic-api/src/chats agentic-api/src/chats/streaming agentic-api/src/chats/use-cases agentic-api/src/chats/queue \
  agentic-api/src/chat-connector-sources agentic-api/src/chat-library client/src/components/sidekick client/src/pages/chats-threads \
  server/services/workspace-connectors server/services/composio server/services/mcp server/services/mcp/connectors \
  agentic-api/src/composio agentic-api/src/custom-connectors agentic-api/src/external-tools/connectors \
  client/src/components/connectors client/src/components/custom-connectors \
  server/services/brain server/repositories/brain server/routes/brain \
  agentic-api/src/brain-rag agentic-api/src/brain-storage client/src/components/brain client/src/domains/brain-documents \
  agentic-api/src/private-chat-attachments agentic-api/src/brain-storage-analytics client/src/pages/brain \
  client/src/components/marketplace/connectors \
  agentic-api/src/agentic-ai/tools/brain-docs agentic-api/src/agentic-ai/tools/knowledge agentic-api/src/agentic-ai/tools/chats agentic-api/src/agentic-ai/tools/chat-library \
  agentic-api/src/agentic-ai/tools/custom-connectors agentic-api/src/agentic-ai/tools/external-tools agentic-api/src/agentic-ai/tools/workspace-connectors agentic-api/src/agentic-ai/tools/connection-sharing; do
  git cat-file -e "$BASE:$p" 2>/dev/null || echo "gone: $p"
done
```

When a path is gone, find where it went and use the new path for this run. Update this file only when you are working in the cmmdstack repo:

```sh
git ls-tree -r -d --name-only "$BASE" | grep -iE 'sidekick|chat|connector|composio|mcp|brain' \
  | grep -vE 'node_modules|fixtures|archive|migrations|mobile/|tests?/|^docs/|^\.agents/' | awk -F/ 'NF<=4'
```

## Where the code is heading

CMMD's `AGENTS.md` freezes the monolith (`server/`) for features: everything new goes to agentic-api, under `.agents/rules/legacy-api/migration-protocol.md`. That rule is in force now. ADR-048 (`docs/adr/ADR-048-The-Agent-Record-Is-The-Agent-Core-Identity-And-agentic-api-Owns-Chats.md`, Proposed) adds that agentic-api owns chats. CMMD has a second, unrelated ADR-048, about Activity, so always cite this one by its file name. A candidate that moves logic into `server/` goes against the freeze and needs the callout in its card. A candidate that moves a seam from `server/` into agentic-api goes with it.

## Sidekick

The assistant a person talks to. It picks tools, reads context and answers. Sidekick is never an Agent (the chat ownership ADR-048 above): Sidekick chats have no agent id.

- Server runtime: `server/services/sidekick/` (`chat-runtime/`, `tool-handlers/`, `providers/`, `provider-adapters/`, `action-providers/`, `context-tag-resolver/`), with `server/repositories/sidekick/`.
- Agent tools it calls: `agentic-api/src/agentic-ai/tools/`. Most of that folder serves other apps. Count only the core subfolders as core: `brain-docs`, `knowledge`, `chats`, `chat-library`, `custom-connectors`, `external-tools`, `workspace-connectors` and `connection-sharing`.
- Client: `client/src/components/sidekick/`.
- ADRs: ADR-025 (Sidekick skills on the card write task artifacts), ADR-044 (Sidekick memory is a snapshot frozen per chat, plus a recall per message).

## Sidekick chat

The conversation itself: threads, messages, streaming, attachments and the sources a chat pulls in.

- agentic-api: `agentic-api/src/chats/` (`streaming/`, `use-cases/`, `queue/`, `guard/`, `agent-messages/`, `learning/`), `chat-library/`, `chat-connector-sources/`, `private-chat-attachments/`.
- Client: `client/src/pages/chats-threads/`, `client/src/components/sidekick/thread-detail/`, `client/src/components/sidekick/drawer-history/`, `client/src/components/agentic/chat-sources/`.
- Calls: the chat page and the Sidekick drawer stream straight from agentic-api (`client/src/lib/agentic/transport.ts`). `server/` joins only when a tool calls back into it.
- ADRs: the chat ownership ADR-048 above, ADR-041 (links to internal items are explicit cmmd URLs, rendered by one shared component). Command Center chat terms are in `CONTEXT.md`.

## Connectors

The outside apps Sidekick can read from and act in. The code uses several names for this idea: Composio, custom connectors, workspace connectors, MCP connectors, external tools, chat connector sources, and "Apps" in the product. That spread of names is itself a finding to check. Ask whether one concept has one module, or several modules that each own part of it.

- Composio: `agentic-api/src/composio/` (`catalog/`, `marketplace/`, `workspace-credentials/`, `adapters/`), `server/services/composio/`.
- Custom connectors: `agentic-api/src/custom-connectors/` (`oauth/`, `auth/`, `guard/`, `resilience/`, `import/`), `client/src/components/custom-connectors/`.
- Workspace and MCP connectors: `server/services/workspace-connectors/`, `server/services/mcp/connectors/`, `agentic-api/src/external-tools/connectors/`.
- Client: `client/src/components/connectors/`, `client/src/components/marketplace/connectors/`.

## Brain

The company's documents and what Sidekick knows from them: upload, storage, search, and the document editor.

- agentic-api: `agentic-api/src/brain-rag/` (`adapters/`, `use-cases/`, `maintenance/`), `brain-storage/`, `brain-storage-analytics/`.
- Server: `server/services/brain/`, `server/repositories/brain/`, `server/routes/brain/`.
- Client: `client/src/components/brain/`, `client/src/domains/brain-documents/`, `client/src/pages/brain/`.
- Glossary: Spec Document, Project Glossary and Brain storage subscription are in `CONTEXT.md`. Brain itself has no entry yet.

## Proof scripts

CMMD keeps scripted proofs in `.agents/verify/`. List the ones for the core:

```sh
git ls-tree -d --name-only "$BASE" .agents/verify/ | grep -iE 'sidekick|chat|connector|composio|brain'
```

On 2026-12-05 there were 36. Most cover Sidekick features and Brain upload and search. None was named for chat streaming or custom connectors, though both were among the top churn areas. A proof's name is a hint, not coverage: read the proof's features before you call an area unproven.

## Churn

File changes per directory over 90 days, across the core.


```sh
git log "$BASE" --since=90.days --no-renames --name-only --format= -- \
  server/services/sidekick server/repositories/sidekick server/services/brain server/repositories/brain server/routes/brain \
  server/services/composio server/services/mcp server/services/workspace-connectors \
  agentic-api/src/chats agentic-api/src/chat-library agentic-api/src/chat-connector-sources agentic-api/src/private-chat-attachments \
  agentic-api/src/agentic-ai/tools/brain-docs agentic-api/src/agentic-ai/tools/knowledge agentic-api/src/agentic-ai/tools/chats agentic-api/src/agentic-ai/tools/chat-library \
  agentic-api/src/agentic-ai/tools/custom-connectors agentic-api/src/agentic-ai/tools/external-tools agentic-api/src/agentic-ai/tools/workspace-connectors agentic-api/src/agentic-ai/tools/connection-sharing \
  agentic-api/src/brain-rag agentic-api/src/brain-storage agentic-api/src/brain-storage-analytics \
  agentic-api/src/composio agentic-api/src/custom-connectors agentic-api/src/external-tools/connectors \
  client/src/components/sidekick client/src/pages/chats-threads client/src/components/brain client/src/pages/brain \
  client/src/domains/brain-documents client/src/components/connectors client/src/components/custom-connectors client/src/components/marketplace/connectors \
  | grep -vE '(^|/)(__tests__|__fixtures__|fixtures)(/|$)' | sed 's#/[^/]*$##' | cut -d/ -f1-4 | sort | uniq -c | sort -rn | head -15
```
