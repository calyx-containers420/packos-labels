# PackOS Labels for Claude

Official quotes for custom printed roll labels from [PackOS](https://packos.ai), inside Claude. Describe a
label or share its artwork (a PDF), and Claude asks only what PackOS needs, then returns the price PackOS's
estimating engine gives: price per label, total, the price-break table, one-time tooling and lead time. Save
the quote to your PackOS account, start an order on packos.ai, or hand a label that cannot be priced online
(foil, oversize, special effects) to a PackOS specialist.

## What it installs

- **The `packos` connector** — PackOS's remote MCP server at `https://mcp.packos.ai/mcp` (streamable HTTP).
- **The `quote-labels` skill** — how to use the connector well: read artwork first, ask only what PackOS asks,
  never recompute a price, and how to handle a label PackOS will not price online. It carries a label-buying
  guide (material, finish, white ink, storage, copy position, effects) so Claude can advise someone who has never
  specified a label, within the options PackOS really offers.
- **Commands (Claude Code only)**: `/packos-labels:quote`, `/packos-labels:quote-artwork` (finds the PDF in your
  workspace and uploads it) and `/packos-labels:compare`. The claude.ai build leaves them out
  (`scripts/build-claude-ai.sh`): claude.ai offers commands to the model as skills and ignores
  `disable-model-invocation`, so a shortcut was picked instead of `quote-labels` and skipped the workflow.

The connector also offers ready-made starters wherever MCP prompts show (the "+" menu in claude.ai, `/mcp__packos__…`
in Claude Code): Quote a label, Quote my label artwork, Compare price breaks, Quote several labels, Check a PackOS quote.

## What it sends, and to whom

Every request goes to PackOS (`mcp.packos.ai`, operated by Calyx Containers). Quoting needs no account: the
label details you describe, or the artwork file you share, are sent to PackOS to be read and priced. Artwork
is kept as an upload in PackOS so the quote can be reopened with its file. Saving a quote, starting an order
and asking a specialist require signing in to PackOS (OAuth); the specialist hand-off shares your account's
email with PackOS Sales so they can reply. The plugin runs nothing on your computer.

## Install

From the Claude plugin directory, or in Claude Code from this folder:

```
claude --plugin-dir ./packos-labels
```

On claude.ai or Claude Desktop, the connector can also be added on its own under Customize › Connectors with the
URL `https://mcp.packos.ai/mcp`.

Prices are ex-works, in US dollars, with freight and tax not included, valid for 30 days. The assistant never
places an order or takes payment: orders are checked and paid for by you on packos.ai.

## Privacy and support

- Privacy policy: https://packos.ai/privacy
- Terms: https://packos.ai/terms
- Support: https://packos.ai/contact

## License

The plugin's files are licensed under the Apache License 2.0 (see `LICENSE`). "PackOS" and its logo are
trademarks of Calyx Containers and are not licensed (see `NOTICE`). The PackOS service the connector reaches
is not part of this repository.

## Manufacturer setup

Ask “Connect our LabelTraxx shop and test a quote through to a ticket.” The manufacturer skill uses the enabled PackOS gateway, the plant’s own pricing and its private PackOS review page. In Claude Code use `/packos-labels:manufacturer-setup`.

Manufacturer setup includes the first estimating sync. Confirm the shop in Connections, ask Claude to start the sync, and follow its receipt before pricing the first test ticket.

## IT setup

Ask “Register our ERP and EDI systems and verify a test artwork import.” In Claude Code use `/packos-labels:integration-setup`. The directory review can register several read-only shadow identities in the signed-in workspace. The artwork workflow follows one selected file into Vault. Both require their tools on the connected gateway. Manufacturer setup can also resume from the shop's current sync and pricing state.

For recurring artwork, ask “Connect our artwork folder and verify the next revision.” Claude can use Connected folders in the signed-in Vault, reuse an existing watch and read the file’s saved version. Availability and provider consent are shown in the workspace. If you return later, supply the folder report ID and generation to resume the same check.

For an ERP sample, ask “Compare these customer numbers and SKUs with our manufacturer mappings.” The integration skill can prepare the identifier columns locally from a CSV. On a gateway that offers mapping previews, it reports exact matches and which source records need review.

In Claude Code, use `/packos-labels:resume-test-ticket` to follow an already approved manufacturer test. In Claude.ai, ask “What happened to our test ticket?” with its original workspace, company and test reference. The receipt reports the recorded writer state. On an enabled gateway it can briefly follow the same run for a verified external ticket ID.

IT Connect can prepare X12 004010 TEST purchase orders (850) and warehouse inventory advice (846) on a gateway with the ERP EDI tools enabled. Open the signed-in ERP connection, reconcile a test file against its receiving record, and follow order acknowledgments, ship notices and invoices in the ERP.
