# QuickFi Design System — brief for AI agents

> Generated from `figma-plugin/code.js`. Do not edit by hand; run `node scripts/gen-design-md.js`.
> CI fails if this file drifts from the token source.

You are generating UI for QuickFi, an equipment-finance platform. This file contains every value you need. **Do not invent colours, sizes, or spacing.** If you need something that is not here, see *When a value is missing* at the end.

---

## The seven rules

1. **Never use a raw hex in a component.** Reference a token by name. This is what makes retheming possible.
2. **Never put white text on the brand green.** It measures 3.02:1 and fails. The brand green takes a near-black label. (`text/on-action` is mode-split — white in light, near-black in dark — because it pairs with the `action/filled/*` fills, not with the brand green.) QuickFi's green button is `action/filled/primary` + `text/on-primary`, resolved by the brand engine, never `brand/green` the primitive.
3. **Never use the brand green for body text.** At 3.02:1 it clears the 3:1 bar for large text and UI boundaries by 0.02 and nothing more. There is no green text token: a link is `text/link`, blue under every credit line.
4. **Never signal status with colour alone.** Success shares the brand hue, so a bare green dot is ambiguous. Always pair with an icon *and* a text label.
5. **One primary action per screen.** Two green buttons compete and neither reads as the answer.
6. **Touch targets are minimums, not fixed heights.** Use `minHeight`, never `height`, or text clips at large font scales.
7. **Navigation is native.** Tab bars, navigation bars, sheets and menus use the platform's own component. Tokens cross platforms; layouts do not. See *Platform components* below.

---

## Building a screen

Work back to front. These five are **structural only** — none of them changes colour for interaction state; that job belongs to `action/selected` (see *Action* below).

| Layer | Token | What goes here |
|---|---|---|
| 1. Background | `container/background` `#EFF2EF` / `#222522` | Every screen background. Always tinted. **Only section headers sit directly on it.** |
| 2. Surface | `container/surface` `#FFFFFF` / `#2D312D` | Cards, sheets, list rows, dialogs, nav bars, tables. Everything lives here. In light mode this is pure white — the lightness ceiling — so it is the LEAST toned of the group, not the most. |
| 3. Surface-1 | `container/surface-1` `#DFE5DF` / `#353935` | One elevation step ABOVE surface: a tab bar or nav bar sitting over a list of raised rows. |
| 4. Surface-2 | `container/surface-2` `#D1D9D1` / `#3B423B` | One step past surface-1, for whatever needs to read as more prominent still. Neither surface-1 nor surface-2 is required on a screen that never nests this deep — there is no surface-3: a dialog or sheet sits on a scrim, which resets the stack, so a modal reuses `container/background` (full-bleed sheet) or `container/surface` (centred dialog). |
| 5. Subsurface | `container/subsurface` `#D3DBD3` / `#383F38` | Recessed wells **inside** a surface, and the fill of a DISABLED field. An enabled field has no fill — see *Text input*. |

Because the background is tinted, surface reads by fill and **needs no border** (1.13 light, 1.17 dark). Surface-1 and surface-2 are each derived to clear a separation floor against every tier already placed before them, not just their immediate neighbour — same rule, same floor, in both modes.

> **Direction flips by mode.** `container/subsurface` is *darker* than its parent in light and *lighter* in dark. There is a floor at black but headroom above it — the same reason iOS uses lighter `systemFill` levels. This is correct, not a bug.
>
> **`text/tertiary` is rated ONLY on `container/background` and `container/surface`.** It lands between 3.1 and 4.2:1 on surface-1, surface-2 and `action/selected` — below the 4.5:1 floor. Use `text/primary` or `text/secondary` there instead.
>
> **This ladder is a declared inversion of Material 3's own container contract, by decision.** Material expects `surfaceContainerLowest` to sit at or above `surface`'s own tone and `surfaceBright` to exceed it — headroom that assumes `surface` isn't already the lightness ceiling. Here it is, so a Material bridge (e.g. `platforms/android/Theme.kt`) can only map those slots to `surface` itself or below, never brighter. Fixing it would mean moving `container/surface` off pure white, which every other pairing in this document already audits against — so it is documented, not changed. No token values differ because of this.


---

## Pairing table — which foreground on which fill

**This is the lookup you need most often.** If a fill is not in this table, it is not a fill.

| Fill | Use these foregrounds |
|---|---|
| `container/background` | text/primary · secondary · tertiary — SECTION HEADERS ONLY |
| `container/surface` | text/primary · secondary · tertiary — all content lives here |
| `container/surface-1` | text/primary · text/secondary — text/tertiary is NOT rated here in either mode, and neither is text/link |
| `container/surface-2` | text/primary · text/secondary — text/tertiary is NOT rated here in either mode, and neither is text/link |
| `container/subsurface` | text/primary · text/secondary — text/tertiary is NOT rated here in either mode |
| `action/selected` | text/primary · text/secondary · text/link — a link inside a selected row keeps its blue: 4.81:1 at worst, asserted per credit line. text/tertiary is NOT rated here |
| `action/filled/neutral · notify · danger, any state` | text/on-action — never text/primary |
| `feedback/error-bg · feedback/error-bg-pressed — the DANGER button` | feedback/error-text — never feedback/error, which is a graphics value |
| `action/filled/primary — any state` | text/on-primary — resolved per credit line with the fill; never text/on-action, never text/primary |
| `action/filled/disabled` | text/on-action-disabled — never text/disabled |
| `action/outline` | no fill; paired with a text/secondary label — its value matches text/secondary exactly, by design |
| `brand/accent` | text/on-brand — never text/on-action; the fallback and the resolved value both need this exact label |
| `brand/background` | text/on-brand-background — never text/primary blindly; the brand engine checks this per credit line |
| `feedback/{status}-bg` | feedback/{status}-text — never feedback/{status} |
| `feedback/badge` | text/on-badge — never feedback/error as a badge fill |
| `feedback/info · feedback/notify as a button fill` | text/on-action — the only two statuses rated for this |

---

## Colour tokens

Format: light / dark.

### Primitives — reference only

**Never bind a component to these.** They feed the semantic layer; a component referencing `brand/green` or `green/500` directly is what makes retheming impossible. Every use you need is covered by `action/*`, `text/*`, `container/*` or `feedback/*`.

| Token | Values | Use |
|---|---|---|
| `brand/charcoal` | `#3A3A3C` / `#3A3A3C` | PRIMITIVE. The neutral anchor; the grey ramp derives from its hue. Never bind a component to this. |
| `brand/green` | `#25AB3A` / `#25AB3A` | PRIMITIVE. The brand colour, for marks, illustration and marketing artwork. Never bind a component to this directly. It doubles as QuickFi's own seed for the runtime brand engine (tokens/brand-engine.md) — the credit-line accent and container tokens derive from a seed exactly like this one, per partner. **Mode-stable** — one value works on white and on the dark surface, at 3.02:1 on white: fills, headings 24pt+ and borders only. |
| `text/link` | `#0867B1` / `#87C2FE` | Tappable text: inline links and the label of a TEXT button. Not rated on `container/subsurface` (4.12:1 light) or `container/surface-2` (as low as 4.01:1 light across the 216-seed sweep) — use `text/primary` there. On `action/selected` and `container/surface-1` it clears 4.5:1 with almost nothing spare (4.81:1 and 4.53:1 at worst across the sweep, light), so it is not rated there either: a pressed or selected label takes `text/primary`. The neutral fallback is `feedback/info-text`'s value in both modes — the blue a link reads as when no credit line has resolved, rather than the near-black/near-white it used to inherit from the text ramp. NOT brand-derived since 2026-12-17: a link is this blue under every credit line. A brand-coloured link was one more thing to confuse with the accent, and the accent's own lightness push (it is kept off the status colours) had already left a dark accent only 1.4:1 from body text. The brand engine still returns this identifier, at this value. |

