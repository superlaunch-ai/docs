# Brands UI — alternative design spec

Status: draft for product review. Scope: Brand create and edit, and the Brand view page. The Brands list changes only for the empty state and the card content.

Source of truth for fields: the MCP tool input schemas in `mcp/superlaunch_mcp/schemas.py` (`BrandCreate`, `BrandUpdate`, `BrandKitUpdate`, `StructuredBrandKit`, `BrandProfileResult`), and the UI models in `frontend/src/api/models.ts`.

Design tokens: `frontend/src/styles/global.css`. Dark theme only. Font: Inter for body, Space Grotesk for headings, IBM Plex Mono for codes and tags.

## 1. What a brand is for

A brand is the business identity that people and agents reuse. It holds:

- Who the business is (name, website, industry, description, markets, languages).
- How it presents itself (main message, tagline, colors, fonts).
- How it sounds (voice traits, writing guidance, up to three verifiable proof points).

Users:

- Marketers and founders: create and check the brand once, then reuse it when they launch ads.
- Agents (through MCP `brands_create`, `brands_update`, `brands_get`, `brands_list`): read the brand before they write creative, and update it when the user asks.

A brand also groups ad accounts (`BrandRecord.accounts`) and is the context for memory and launches.

## 2. Data model

Limits come from the MCP schema. The UI must not allow more than the MCP accepts.

| Field | Type | Required | Limits | Source |
|---|---|---|---|---|
| name | string | yes | 1–200, must contain a non-space character | Both |
| website | URL string | no | max 500 (MCP does not check URL form) | Both |
| industry | string | no | max 200, from industry list in UI | Both |
| description | text | no | UI max 2000; MCP max 10,000 | Both (limits differ) |
| markets | list of labels | no | max 50 items, each 1–100 chars | Both (create only in UI) |
| languages | list of labels | no | max 50 items, each 1–100 chars | Both (create only in UI) |
| status | string | system | e.g. `active` | MCP and core only |
| kit.positioning | string | yes, inside kit | 1–300 chars | Both |
| kit.tagline | string | no | max 160 | Both |
| kit.colors | list of 5 roles | no | roles: primary, secondary, accent, background, text; unique roles; name 1–80; hex `#RRGGBB` | Both |
| kit.typography.heading_font | string | no | max 120 | Both |
| kit.typography.body_font | string | no | max 120 | Both |
| kit.voice.traits | list | no | max 5 | Both |
| kit.voice.guidance | text | no | max 500 | Both |
| kit.proof_points | list | no | max 3 strings | Both |
| kit version | integer | system | `active_kit_version`, starts at 1 | MCP read, UI read |
| accounts | list of ad accounts | system | linked by the ad-account side | UI API exists, not shown |
| brand files | file metadata (kind, mime, checksum, kit version) | optional | stored in core `brand_files` | Core only; no brand page or MCP tool shows them |

### Fields that exist in one surface only

MCP supports and the UI does not show:

- `markets` and `languages` on edit and on the view page (UI only lets you enter them on create, and never shows them afterwards).
- `status` on the view page.
- `active_kit_version` on the view page.
- Brand files (core model). No MCP tool or UI page reads or writes them.
- Partial kit updates with explicit null clears (for example clear one font only). The UI always sends the full kit.

UI shows and MCP does not:

- `industry` on the brand list is shown in the UI, but `brands_list` (`BrandSummary`) returns no industry, so an agent cannot read it from the list.
- Ad accounts linked to a brand (`getBrandAccounts`, `/brands/{id}/ad-accounts`) are fetched by the UI query layer but no component renders them.

## 3. Problems in the current UI

Files are under `frontend/src/features/brands/`.

