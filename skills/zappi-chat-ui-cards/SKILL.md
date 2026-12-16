---
name: zappi-chat-ui-cards
description: >-
  Use when changing, adding, reviewing or briefing a coding agent on Zappi's
  in-chat MCP UI cards (pots, quote, send, receive) in zappi-nest: buttons,
  states, copy, styling, tests or screenshots.
---
# Zappi chat UI cards

The in-chat cards that the Zappi MCP server shows (pots, quote, send, receive). The code is in `armmosikyan66/zappi-nest`, not `edogbeatz/zappi`. Repo work goes to a cloud agent (load `code-changes`). Paste the facts below into its brief.

## Where the cards live
- `src/mcp/ui/`. One `.ts` file per card, with a `.spec.ts` beside it.
  - `pots-card.ts` (`ui://zappi/pots`), `quote-card.ts` (`ui://zappi/quote`), `send-card.ts` (`ui://zappi/send`), `receive-card.ts` (`ui://zappi/receive`).
  - `zappi-card-theme.ts`: the shared CSS (`ZAPPI_CARD_THEME_CSS`) for the quote and send cards.
  - `quote-send-confirm.ts`: decides whether `quote_send` attaches the quote card.

## How a card works
- One static HTML document built in TypeScript (for example `potsCardHtml()`). MIME `text/html;profile=mcp-app`, served with `registerResource`.
- The tool points at it with `_meta.ui.resourceUri` and `openai/outputTemplate`.
- The CSP allows no connect, resource or frame domains.
- Host protocol is `postMessage` JSON-RPC:
  1. The card calls `ui/initialize`, then sends `ui/notifications/initialized`.
  2. The host sends `ui/notifications/tool-result`. The card reads `params.structuredContent`.
  3. The card reports its height with `ui/notifications/size-changed`.
- Theme comes from `hostContext.theme` (`light` or `dark`) and host CSS variables. The pots card remaps only chrome variables (`--bg`, `--card`, `--text`, `--muted`, `--line`, `--font`, `--radius`) and keeps its own `--zappi-*` brand tokens.

## Buttons
- A button never holds a token.
- Pots card: posts `ui/message` (role `user`, one text block), or `ui/open-link` when `hostCapabilities.openLinks` is set and the row has a safe `https` cashier URL.
- Pair here has no URL. It posts `Pair pot {name} here`. After it posts, the note says "Posted in chat. Send that message so the agent continues."
- Pots and receive cards have no `tools/call`. The send card calls `tools/call` with `name: "send"` when `hostCapabilities.serverTools` or `hostCapabilities.tools` is set, else falls back to `ui/message`. Approve uses `ui/open-link` for a safe `approveUrl`.

## Pots data and states
- `list_pots` rows: `name`, `usdb`, `btc`, `status`, `attachment`, `session`, `actions`, and `sendUrl` / `depositUrl` once a `potId` exists.
- Status values: `Attached` (badge shows Paired), `Not paired`, `Not paired to this chat`, `Pairing`, `Paired elsewhere`.
- `Paired elsewhere` = attachment `attached`, session `unattached`, plus `pairedClientKind`.
- Actions: `start_pairing`, `revoke`, or an attach URL rewritten to `start_pairing` before the card sees it.
- Rule (Edgar, 2026-12-14): a `Paired elsewhere` pot shows only the full-width primary Pair here button and "The other app stays paired." Send and Add money show only once the pot is paired here. Pair here shows when `actions` has `start_pairing`. Pairing here adds this chat and does not remove the other app's grant.

## Style and copy
- Quote and send cards use `ZAPPI_CARD_THEME_CSS` (web app palette, radius, control height).
- Pots card buttons: `btn-primary`, `btn-secondary`, 40px min height, 12px radius.
- Short plain English. Dollars as `0.00 USD`.
- Check `context/standing-rules.md` in `edogbeatz/grok-bots`. Say Spark if needed, never Orchestra, Flashnet or Nest. Say USD, not USDB.

## Tests
- Jest specs connect an in-memory MCP client, read the resource, and assert on the HTML string.
- Run: `npm test -- --testPathPatterns='mcp/ui/pots-card.spec|mcp/list-pots-result.spec' --watchAll=false` (change the pattern for other cards).

## Screenshot a card
1. Write `potsCardHtml()` (or the card's HTML) to a file.
2. Load it in an iframe on a parent page.
3. Answer `ui/initialize` with `hostContext.theme`, then post `ui/notifications/tool-result` with `structuredContent` (for example `pots`).
4. Screenshot the parent page in headless Chrome. Show every state you changed side by side.

## Delivery
- Cloud agents use branch prefix `cursor/`. Their PR tool may not be able to write to `zappi-nest`; then share the compare link `https://github.com/armmosikyan66/zappi-nest/compare/develop...<branch>?expand=1` so a repo owner opens the PR.
- Track the change in Linear (workspace skribz, team LaunchPad, project Zappi).
