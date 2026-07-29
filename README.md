[README.v1.md](https://github.com/user-attachments/files/30511539/README.v1.md)
# dbnk — Business Account Application (v1)

Warm, editorial, unhurried — a private-bank reading of a compliance form.

A nine-step client onboarding flow for a business account with **dbnk**, a digital financial institution operating under a Canadian EMI. Built as a single self-contained Design Component — open the HTML file directly in a browser, no build step, no dependencies.

## Look and feel

- Paper palette: warm off-white (`#F3F1EC`) surfaces, ink `#14140F`, deep green `#14342B` for actions
- Newsreader for headings, IBM Plex Sans for interface text, IBM Plex Mono for figures and metadata
- Generous whitespace, hairline rules, quiet amber for outstanding items instead of red errors
- Pill radio controls and chips; 9–14px radii throughout

## Running it

```bash
git clone <this-repo>
cd <this-repo>
open "Onboarding Flow.dc.html"   # or double-click the file
```

Serve it over HTTP if your browser blocks local module loads:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Files

| File | Purpose |
| --- | --- |
| `Onboarding Flow.dc.html` | The whole application — markup, state and logic |
| `support.js` | Runtime that renders the component |

## The flow

1. **Contact Details** — applicant identity, role, messaging channels
2. **Company Details** — legal identity, registered office, tax identifiers, regulatory status
3. **Business Profile** — activities, websites, markets, counterparties, financials and account purpose
4. **Directors & Owners** — people and entities, capacities, shareholding and voting, PEP screening
5. **Structure Review** — ownership map derived from step 4, with auto-calculated beneficial owners
6. **AML & Internal Controls** — applicability, AML programme, governance questions, restricted activities
7. **Products & Services** — multicurrency accounts, optional Cashier
8. **Document Upload** — document list generated from the answers given
9. **Declaration** — outstanding-items review, signature and submission

## UX decisions

- **Progress is always legible.** Percentage complete, minutes remaining, and per-step counts of what is still open.
- **No error walls.** Nothing turns red on arrival; each step carries a running checklist of what is still outstanding, and the Declaration step summarises every gap with a jump link.
- **Conditional questions are explained.** Follow-ups are labelled with why they appeared, and the rail reports how many questions were skipped as not applicable.
- **Delegation is first-class.** Any step — or a single document — can be handed to a colleague, who receives a link scoped to that step alone.
- **Structure is drawn, not described.** The ownership chain is built by adding parties, then rendered as a map with effective beneficial-ownership percentages and a 25% threshold flag.
- **Resumable.** A magic link reopens the application where it was left.

## Tweakable props

| Prop | Type | Default |
| --- | --- | --- |
| `brandName` | string | `dbnk` |
| `showTimeEstimates` | boolean | `true` |


## Related versions

Three visual directions share the same content and logic:

- **v1** — warm paper palette, serif headings, editorial calm
- **v2** — high-contrast fintech: dark nav rail, geometric sans, blue accent
- **v3** — glass panels, neutral light wash, purple used only as a thin accent