1. **Edit form cannot change markets or languages.** `BrandEditPage.tsx` and `brand-edit-model.ts` do not include them, so a value entered on create is never shown again. The view page does not show them either.
2. **Description limit mismatch.** `BrandDetailsFields.tsx` and `NewBrandPage.tsx` cap description at 2000 characters. The MCP accepts 10,000. An agent can write a longer description than a person can edit.
3. **Positioning is required only by HTML.** `BrandMessagingFields.tsx` uses `required` on "How your brand stands out". `planBrandProfile` in `brand-edit-model.ts` does not check it. A blank value is sent and the server error is shown only as the generic "could not be saved" message.
4. **Generic save error.** `BrandEditPage.tsx` shows "The brand could not be saved. Your changes remain in the form." for every failure. A person cannot tell a validation error from a network or permission error.
5. **Create and edit use different forms.** `NewBrandPage.tsx` has its own fields and its own error handling. Create does not show the messaging, colors or fonts. The user must go to edit after create. The copy says "After creating the brand you can add messaging, colours and fonts" and mixes British and US spellings ("colours", "colors").
6. **Lack of structure on the edit page.** `BrandEditPage.tsx` has three long panels (details, messaging, colors and fonts) with no progress or summary. Save is in the side column, so a long form loses it on small screens.
7. **Color inputs are three controls per role.** `BrandVisualFields.tsx` shows a color picker, a name and a hex code for each of five roles, always. The "Preview" label is on the picker. Five roles with empty values make a long, noisy grid.
8. **Tag input is hard to use.** `BrandVoiceInputs.tsx` (`TagInput`) adds on Enter or comma. The limit message "Trait limit reached" is only a placeholder.
9. **Key claims lack a clear empty state.** The "Key claims" list shows "No claims added." and an "Add claim" button. There is no text that says why the claims matter.
10. **View page shows "Not added" for many fields.** `BrandDetailPage.tsx` shows "Not added" for empty website, industry, fonts and message. It does not say what the person should do next.
11. **View page has no change history.** It shows no `updated at`, no version, and no sign of who or what changed the brand.
12. **Brand list card shows description as-is.** `BrandsPage.tsx` shows `brand.description` with no line limit. Long text makes uneven cards.
13. **Industry select depends on a remote list.** `IndustrySelect.tsx` disables the field while the list loads or fails. On error the field is disabled with a small message, so the person cannot correct the value.
14. **No unsaved-changes guard.** Leaving the edit page with changes discards them with no warning (the Cancel link navigates directly).
15. **Accessibility.** The color hex input has `aria-label` and a visible label, both saying "hex value" in different ways. The remove buttons are labelled "Remove key claim 1" but the list items have no heading.

## 4. The alternative

### 4.1 Overview flow

List → New brand → View → Edit → back to View.

- The view page is the home of a brand. Edit is a separate page with the same sections as the view, in the same order.
- Create uses a short form: only what is needed to start (name, website, industry, description). After create the app opens the view page at the "Set up" state, which lists the empty sections and links to each one. No extra form is needed on create.
- A single section model is used on create (optional section), edit and view.

### 4.2 Brand create

Route: `/app/brands/new`. One column of sections. Side column on desktop with Create and Cancel.

Section order:

1. **Basics** — Name (required), Website, Industry (select), Description (max 2000 in UI; 10,000 is not shown).
2. **Where and in what language** — Markets (tags), Languages (tags). Shown as optional with helper text "Used to choose where and in which language ads run."

Validation:

- Name is required. Message: "Enter a brand name." (shown under the field and in the side column).
- Name contains only spaces: "Use letters or numbers in the brand name."
- Website is not a valid URL: "Enter a full web address, such as https://example.com."
- Description over 2000: counter shows "2000 of 2000 characters" and blocks typing.
- Tag limit reached: "You can add up to 50 markets." (same for languages).
- Server error: show the server's message in plain text under the field (for example "This brand name is already used in this workspace."). If the request failed, show "We could not create the brand. Your input is kept. Try again."

Side column: title "Create brand", one-line purpose, Create button (primary), Cancel link, error summary with links to fields (`aria-live="polite"`).

After success the app shows the view page with a banner: "Brand created. Add messaging, colors and fonts when you are ready."