### Text — pick by emphasis, then check the pairing table

| Token | Values | Use | On surface |
|---|---|---|---|
| `text/primary` | `#0B0A0F` / `#F3F3F6` | Titles, body, values. Also the label of an OUTLINE button. | 19.73 / 11.93 |
| `text/secondary` | `#3B3B3B` / `#E6E6E6` | Supporting copy, row detail, captions. | 11.20 / 10.59 |
| `text/tertiary` | `#6D6D72` / `#9999A0` | Timestamps and hints. NOT placeholders — a placeholder is `text/secondary`, one token wherever the field sits. Still AA on `container/background` AND `container/surface` — and ONLY there. Everywhere else it lands 3.55-4.02:1, under the 4.5:1 floor: use `text/primary` or `text/secondary`. See the pairing table. | 5.15 / 4.67 |
| `text/disabled` | `#A7A7AD` / `#68686F` | Disabled control labels ONLY, never content. Below AA by design — WCAG 1.4.3 exempts the text of an inactive control by name, and a disabled label that clears the active floor reads as enabled. | 2.39 / 2.39 |
| `text/on-action` | `#FFFFFF` / `#090C08` | Label on every `action/filled/*` intent and on solid feedback fills. MODE-SPLIT: white in light, near-black in dark. | — |
| `text/on-action-disabled` | `#606067` / `#BABAC1` | Label on `action/filled/disabled`. Nothing else — never `text/disabled`, which is a content token. 4.6:1. | — |
| `text/on-badge` | `#FFFFFF` / `#090C08` | The numeral on the count badge. Nothing else. MODE-SPLIT: white in light, near-black in dark — same logic as `text/on-action`, kept separate so badges can retheme independently. | — |
| `text/on-primary` | `#FFFFFF` / `#0B0A0F` | Label on `action/filled/primary` in all three states. Nothing else. Resolved with the fill at runtime: white where white reads on the credit line's colour, near-black where it does not. Never substitute `text/on-action`: it is right for some credit lines and unreadable for others. | — |
| `text/link` | `#0867B1` / `#87C2FE` | Tappable text: inline links and the label of a TEXT button. Not rated on `container/subsurface` (4.12:1 light) or `container/surface-2` (as low as 4.01:1 light across the 216-seed sweep) — use `text/primary` there. On `action/selected` and `container/surface-1` it clears 4.5:1 with almost nothing spare (4.81:1 and 4.53:1 at worst across the sweep, light), so it is not rated there either: a pressed or selected label takes `text/primary`. The neutral fallback is `feedback/info-text`'s value in both modes — the blue a link reads as when no credit line has resolved, rather than the near-black/near-white it used to inherit from the text ramp. NOT brand-derived since 2026-12-17: a link is this blue under every credit line. A brand-coloured link was one more thing to confuse with the accent, and the accent's own lightness push (it is kept off the status colours) had already left a dark accent only 1.4:1 from body text. The brand engine still returns this identifier, at this value. | 5.86 / 7.04 |
| `text/cursor` | `#11641E` / `#8ADF8D` | The caret in a text field. Nothing else. BRAND-DERIVED, to the same value as `border/focus` — a caret and a focus ring are one signal on one control, both saying THIS is where typing goes. This value is QuickFi's own, shown before a credit line resolves. Left unbound, Material resolves the caret to its primary slot, which in this system is `action/filled/neutral` charcoal — a credit line's field would blink in QuickFi's grey. Rated as a graphic (3:1), not as text: a caret is a thin mark, not something anyone reads. Measured against `container/subsurface`, `container/surface` and `container/background`. | 5.18 / 6.72 |
| `text/selection-bg` | `#B6D3B6` / `#374F37` | The wash behind selected text INSIDE a field. Nothing else. BRAND-DERIVED, and deliberately NOT the same token as `action/selected`. `action/selected` is a mix over `container/surface`, drawn with a border; selected text sits inside a field — on `container/background` or `container/surface` now that an enabled field has no fill, and on `container/subsurface` when the field is disabled — with no border to help it. Different backdrop, different separation obligation, so they cannot share one value. `text/primary` must clear 4.5:1 on it. That is the pairing Material never audits, and the reason an unbound selection wash is a risk in a field. | 12.20 / 8.12 |

### Action — fills of an interactive control, by intent and state

Buttons come in **three intents**: primary, notify, danger. PRIMARY carries `text/on-primary`; NOTIFY carries `text/on-action`; DANGER is a pale `feedback/error-bg` fill under `feedback/error-text`. Hover is web-only; mobile has no hover. There is no SUCCESS or INFO filled button (retired 2026-12-20) and no SECONDARY one: a second coloured fill beside the primary made two primaries. Rank is shown by tier (filled, outline, text) and by size.

**The primary is the credit line's real colour (2026-12-20).** This reversed "there is no BRAND intent": a charcoal primary blended into the page and no partner recognised their own programme in it. The brand engine resolves the fill and its label together per credit line and guarantees the label reads in all three states; the values shown here are QuickFi's, the static tier. Never pair it with `text/on-action`: that is right for some credit lines and unreadable for others.

`action/filled/neutral` (charcoal) is what the primary resolves to for a brand with no hue (white, black, grey). It is not a second button to choose.

| Intent | Use | Default | Hover | Pressed |
|---|---|---|---|---|
| `action/filled/primary` | **The one main action on a screen**: Continue, Sign now, Send. Pair with `text/on-primary`. | `#11641E` / `#25AB3A` | `#105C1C` / `#36B24A` | `#0F581A` / `#3FB552` |
| `action/filled/neutral` | The primary's fallback for a brand with no hue. Pair with `text/on-action`. | `#3A3A3C` / `#EDEDED` | `#313133` / `#DEDEDE` | `#28282A` / `#D0D0D0` |
| `action/filled/notify` | The first send of something to a customer. Nothing else. Same purple as `feedback/notify`. | `#8B37C3` / `#A96CD3` | `#7F31B4` / `#B27AD8` | `#7229A5` / `#BB88DE` |
| `action/filled/danger` | The solid error red. **Not a button since 2026-12-20** (the danger button is pale, see *Buttons*); it stays for Material's `error` slot. | `#C8102E` / `#FF8983` | — | — |