### 4.3 Brand edit

Route: `/app/brands/$brandId/edit`. Same sections as the view page, in the same order. Each section can be edited in place as a group: the section shows its current values and an "Edit" button that opens its fields.

Why: a person sees what they change, and a save covers one part at a time. The whole page still saves in one request (the API takes one brand profile write), so the design shows "Save changes" in a sticky footer and keeps the draft for all sections.

Sections in order:

1. Basics (name, website, industry, description).
2. Markets and languages.
3. Message (positioning, tagline, key claims max 3).
4. Voice (traits max 5, writing guidance max 500).
5. Colors (five roles, shown as swatches; edit opens the roles table).
6. Fonts (heading, body).

Rules:

- Unsaved changes: a bar above the footer says "You have unsaved changes in 2 sections." Section headers show a dot for each changed section. Cancel asks "Discard 2 unsaved changes?" before leaving. Browser "leave page" warning is shown when there are unsaved changes.
- Positioning is required on save. Message: "Enter how your brand stands out. This is needed for agents to write on brand." Field is marked as required, and the save button moves focus to the first invalid section.
- Color rows: a role with no name and no hex is skipped on save. A role with only one of name or hex shows "Enter a name and a six-digit color code, such as #4BA85C." under the row.
- Tags: Enter, comma or Add adds a tag. Limit message under the field: "Up to 5 traits. Remove one to add another."
- Save error: show the reason from the server when it is a validation error, and "Your changes are kept. Try again." for other failures. Show "Saved" for 3 seconds on success and then return to view.
- Conflict: if the brand changed after the page loaded (new `activeKitVersion` from the server), show a notice: "This brand changed while you were editing. Review the new version before you save." with "Load latest" and "Keep my changes" buttons. (The current API does not send a version with a write; see open questions.)

### 4.4 Brand view page

Route: `/app/brands/$brandId`. Header: brand name, website (link), status badge (active), and Edit button. Under the header: "Brand version 4 · Updated 2 hours ago by Claude (agent)".

Layout (desktop: two columns, 8/4 split; mobile: one column):

Main column:

1. **Summary card** — description, industry, markets, languages (chips), website.
2. **Message** — main message, tagline, key claims (numbered list, max 3).
3. **Voice** — traits (chips), writing guidance.
4. **Colors** — five role swatches in one row, each with role, name and hex. Empty role shows "Not set".
5. **Fonts** — heading font and body font, shown as text in that font when a name is set. Font sample is text only; no webfont loading.
6. **Used in** — ad accounts linked to this brand (name and provider). Empty: "No ad accounts use this brand yet. Connect an ad account to start."
7. **Files** — (only when the data supports it; see 4.6).

Side column:

- **Setup** — checklist: Basics ✓, Markets and languages, Message, Voice, Colors, Fonts. Each item links to the matching edit section.
- **Changes** — last 5 changes (see 4.5).

### 4.5 How an agent's changes show to a person

Data: `brands_update` returns the new profile. The UI does not store a change log yet. Proposed: show "Last changed by Claude (agent) at 10:42" from the brand's activity records, with the sections that changed. This needs an activity read for brand targets (core `activity.py` records MCP tool calls with `target_type="brand"`). Until that exists, the view shows only "Updated at" and the version number.

When a change came from an agent, the view page shows a banner for 24 hours: "Claude updated Message and Colors 12 minutes ago. View changes." The banner links to the Changes list in the side column.

The Changes list shows: time, actor (person or agent), sections changed. It does not show full values in the list. The person opens a change to compare before and after values for that section.

### 4.6 Files and assets

Brand files exist in core (`brand_files`: kind, mime type, checksum, kit version). No brand page or MCP tool uses them today. The alternative shows a "Files" section only when the API returns files. Each file shows kind, file name, type, date and the kit version it belongs to. No file preview in the brand page. Deleting or replacing files is not in this scope.

Empty state: no section is shown (the section is absent, not empty), so the view stays clean.

### 4.7 States

1. **Empty list** (`/app/brands`, no brands): title "No brands yet". Text: "A brand holds the name, message, colors and voice that Superlaunch uses for your ads and agents." Primary button "Create brand". Secondary text link "What a brand is used for".
2. **New brand**: form with Basics and Markets and languages. Create button disabled until name has text.
3. **Edit with unsaved changes**: section dot, unsaved bar, sticky footer with Save and Discard.
4. **View with all data**: all sections as in 4.4.
5. **View with little data**: header, description and Setup checklist. Each empty section shows one line and an "Add" link. No "Not added" repeated in every row.
6. **Loading**: skeleton for header and the first two sections. Text "Loading brand…" for screen readers.
7. **Error**: a panel with the title "Brand couldn’t be loaded", the cause in one line ("Check your connection, then try again.") and "Try again" and "Back to brands" buttons.
8. **No permission**: title "You can read this brand but not change it." (when the brand is read-only for the person) — Edit is hidden. If the person cannot read the brand: "This brand is not shared with you. Ask the brand owner for access." Returns 404-style copy with no brand name.

### 4.8 Brands list

Card: name, website (single line, truncated), industry, first line of description. Clamp the description to two lines so cards stay even. Add status badge when not active. Empty state as in 4.7.

## 5. Notes on tokens and components

- Use `sl-panel` for sections, `sl-control` for inputs, `rounded-control` (6px) for buttons, `rounded-panel` (8px) for panels.
- Colors: page `#0b0e11`, raised `#12161b`, hover `#161b21`, border `#232a31`, text `#e8ebed`, dim `#8a949d`, accent `#e8a33d` (primary buttons), danger `#f0705e`, success `#6cc47a`.
- Headings: Space Grotesk. Body: Inter. Codes, hex values, tags: IBM Plex Mono.
- No gradients, glass, floating shadows or decorative illustrations.
- Touch targets at least 44px high.

## 6. Open questions for the product owner

1. Should markets and languages be editable after create? The MCP supports them. Is there a reason the UI hides them?
2. Description limit: keep 2000 in the UI and accept that agents can write up to 10,000, or raise the UI to 10,000?
3. Should positioning be required for a brand to be saved, or can a brand be saved as a draft with no message?
4. Is there a version or conflict check on writes? The API does not take a version. Should the UI send `active_kit_version` to avoid overwriting an agent's change?
5. Is a change history (who or what changed a brand, and when) in scope? It needs an activity read per brand.
6. Should brand files be shown in the product at all? Core has the model. Who uploads them, and through which route?
7. Which ad accounts are shown under "Used in"? All linked accounts, or only the ones the person can read?
8. Who may edit a brand: the creator only, or all writable team members (MCP says the creator gets write access)?
9. Should `status` be shown in the UI? The MCP and core return it. No MCP tool in `brands_*` changes it.
10. Should `brands_list` return `industry` so the agent and the list match?
11. Spelling: the product copy mixes "colours" and "colors". Which spelling is the house style?

## 7. Figma boards

File: "Superlaunch — Brands UI (alternative)", key `80FgoVF7bf1nlYN3ENFgcE`, page "Page 1".
URL: https://www.figma.com/design/80FgoVF7bf1nlYN3ENFgcE

| Board | Node id | Contents |
|---|---|---|
| 1. Overview | 1:51 | Flow list, create, view, edit; section order; notes |
| 2. Create and edit | 3:2 | Edit brand (main state); states row 3:182: new brand, validation error, leave with unsaved changes |
| 3. View brand | 4:2 | View with all data; little-data state 4:122; change history state 4:159 |
| 4. List and states | 5:2 | Brands list cards; empty list, loading, error, no permission |

Sample brand names and values are invented. Fonts: Space Grotesk (headings), Inter (body), IBM Plex Mono (codes, tags). Colors are the tokens in `frontend/src/styles/global.css`.