| Token | Values | Use |
|---|---|---|
| `action/filled/disabled` | `#DDDDE7` / `#494950` | The ONE disabled fill, shared by every intent — a dead button has no intent. Desaturated — reads inert, not brand. Pair with `text/on-action-disabled`. |
| `action/selected` | `#E2ECE4` / `#384639` | The ONLY token in the system whose job is purely interaction state, not structure. Fill of a selected row, chip or tab, always with a 1px `brand/accent` border and `text/primary` labels; pressed fill for an OUTLINE or TEXT button. Audited against both `container/surface` and `container/surface-1` — the two real layers it sits on top of — not just one. Takes `text/primary` only — `text/link` is not rated on it, same as `container/subsurface`. BRAND-DERIVED: `brand/accent` composited over containerSurface at 12%. This value is QuickFi's own mix, used before login. The engine asserts its floors per credit line — separation from containerSurface and from `action/filled/disabled`, `text/primary` and `text/secondary` on it, and `brand/accent` at 3:1 against it. |
| `border/default` | `#D4D4D4` / `#54545D` | Hairlines, dividers, table rules — plus the stroke of a DISABLED field. Never a button outline, enabled or disabled: a disabled one takes `action/outline-disabled`. NOT a control boundary: at 1.48:1 it cannot carry one. |
| `border/control` | `#858589` / `#7D7D83` | Resting boundary of a text field — on a card or directly on the page. The field has no fill; this stroke is what draws it. A control boundary: clears 3:1 against `container/background` and `container/surface` in both modes, which `border/default`, a hairline, cannot. Deliberately far lighter than `action/outline` — that is label ink, and as a field edge it reads as a heavy box. NOT brand-derived, and rated on background and surface only: it is under 3:1 on surface-1 and surface-2. |
| `border/focus` | `#11641E` / `#8ADF8D` | Focus ring. 2pt, never thinner. BRAND-DERIVED, same override relationship as `text/link`: this value is QuickFi's own pre-resolution; the runtime brand engine (tokens/brand-engine.md) supplies the credit line's tone once known. |

### Feedback — three roles per status, always used together

- **`{status}`** — icon glyphs on a surface, solid fills, 2px borders. Tuned to clear 3:1 for graphics against `container/surface` (measured ≈3.4) — NOT against its own `-bg` tint, where light error measures 2.88:1.
- **`{status}-text`** — text on the tint, and any icon on the tint. The only one of the three safe to read.
- **`{status}-bg`** — the tint.

A banner is: `-bg` behind, `-text` on the icon AND the words. **Never** use `{status}` on `{status}-bg`, for text or for the icon.

| Status | `{status}` — graphic | `{status}-text` — words + banner icon | `{status}-bg` — tint |
|---|---|---|---|
| error | `#F55155` / `#F97774` | `#C1152B` / `#FFA19D` | `#FFE7E4` / `#562D2C` |
| warning | `#C77912` / `#D19251` | `#9B5100` / `#EDB073` | `#FFEEDD` / `#4A3623` |
| success | `#2E9F3C` / `#56B25C` | `#007700` / `#70CB74` | `#E0FAE0` / `#243C25` |
| info | `#1778C9` / `#66A3E2` | `#0867B1` / `#87C2FE` | `#E3F4FF` / `#293C50` |
| notify | `#8B37C3` / `#A96CD3` | `#8548AC` / `#D9A7FE` | `#FBEAFF` / `#433250` |

**`feedback/badge`** `#C8102E` / `#FF8983` is the **count badge** — unread counts, cart totals, alert tallies. Not a status: one solid fill, no `-text` or `-bg` role. Its numeral is `text/on-badge` (5.88:1 light / 8.58:1 dark). Never use `feedback/error` as a badge fill — it is a graphics red tuned to 3:1 and unreadable under a numeral. A badge never appears without its count.

### The green ramp is off-limits

You will find `green/50` through `green/700` in `tokens/values.json`. **Do not reference them.** They are primitives that feed the semantic layer, and binding a component to `green/500` is exactly what makes a system impossible to retheme. Every use you need is already covered by `brand/*`, `action/*`, or the neutral wash `container/subsurface`.

---

## Brand engine — dynamic colour per credit line

QuickFi is white-labelled per credit line (Partner Blue-1, Partner Red-1, Partner Blue-2, QuickFi's own, and others to come). Most tokens above this line are static and brand-agnostic — generated once, identical for every partner. A second tier is **computed at runtime** instead, one derivation per credit line, from a single seed colour. Full spec, algorithm and the seed registry: `tokens/brand-engine.md` and `tokens/credit-lines.json`. Summary:

| Token | Job | Static fallback |
|---|---|---|
| `container/background`, `container/surface`, `-surface-1`, `-surface-2`, `container/subsurface` | Every surface, given a faint per-credit-line tint — same lightness ladder, only the hue changes. Light `container/surface` is the exception and stays pure white. | QuickFi's own tint, the values shown earlier |
| `action/selected` | The selection tint: `brand/accent` composited over `container/surface` at 12%. A mix, not a searched tone, so it cannot drift from the accent beside it. Always drawn with a `brand/accent` border. | `#E2ECE4` / `#384639`, QuickFi's own mix (the pre-login app is the QuickFi app) |
| `action/filled/primary`, `-hover`, `-pressed`, `text/on-primary` | The primary button and its label: the credit line's real colour where a label reads on it, changed only as far as the label needs. A brand with no hue gets the charcoal `action/filled/neutral`. | QuickFi's: dark green under white in light, brand green under near-black in dark |
| `brand/accent` | The border of a selected row, chip or tab; an emphasis/progress bar — never a button fill. | `#11641E` / `#8ADF8D`, QuickFi's own accent |
| `brand/accent-hover`, `-pressed` | A fixed-opacity state layer over `brand/accent` (Material 3's mechanism) — not an independently derived tone. | QuickFi's own |
| `text/on-brand` | Label on a `brand/accent` fill. | `#FFFFFF` / `#0B0A0F`, identical to `text/on-action` |
| `brand/background` | One MORE tinted tonal surface than the card tint above: a credit-line hero card or program switcher. Nowhere else. Named to avoid colliding with the static `container/*` group. | `#DEFBDE` / `#243C25` |
| `text/on-brand-background` | Label on `brand/background`. | `#0B0A0F` / `#F3F3F6`, identical to `text/primary` |
| `text/cursor` | The caret. Always equal to `border/focus`. | the neutral value shown earlier in this document |
| `border/focus` | The focus ring. | the neutral value shown earlier in this document |

**Every surface carries the hue, faintly (2026-12-20).** All five containers take the credit line's hue at a chroma of 0.010 times a per-tier share; light `container/surface` stays pure white. This reversed "the brand reaches less" (2026-12-17), which held the page and the disabled fill neutral: a ladder of pure greys read as disabled. A brand with no hue derives neutral surfaces. `text/link` is still NOT brand-derived: a link is the same blue under every credit line. The two retired page-wash bands equal the derived page, so the wash paints flat.

**Why runtime, not another hand-audited static tier.** This system's whole discipline is measuring every pairing by hand in `tokens/audit.json`. That does not scale to an open-ended list of partner colours picked for marketing reasons, not accessibility ones. Instead the derivation algorithm itself carries the contrast guarantee — muted chroma, a search over lightness until the WCAG floor is met, checked on every mode for every seed, including the surface wash itself — and `scripts/check-brand-derivation.js` proves that guarantee holds, both for today's four seeds and for a synthetic sweep standing in for whatever partner comes next.

**Before a credit line is known** (mid-login, or a brand-agnostic surface like marketing), the app renders the static values above, which are QuickFi's own derivation. Before login the app is the QuickFi app. Once the credit line resolves, every token in the table above is overridden or tinted in place and the change is a cross-fade, not a reload. For a QuickFi customer nothing changes at all.


## Typography

**Work Sans** for display and numerics. **Work Sans** for everything else.

Token names are shared across platforms except `display` and `numericXxl`, which are web-only; **the metrics are not shared, and must not be unified**. 17pt body is correct on iOS; 16sp is correct on Android.


**Thirteen roles on mobile, fifteen on web.** Each has one job. `displayMedium`, `displaySmall`, `titleLarge` and `bodyStrong` were removed early on because each collapsed onto a neighbour in practice. `display` and the largest numeral were removed from mobile later — both were 28pt there, identical to each other, and still small next to Apple's Large Title (34) or M3's Display roles (57/45/36). Mobile's ceiling is `title` (22pt) plus a numeric amount, not a headline treatment inherited from web marketing pages; `display` and `numericXxl` stay web-only, at their original desktop-appropriate sizes.

**Five of the thirteen are the numeric ladder** — `numericXs` 10 / `numericSm` 12 / `numericMd` 14 / `numericLg` 16 / `numericXl` 20, plus web-only `numericXxl` 32. It is a t-shirt scale rather than a small/medium/large trio because the app reached for 12, 14 and 16 and found only 14 and 20 to bind to, and a size that is not in the scale gets hardcoded.

Eight of the thirteen mobile sizes are **identical** across iOS and Android (`title`, `overline`, `tabLabel`, and every rung of the numeric ladder). The numeric ladder's agreement is deliberate, not incidental: an amount is the one thing a customer reads off both apps and compares, so a figure a point larger on one platform reads as a different number's worth of emphasis. The other five roles differ by exactly 1pt: that gap is the genuine platform difference (17pt body vs 16sp body), not drift, and must not be "fixed".


### iOS — Apple Dynamic Type ladder

| Token | Family | Weight | Size / Line height | Tracking |
|---|---|---|---|---|
| `title` | Work Sans | SemiBold | 22 / 28 | -0.2 |
| `label` | Work Sans | SemiBold | 17 / 22 | 0 |
| `body` | Work Sans | Regular | 17 / 22 | 0 |
| `bodySmall` | Work Sans | Regular | 15 / 20 | 0 |
| `caption` | Work Sans | Regular | 13 / 18 | 0 |
| `overline` | Work Sans | SemiBold | 11 / 13 | 1.1 |
| `controlLabel` | Work Sans | SemiBold | 15 / 20 | 0 |
| `tabLabel` | Work Sans | SemiBold | 12 / 16 | 0 |
| `numericXl` | Work Sans | SemiBold | 20 / 25 | 0 |
| `numericLg` | Work Sans | SemiBold | 16 / 21 | 0 |
| `numericMd` | Work Sans | SemiBold | 14 / 18 | 0 |
| `numericSm` | Work Sans | SemiBold | 12 / 16 | 0 |
| `numericXs` | Work Sans | SemiBold | 10 / 13 | 0 |

Line heights are deliberately **off** a 4pt grid. That is Apple's ladder, and matching it keeps text flush with nav bars and system controls. Always pass `relativeTo:` so Dynamic Type works.

**Binding on iOS.** SwiftUI: `.quickFiText(.body)` on a `Text`, colours from `QuickFiColor`. UIKit: `QuickFiTextStyle.body.uiFont` for a `UILabel`'s font, `QuickFiTextStyle.body.attributes` for an `NSAttributedString` (font, kern, line spacing), colours from `QuickFiUIColor` — the same identifiers, typed `UIColor`. Both paths scale with Dynamic Type and set the same line height; `overline`'s uppercase is applied by the SwiftUI modifier but is not an attribute, so a UIKit caller uppercases the string.

### Android — Material 3

| Token | Family | Weight | Size / Line height | Tracking |
|---|---|---|---|---|
| `title` | Work Sans | SemiBold | 22 / 28 | 0 |
| `label` | Work Sans | SemiBold | 16 / 24 | 0.15 |
| `body` | Work Sans | Regular | 16 / 24 | 0.5 |
| `bodySmall` | Work Sans | Regular | 14 / 20 | 0.25 |
| `caption` | Work Sans | Regular | 12 / 16 | 0.4 |
| `overline` | Work Sans | SemiBold | 11 / 16 | 0.5 |
| `controlLabel` | Work Sans | SemiBold | 14 / 20 | 0.1 |
| `tabLabel` | Work Sans | SemiBold | 12 / 16 | 0.5 |
| `numericXl` | Work Sans | SemiBold | 20 / 28 | 0 |
| `numericLg` | Work Sans | SemiBold | 16 / 24 | 0 |
| `numericMd` | Work Sans | SemiBold | 14 / 20 | 0 |
| `numericSm` | Work Sans | SemiBold | 12 / 16 | 0 |
| `numericXs` | Work Sans | SemiBold | 10 / 12 | 0 |

Every line height is a 4pt multiple. Sizes are `sp` and scale independently of `dp` spacing.

### Web — its own tier

| Token | Family | Weight | Size / Line height | Tracking |
|---|---|---|---|---|
| `display` | Work Sans | Bold | 40 / 48 | -0.5 |
| `title` | Work Sans | SemiBold | 28 / 36 | -0.3 |
| `label` | Work Sans | SemiBold | 16 / 24 | 0 |
| `body` | Work Sans | Regular | 16 / 26 | 0 |
| `bodySmall` | Work Sans | Regular | 14 / 22 | 0 |
| `caption` | Work Sans | Regular | 13 / 20 | 0 |
| `overline` | Work Sans | SemiBold | 12 / 16 | 1 |
| `controlLabel` | Work Sans | SemiBold | 14 / 20 | 0 |
| `tabLabel` | Work Sans | SemiBold | 12 / 16 | 0 |
| `numericXxl` | Work Sans | Bold | 32 / 40 | -0.4 |
| `numericXl` | Work Sans | SemiBold | 20 / 28 | 0 |
| `numericLg` | Work Sans | SemiBold | 16 / 24 | 0 |
| `numericMd` | Work Sans | SemiBold | 14 / 20 | 0 |
| `numericSm` | Work Sans | SemiBold | 12 / 16 | 0 |
| `numericXs` | Work Sans | SemiBold | 10 / 14 | 0 |

Wider measures need looser leading than either mobile platform, and `display`/`numericXxl` exist only here — web is the one tier with a genuine hero size (40px) and a large tabular numeral (32px). Emitted as CSS custom properties and utility classes in `platforms/web/quickfi.css` — import that rather than re-declaring values.

**Numerics use tabular figures.** Payment amounts, rates, and amortization rows stack in columns; proportional digits make them ragged.

---

## Spacing, radius, touch

| Group | Values |
|---|---|
| `spacing/*` | xxxs 2 · xxs 4 · xs 8 · sm 12 · md 16 · lg 20 · xl 24 · xxl 32 · xxxl 40 · huge 48 |
| `radius/*` | xs 4 · sm 6 · md 8 · lg 12 · xl 16 · sheet 24 |
| `icon/*` | sm 16 · md 20 · lg 24 · xl 32 |
| `touch/*` | min-target 44 · min-gap 8 · control-height 48 · control-height-lg 44 · control-height-md 40 · control-height-sm 32 · list-row 56 · list-row-two-line 72 |

Spacing is on a 4pt base. `16` is the standard screen edge inset; `24` separates major sections.

### Radius — one step per component

Radius is bound per component, from one ladder. There is no nesting formula: a component keeps its radius wherever it sits.

| Step | Components |
|---|---|
| `radius/xs` (4) | marks and hairline-scale detail, never a control |
| `radius/sm` (6) | small non-control detail |
| `radius/md` (8) | **button (fixed)**, text input, chip, status banner, list row, choice card, a well, a table cell |
| `radius/lg` (12) | **card (minimum)**, a selected list row |
| `radius/xl` (16) | a selected chip, dialogs, large cards |
| `radius/sheet` (24) | bottom-sheet top corners |

Two of those are rules, and they are different KINDS of rule:

**A button is `radius/md` (8dp), fixed.** Not a minimum, not a default — the value. Every tier (FILLED, OUTLINE, TEXT), every intent, every size, every platform. A button that rounds differently from the button beside it reads as a different control, and the one thing a button must not be is ambiguous about being a button. A segment in a segmented control is a button and takes the same radius; its container takes `radius/lg`. There is deliberately no larger-button or pill-button variant in this system: a capsule is a platform idiom (`radius/full` names it, but it is not a token — CSS `999px`, SwiftUI `Capsule()`, Compose `CircleShape`), and no button uses one.

**A card is `radius/lg` (12dp) MINIMUM.** A floor, not a value. A card may round larger where the composition calls for it — `radius/sheet` (24dp) is the top of the authored ladder — but never smaller.

The gap between them is the point. A card at 12dp and a button at 8dp are 4dp apart, so a button sitting inside a card never looks like a miniature of it.

**Every radius came down one step on 2026-12-15** (button 12 to 8, card 16 to 12, and `radius/xs` 2 to 4). The rounder set read as friendly; a financing product has to read as serious and safe. Do not "restore" 12dp buttons.

**Selected is rounder, for a chip and for a row in a list.** A list row is `radius/md` and `radius/lg` when selected, one step. A chip is `radius/md` and `radius/xl` when selected — two steps, on purpose: at chip height `radius/xl` is a full pill, so a chosen chip is the one pill in a row of squared outlines. The shape change is the non-colour cue, so a selected chip carries no check mark. **A tab is not a chip**: it is `radius/md` selected or not, the radius of the buttons it sits beside, and is marked by its tint and border alone. This applies to a row in a LIST (a contact list, a role list) — not to a radio-style choice between a few separate cards, which keep `radius/md` selected or not and are marked by the `brand/accent` border alone.

**Nesting.** A box inside a card never rounds MORE than the card. Beyond that it takes its own component radius; do not compute one. The concentric formula (inner = outer − padding) is only for a shape inset tightly inside another — closer than the outer radius — such as a segment inside its container (12 − 4 = 8). With ordinary card padding it returns 0 and the inner box stops looking related to its card.

**Android costs one line per card.** Material 3 has a single `shapes.medium` slot and stock `Button`, `Card`, `Chip` and `Menu` all read it, so it cannot deliver 8dp and 12dp at once. `QuickFiTheme` binds it to `radius/md`, so **buttons and resting chips are correct for free** and a stock `Card` rounds 4dp under its floor. Give it the shape explicitly:

```kotlin
Card(shape = RoundedCornerShape(QuickFiTheme.radius.lg)) { /* ... */ }
```

Anything reading `shapes.large` already lands on the card floor — that slot binds `radius/lg`. `radius/xl` has no Material slot; reach it as `QuickFiTheme.radius.xl`. On iOS and web there is no shared slot to fight: SwiftUI takes `QuickFiRadius` directly, and `.qf-button-*` already carries `--qf-radius-md`.

**Two border widths.** `border/width-thin` (1px) draws everything at rest: a field, the outline button, a selected control's border, a divider, a table rule. `border/width` (2px) is for attention only: the focus ring, a focused field, a field in error. This reversed "every border is 2px" (2026-12-20): 2px on every resting control read as heavy boxes. When a border goes from 1px to 2px, draw the second pixel inside the box so nothing shifts. On iOS and Android take the platform's own resting border where the control is native.

**Touch minimums:** 44pt target (Apple floor; Material asks 48), 8pt between adjacent targets, 48pt controls, 56pt single-line rows, 72pt two-line rows. **On web, pointer targets are at least 24×24 CSS px**, or spaced so a 24px circle centred on each target does not overlap another (WCAG 2.5.8, AA) — a mouse is precise, but not that precise. A touch-first web layout, anything a phone renders, uses `touch/min-target` (44) as on mobile. The mobile values above do not change.

**Icon sizes** are a glyph scale, not a container scale: `icon/md` (20) is the default, not Material's 24. Avatars and chat thumbnails are deliberately outside it — a separate scale with its own rhythm.

### Elevation — a stacking order

Depth is an **order**, and the order is the whole point. Read it top to bottom and the rule falls out: content is flat, a picked-up card lifts above it, the bars the page scrolls under sit above that, and one floating layer sits above everything.

In-flow content separates **by fill and hairline, never by shadow** — the tinted page is what makes that work. A card that casts a shadow at rest is the bug this ladder exists to prevent.

| Level | Use | dp | iOS / Web geometry | Web |
|---|---|---|---|---|
| `flat` | cards, list rows, tiles — everything in-flow | 0 | no shadow | none |
| `lifted` | a card dragged, reordered or picked up | 2 | 0 1 3 + 0 1 2 | `--qf-shadow-lifted` |
| `raised` | nav bar, tab bar, sticky headers | 4 | 0 3 8 + 0 1 3 | `--qf-shadow-raised` |
| `floating` | dialogs, sheets, menus | 8 | 0 8 24 + 0 2 6 | `--qf-shadow-floating` |

`raised` moved 2 → 4. At 2 a nav bar tied with a lifted card and lost to anything above it, which is backwards — the bar is what the page passes beneath. The old 2dp shadow is `lifted` now, unchanged.

**Both modes carry shadows.** The tint is `shadow/tint` — near-black in light, **pure black in dark**, because a shadow there has to darken a `container/background` of #222522 rather than a near-white page. Dark alphas run four to five times the light ones for the same reason. No platform ever suppressed shadows by theme; Compose, SwiftUI and CSS all draw them in dark, so the previous light-only rule was this system's choice, not a platform default.

**The dp ladder is the cross-platform contract, and it is the only part that can be identical everywhere.** Compose derives blur and offset from elevation dp and exposes only the ambient and spot *colour* — pass `shadowTint` as both, or Compose falls back to its own default and the token does nothing. CSS and SwiftUI take explicit blur and offset, so their geometry approximates Android's render at each step rather than matching it.

Two layers per level, a broad ambient pass and a tight contact pass; one layer reads as a blur rather than as depth. Never fake dark-mode depth with a border on a raised layer — that is the double-outline failure from the self-check below.

---

## Component recipes

**Buttons — three tiers.** All share `radius/md` (8dp — fixed, never a minimum; see *Radius* above) and the `label` type role at the default size (see *Button sizes* below). **Rank is shown by tier and by size, never by a second coloured fill**: one primary per screen, everything beside it is outline or text.

| Tier | Fill | Border | Label | Hover (web) | Pressed | Disabled |
|---|---|---|---|---|---|---|
| Filled | `action/filled/primary` · `action/filled/notify` | — | `text/on-primary` on primary, `text/on-action` on notify | `action/filled/{intent}-hover` | `action/filled/{intent}-pressed` | `action/filled/disabled` + `text/on-action-disabled` |
| Danger (pale) | `feedback/error-bg` | none at rest | `feedback/error-text` | same fill + a 1px `feedback/error-text` border | `feedback/error-bg-pressed` + the same border | `action/filled/disabled` + `text/on-action-disabled` |
| Outline (the quiet button) | none, in every state | `action/outline` at `border/width-thin` (1px) | `text/secondary` | border and label both `brand/accent` | border and label both `brand/accent-pressed` | `action/outline-disabled` + `text/disabled` |
| Text | none | none | `text/primary`, no underline | `action/selected` fill, same label | `action/selected` fill, same label | `text/disabled` |

**The outline button never takes a fill.** Hovered or pressed, its stroke and label take the accent instead: a filled hover made it a second filled button. `brand/accent` and `brand/accent-pressed` are audited as label text on `container/surface` and `container/background` for this. `action/outline`'s value is set equal to `text/secondary`'s, so the border and the label read as one weight. Beside a primary, the outline button may be one size smaller (40 beside 44 on web): size shows rank, and the two are not equalised.

**Danger is pale, and it is for terminal actions.** Delete, Cancel contract, Exit application, "Yes, leave", a delete icon. The fill is the error tint, not a solid red, because the primary is the credit line's real colour and a red line's primary beside a solid red danger button is the same button twice. A pale fill has little room to darken under its own label (5.22:1 at rest in light), so hover adds only a border and pressed adds `feedback/error-bg-pressed` (4.59:1). An icon may lead the label. **Sign out is the exception**: a plain menu item with the sign-out icon, not red. `action/filled/danger` (solid) is no longer a button; it remains for Material's `error` slot.

**A terminal action in a row demotes the primary.** When a terminal action sits on the same row as what would be the primary button, the other button is the OUTLINE (quiet) button, not the primary: quiet "No, stay" beside pale-danger "Yes, leave". Under a red credit line the primary is red, and a red primary beside a red terminal action is two red buttons with opposite meanings. The row then has no primary, which is correct: neither choice should be pushed.

**A dialog on web shows its primary.** A web dialog or modal uses the ordinary buttons: the primary for its main action, the outline button for Cancel, right-aligned. Text buttons in web dialogs were tried on 2026-12-20 and reverted the same day: with no fill on any action, nothing said which one to press. When the dialog's action is terminal, the rule above applies inside it: outline "No, stay" beside pale-danger "Yes, leave", and no primary. On iOS and Android a system alert keeps the platform's own text buttons, with `feedback/error-text` on a terminal one.

**A text button is not a link.** Its label is `text/primary` with no underline; `text/link` is for links in running text. A link INSIDE a selected row, chip or tab keeps `text/link`: it measures 4.81:1 at worst on `action/selected` and is audited there.

**Button sizes — one on mobile, three on web.** Size changes height, side padding and the label role. It never changes radius, border width, colour or state.

| Size | Min height | Label role | Side padding | Use |
|---|---|---|---|---|
| Mobile | `touch/control-height` (48) | `label` | `spacing/lg` (20) | Every button on iOS and Android. The only size there. |
| Large (web default) | `touch/control-height-lg` (44) | `label` | `spacing/lg` (20) | **Web only.** Page-level and form actions; the primary. Fields match it. |
| Medium | `touch/control-height-md` (40) | `controlLabel` | `spacing/md` (16) | **Web only.** Card actions, toolbars, dense forms. |
| Small | `touch/control-height-sm` (32) | `controlLabel` | `spacing/sm` (12) | **Web only.** A pager, an action inside a table row, a view toggle. |

Each height is the label's line height plus even padding. Small keeps `controlLabel` (14px): no size has a type role of its own, so do not shrink a label to `caption` and bold it. Medium and small are for a pointer; on a coarse pointer both grow back to `touch/min-target` (`quickfi.css` does this for `.qf-button-md` / `.qf-button-sm`), and a mobile app never uses them. When in doubt, large. Web large was 48 until 2026-12-20; 44 is the height the product site settled on, and it equals `touch/min-target`.

**Only the primary's fill is brand-coloured.** Filled binds `action/filled/primary` by default, which is the credit line's real colour. Everywhere else the credit line shows up as the muted accent: the focus ring, the caret, a selected control's tint and border, or an emphasized numeral, and never as a link (`text/link` is the same blue for every credit line). See the brand engine section below.

**Never use `border/default` as a button outline**, enabled or disabled. It is a hairline at 1.22:1; an active control boundary needs 3:1, which is what `action/outline` is for, and a disabled one takes `action/outline-disabled`. That token's value is set equal to `text/disabled`'s, the same way `action/outline` is set equal to `text/secondary`'s — a control's boundary and its label are one signal, so they move together. It sits **below** 3:1 on purpose (2.39 light, 2.39 dark): WCAG 1.4.11 exempts inactive components by name, and a disabled control that clears the active threshold looks enabled.

**A disabled glyph takes `text/disabled`, same as a disabled label.** There is no icon colour group — every glyph in this system binds to a `text/*` or `feedback/*` token — and `border/default` is never a glyph colour.

Press feedback on the text tier is deliberately subtle because touch confirms it. On web, pair it with hover rather than relying on it alone.

**Card** — `container/surface` fill, `radius/lg` (12dp) or larger — a floor, not a value; see *Radius* above — `spacing/sm` to `spacing/md` padding. No border needed on a tinted background.

**Text input** — NO fill, a `border/control` border at `border/width-thin` (1px), `radius/md`, `touch/control-height` min height (`touch/control-height-lg` on web), `text/primary` value, `text/secondary` placeholder (NOT `text/tertiary`). On focus the border becomes `border/focus` at `border/width` (2px), the second pixel drawn inside so nothing shifts. On web this is `.qf-input`, which also binds the caret to `text/cursor` and selected text to `text/selection-bg` — never leave a field on the browser's default placeholder grey. A native date popup is fine.

**Text input, error** — the border becomes `feedback/error` at `border/width` (2px); the value stays `text/primary`. Below the field: the error icon (a circled exclamation, not a triangle) and a message in `feedback/error-text`. Never colour alone. **Focused while in error**, the field keeps its red border and its focus ring is `text/primary`, not `border/focus`: under a red credit line an accent ring beside a red border reads as one thick line. On web: `aria-invalid="true"` on `.qf-input`, message in `.qf-input-error`.

**On Android, set the field's colours at the call site — the theme does not do it for you.** Stock `OutlinedTextField` reads Material's `outline` slot, which is bound to `action/outline` (Checkbox, RadioButton and Switch share that slot), so an unconfigured field draws the heavy ink border this recipe forbids. Every `OutlinedTextField` takes:

```kotlin
colors = OutlinedTextFieldDefaults.colors(
    unfocusedBorderColor      = QuickFiTheme.colors.borderControl,
    focusedBorderColor        = QuickFiTheme.colors.borderFocus,
    unfocusedPlaceholderColor = QuickFiTheme.colors.textSecondary,
    focusedPlaceholderColor   = QuickFiTheme.colors.textSecondary,
    disabledBorderColor       = QuickFiTheme.colors.border,
    disabledContainerColor    = QuickFiTheme.colors.subsurface,
    disabledTextColor         = QuickFiTheme.colors.textDisabled,
)
```

Never use the filled `TextField` — its container is the grey fill that reads as disabled. Stock `OutlinedTextField` is 1dp at rest and 2dp focused, which is this recipe. For the error state pass `isError = true` with `errorBorderColor = QuickFiTheme.colors.error` and a `supportingText` in `errorText`.

**Disabled text input** — `container/subsurface` fill, `border/default` stroke, `text/disabled` value. A grey fill means *unavailable* and nothing else, which is exactly why an enabled field does not carry one: filled and enabled read as disabled.

**The stroke identifies the field**, wherever it sits — one field, one look:

| Field sits on | `border/control` vs its backdrop |
|---|---|
| `container/surface` | 3.68:1 / 3.23:1 |
| `container/background` | 3.26:1 / 3.79:1 |

Both clear the 3:1 WCAG 1.4.11 asks of a control boundary, in both modes, and both are rows in `tokens/audit.json`. `border/control` is NOT rated on `container/surface-1` (2.87:1 / 2.87:1) or `container/surface-2` (2.55:1 / 2.53:1) — do not put a field there. Never use `border/default` (a hairline) or `action/outline` (label ink — a heavy box) as an enabled field's border. A field still needs a **visible label**: placeholder-only fields are not sufficient.

A field is the only thing that may sit directly on the background. Cards, rows, banners and every other control still sit on a surface.

**List row** — `container/surface`, `radius/md`, `touch/list-row` min height (`list-row-two-line` with a subtitle), `label` primary line, `bodySmall` secondary in `text/secondary`.

**Status banner** — `feedback/{status}-bg` fill, `radius/md`, `feedback/{status}-text` icon and words. Icon and label both required.

**Count badge** — `feedback/badge` fill, fully rounded, `text/on-badge` numeral in `caption` at `label` weight, tabular figures. Minimum 16pt diameter, hit area untouched — a badge is not a target. Never `feedback/error` as the fill.

**Selected row** — `action/selected` fill, a 1px `brand/accent` border, `text/primary` label, `text/secondary` for a second line. In a list it also rounds one step up, to `radius/lg` (see *Radius* above). Selection is TONAL: the fill is the accent at 12% over `container/surface`, and the border is what draws the boundary. Three alternatives were rejected on sight — a 1px border with no fill (too thin), a solid `brand/accent` fill (it competed with the primary button), and a grey wash (read as disabled; the rejection was the grey, not the wash). Draw the border inside the row's box so selecting never shifts layout. The border is 1px since 2026-12-18 (it was 2px): 2px belongs to button outlines and the focus ring only. The focus ring is the same colour at 2px, outside the row at a 2px offset with no fill, so selected and focused differ by weight and position, and a row that is both shows both. Rated on `container/surface` only.

**Hover (web only)** — the same mix at 8%: `background: color-mix(in srgb, var(--qf-brand-accent) 8%, var(--qf-container-surface))`. Always weaker than selected, never darker than it. No border. There is no token for it because hover does not exist on iOS or Android.

**A web table is a zebra table in a card (2026-12-20).** This reversed the ruled table of 2026-12-18. The table sits in one `container/surface` card at `radius/lg`; the header is `container/surface-1` with `overline`-weight labels in `text/secondary`; rows alternate `container/surface` and `container/background`, with no rules between them; hover is the 8% accent mix. Status sits in its own column as a pill (see *Status pill*). The pager is a row of small outline buttons.

**A list of deals or transactions is a card list, not a table.** One `container/surface` card per item at `radius/lg`, `spacing/xs` apart on `container/background`. The selected card expands in place; its actions are an outline button at medium beside the primary at large. Use the table for rows a customer scans down a column; use the list when each item is read on its own.

**Selected inside a tinted panel** — a nav item or the current step on a `container/surface-1` panel is `container/surface` under a 1px `brand/accent` border, not the `action/selected` tint: the tint measures about 1.03:1 on `surface-1` and disappears. A segmented control keeps the tonal selection.

**Progress and steps take success, never the brand.** A progress bar's fill and a finished step's mark are `feedback/success-text` (4.51:1 on `surface-1` in light; `feedback/success` itself is a graphics value and too weak on a tinted panel). The current step's mark is `text/primary`. An upcoming step is `text/tertiary` on a `border/default` ring.

**Status pill** — `feedback/{status}-bg` fill, `feedback/{status}-text` label, an icon or dot with the word. Credit decisions map one way and are not to be re-argued: Approved is success (green), Pending is warning (amber), Declined is error (red), More information needed is info (blue, with the info icon).

**Label pill** — the status pill without its status icon, for a pill that names a direction or a note and not a state: `▲ Gain` on the success pair, `▼ Margin` on the error pair, `Optional` on the info pair. Same fill, label, radius and type as the status pill. The arrow is part of the label and stands in for the icon; a pill with neither arrow nor icon is allowed only when its word is the whole message (`Optional`). A credit decision is never a label pill: it keeps its icon.

**Busy button** — a button that started a call the customer waits on shows a ring before its label and keeps its label and fill: `aria-busy="true"`, a `icon/sm` (16) ring drawn at `border/width` in the label's own colour with one quarter open, `spacing/xs` before the label. The app ignores clicks while it is busy (the stylesheet does not block them) and it does not go to the disabled colours, which would say the action is unavailable. The ring turns once every 0.8s; under reduced motion it stands still. `quickfi.css` draws it for any `.qf-button-*` carrying `aria-busy="true"`. For a wait longer than about three seconds add a line of `text/secondary` saying what is happening.

**Icon button** — a glyph with no label, for an action repeated on every row of a list (edit, delete). Square at the control height of its size (`touch/control-height-md` on web, `touch/control-height` on mobile), `radius/md`, no fill and no border at rest, an `icon/md` glyph in `text/primary`; hover and pressed take the `action/selected` fill, as the text button does. A terminal one (delete) takes a `feedback/error-text` glyph and `feedback/error-bg` on hover and pressed. It always carries an accessible name (`aria-label`, `contentDescription`, `accessibilityLabel`). Use it only where the glyph is one a customer already knows; anywhere else the action is a text or outline button. `quickfi.css` has `.qf-button-icon` and `.qf-button-icon--danger`.

**Required field** — a `*` after the label text in `feedback/error-text` at the label's own size, with `aria-hidden="true"` on the star and `required` (or `aria-required="true"`) on the control so the mark is not colour alone. An optional field keeps the word `Optional` in `text/secondary`. Mark whichever is the minority on the form, never both on one field.

**Computed value** — a value the product calculates (an invoice total, an amount to finance) is a summary row: the name in `text/secondary`, the amount in `text/primary` in a `numeric*` role. It is never a read-only or disabled text input: a box says the customer can type in it, and a grey box says something is unavailable.

**Box inside a card** — a table or group that has to read as one unit inside a `container/surface` card takes a 1px `border/default` outline, `radius/lg` and `spacing/sm` (12) padding, no fill. `border/default` is a divider colour, so this is a grouping line and not a control boundary; never bind the outline to a `container/*` surface colour or to `border/control`, which is a field's stroke.

**Chip, at rest** — NO fill, a 1px `border/control` outline, `radius/md`, `text/primary` label in `controlLabel`. It was a `container/surface-1` fill until 2026-12-15: a grey chip beside a grey selected chip read as two disabled controls, and grey fill is the disabled mark in this system. Sits on `container/surface` or `container/background` only, the two layers `border/control` is rated on.

**Selected chip / tab** — `action/selected` fill, a 1px `brand/accent` border, `text/primary` label. A chip goes from `radius/md` to `radius/xl` when selected, with no check mark; a tab stays `radius/md` (see *Radius* above). The label is `text/primary`, not accent ink: `brand/accent` as text on its own tint drops to 4.38:1 for a red credit line in light and 3.74:1 across the seed sweep in dark. `action/selected` is brand-derived because a neutral grey selection reads as disabled — in dark mode the old static value measured 1.005:1 against `action/filled/disabled`. See `tokens/brand-engine.md`.

**Currency or rate** — pick the rung by how much of the screen the number is answering for, not by how big the number is. `numericXl` (20) is the amount a card is about and is mobile's ceiling; `numericXxl` (32) is the web-only hero. `numericLg` (16) sits level with `label` and `body`, so an amount can share a line with words without out-shouting them. `numericMd` (14) is the table cell and the list row's trailing amount. `numericSm` (12) is a secondary figure beside a larger one. `numericXs` (10) is numerals only — chart axis ticks, dense grid captions — and never words. Tabular figures on, `text/primary`.

---

## Self-check before you ship

| Pairing type | Minimum |
|---|---|
| Normal text on its background | 4.5:1 |
| Large text (18pt+) and graphical objects | 3.0:1 |
| One surface reading as distinct from another | 1.10 |

Disabled control labels are exempt from the text minimum.

Two failures that are invisible unless you look for them:

- **A dark token below the background.** Dark mode here is mid-grey elevated (`#222522`), not near-black. Anything darker than the background reads as a hole punched in the screen.
- **A bordered card on a tinted background.** Reads as a double outline. Pick fill separation *or* a border, never both.

---

## Platform components

**Feed tokens into the platform's own navigation components. Do not port one platform's container to the other.**

| | iOS | Android |
|---|---|---|
| Tab / navigation bar | `TabView` (Liquid Glass) | `NavigationBar` |
| Selected fill | system tint | `secondaryContainer` ← `action/selected` |
| Selected label and icon | `text/link` | `onSecondaryContainer` ← `text/primary` |
| Unselected | `text/secondary` | `onSurfaceVariant` ← `text/secondary` |
| State cue | tint **and** a non-colour cue | indicator **and** a non-colour cue |
| Non-colour cue | filled vs outlined icon, or `tabLabel` vs `caption` | filled vs outlined icon, or `tabLabel` vs `caption` |

Three reasons this is not a stylistic preference:

**The two platforms answer the same question differently.** iOS expresses hierarchy through translucency; Material 3 Expressive uses colour and weight, and has no translucent material for app surfaces. Replicating glass on Android does not read as brand consistency — it reads as an iOS app that was ported.

**Native components carry their own accessibility.** Dynamic Type, Reduce Transparency, Increase Contrast, backdrop adaptation and correctly-contrasting selection indicators all come free. A custom navigation bar opts out of every one of them, and you own the backdrop-contrast problem on a surface whose backdrop is whatever happens to scroll under it.

**Selection state must survive an arbitrary backdrop.** Always pair the colour change with a non-colour cue. Colour alone fails WCAG 1.4.1, and on a translucent surface the colour cue itself is not guaranteed — the same label can measure 4.6:1 over a white page and 2.7:1 over a dark card.

Two cues satisfy this, in order of preference:

1. **A filled versus outlined icon.** The platform-native answer on both, and what a native tab bar expects. Requires the icon set to actually ship both variants per tab.
2. **`tabLabel` selected, `caption` unselected.** The fallback when it does not — and it frequently does not, which is why this is written down rather than assumed. Both roles are 12/16, so there is no layout shift; the cue is **weight** (SemiBold vs Regular), which survives any backdrop, any credit line's surface wash, and greyscale.

**What the theme gives you, and what it does not.** Material resolves ONE type style for a nav label and applies it to both states — `NavigationBarItem` reads `NavigationBarTokens.LabelTextFont` (`labelMedium`, bound here to `tabLabel`) once, and only the *colour* animates per state. So the theme delivers the right size for free and delivers **no weight cue at all**. Cue 2 therefore costs a state-conditional style at the call site:

```kotlin
label = {
    Text(screenName, style = if (selected) QuickFiTheme.typography.tabLabel
                             else QuickFiTheme.typography.caption)
}
```

Cue 1 costs nothing at the call site by comparison: `NavigationBarItem` already takes `selectedIcon` and `icon` separately, so the state cue lands where Material expects it. **On Android, cue 1 is the cheaper path as well as the better one** — the preference order above is about correctness, and on this platform effort agrees with it. On iOS the asymmetry is sharper still: `TabView` draws no indicator and gives far less control over per-item label styling, so cue 1 is close to mandatory rather than merely preferred.

**Do not treat the indicator itself as the non-colour cue.** It is a fill, and since 2026-12-17 close to an invisible one on a nav bar: `action/selected` is a tint defined over `container/surface`, and against the `container/surface-1` a `NavigationBar` sits on it measures **1.03:1** in light and **1.25:1** in dark as static values, and as low as **1.03:1** across the credit lines once derived. Stock Material cannot draw the `brand/accent` border that carries a selected chip or row, so on a nav bar the pill is decoration at best — an accepted gap, chosen over a second selection token. The selected/unselected label delta is no better on its own: `text/primary` against `text/secondary` is 1.76:1 in light and **1.13:1** in dark, which is why a nav bar relying on colour alone had a selected tab indistinguishable from its neighbours.

Cue 1 above is therefore not optional on Android: the filled-versus-outlined icon is the selected state.

What *does* cross platforms: the tokens, the type roles, the iconography, the copy, and the information architecture. That is what makes it recognisably the same product. The container is not.

---

## Web

The token layer carries over unchanged. Six differences:

- **Links need a non-colour cue.** Colour alone fails WCAG 1.4.1. Add an underline.
- **The focus ring is mandatory and frequently seen** — a keyboard user's only orientation cue.
- **A disabled button may be `aria-disabled="true"` instead of `disabled`** — it stays focusable, so a screen reader can reach it and say why. `quickfi.css` styles both the same; CSS cannot stop the click, so the app must ignore activation on an `aria-disabled` button.
- **Forced colours (Windows High Contrast) removes every fill.** `quickfi.css` gives buttons, surfaces and the badge a transparent edge that the system paints in that mode, and draws filled buttons solid in the user's own `ButtonText`/`ButtonFace` so primary still reads as primary. Never set `forced-color-adjust: none` with your own colours — that overrides the palette the user chose.
- **Surface layers become max-width containers.** Keep a consistent container rhythm or the background tint starts reading as dead space.
- **Layout steps at 600 / 720 / 1100 px (min-width); 720 is where tables stack.** Content sits in a container of at most 1280px (`--qf-container-max`) with a 16px gutter, 24px from 720 up (`--qf-gutter`). The breakpoints are numbers, not variables — CSS ignores `var()` inside a media query.

---

## Known gaps

- **Hover exists only on the filled tier.** `action/filled/{intent}-hover` is web-only; mobile has no hover. Outline and text tiers hover with their pressed fills. **Do not invent additional hover values.**
- **Elevation is scaffolding, not token data.** The three shadow levels (`lifted`, `raised`, `floating`; `flat` casts none) live in each platform's hand-written layer (`QuickFiElevation`, `--qf-shadow-*`) rather than in `tokens/values.json` — a composite shadow does not fit the float-only token schema. The recipes are documented in *Elevation* above and must be changed in all three places together.

---

## When a value is missing

**Do not invent one.** This system exists because a value was once invented to solve a real contrast problem, and it moved the brand 12.6° off-hue while making the shipped pairing 15% worse.

Instead:

1. Check whether an existing token covers the case — the pairing table is the fastest route.
2. If nothing fits, say so explicitly in your output and name what is missing.
3. Propose a value *with its measured contrast against the surfaces it will sit on*, and flag it as a proposal requiring a token addition.

A named gap is useful. A silently invented value is how a design system dies.

